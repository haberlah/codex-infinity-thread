# Keeping a Codex conversation alive across hundreds of tasks

The most valuable thing I have built with Codex over the past few months is a single conversation. One working thread of mine ran for a week across more than a hundred pull requests on one compliance programme, and staying inside it was the entire point of the exercise. The agent carried the architecture in its head, the naming conventions we had settled on, the decisions we had already argued our way through, and, just as importantly, the long tail of approaches we had tried and abandoned. Every time I was tempted to open a clean thread for a fresh task, I reminded myself that doing so would mean re-onboarding a colleague who had sat in every meeting since the project began, and that the cost of that re-onboarding was almost always higher than the cost of letting the thread grow.

My desk has more than one coding agent on it. Codex and Claude Code stay open side by side on the same machine, and a good deal of my day goes on handing the same task to both, or letting one review what the other has written. They have different strengths, and working them in parallel is simply how I operate now. That detail matters for what follows, because when the Codex thread I am about to describe broke, the agent that put it back together was the other one.

Jason Liu describes the same habit in his "Codex-maxxing" write-up (Liu, 2026), where he talks about megathreads he has been compacting for months: long-running conversations that accumulate history, preferences, and old decisions until they stop feeling like chats at all. His list of working practices puts two recommendations close together, and on their own each one is sound. Keep your megathreads alive rather than starting over, and lean on the browser and computer-use tooling (`$browser`, `@chrome`, `@computer`) when a task needs the agent to actually drive a screen. What neither of us flagged early on is that those two habits compound in an awkward way: followed together for long enough, they quietly grow a file on disk large enough to lock you out of the very thread you have been so carefully tending. The rest of this post is about how that lock-out happens, why it is recoverable, and how I now keep a thread healthy enough to avoid it.

## The one thing that can lock you out

The first sign of trouble was mundane. After an ordinary restart, Codex Desktop simply refused to open, and every launch produced the same dialogue box before the window had even drawn itself:

```
A JavaScript error occurred in the main process
Uncaught Exception:
RangeError: Invalid string length
```

The reason it fails on launch, rather than at some later point, is that Codex automatically restores your most recent session when it starts. When the session it tries to restore is the one that has grown too large, the restore step throws before the interface is ready, so the application dies on every subsequent start as well. Force-quitting and relaunching changes nothing, because the app keeps reaching for the same broken session each time, and from the outside it looks for all the world as though a week of work has simply vanished.

The work had not vanished, and nothing had been deleted. Understanding why means looking at how Codex actually stores a session on disk, because the crash turns out to be a property of the file's size rather than any corruption of its contents.

## Where a Codex session lives

Codex writes each session to a JSONL file, one JSON object per line, under a dated path in your home directory:

```
~/.codex/sessions/YYYY/MM/DD/rollout-<timestamp>-<uuid>.jsonl
```

These "rollout" files are append-only transcripts of everything that happened in the conversation. The UUID in the filename matches an `id` recorded on the first line of the file, which is how the loader identifies a given thread. When the desktop app opens a session, its internal app-server reads the rollout off disk and assembles the whole transcript into a single JSON string to hand across to the UI, and it is that assembly step where everything comes apart.

The trouble is the single string. V8 and Node cap the maximum length of any one string at 536,870,888 bytes, a little over 512 MB (Node.js, n.d.), and that limit is not configurable from application code. My rollout had grown to 1.27 GB across roughly 32,000 lines, so the moment the app-server tried to concatenate it into one string, the length ran past the cap, V8 raised `RangeError: Invalid string length`, the exception went unhandled, and the main process fell over. The conversation itself was perfectly intact on disk; what had become impossible was the specific act of loading it the way the app insists on loading it.

## What actually fills 1.27 GB

A gigabyte is an enormous amount of text, and a week of dense engineering work does not come close to producing that much prose on its own, so I profiled the rollout by record type to find out where the weight was coming from. The answer was blunt. About 56% of the file was base64-encoded screenshots, another sizeable slice was redundant compaction snapshots that had long since been superseded, and the conversation proper, with all its messages, reasoning traces, and tool calls, accounted for only a few tens of megabytes. The thing I cared about keeping was a rounding error next to the thing that had broken the file.

The screenshots are a direct consequence of the computer-use and browser tooling. Every action the agent takes against a screen captures an image, and each capture is written into the rollout not once but twice. It appears first in the model-facing record, as a `data:image/...;base64,...` data URI tucked inside a `function_call_output`, which is the copy the model is meant to see on replay. It appears a second time in a display-only event record, as an MCP image block of the form `{"type":"image","data":"<base64>","mimeType":"image/jpeg"}`, which exists purely so the transcript can render the screenshot in the UI. Two full copies of every screen the agent ever looked at, accumulating silently over a week.

