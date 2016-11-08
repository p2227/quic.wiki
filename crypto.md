https://docs.google.com/document/d/1g5nIXAIkN_Y-7XJW5K45IblHd_L2f5LTaDUDwvZ5L6g/edit?usp=sharing

1. 源地址欺骗
2. 重放保护
3. 握手消耗
4. [**报文协议**](#wire-protocol)，重点，报文格式的产生
5. 客户端握手：握手的步骤和内容
6. 密钥的产生
7. 客户加密标签值：说一下CETV这个标签的值的产生
8. 证书压缩
9. 未来展望
10. 感谢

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


Key derivation 利用HKDF算法传递密钥，【保证密钥传递的对方就是要传递的人，保证密钥传递过程中没有被篡改】



#wire-protocol
4. **报文协议**
```
0          1         …                 SLEN
+--------+--------+--------+--------+--------+
|Type   (8)|   Stream   ID   (8,   16,   24,   or   32   bits)   |
|          |       (Variable   length   SLEN   bytes)     |
+--------+--------+--------+--------+--------+
SLEN+1    SLEN+2       …                                           SLEN+OLEN 
+--------+--------+--------+--------+--------+--------+--------+--------+
|     Offset   (0,   16,   24,   32,   40,   48,   56,   or   64   bits)   (variable   length)      |
|                      (Variable   length:   OLEN    bytes)                       |
+--------+--------+--------+--------+--------+--------+--------+--------+
SLEN+OLEN+1     SLEN+OLEN+2
+-------------+-------------+
|   Data   length   (0   or   16   bits)|
|    Optional(maybe   0   bytes)    |
+------------+--------------+
```
下接crypto文档：

1. The   tag   of   the   message. 
2. A   uint16   containing   the   number   of   tag‑value   pairs. 
3. Two   bytes   of   padding   which   should   be   zero   when   sent   but   ignored   when   received. 
4. A series of uint32 tags and uint32 end offsets, one for each tag‑value pair . The tags must be                                    
strictly monotonically increasing, and the end‑offsets must be monotonic non‑decreasing.                    
The end offset gives the offset, from the start of the value data, to a byte one beyond the end                                        
of the data for that tag. (Thus the end offset of the last tag contains the length of the value                                        
data). 
5. The   value   data,   concatenated   without   padding. 

```
|  1.TAG(4*8位)  |  2.tag-pairs的数量(16位无符号正数)  |  3.16位的`0` 
|  4.一系列的tags-value对，数量见2，其中key的规则和1一样，value是小端的偏移值，这个偏移值的计算是从value区域开始计算的长度
|value值|
```

message的key是一个32bit的标志，这是一个权衡值，在一个魔鬼数字和冗余的字符串之间。
这个标志(tag key)有可能是一个ASCII字符串，或者直接以16进制的形式出现（事实上一般是3个或者4个的ASCII字符）
如果报文是少于4个字符的，以`0`填充
(tag values)，默认以小端填充。16位的无符号正数。
用两个字节的\0去填充的padding


客户端在发送一个完整的CHLO之后，意味着客户端可从server config和PUBS中计算出**非前向安全密钥**。我们称之为初始化密钥。
服务端会接受或者拒绝这次握手。如果服务端拒绝，会发送一个REJ消息
如果服务端接受，会发送一条SHLO消息，里面带有一个PUBS数据
利用这个PUBS，两端再次计算出一个**前向安全密钥**
以后的数据交换就利用这个**前向安全密钥**


## 为什么ClientHello需要padding？从源代码的注释中找到，是为了在一定程度上防止自己服务器被别人利用来进行DDOS攻击
https://www.v2ex.com/t/316882


dh vs ecdh?

dh是基于代数的，ecdh是基于椭圆曲线的，更加复杂。破解难度更大

这里有ecdh的js实现 http://www-cs-students.stanford.edu/~tjw/jsbn/ecdh.html


curve25519 vs p256?

p256是美国某个机构制定的，具体应该是一些参数不一样，参考

https://safecurves.cr.yp.to/