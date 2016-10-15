https://docs.google.com/document/d/1g5nIXAIkN_Y-7XJW5K45IblHd_L2f5LTaDUDwvZ5L6g/edit?usp=sharing

1. 源地址欺骗
2. 重放保护
3. 握手消耗
4. 电报协议
5. 客户端握手
6.
7. 客户加密标签值
8. 证书压缩
9. 未来展望
10.感谢

两个问题：
IP address spoofing 
mirror DDoS

源地址token，减少RTT，识别源ip

QUIC用一个熵位的哈希去解决TCP连接饱和不能建立连接的问题？
latency 延时
nonce 随机数

Replay   protection 。不提供
密钥交换，利用 Diffie‑Hellman 算法 ，减少RTT 
https://nodejs.org/dist/latest-v6.x/docs/api/crypto.html#crypto_class_diffiehellman

服务端使用DH算法的配置能静态下来，如果泄露了，数据会被解密
所以QUIC提供两级安全，config可保存几天，或者用完即废

DH：算法基本要 m^e mod n=(m mod n)^e mod n
http://crypto.stackexchange.com/questions/13288/proof-for-exponentiation-in-modular-arithemtic

缺点：无法证明对方身份

客户端握手：交换很多密码学的参数。
CHLO 客户端hello包
REJ 服务端拒绝包
SCFG 服务端配置包
SHLO 服务端hello包


Key derivation 未看懂