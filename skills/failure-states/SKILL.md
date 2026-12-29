---
name: failure-states
description: Loading and error screens. Open this first, even if the task looks routine, before building or reviewing a component, page, dashboard, form, streaming output or lazy-loaded part that loads or saves data. Makes screens behave when data is missing, slow, partial or refused, instead of going blank or showing something false. Also use when a screen goes blank, never finishes loading or shows zeros. For speed use fast-pages.
---

# Failure states

The normal case gets built because someone looks at it. These are the cases nobody looks at until a customer does. For a small edit to an existing screen, check only the states your change affects.

## Design five versions of every view

| State | Show |
|---|---|
| Waiting | A placeholder the size of the real thing |
| Nothing yet | Why it's empty and the next step |
| Failed | What happened, whether their work is safe, a way to retry |
| Partly loaded | What you have, with the gap marked |
| Old | The data, with its time |

### Never let a failure look like a zero
- **Breaks when:** a failed request falls back to an empty list, and the balance reads $0.
- **Check:** block the request in the browser. The screen should say it couldn't load.

## Rules

### Contain optional parts
A chart, map, 3D view or chat box shouldn't be able to take the page with it. Give each an error boundary and a simple fallback. In React, boundaries catch errors from rendering, effects and failed `React.lazy` loads. They don't catch clicks, timers or data requests, so catch those yourself, keep the error in state and show the same fallback.
- **Seen:** a 3D viewer needed a photo fallback for browsers and devices that couldn't run it.
- **Check:** block the widget's script, then only its data. Both show the fallback.

### Expect old tabs after a release
Someone with yesterday's page open will ask for files that no longer exist. Reload once, then show an error. Reloading without a limit traps them in a loop.
- **Check:** open the app, delete a built script from the server and visit the page that needs it.

### Undo what you showed early
If the screen updates before the server agrees, put it back when the server refuses, and say so.
- **Seen:** an app kept showing changes that had never been saved.

### Treat a stream that stops as unfinished
Wait for the explicit end message, then check why it ended. An AI reply that hits its length limit still ends normally. With Claude, only a `stop_reason` of `end_turn`, or a `stop_sequence` you set, means a finished reply; `max_tokens`, `refusal` and the rest don't. Save it as complete only if both are right.
- **Seen:** AI summaries that were cut off halfway were saved as if they were whole.
- **Check:** set a very low length limit. The result is marked incomplete and isn't saved as finished.

### Protect what people typed
Keep the form filled after an error, put the message beside the field, and stop a second click sending it twice. Clearing an optional field must really clear it.

### Assume browser features can refuse
Storage, clipboard, notifications and graphics can throw in private windows or locked-down browsers. Wrap them, and carry on without.

### Keep component structure the same on every render
In React, call every hook before any early return.
- **Seen:** a dashboard crashed the moment its data arrived, because one hook came after the "still loading" return.
- **Check:** watch each page go from loading to loaded, not only one state.

### Say why access was refused
Signed out, not allowed and plan expired are three different messages with three different next steps.

## Try it with ugly data

One letter and sixty letters. No spaces. Another alphabet. Zero, one and ten thousand items. Negative amounts. Every optional field missing.

## By architecture

**3-tier:** the likely failures are a slow query, an expired session and an old tab. Cover those first.

**Microservices:** some of a page's sources will be down while others are fine. Let the layer that gathers them return what it has, with a list of what's missing, and have the page mark those parts.

## Finish

List each view with the states you saw working and how you triggered them. Mark any you didn't try.