The two habits compound. The longer a thread runs the more turns it carries, and the more the agent drives a browser the more screenshots each turn deposits, so a long megathread that also leans on computer-use becomes an efficient machine for manufacturing a file that will eventually exceed the cap. Each piece of advice is sound on its own, which is what makes the combination easy to overlook: the file only runs away when a thread is both long-lived and heavy on screenshots, and by the time it is large enough to matter the habit is well established.

## The fix that works

Once the profile made it clear that most of the weight was screenshots, and that the model has no real need for week-old screenshots in order to carry on with today's task, the shape of the fix was obvious: take the images out and keep everything else. The only hard part is doing that surgery without breaking the session in some other way, and to get that right you have to understand how a resume actually works.

A Codex session resumes by stateless replay. There is no server-side memory of the conversation sitting somewhere waiting to be reconciled; on every single turn, Codex rebuilds the entire input from the local rollout and sends that to the model afresh. The file on disk genuinely is the context, which cuts in two directions at once. It means that trimming the file really does change what the model sees on the next turn, so you cannot be careless about what you remove. It also means that a careful trim is the whole job, because there is no hidden state anywhere else that could disagree with the file you have edited.

My first attempt was to keep each screenshot record structurally intact by swapping its payload for a one-pixel transparent PNG, on the theory that the record would still be a valid image and nothing downstream would notice. The session reloaded perfectly, which was encouraging right up until I sent a prompt and got back:

```
Invalid image in your last message. Please remove it and try again.
```

The replay had dutifully handed the model a one-pixel image, and the API rejects any image below a minimum size, so a structurally valid but tiny PNG gets me nowhere: it passes the loader and then fails the model call. The lesson was to **replace each screenshot with text rather than with a smaller image**. A text marker such as `[image removed to reduce session size]` is never treated as image data, so the loader assembles it without complaint and the model call has nothing to validate, and the model simply reads it as a note that a screenshot used to sit in that position, which is exactly the information it needs and nothing it can choke on.

With every screenshot rewritten to a text marker and the superseded compaction snapshots dropped, the 1.27 GB rollout came down to 152 MB, and every turn of the conversation was still present. The session reopened without complaint, the test prompt replayed cleanly, the agent still knew the architecture and the naming conventions and the dead ends, and I picked up the same thread where I had left it.

## Take the least first

Stripping screenshots is the obvious lever for a screenshot-heavy thread, but it is neither the only one nor always the gentlest, and a rollout that grew large for some other reason needs a more considered approach. The way I now think about slimming a file is as a ladder applied least-lossy first, where you climb only as far as you must and stop the instant the file is safely under the cap, so that you never throw away more context than the crash actually requires.

What makes the ladder work is the distinction between the records the model replays and the records that exist only for the transcript UI. The model-facing records are the conversation items themselves, the messages, the reasoning traces, the tool calls and their outputs, together with the single active compaction checkpoint, and touching any of these changes what the model sees. The display-only records are the event stream that drives the rendered transcript, and they never reach the model at all, which makes them the cheapest thing to discard. Holding that line in your head is what lets you trade away file size while spending context as slowly as possible, and it produces a natural ordering of moves.

1. **Drop superseded compaction checkpoints.** Each time you run Codex's `/compact`, it writes a checkpoint whose summary becomes the baseline for the resume, and on reload the newest checkpoint supersedes every older one. That makes the older checkpoints pure dead weight, still occupying space in the file while contributing nothing to what the model replays, so removing them reclaims room at no cost to context whatsoever.
2. **Replace images with text.** The large lever for any thread that has done real browser or computer-use work, swapping each base64 screenshot for a short text marker as described above; for most overgrown rollouts this single step does almost all of the work on its own.
3. **Truncate oversized text outputs.** Some single tool outputs are enormous in their own right, and these can be trimmed to a head and a tail joined by an elision marker. You lose the middle of a handful of large outputs and nothing structural, which keeps the shape of the conversation intact while still recovering meaningful space.
4. **Keep the header and the most recent turns.** Only as a genuine last resort do you drop the oldest turns outright, because this is the single step that sacrifices real conversation rather than redundancy or display data. When it does have to run, it cuts only on a user-message boundary, so that it never leaves a reasoning step orphaned from the turn it belongs to, an arrangement the API would reject on the next replay.

Two invariants hold at every rung of that ladder. The first line of the file, the `session_meta` record carrying the session `id`, has to survive untouched, because without it the loader cannot identify the thread it is being asked to open. And tool calls should stay paired with their outputs, though in practice Codex's own history normalisation will reconcile a stray pair on load if a trim happens to split one, so this is a guideline to respect rather than a tripwire that will detonate the session.

