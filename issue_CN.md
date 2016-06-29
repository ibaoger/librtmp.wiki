##librtmp 问题列表

###已知问题
* ~~网络发送阻塞，源于TCP阻塞模式~~ (v2.4.2)
* ~~网络接收阻塞，源于TCP阻塞模式~~ (v2.4.2)
* 域名解析阻塞，源于TCP阻塞模式
* ~~不兼容 IPv6~~ (v2.4.1)
* 错误类型判断
* ~~POSIX socket signal SIGPIPE~~ (v2.4.4)
* ~~移除SSL库依赖~~ (v2.4.3)

###待确认问题
* 时间戳 roll over
* URL长度限制

by shishuo 2016.06