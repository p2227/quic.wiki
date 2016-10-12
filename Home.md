Welcome to the quic wiki!

Special Packets:Version Negotiation Packets and Public Reset Packets. 特殊包：版本协商和连接重置
Regular Packets：Frame Packets, and FEC Packets。常规包：帧（内容包）和检验包

Special Frame Types, 
Regular Frame Types.

几个概念
packet，stream, connection
"Stream": A bi-directional flow of bytes across a logical channel within a QUIC connection.//流大于包，相当于http1.1时代的一个请求，或者一个响应。但是参考h2的模型，流应该是分帧，一个流里面可能会包含以前多个请求的数据，并且可能是稍微有点乱序
packet包是限制在 1350/1370 字节的，相当于segment in tcp
Stream类似于一个请求/响应
Frame FramePacket的内容，比包要小
Connection 一次连接

packet 1350/1370 字节

the Stream-ID must be
   even if the server initiates the stream, and odd if the client
   initiates the stream. 0 is not a valid Stream-ID.
服务端的流ID是偶数的，客户端的流ID是奇数的。0不是一个有效的流ID，流1是客户端的第一个初始化的加密握手保留流
流3也是保留的
流是双向单调递增的，如果服务端先收到 流9，再收到 流7，它应该优雅地处理这事


 This also
       means that the sender of a RST_STREAM frame needs to continue
       responding to incoming STREAM_FRAMEs on this stream with the
       appropriate WINDOW_UPDATEs to ensure that the sender does not get
       flow control blocked attempting to delivery the FIN.
没看懂，应该是关于异常关闭流的情况

一个Frame Packet可以包含多个帧，但不会有一个帧横跨多个包

ACK帧，很复杂，待复读

9. 传输参数
必传
SFCW
CFCW 
可选
SRBF TCID COPT 
10 错误码，11权重


1-5介绍性，概览性的东西
6-11章在说止是在说quic的组成，当然有一部分关于建立连接
12 在说基于quic的http/2，意在应用，服务端与客户端怎么配合使得减少RTT
13 在应用上要注意的东西
12-13应用
1415是修改记录和参考资料

还有其他文档：QUIC-CRYPTO是描述加密和传输握手
draft-quic-loss-recovery是描述丢失恢复
还有一些原理说明的文档