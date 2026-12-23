gpui_scheduler: Dropping a `DedicatedExecutor` no longer cancels submitted
work. [Migrate cancellation and custom schedulers](#migration).

## Start a dedicated session

Keep the `Task` handles and drop them to cancel individual submissions.
Queued and parked work can now finish after the executor is dropped.
Detached work runs independently and can keep the worker alive indefinitely
if it remains parked on an external wake source.

Replace `Scheduler::spawn_dedicated` and `Scheduler::spawn_dedicated_with`
with `Scheduler::start_dedicated_session`. Allocate a fresh session ID and
call `DedicatedExecutor::start_thread(self, session_id, options)`
instead of the free `spawn_dedicated_thread` helpers.
For a custom queue, use `DedicatedExecutor::from_dispatch(session_id, dispatch)`
to enqueue runnables without blocking. Run and drop them on the same session
thread. Keep draining the queue while any submitted future can still wake.
Dropping a worker startup callback before it runs cancels the queued work.

The `gpui_scheduler` feature `wasm-threads` is deprecated and has no effect.
Remove it from your dependency features. `gpui_platform_web` still uses
`multithreaded` to enable Web Workers.

Applications can keep using `executor.dedicated().spawn(...)` or `.executor()`.
Dedicated task outputs now require `Send` but no longer need `Sync`.
On real workers, panics propagate to the task's awaiter rather than stopping
the session. Under `TestScheduler`, panics unwind the scheduler so detached
tasks cannot silently swallow failed assertions.

`Task::downcast` has been removed. Dedicated tasks return their concrete
output directly. If you explicitly boxed a result as `dyn Any + Send + Sync`,
use `task.await.downcast::<T>()` and handle the result instead of calling
`task.downcast::<T>().await`.
