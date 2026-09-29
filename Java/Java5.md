Absolutely. **Stage 5 — Multithreading & Concurrency** is the final major part of our Core Java foundation, and for a **3-year Java/Spring Boot interview**, this is an important area.

The interviewer usually doesn't expect you to build a complex concurrent system. They want to know whether you understand:

* How threads work
* How multiple threads interact with shared data
* Why race conditions happen
* How synchronization works
* What deadlocks are
* Why thread pools exist
* `ExecutorService`
* `Callable` / `Future`
* `CompletableFuture`
* Basic concurrent collections
* Practical production scenarios

Let's go from fundamentals → advanced → interview scenarios.

---

# 🚀 Stage 5 — Multithreading & Concurrency

## Roadmap

1. Process vs Thread
2. Why Multithreading?
3. Creating a Thread
4. Thread lifecycle
5. `start()` vs `run()`
6. `Runnable`
7. `Callable`
8. Thread naming
9. `sleep()`
10. `join()`
11. Race conditions
12. Critical sections
13. Synchronization
14. Synchronized method vs block
15. Intrinsic locks / monitors
16. Atomic variables
17. `volatile`
18. Visibility vs atomicity
19. `Lock` / `ReentrantLock`
20. `ReadWriteLock`
21. Deadlock
22. Starvation
23. Livelock
24. ExecutorService
25. Thread pools
26. `submit()` vs `execute()`
27. Callable + Future
28. Future limitations
29. CompletableFuture
30. Chaining async operations
31. Combining async operations
32. Exception handling in CompletableFuture
33. ConcurrentHashMap
34. Synchronization vs concurrency utilities
35. Parallel streams
36. Production scenarios
37. Common interview traps

---

# 1. Process vs Thread ⭐⭐⭐⭐⭐

A **process** is an executing program with its own memory/resources.

A **thread** is an execution path within a process.

Example:

```text id="2g5c52"
Java Application / Process
│
├── Thread 1
├── Thread 2
├── Thread 3
└── Thread 4
```

Threads within the same process generally share resources such as heap memory.

But each thread has its own:

```text id="l7e0kw"
Stack
Program Counter
```

### Interview answer

> A process is an independent execution environment, while a thread is a lightweight execution unit within a process. Threads in the same process share resources such as heap memory but have their own execution stack.

---

# 2. Why Multithreading?

Suppose a Spring Boot API needs to:

```text id="4gk4sl"
1. Fetch customer
2. Fetch order history
3. Fetch recommendations
4. Call notification service
```

Some operations may be independent.

Instead of doing everything sequentially:

```text id="v8w8b6"
Customer ──→ Orders ──→ Recommendations ──→ Notification
```

you might execute independent work concurrently:

```text id="7k1q7v"
             ┌── Customer
             │
Request ─────┼── Orders
             │
             └── Recommendations
```

This can improve throughput/latency when the workload and resources benefit from concurrency.

### But:

More threads ≠ automatically more performance.

Too many threads cause:

* context switching
* memory overhead
* contention
* scheduling overhead

---

# 3. Creating a Thread

There are two traditional approaches.

## Extending Thread

```java id="9g4h7y"
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println("Running");
    }
}
```

Then:

```java id="4j6f34"
MyThread thread = new MyThread();

thread.start();
```

---

## Implementing Runnable ⭐⭐⭐⭐⭐

Preferred when you simply want to define work:

```java id="pj4qz7"
class MyTask implements Runnable {

    @Override
    public void run() {
        System.out.println("Running");
    }
}
```

```java id="v7o3fw"
Thread thread = new Thread(new MyTask());

thread.start();
```

### Why prefer Runnable?

Java supports single class inheritance.

If you extend `Thread`, you've used your inheritance slot.

With `Runnable`, your class can still extend another class.

Also, `Runnable` separates:

```text id="1e3qv8"
Task
  ≠
Thread
```

That's an important design principle.

