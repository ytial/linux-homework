# Linux 常用命令

本文整理第二次实验常用的 Linux 命令，按功能分类记录，便于查阅和记忆。

## 一、目录与文件操作

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `pwd` | 显示当前所在目录 | `pwd` |
| `ls` | 列出目录内容 | `ls -al` 显示全部文件及详细信息 |
| `cd` | 切换目录 | `cd /etc`、`cd ..` 返回上一级 |
| `mkdir` | 创建目录 | `mkdir -p project/src` 递归创建目录 |
| `touch` | 创建空文件或更新时间戳 | `touch test.txt` |
| `cp` | 复制文件或目录 | `cp a.txt b.txt`、`cp -r dir1 dir2` |
| `mv` | 移动或重命名文件 | `mv old.txt new.txt` |
| `rm` | 删除文件或目录 | `rm file.txt`、`rm -r dir` |
| `find` | 按条件查找文件 | `find . -name "*.py"` |

## 二、文件内容查看与编辑

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `cat` | 查看文件全部内容 | `cat test.txt` |
| `head` | 查看文件开头若干行 | `head -n 10 test.txt` |
| `tail` | 查看文件末尾若干行 | `tail -n 20 test.txt`、`tail -f log.txt` |
| `less` | 分页查看大文件 | `less /var/log/syslog` |
| `grep` | 搜索匹配的文本 | `grep -n "error" app.log` |
| `wc` | 统计行数、单词数、字节数 | `wc -l test.txt` |
| `vim` | 文本编辑器 | `vim a.txt`，按 `i` 编辑，`:wq` 保存退出 |
| `nano` | 简单文本编辑器 | `nano a.txt` |

## 三、权限与用户管理

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `chmod` | 修改文件权限 | `chmod 755 run.sh` |
| `chown` | 修改文件所有者 | `chown user:group a.txt` |
| `whoami` | 查看当前用户 | `whoami` |
| `id` | 查看用户 UID、GID 信息 | `id` |
| `sudo` | 以管理员权限执行命令 | `sudo apt update` |
| `passwd` | 修改用户密码 | `passwd` |

## 四、进程与系统信息

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `ps` | 查看进程 | `ps aux`、`ps -ef` |
| `top` | 实时查看系统资源占用 | `top` |
| `kill` | 终止进程 | `kill -9 PID` |
| `df` | 查看磁盘空间 | `df -h` |
| `du` | 查看目录占用空间 | `du -sh /home` |
| `free` | 查看内存使用情况 | `free -h` |
| `uname` | 查看系统内核信息 | `uname -a` |
| `date` | 查看或设置日期时间 | `date` |
| `history` | 查看历史命令 | `history` |
| `clear` | 清屏 | `clear` |

## 五、压缩与解压

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `tar` | 打包/解压文件 | `tar -czvf test.tar.gz dir`、`tar -xzvf test.tar.gz` |
| `zip` | 压缩为 zip | `zip -r test.zip dir` |
| `unzip` | 解压 zip | `unzip test.zip` |

## 六、网络相关

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `ip` | 查看网卡和 IP 地址 | `ip addr` |
| `ping` | 测试网络连通性 | `ping www.baidu.com` |
| `curl` | 访问 URL 或下载内容 | `curl -I https://github.com` |
| `wget` | 下载文件 | `wget https://example.com/a.zip` |
| `ssh` | 远程登录 | `ssh user@192.168.1.100` |
| `scp` | 远程复制文件 | `scp a.txt user@192.168.1.100:/tmp/` |

## 七、软件包管理

- Debian/Ubuntu：`sudo apt update`、`sudo apt install 软件名`、`sudo apt remove 软件名`
- CentOS/RHEL：`sudo yum install 软件名` 或 `sudo dnf install 软件名`

## 八、其他常用命令

| 命令 | 作用 |
| --- | --- |
| `echo` | 输出文本，例如 `echo "Hello Linux"` |
| `man` | 查看命令帮助手册，例如 `man ls` |
| `which` | 查看命令所在路径 |
| `alias` | 查看或设置命令别名 |
| `exit` | 退出当前终端 |

## 小结

Linux 命令通常由“命令 + 选项 + 参数”组成。学习时应多动手练习，并善用 `man`、`--help` 查看帮助文档，逐步熟悉常见命令的使用方法。
