[参考资料](http://www.ruanyifeng.com/blog/2018/07/web-worker.html)

**Web Worker 的作用，就是为 JavaScript 创造多线程环境，允许主线程创建 Worker 线程，将一些任务分配给后者运行。在主线程运行的同时，Worker 线程在后台运行，两者互不干扰**

### 注意点

- 同源限制

分配给 Worker 线程运行的脚本文件，必须与主线程的脚本文件同源。

- DOM 限制

Worker 线程所在的全局对象，与主线程不一样，无法读取主线程所在网页的 DOM 对象，也无法使用 document、window、parent 这些对象。但是，Worker 线程可以 navigator 对象和 location 对象。

- 通信联系

Worker 线程和主线程不在同一个上下文环境，它们不能直接通信，必须通过消息完成。

- 脚本限制

Worker 线程不能执行 alert()方法和 confirm()方法，但可以使用 XMLHttpRequest 对象发出 AJAX 请求。

- 文件限制

Worker 线程无法读取本地文件，即不能打开本机的文件系统（file://），它所加载的脚本，必须来自网络。


### websocket放在webworker里的好处

1. 主线程解耦： 避免 WebSocket 的 I/O 操作影响主线程的 UI 渲染。
2. 性能提升： Web Worker 使得复杂的计算、数据处理与 UI 渲染相分离，从而提升整体性能。
3. 增强稳定性和健壮性：Web Worker 崩溃不会影响主线程，通信机制清晰，利于代码分离。