---

# 4. Thread Lifecycle

Conceptually:

```text id="3ixxbr"
NEW
 ↓
RUNNABLE
 ↓
RUNNING
 ↓
TERMINATED
```

There can also be waiting/blocking states:

```text id="m52a7b"
RUNNABLE
   ↓
BLOCKED
WAITING
TIMED_WAITING
```

Java exposes these through:

```java id="f7my5p"
Thread.State
```

For example:

```java id="k1e0cc"
Thread.State state = thread.getState();
```

Possible states:

```text id="3a20ck"
NEW
RUNNABLE
BLOCKED
WAITING
TIMED_WAITING
TERMINATED
```

### Important

Java's `RUNNABLE` state can encompass a thread that is ready to run as well as one actually running, depending on JVM/OS scheduling.

---

# 5. `start()` vs `run()` ⭐⭐⭐⭐⭐

Very common interview question.

Correct:

```java id="a7g1yt"
Thread t = new Thread(() -> {
    System.out.println("Task");
});

t.start();
```

`start()` asks the JVM to start a new thread of execution.

But:

```java id="7pjq5a"
t.run();
```

is simply a normal method call.

It does **not** create a new thread.

### Remember:

```text id="qbg1t5"
start()
 ↓
new thread
 ↓
run()
```

Whereas:

```text id="6n4w0d"
run()
 ↓
normal method call
```

---

# 6. Runnable ⭐⭐⭐⭐⭐

`Runnable` is a functional interface:

```java id="m38uz2"
@FunctionalInterface
public interface Runnable {
    void run();
}
```

Therefore:

```java id="6xrxuo"
Runnable task =
        () -> System.out.println("Hello");

Thread thread = new Thread(task);

thread.start();
```

This connects directly to **Stage 3 — Java 8**.

---

# 7. Callable ⭐⭐⭐⭐⭐

`Runnable` doesn't return a result.

`Callable` can.

```java id="q5yq4c"
Callable<Integer> task = () -> {
    return 10 + 20;
};
```

The result is retrieved through a `Future`.

We'll see this shortly with `ExecutorService`.

### Difference

| Runnable                                 | Callable                     |
| ---------------------------------------- | ---------------------------- |
| `run()`                                  | `call()`                     |
| No return value                          | Returns a value              |
| Cannot directly throw checked exceptions | Can throw checked exceptions |
| `void`                                   | Generic return type          |

---

# 8. Thread Naming

Useful for debugging production systems.

```java id="f2wzgi"
Thread thread = new Thread(
        () -> System.out.println("Working"),
        "Payment-Thread"
);

thread.start();
```

You can also:

```java id="5nwy1k"
System.out.println(
    Thread.currentThread().getName()
);
```

In production debugging, meaningful thread names can make logs and thread dumps much easier to understand.

---

# 9. `Thread.sleep()` ⭐⭐⭐

```java id="1p3yib"
Thread.sleep(1000);
```

The current thread enters `TIMED_WAITING` for approximately the requested duration, subject to scheduling.

### Important interview point

`sleep()`:

* doesn't release locks held by the thread
* pauses the current thread
* throws `InterruptedException`

Example:

```java id="8z8c82"
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

That last line is an important best practice: **restore the interrupted status** when you catch `InterruptedException` and aren't handling the interruption in another appropriate way.

---

# 10. `join()` ⭐⭐⭐

Suppose:

```java id="7p5cl7"
Thread t = new Thread(() -> {
    // work
});

t.start();

t.join();

System.out.println("Main continues");
```

`join()` causes the current thread to wait for `t` to terminate.

Conceptually:

```text id="y5r3js"
Main thread
    |
    | start
    ↓
Worker thread
    |
    | work
    ↓
  finish
    |
    ↓
Main continues
```

---

# 11. Race Condition ⭐⭐⭐⭐⭐

This is one of the most important concepts.

Suppose:

```java id="5hy3yn"
class Counter {

