# 目的 #
基于EFK实现日志收集功能
# 修改docker 日志模式 #
 首先修改docker 的日志模式为json，对于CentOS使用的yum安装的的docker-1.12，我们需要使用如下进行配置。<br>
shell># Shell># vi /etc/sysconfig/docker<br>
| 项 | 内容|
|---|---|
原始|OPTIONS='--selinux-enabled --log-driver=journald --signature-verification=false'|
修改|OPTIONS='--selinux-enabled --signature-verification=false'|