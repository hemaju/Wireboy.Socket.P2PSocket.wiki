# 说明
AllowPort属性，位于Common分类下，用于设置允许P2P的本地端口

# 模式一：禁止P2P连入
## 范例
`[Common]`

`AllowPort=`
## 说明
1.AllowPort值为空时禁止P2P连入，默认为空

# 模式二：无限制
## 范例
`[Common]`

`AllowPort=0-0`
## 说明
将AllowPort值设置为“0-0”时，即允许所有客户端通过P2P连接所有端口
# 模式三：允许指定端口
## 范例
`[Common]`

`AllowPort=3389,80`
## 说明
1.通过“,”（英文）分割多个端口

2.仅允许其他客户端通过P2P连接3389与80端口
# 模式四：允许指定端口范围

## 范例
`[Common]`

`AllowPort=1000-2000`

## 说明

允许其他客户端通过P2P连接到1000~2000范围内的本地端口

# 模式五：限制客户端名称
## 范例
`[Common]`

`AllowPort=1000~2000:Name01,3389:Name02,80`
## 说明
1.通过“,”（英文）分割多个端口

2.仅允许[ClientName](https://github.com/bobowire/Wireboy.Socket.P2PSocket/wiki/客户端---Common.ClientName)为Name01的客户端通过P2P连接1000 ~ 2000端口，其它客户端通过P2P连接1000 ~ 2000的端口时将被拦截

3.仅允许[ClientName](https://github.com/bobowire/Wireboy.Socket.P2PSocket/wiki/客户端---Common.ClientName)为Name02的客户端通过P2P连接3389端口，其它客户端通过P2P连接3389端口时将被拦截