    int count = 0;

    void increment() {
        count++;
    }
}
```

You run:

```java id="u8wq3r"
Counter counter = new Counter();
```

and two threads execute:

```java id="ux9j0c"
counter.increment();
```

You might expect:

```text id="i2h8xk"
0 → 1 → 2
```

But:

```java id="3f0hr2"
count++;
```

is not one indivisible operation.

Conceptually:

```text id="r84j9v"
Read count
   ↓
Add 1
   ↓
Write count
```

Two threads can interleave:

```text id="o7bq0e"
Thread A       Thread B

read 0
               read 0
add 1
               add 1
write 1
               write 1
```

Final result:

```text id="nh0o5v"
1
```

instead of:

```text id="i9jv5g"
2
```

That's a **race condition**.

---

# 12. Critical Section

A critical section is code that accesses shared state and must be coordinated to preserve correctness.

Example:

```java id="5o8i9v"
void increment() {
    count++;
}
```

If multiple threads execute it concurrently, it needs appropriate synchronization/atomicity.

Think:

```text id="2ckk75"
Shared data
    ↓
Critical section
    ↓
Synchronization / atomic operation
```

---

# 13. Synchronization ⭐⭐⭐⭐⭐

The simplest solution:

```java id="yr9j3e"
class Counter {

    private int count = 0;

    synchronized void increment() {
        count++;
    }
}
```

Now only one thread at a time can execute that synchronized method for the same object's monitor.

---

# 14. Synchronized Method vs Block

### Method

```java id="6c0o9k"
public synchronized void increment() {
    count++;
}
```

Locks the monitor associated with the current object (`this`).

### Block

```java id="ysj8vh"
public void increment() {

    synchronized (this) {
        count++;
    }
}
```

Same basic lock in this example.

But you can lock on a dedicated object:

```java id="c67e1f"
private final Object lock = new Object();

public void increment() {

    synchronized (lock) {
        count++;
    }
}
```

This gives you more precise control over what is protected.

---

# 15. Intrinsic Locks / Monitors ⭐⭐⭐⭐

Every Java object can be associated with an intrinsic lock/monitor.

When you do:

```java id="sl0r1v"
synchronized (lock) {
    // critical section
}
```

the thread must acquire that object's monitor.

Conceptually:

```text id="g7j3m2"
Thread A
   ↓
acquire lock
   ↓
critical section
   ↓
release lock
```

If Thread B wants the same monitor:

```text id="c3j6bq"
Thread B
   ↓
waits / BLOCKED
   ↓
lock available
   ↓
acquire
```

---

# 16. Atomic Variables ⭐⭐⭐⭐⭐

For simple atomic operations, Java provides:

```java id="8l0p5u"
AtomicInteger
AtomicLong
AtomicBoolean
```

Example:

```java id="4w6yte"
AtomicInteger counter =
        new AtomicInteger(0);

counter.incrementAndGet();
```

No explicit `synchronized` is needed for that atomic increment operation.

You can also:

```java id="h3k5p7"
counter.get();
counter.set(10);
counter.decrementAndGet();
```

### When useful?

For simple shared counters/state where atomic operations are sufficient.

### Important

Atomic classes don't magically make **arbitrary multi-step business logic** thread-safe.

---

# 17. `volatile` ⭐⭐⭐⭐⭐

`volatile` is often misunderstood.

```java id="w9v0pj"
private volatile boolean running = true;
```

It helps guarantee that reads see appropriately published writes to that variable across threads.

### Typical use

```java id="2k3z88"
class Worker implements Runnable {

    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    @Override
    public void run() {

        while (running) {
            // work
        }
    }
}
```

Without appropriate visibility guarantees, another thread might not observe the updated value as expected.

### But:

`volatile` does **not** make compound operations atomic.

This is still unsafe:

```java id="3r75ha"
volatile int count;

