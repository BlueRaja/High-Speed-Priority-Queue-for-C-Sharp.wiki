### Adding the Priority Queue to your project ###

1.  [Add](http://msdn.microsoft.com/en-us/library/ms173814.aspx) `Priority Queue/Priority Queue.csproj` to your solution.
2.  [Reference](http://msdn.microsoft.com/en-us/library/wkze6zky%28v=vs.80%29.aspx) the `Priority Queue` project from any projects you want to use it from.
3.  Add `using Priority_Queue` to the top of any files you want to use it from.

### Which implementation should I use? ###

This project comes with two `IPriorityQueue` implementations:

* [`SimplePriorityQueue`](https://github.com/BlueRaja/High-Speed-Priority-Queue-for-C-Sharp/wiki/Using-the-SimplePriorityQueue) is thread-safe, contains safety checks, and is easy-to-use.
* [`FastPriorityQueue`](https://github.com/BlueRaja/High-Speed-Priority-Queue-for-C-Sharp/wiki/Using-the-FastPriorityQueue) is less convenient and safe, but has been optimized to be as absolutely fast as possible.

Click the above links to learn how to use each one.