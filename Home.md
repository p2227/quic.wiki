Welcome to the quic wiki!


the Stream-ID must be
   even if the server initiates the stream, and odd if the client
   initiates the stream. 0 is not a valid Stream-ID.
服务端的流ID是偶数的，客户端的流ID是奇数的。0不是一个有效的流ID，流1是客户端的第一个初始化的加密握手保留流
流3也是保留的
流是双向单调递增的，如果服务端先收到 流9，再收到 流7，它应该优雅地处理这事