count++;
```

Because:

```text id="m4gjm6"
read
+
write
```

is still multiple steps.

### Interview-perfect distinction

```text id="3hl1qy"
volatile
→ visibility / ordering guarantees

synchronized / locks
→ mutual exclusion + visibility

AtomicInteger
→ atomic operations
```

---

# 18. Visibility vs Atomicity ⭐⭐⭐⭐⭐

These are different concepts.

### Visibility

Thread B sees the value written by Thread A.

```text id="upg0im"
Thread A
  |
  | writes
  ↓
shared variable
  |
  ↓
Thread B sees updated value
```

`volatile` can provide appropriate visibility semantics.

### Atomicity

An operation happens indivisibly.

```java id="p9m6qv"
count++;
```

needs atomicity if shared among threads.

`AtomicInteger.incrementAndGet()` provides an atomic increment.

### Important interview question

> Is volatile enough for `count++`?

**No.**

---

# 19. `Lock` / `ReentrantLock` ⭐⭐⭐⭐⭐

Java provides explicit lock APIs.

```java id="h6h6s8"
private final Lock lock =
        new ReentrantLock();

public void increment() {

    lock.lock();

    try {
        count++;
    } finally {
        lock.unlock();
    }
}
```

### Why `finally`?

To ensure the lock gets released even if an exception occurs.

### Advantages over synchronized

`ReentrantLock` provides features such as:

* `tryLock()`
* interruptible lock acquisition
* configurable fairness options
* explicit lock/unlock control

Example:

```java id="wq2b7e"
if (lock.tryLock()) {
    try {
        // work
    } finally {
        lock.unlock();
    }
}
```

---

# 20. ReadWriteLock

Useful when:

```text id="x6b7aq"
Reads >> Writes
```

Example:

```java id="xyd4bi"
ReadWriteLock lock =
        new ReentrantReadWriteLock();

lock.readLock().lock();

try {
    // read
} finally {
    lock.readLock().unlock();
}
```

Multiple readers can generally hold the read lock simultaneously, while writers require exclusive access.

---

# 21. Deadlock ⭐⭐⭐⭐⭐

A deadlock occurs when threads wait indefinitely for locks held by each other.

Example:

```java id="7h34t4"
Object lock1 = new Object();
Object lock2 = new Object();
```

Thread A:

```java id="6n7j4q"
synchronized (lock1) {

    synchronized (lock2) {
        // work
    }
}
```

Thread B:

```java id="x3b7l1"
synchronized (lock2) {

    synchronized (lock1) {
        // work
    }
}
```

Possible situation:

```text id="3cg0su"
Thread A
holds lock1
waits for lock2

Thread B
holds lock2
waits for lock1
```

Neither can continue.

### Preventing deadlocks

Common strategies:

* consistent lock ordering
* avoid unnecessary nested locks
* use `tryLock()` with timeouts where appropriate
* minimize lock scope

---

# 22. Starvation

Starvation occurs when a thread repeatedly fails to get the resources/CPU time it needs to make progress.

Example concept:

```text id="p1j43w"
Thread A
Thread B
Thread C

A/B repeatedly acquire a resource
        ↓
C rarely gets access
```

Unlike deadlock, the system may still be making progress overall.

---

# 23. Livelock

Threads aren't blocked, but they keep responding to each other and fail to make useful progress.

Conceptually:

```text id="s8b7o1"
Thread A → changes behavior
Thread B → reacts
Thread A → reacts
Thread B → reacts
...
```

They're active but accomplishing nothing.

### Easy distinction

```text id="6s7x5k"
Deadlock → blocked
Starvation → can't get resources
Livelock → active but no useful progress
```

---

# 24. ExecutorService ⭐⭐⭐⭐⭐

This is **far more important in real Java applications** than manually creating threads.

Instead of:

```java id="q2e5dx"
new Thread(task).start();
```

use:

```java id="4b4p9r"
ExecutorService executor =
        Executors.newFixedThreadPool(5);