## Is it just me?

I was not the only one, which was the first thing I checked once my own thread was back. The same crash recurs across the Codex issue tracker, on more than one platform and from more than one cause. The closest case to mine is a macOS startup crash triggered by a single enormous line inside a rollout file (kaonis, 2026), which is the same shape as my own failure. On Windows, the identical `RangeError` has been traced to the desktop app's stdout aggregator overflowing V8's string limit while loading an image-heavy session whose rollout had passed 1.6 GB (inGramGames, 2026). Others describe the desktop app becoming unrecoverable on launch once a session crosses roughly 500 MB (raederhans, 2026). The pattern holds across machines and triggers, which told me this was a property of how Codex stores and loads sessions rather than anything peculiar to my setup.

What is missing is any official remedy. There is no merged fix, no documented size limit to warn you before you reach it, and no built-in repair command to reach for when you do. The nearest the tracker comes is a bug report showing that remote compaction can itself produce oversized records and leave a session unrecoverable, which floats a `codex debug prune-session` command as one possible fix (huzp611, 2026), but nothing of the sort has shipped. In its absence, the workaround circulating in the threads is to delete the offending rollout file, which solves the crash by destroying the very session you were trying to preserve. For anyone who keeps long threads on purpose, deleting the session is no remedy at all, since it throws away exactly what they set out to protect.

## A tool, so I never rebuild this under pressure

Having worked the procedure out once with a broken thread staring at me, I had no desire to reconstruct it from memory the next time it happened, so I turned it into a small Claude Code skill called [codex-infinity-thread](https://github.com/haberlah/codex-infinity-thread). The repair has to run while Codex itself is down, which is why it belongs with the other agent on my desk: Claude Code can invoke it even when Codex will not open. Underneath, it is two Python scripts with no external dependencies, so anyone can run them directly, with or without Claude Code. The first diagnoses a rollout and slims it along the ladder above, archiving the original before it touches anything and swapping the result in atomically, so the whole operation stays reversible if I do not like what it produces. The second verifies that the slimmed file is actually safe to load before I relaunch, so that I find out about any problem from a script rather than from a dialogue box on startup. Packaging the procedure this way is itself one of Liu's recommendations (Liu, 2026): when a workflow proves worth repeating, it is better turned into a reusable unit than left as something you have to remember how to do.

## Keeping the thread healthy

Being able to repair a broken rollout is reassuring, but the cheaper habit by far is not breaking one in the first place, and a few practices keep a long-lived thread well clear of the cap. Running `/compact` at natural boundaries in the work is the most useful of them, because it writes a fresh checkpoint that supersedes the heavy history, which keeps both the model's working context tight and the file size in check at the same time. Screenshot-heavy browser loops inside the one megathread deserve the same care, since they are the single largest contributor to file growth, and a long visual session is often better run somewhere it will not bloat the thread you mean to keep for months. It also helps to treat the rollout as a recoverable artefact rather than a sacred one, because it is a plain JSONL file that you can read, profile, back up, and trim, and seeing it that way takes a good deal of the fear out of an overgrown thread.

Liu is right that a long, well-tended conversation eventually stops feeling like a chat and starts behaving like a colleague who remembers everything. The wall this post is about is real, and a week of compounding screenshots will walk you straight into it, but it turns out to be a low wall once you understand what builds it, and getting over it never has to mean abandoning the thread on the other side.

## References

huzp611. (2026, May 23). *Remote compact can create huge compacted records and make session unrecoverable* [GitHub issue #24191]. openai/codex. GitHub. https://github.com/openai/codex/issues/24191

inGramGames. (2026, May 10). *Codex desktop main-process crash: RangeError: Invalid string length when loading sessions whose rollout JSONL exceeds V8's max string length* [GitHub issue #22004]. openai/codex. GitHub. https://github.com/openai/codex/issues/22004

kaonis. (2026, March 21). *macOS desktop startup crash when a rollout JSONL contains a huge single line* [GitHub issue #15411]. openai/codex. GitHub. https://github.com/openai/codex/issues/15411

Liu, J. (2026, May 10). *Codex-maxxing*. Jason Liu. https://jxnl.github.io/blog/writing/2026/05/10/codex-maxxing/

Node.js. (n.d.). *Buffer*. Node.js v26 documentation. Retrieved May 27, 2026, from https://nodejs.org/api/buffer.html

raederhans. (2026, April 29). *Codex Desktop becomes unrecoverable on launch when the most recent session rollout exceeds ~500 MB* [GitHub issue #20269]. openai/codex. GitHub. https://github.com/openai/codex/issues/20269

---

*Companion skill: [github.com/haberlah/codex-infinity-thread](https://github.com/haberlah/codex-infinity-thread) (MIT).*
