gpui_scheduler: `TestScheduler` now destroys tasks parked on external wake
sources when a test ends, on the test's own thread and even if the test
panics. Previously a late wake could run their destructors inside the waker's
call. Dropping the last handle to a `TestScheduler` on another thread, or
waking one of its local tasks there afterwards, no longer aborts the process.