```

Submit work:

```java id="5v7x3x"
executor.submit(() -> {
    System.out.println("Processing");
});
```

Shutdown:

```java id="z7yq2t"
executor.shutdown();
```

### Why?

The Executor framework separates:

```text id="0ocpqh"
Task
  ↓
Executor
  ↓
Thread management
```

You don't need to create a new OS/JVM thread for every task.

---

# 25. Thread Pools ⭐⭐⭐⭐⭐

A thread pool maintains reusable worker threads.

Conceptually:

```text id="0m9qaa"
              ExecutorService
                    │
              ┌─────┼─────┐
              ↓     ↓     ↓
           Thread Thread Thread
              │
              ↓
           Task Queue
```

Suppose 1000 requests arrive.

You might have:

```text id="8v4g3z"
Thread pool = 10 threads
Tasks = 1000
```

The tasks are queued and processed by available workers.

### Why thread pools?

* Reuse threads
* Limit concurrency
* Reduce thread-creation overhead
* Control resource usage
* Queue excess work

---

# 26. `submit()` vs `execute()` ⭐⭐⭐⭐

### `execute()`

For `Runnable` when you don't need a result.

```java id="54b6cc"
executor.execute(() -> {
    System.out.println("Hello");
});
```

### `submit()`

Returns a `Future`.

```java id="d2x6jr"
Future<Integer> future =
        executor.submit(() -> 10 + 20);
```

Now you can obtain the result.

---

# 27. Callable + Future ⭐⭐⭐⭐⭐

```java id="p2wtm4"
ExecutorService executor =
        Executors.newFixedThreadPool(2);

Callable<Integer> task = () -> {
    return 10 + 20;
};

Future<Integer> future =
        executor.submit(task);

Integer result = future.get();

System.out.println(result);

executor.shutdown();
```

Output:

```text id="t5v3a8"
30
```

### Important

```java id="c1w2uw"
future.get();
```

can block until the computation completes.

This is one of the limitations of Future.

---

# 28. Future Limitations

Suppose:

```java id="d0j0ex"
Future<A> futureA = ...
Future<B> futureB = ...
Future<C> futureC = ...

futureA.get();
futureB.get();
futureC.get();
```

This can lead to cumbersome orchestration.

You have to manually coordinate:

* waiting
* combining
* error handling
* sequencing

This is where:

# `CompletableFuture`

becomes useful.

---

# 29. CompletableFuture ⭐⭐⭐⭐⭐

Example:

```java id="5c3r8u"
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
            () -> "Hello"
        );
```

Transform:

```java id="2f6b4q"
CompletableFuture<String> result =
        future.thenApply(
            value -> value + " World"
        );
```

Get result:

```java id="3b0zcr"
System.out.println(result.join());
```

Output:

```text id="i4gmyq"
Hello World
```

---

# 30. `thenApply()` vs `thenAccept()` vs `thenRun()` ⭐⭐⭐⭐⭐

Very common interview question.

### `thenApply`

Transforms a result.

```java id="4l3z1c"
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApply(x -> x * 2);
```

```text id="i9f4zz"
T → R
```

---

### `thenAccept`

Consumes result and returns no result.

```java id="cb6tdq"
future.thenAccept(
    x -> System.out.println(x)
);
```

```text id="r4d9j4"
T → void
```

---

### `thenRun`

Runs an action without using the previous result.

```java id="w6k3az"
future.thenRun(
    () -> System.out.println("Done")
);
```

Think:

```text id="zplpkr"
thenApply  → transform
thenAccept → consume
thenRun    → just run something
```

---

# 31. Combining CompletableFutures ⭐⭐⭐⭐⭐

Suppose we need:

```text id="f0h3nf"
Get Customer
Get Orders
```

independently.

```java id="9f7i1u"
CompletableFuture<Customer> customerFuture =
    CompletableFuture.supplyAsync(
        () -> getCustomer()
    );

