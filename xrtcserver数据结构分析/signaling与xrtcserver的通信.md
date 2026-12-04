# xrtcserver数据结构分析



![xrtcserver数据结构图](.\xrtcserver数据结构图.jpg)

----

`RtcWorker`，`RtcStreamManager`，`RtcStream`，这些结构体的 `EventLoop` 都是共用同一个的，源头是 `RtcWork` 创建的时候 new 了 `EventLoop`，如下：

```
RtcWorker::RtcWorker(int worker_id, const RtcServerOptions& options) :
    _options(options),
    _worker_id(worker_id),
    _el(new EventLoop(this)),
    _rtc_stream_mgr(new RtcStreamManager(_el)){}
```

后续都是把 `EventLoop` 作为指针传给后面的 RtcStreamManager 跟 RtcStream。

这几个结构体都是在同一个线程里面运行的。

---

