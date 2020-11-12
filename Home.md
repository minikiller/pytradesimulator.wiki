Welcome to the pytradesimulator wiki!

https://blog.csdn.net/u011279740/article/details/9406307

工作原理简述

1. 通信双方，一方叫Initiator(客户端）,另一方叫Acceptor(服务器)，各自维护2个递增的序列号(发送消息序列号--每发送一个消息加1，接受消息序列号--每收到一个消息加1)。

2. 通信首先由Initiator开始发起建立一个网络连接 ， Acceptor(服务器),接受网络连接建立。

3. Initiator 发起登录消息请求。

4. Acceptor 收到登录请求后，经过一系列消息检查，合格后，返回登录确认。Initiator 收到登录确认后，经过一系列消息检查，合格后，双方Fix 会话层连接成功。

5. 双方交换消息

6. 退出(任意一方均可发退出消息）
