# 说明
LogLevel属性，位于Common分类下，用于设置日志记录等级。

# 支持的值

None：无日志模式

Error：致命错误模式

Info：普通模式

Warning：警告模式

Debug：调试模式

日志范围：None < Error < Info < Warning < Debug，即Debug模式将记录所有等级日志

# 使用方法

`[Common]`

`LogLevel=Debug`

说明：日志记录级别设置位Debug，将记录调试级别日志。

# 注意
属性与[Common]不能在同一行