CompletableFuture<List<Order>> ordersFuture =
    CompletableFuture.supplyAsync(
        () -> getOrders()
    );
```

Combine:

```java id="l6n3n5"
CompletableFuture<String> result =
    customerFuture.thenCombine(
        ordersFuture,
        (customer, orders) ->
            customer.getName()
                + " has "
                + orders.size()
                + " orders"
    );
```

This is much cleaner than manually blocking on multiple Futures.

---

# 32. `thenCompose()` ⭐⭐⭐⭐⭐

Suppose the second operation depends on the first.

```text id="c0apz6"
Get User
   ↓
Get User's Orders
```

You can do:

```java id="g5j9de"
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(
        () -> getUser()
    );

CompletableFuture<List<Order>> ordersFuture =
    userFuture.thenCompose(
        user -> getOrders(user.getId())
    );
```

### Difference

```text id="f9qv24"
thenCompose
→ sequential/dependent async operations

thenCombine
→ independent async operations
```

This distinction is **very interview-friendly**.

---

# 33. CompletableFuture Exception Handling ⭐⭐⭐⭐⭐

Example:

```java id="z4n8ud"
CompletableFuture.supplyAsync(
    () -> riskyOperation()
)
.exceptionally(ex -> {
    System.out.println(
        "Error: " + ex.getMessage()
    );

    return "Fallback";
});
```

Another useful API:

```java id="r4wx17"
.handle((result, exception) -> {
    if (exception != null) {
        return "Fallback";
    }

    return result;
});
```

### `exceptionally()`

Primarily provides a recovery value when the pipeline fails.

### `handle()`

Receives both:

```text id="b4x2be"
result
exception
```

and can transform either outcome.

---

# 34. ConcurrentHashMap ⭐⭐⭐⭐⭐

You saw this in Stage 2, but it belongs strongly here too.

```java id="8c0h7v"
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();
```

It is designed for concurrent access.

Example:

```java id="l0a0mb"
map.put(101, "Ravi");
map.put(102, "Amit");
```

Unlike:

```java id="3h0c4p"
HashMap
```

it is appropriate when multiple threads concurrently access/update the map under the collection's concurrency guarantees.

### Important

It doesn't mean:

> "Every operation on every object is automatically thread-safe."

For compound application logic, you still need to reason about atomicity.

Useful atomic-style methods include:

```java id="4mgkpu"
putIfAbsent()
compute()
computeIfAbsent()
merge()
```

Example:

```java id="1bj1s5"
map.computeIfAbsent(
    101,
    key -> "Ravi"
);
```

---

# 35. Synchronization vs Concurrent Collections

Suppose you have:

```java id="8v2u9d"
Map<Integer, String> map =
        new HashMap<>();
```

and multiple threads access it.

You could synchronize access externally, but that's often cumbersome.

Alternatively:

```java id="4a6v0k"
Map<Integer, String> map =
        new ConcurrentHashMap<>();
```

The collection is specifically designed for concurrent access.

### Interview answer

> I would choose a concurrent collection when the data structure itself needs to support concurrent access. Synchronization is broader and may be appropriate when I need to protect a larger multi-step critical section or multiple related pieces of state.

---

# 36. Parallel Streams

From Stage 3:

```java id="m9f5pf"
numbers.parallelStream()
       .map(this::process)
       .collect(Collectors.toList());
```

Parallel streams use the JVM's common ForkJoinPool by default for parallel stream processing.

### Don't use them blindly.

Potential problems:

* overhead
* shared mutable state
* blocking I/O
* ordering requirements
* contention
* common-pool interaction

For Spring Boot services, deliberately managing application concurrency is often preferable to casually introducing `parallelStream()`.

---

# 37. Production Scenario ⭐⭐⭐⭐⭐

Imagine your Spring Boot service receives:

```text id="2pqq3j"
POST /order
```

It needs to:

```text id="c7s2vr"
1. Save order
2. Call inventory service
3. Call payment service
4. Send notification
```

A naive implementation:

```text id="h18c3d"
Save
 ↓
