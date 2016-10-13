https://docs.google.com/document/d/1g5nIXAIkN_Y-7XJW5K45IblHd_L2f5LTaDUDwvZ5L6g/edit?usp=sharing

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