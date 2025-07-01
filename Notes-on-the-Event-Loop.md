Notes on [Jake Archibald on the web browser event loop](https://www.youtube.com/watch?v=cCOL7MC4Pl0)

The main thread is where javascript happens, where rendering happens, where the DOM lives.

The main thread has a deterministic order.

Take `setTimeout(_callback_, _ms_)`. The zero millisecond callback `setTimeout(_callback_, 0)` sets a task on the task queue at "zero" milliseconds, which is actually takes about 4 to 5 milliseconds by most browsers. The spec leaves the zero case up to the browser engine.

"Is it badly named? Yes. Are the arguments in the wrong order? I'd say so."

To keep a callback's interaction with the main thread deterministic we queue a task.

Render: Style parsing, parsing the render tree, painting the pixels.

A script runs as a task and it runs to completion before the main thread advances to rendering.

Code than manages rendering should not be done as tasks. They should be done as frames.

This is where the `requestAnimationFrame` comes in. RAF is the abbreviation.

RAF callbacks happen as part of the render steps, not as a task in the task queue.

The browser won't loop through the render step unless there is something to render. And the RAF is based on screen refresh rate.

User events are delivered by tasks.

But with network requests and timer-based you can batch work with RAF and save a lot of work.

RAF comes before processing CSS and before painting. 

A bunch of logic that makes small CSS changes doesn't change the performance of the rendering step. It can also mean that the later CSS change may overwrite some other CSS change in the same task. And a task that changes CSS in a RAF may happen before the rendering you expected.

Edge and Safari actually put RAF after paint. This is wrong.