# signaling与xrtcserver的通信

signaling 项目里面的推流动作在 `src/action/push.go` 的 `Execute()` 函数，如下：

![1-1](.\1-1.png)

`Execute()` 里会拼出一个 json 请求，通过 tcp 发送给  `xrtcserver`，`xrtcserver` 内部架构如下：

----



