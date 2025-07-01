Notes on [Jake Archibald on the web browser event loop](https://www.youtube.com/watch?v=cCOL7MC4Pl0)

# The Main Thread

The main thread is where javascript happens, where rendering happens, where the DOM lives.

The main thread has a deterministic order.

Take `setTimeout(_callback_, _ms_)`. The zero millisecond callback `setTimeout(_callback_, 0)` sets a task on the task queue at "zero" milliseconds, which is actually takes about 4 to 5 milliseconds by most browsers. The spec leaves the zero case up to the browser engine.

"Is it badly named? Yes. Are the arguments in the wrong order? I'd say so."

To keep a callback's interaction with the main thread deterministic we queue a task.

# Rendering

Render: processing CSS, parsing the render tree, painting the pixels.

A script runs as a task and it runs to completion before the main thread advances to rendering.

Therefore functions that manage rendering should not be done as tasks. They should be done as frames.

This is where the `requestAnimationFrame` (RAF) comes in.

RAF callbacks happen as part of the sequence of render steps, not as a task in the task queue.

The browser won't loop through the render step unless there is something to render. At a minimum, the screen referesh rate.

With network requests and timer-based you can batch work with RAF and save a lot of work.

RAF comes before processing CSS and before painting. 

A bunch of logic in a task that makes small CSS changes doesn't change the performance of the rendering step. It can also mean that the later CSS change may overwrite some other CSS change in the same task. And a task that changes CSS in a RAF may happen before the rendering you expected unless you assign both changes to a RAF.

Edge and Safari actually put RAF after paint. This is wrong.

# Microtasks

Originally created by mutation observers.

Then applied to Promise callbacks.

Promises are async. What does async actually mean?

Tasks are run from the queue one at a time.

Animation callbacks are run all in a frame, but any callbacks added to the animation queue are deferred to the next frame.

Microstasks are all run after the task queue empties, including any callbacks added in the processing of the microtasks already in that queue. This means that microtasks can actually block rendering if microtasks add more microtasks to the microtask queue, in a loop.

Fascinating example at the end of lecture. A click event by a user will add a task to the queue, then the queue empties when that task is done, enabling the microtasks to happen. A click event invoked by a script first adds the script to the queue, then the click task. So any other operations by the same script are going to happen before the microtasks. This has real-world implications for automated testing.