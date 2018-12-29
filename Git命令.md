* config 配置有system级别 global（用户级别） 和local（当前仓库）

* 查看git帮助文档：git config --help | git help config 
* 添加提交git文件时的用户名：git config --global user.name xxx
* 添加提交git文件时的邮箱：git config --global user.email xxx@xxx
* 查看git中配置的信息：git config --list --global
* 查看git中配置的用户名：git get --get user.name
* 添加git用户名：git config --global --add user.name xxx
* 删除git中的用户名：[单个]git config --global --unset user.name 
                   [多个]git config --global --unset user.name xxx[用户名]
* 子命令起别名：git config --global alias.co checkout[co表示checkout]