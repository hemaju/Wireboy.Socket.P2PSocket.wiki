# 说明
AllowClient属性，位于Common分类下，用于限制连接的客户端。

# 授权模式

## 模式一：无限制

方法一：配置文件不设置AllowClient属性

方法二：AllowClient值置空

说明：此时，允许所有客户端连入服务器

## 模式二：客户端名称

`[Common]`

`AllowClient=Name01,Name02,Name03`

说明：

1.使用“,”（英文）分割多个客户端授权

2.仅允许[ClientName](https://github.com/bobowire/Wireboy.Socket.P2PSocket/wiki/客户端---Common.ClientName)为Name01，Name02和Name03的客户端连接

## 模式三：客户端名称+授权码

`[Common]`

`AllowClient=Name01:psw01,Name02:psw02`

说明：

1.使用“,”（英文）分割多个客户端授权

2.对“Name01:psw01”说明，当连入的客户端[ClientName](https://github.com/bobowire/Wireboy.Socket.P2PSocket/wiki/客户端---Common.ClientName)为Name01，且[AuthCode](https://github.com/bobowire/Wireboy.Socket.P2PSocket/wiki/客户端---Common.AuthCode)为psw01时，允许连接服务器。

3.仅在[ClientName](https://github.com/bobowire/Wireboy.Socket.P2PSocket/wiki/客户端---Common.ClientName)与[AuthCode](https://github.com/bobowire/Wireboy.Socket.P2PSocket/wiki/客户端---Common.AuthCode)匹配时允许连接