Inventory
 ↓
Payment
 ↓
Notification
```

Everything is sequential.

But suppose inventory and notification can safely happen independently of some other operations. You might use asynchronous execution carefully:

```java id="1ap4os"
CompletableFuture<InventoryResult> inventory =
    CompletableFuture.supplyAsync(
        () -> inventoryService.reserve(order)
    );

CompletableFuture<NotificationResult> notification =
    CompletableFuture.supplyAsync(
        () -> notificationService.send(order)
    );
```

Then combine when appropriate.

But there's a crucial production question:

> **Should we really make these calls asynchronous?**

You need to consider:

* transaction boundaries
* failure handling
* retries
* thread-pool capacity
* downstream service capacity
* timeouts
* idempotency
* consistency

This is why knowing concurrency isn't just about knowing `CompletableFuture`.

---

# 38. Thread Pool Sizing — Interview Level ⭐⭐⭐⭐

An interviewer may ask:

> "How many threads should you create?"

There is no universal number.

Consider workload.

### CPU-bound

Examples:

```text id="0br4eo"
Image processing
Compression
Complex calculations
```

You generally don't want a huge number of threads relative to available CPU cores.

### I/O-bound

Examples:

```text id="w7exy5"
Database calls
HTTP calls
File operations
```

Threads may spend significant time waiting, so a larger pool may be appropriate—but it should be bounded and based on measured workload and downstream capacity.

### Strong interview answer

> Thread-pool sizing depends on whether the workload is CPU-bound or I/O-bound, the available CPU/resources, task latency, and downstream capacity. I wouldn't choose an arbitrary large number; I'd measure and tune it.

---

# 39. Deadlock vs Race Condition ⭐⭐⭐⭐⭐

Another favorite.

### Race condition

Result depends on timing/interleaving.

```text id="2pqjbc"
Thread A ─┐
          ├─→ shared data
Thread B ─┘
```

Incorrect/unpredictable result.

### Deadlock

Threads are waiting forever for each other's locks.

```text id="1ydy3v"
A holds Lock 1
A waits for Lock 2

B holds Lock 2
B waits for Lock 1
```

### Difference

```text id="1n5u4j"
Race condition → incorrect result due to unsafe concurrent access

Deadlock → no progress due to circular resource waiting
```

---

# 40. How Would You Debug a Production Threading Issue? ⭐⭐⭐⭐⭐

This is a **very good 3-year interview question**.

Suppose your Spring Boot service becomes slow and threads appear stuck.

A strong answer:

```text id="9x1vup"
1. Check application metrics
2. Check thread count
3. Capture a thread dump
4. Look for BLOCKED/WAITING threads
5. Identify lock contention/deadlocks
6. Check thread-pool saturation
7. Check downstream calls
8. Check database connection pool
9. Inspect CPU and memory
10. Fix the bottleneck and retest
```

Useful tools/concepts:

```text id="zq8yit"
jstack
JFR
VisualVM
thread dumps
Actuator metrics
JMX
APM tools
```

This is much better than saying:

> "I'll restart the application."

---

# 🔥 Common Interview Traps

## ❌ `start()` and `run()` are the same

No.

```text id="k1u6bs"
start() → starts a new thread
run()   → normal method invocation
```

---

## ❌ `volatile` makes everything thread-safe

No.

```java id="3d4f4y"
volatile int count;

