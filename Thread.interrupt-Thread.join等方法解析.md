### Thread.interrupt
> 对于线程中断interrupt而言，执行thread.interrupt并不会立马停止当前线程的任务，但是如果线程处理阻塞状态sleep、join等，则会抛出异常interruptException。

> 线程执行interrupt后实际上对于线程而言可以理解设置了一个interrupt的标志位，而对于线程本身而言在检测到中断标志位后如果处理中断，则由thread自身决定。

> 所以当前线程中断thread.stop()已经不提倡使用，因为stop会强制终止线程操作，过于暴力，以至于线程退出时可能需要进行的资源释放的操作无法执行，

```java

```
1. thread.interrupt()
2. thread.interrupted()
3. thread.isInterrupted()