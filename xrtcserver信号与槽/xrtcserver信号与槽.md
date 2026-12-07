# xrtcserver信号与槽

回调流程：

![信号槽回调流程图](.\信号槽回调流程图.jpg)

流程图中，红色是信号函数，蓝色是槽函数。

---

`IceTransportChannel`，`IceAgent`，`TransportController`，`PeerConnection` 这些类都有两个相同的函数名，容易混淆，注意区分。

1. `signal_candidate_allocate_done()`
2. `on_candidate_allocate_done()`

通过这两个信号槽函数，一级一级往上调用，最后调到 `PeerConnection` 来保存 candidate。