count++;
```

is still not atomic.

---

## ❌ `synchronized` makes the whole application thread-safe

No.

It protects the synchronized region associated with the particular lock.

---

## ❌ More threads = better performance

No.

Too many threads can make performance worse.

---

## ❌ `sleep()` releases locks

No.

A sleeping thread does **not automatically release intrinsic locks it holds**.

---

## ❌ `ConcurrentHashMap` makes compound logic automatically atomic

No.

For example:

```java id="d3l0r6"
if (!map.containsKey(key)) {
    map.put(key, value);
}
```

The check-and-put sequence isn't automatically one atomic operation merely because the map is concurrent.

Prefer appropriate atomic APIs:

```java id="2br0lr"
map.putIfAbsent(key, value);
```

---

## ❌ `Future.get()` is asynchronous

The task may execute asynchronously, but:

```java id="eq4i5v"
future.get();
```

is a blocking call from the thread that invokes it.

---

## ❌ CompletableFuture automatically means a new thread

Not always.

Some stages execute in the thread completing the previous stage, while `*Async` variants generally use an executor (the common pool by default if you don't provide one).

Example:

```java id="l2c7jo"
thenApply(...)
```

vs:

```java id="lq7e6v"
thenApplyAsync(...)
```

This distinction can become an interview follow-up.

---

# ⭐ Most Important Interview Questions

For your 3-year Java/Spring Boot profile:

### 🔴 Master these

1. Process vs Thread
2. How do you create a thread?
3. `Runnable` vs `Callable`
4. `start()` vs `run()`
5. Thread lifecycle
6. Race condition
7. Critical section
8. `synchronized`
9. Synchronized method vs block
10. `volatile`
11. Atomicity vs visibility
12. `AtomicInteger`
13. `ReentrantLock`
14. Deadlock
15. Starvation vs deadlock
16. ExecutorService
17. Why thread pools?
18. `execute()` vs `submit()`
19. Callable + Future
20. Future limitations
21. CompletableFuture
22. `thenApply` vs `thenAccept` vs `thenRun`
23. `thenCompose` vs `thenCombine`
24. CompletableFuture exception handling
25. HashMap vs ConcurrentHashMap
26. Thread pool sizing
27. How to debug thread issues in production

---

# 🧠 The Big Picture

You've now completed the **entire Core Java foundation track**:

```text
             CORE JAVA
                 │
        ┌────────┴────────┐
        ▼                 ▼
      OOP              Java Basics
        │
        ▼
   Collections
        │
        ▼
     Java 8+
        │
        ▼
 Memory Management
        │
        ▼
 Multithreading
```

And importantly, these topics aren't independent.

A real interview might combine them:

> **"You have a HashMap shared between multiple threads. What can go wrong?"**

That combines:

```text
Collections
     +
hashCode/equals
     +
Concurrency
     +
Race conditions
     +
ConcurrentHashMap
```

Or:

> **"Your Spring Boot API calls three independent services. How could you reduce the response time?"**

That combines:

```text
CompletableFuture
     +
Thread pools
     +
Concurrency
     +
Exception handling
     +
Microservices
```

Or:

> **"Your application is throwing OutOfMemoryError after several hours."**

That combines:

```text
Heap
  +
GC
  +
Reachability
  +
Memory leaks
  +
Production debugging
```

**That's the level we should target for your interview—not isolated definitions.**

---

# 🏆 Core Java Is Now Covered

Our learning roadmap is now:

| Stage | Topic             | Status |
| ----- | ----------------- | ------ |
| 1     | Core Java + OOP   | ✅      |
| 2     | Collections       | ✅      |
| 3     | Java 8+           | ✅      |
| 4     | Memory Management | ✅      |
| 5     | Multithreading    | ✅      |
| 6     | Spring Core       | ⏭️     |
| 7     | Spring Boot       |        |
| 8     | Spring MVC + REST |        |
| 9     | JPA + Hibernate   |        |
| 10    | Microservices     |        |
| 11    | SQL/Database      |        |
| 12    | Design Patterns   |        |
| 13    | LLD               |        |

Before jumping into Spring, I'd recommend that we **don't redo the theory**. As you said earlier, we'll tackle the **mock interview questions together** separately. That will let us test all five Core Java stages through progressively harder questions rather than rereading the material.
