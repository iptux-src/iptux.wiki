非 UI 部分的核心是 `CoreThread` 类，CoreThread 类是整个 iptux 底层服务的入口，包括启动，产生事件并回调，发送消息/文件，关闭等。

## 启动

启动的代码位于 `CoreThread::start`, 主要包括启动 UDP 监听线程，TCP监听线程，并且发出广播通知好友你已上线。

## 产生事件

_这部分还在重构中，部分代码的行为跟描述不符_

事件分为UDP事件和TCP事件，UDP和TCP端口收到包后会发出一个 `Event`, 希望监听事件的服务可以通过 `CoreThread::registerCallback` 来接收事件。

### UDP 事件

UDP 事件的入口在 `CoreThread::RecvUdpData`, 每收到一个 UDP 包，都通过 `UdpData::UdpDataEntry` 来创建一个新的 `UdpData` 实例来处理收到的 UDP 包，在处理 UDP 包的过程中


