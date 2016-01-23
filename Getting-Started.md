### Adding the Priority Queue to your project ###

##### Method 1: NuGet _(recommended)_ #####

1. Right-click your project in Visual Studio and choose "Manage NuGet Packages".
2. Under 'Browse', search for `OptimizedPriorityQueue`, then click 'Install'.
3. Remember to add `using Priority_Queue;` to the top of any classes you want to use the Priority Queue from.

##### Method 2: Clone the repo #####

1. Clone the repo using git.
2.  [Add](http://msdn.microsoft.com/en-us/library/ms173814.aspx) `Priority Queue/Priority Queue.csproj` to your solution.
3.  [Reference](http://msdn.microsoft.com/en-us/library/wkze6zky%28v=vs.80%29.aspx) the `Priority Queue` project from any projects you want to use it from.
4. Remember to add `using Priority_Queue;` to the top of any classes you want to use the Priority Queue from.

### Which implementation should I use? ###

This project comes with two `IPriorityQueue` implementations:

* [`SimplePriorityQueue`](https://github.com/BlueRaja/High-Speed-Priority-Queue-for-C-Sharp/wiki/Using-the-SimplePriorityQueue) is thread-safe, contains safety checks, and is easy-to-use.
* [`FastPriorityQueue`](https://github.com/BlueRaja/High-Speed-Priority-Queue-for-C-Sharp/wiki/Using-the-FastPriorityQueue) is less convenient and safe, but has been optimized to be as absolutely fast as possible.

Click the above links to learn how to use each one.