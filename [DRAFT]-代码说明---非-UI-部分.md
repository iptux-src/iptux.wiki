非 UI 部分的核心是 `CoreThread` 类，CoreThread 类是整个 iptux 底层服务的入口，包括启动，产生事件并回调，发送消息/文件，关闭等。

## 启动

启动的代码位于 `CoreThread::start`, 主要包括启动 UDP 监听线程，TCP监听线程，并且发出广播通知好友你已上线。

