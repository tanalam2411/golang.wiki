**Communicating Sequential Processes**


Sharing Memory
- Race Condition - When two or more threads compete for the same resource.d to
  - Are non-deterministic.
  - Hard to reproduce.
  - Hard to debug.
  - Few solutions around:
    - Semaphores - (Counter locks, so multiple threads can acquire resource) 
    - Mutexes(or Binary Semaphore) & locks - Lock is either acquired or released(so if one thread has acquired the lock other thread has to wait until lock has been released) 
    - Atomic ( an operation done by a computer is considered atomic if it is guaranteed to be isolated from other operations that may be happening at the same time.) operations
    - Compare and swap
    - Synchronization 















________________________________________________________________________-
Notes:
- In go values are passed to channel not reference, so pointers can't be passed to channels.
- If multiple process are listening to the channel, once one process reads the data from channel its gone(pop operation)
- Goroutines are not thread, they are light weight thread. They are in size of kbs so we can have thousands or millions of goroutines are a time.
- Go is by default synchronous I/O.
 