---
title: Tmux
date: 2019-02-28 17:43:53
tags: 
categories: 
    - 工具
---

💠

- 1. [Tmux](#tmux)
- 2. [基本操作](#基本操作)
    - 2.1. [默认指令](#默认指令)
    - 2.2. [编译安装](#编译安装)
- 3. [配置](#配置)
    - 3.1. [个人配置](#个人配置)
        - 3.1.1. [开启panel日志记录](#开启panel日志记录)
    - 3.2. [键绑定](#键绑定)
- 4. [TPM插件管理](#tpm插件管理)
    - 4.1. [tmux-resurrect](#tmux-resurrect)
    - 4.2. [maglev](#maglev)
    - 4.3. [copycat](#copycat)
- 5. [Advanced](#advanced)
- 6. [Tips](#tips)

💠 2026-12-18 17:18:50
****************************************
# Tmux
> [Arch wiki: tmux](https://wiki.archlinux.org/index.php/Tmux_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))

> [tmux简洁教程及config关键配置](https://www.jianshu.com/p/fd3bbdba9dc9)  
> [参考: 程序员高效技巧系列](http://cenalulu.github.io/linux/professional-tmux-skills/)  
> [Tmux](https://github.com/skywind3000/awesome-cheatsheets/blob/master/tools/tmux.txt)  

> [Byobu](https://github.com/dustinkirkland/byobu)`window manager and terminal multiplexer.`  

> [libtmux](https://github.com/tmux-python/libtmux)`Python lib操作Tmux动作`
> [tmuxp](https://github.com/tmux-python/tmuxp)`声明式会话管理`  

************************
# 基本操作

- 新建会话 `tmux new -s test`
- 连接会话 `tmux a -t test`
- 关闭会话 `tmux kill-session -t test`
- 显示所有 `tmux ls`
- 重新加载配置文件 `tmux source ~/.tmux.conf`

## 默认指令
> Prefix + 以下键 组合实现的功能

| 键 | 功能 |
|:----|:----|
| ? | 帮助 |
| s | 选择 session |
| w | 选择 window |
| d | deattach 脱离 |
| k | 上 panel |
| j | 下 panel |
| h | 左 panel |
| l | 右 panel |
| ; | 最近的 panel |
| $ | 重命名 session |
| , | 重命名 panel |
| Alt+方向键 | 往指定方向扩展当前 panel 大小 |

************************

## 编译安装
> 场景： 目标机器Linux内核版本较低，或者是Debian Centos等发行版，源中没有高版本的Tmux，甚至没有Tmux，这个时候通过静态编译安装，能在影响最小的情况下使用上新版本的Tmux

因为低版本Tmux不支持鼠标，导致无法使用滚轮上翻命令输出记录。

> [CentOS 静态编译](https://zhengzexin.com/archives/Tmux_static_compilation/)`但是在Centos6上没成功 内核3.10 gcc 4.6.8`

************************

# 配置
> [Oh My Tmux!](https://github.com/gpakosz/.tmux)

## 个人配置
> [Tmux配置文件](https://gitee.com/gin9/Configs/blob/master/Linux/tmux/tmux.conf)`完全简化prefix的存在 Alt实现大部分功能 更直观`  

步骤  
1. 桌面端完整配置 `wget https://raw.giteeusercontent.com/gin9/Configs/raw/master/Linux/tmux/tmux.conf`
1. `ln -s $(pwd)/tmux.conf ~/.tmux.conf` 方便做版本管理，或者直接cp过去
1. `git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm`
1. `tmux source ~/.tmux.conf`
1. `Ctrl A, I` 等待插件安装完成

> [服务器简洁版配置文件](https://gitee.com/gin9/Configs/blob/master/Linux/tmux/sim-tmux.conf)  
- 服务端简化配置 `wget https://raw.giteeusercontent.com/gin9/Configs/raw/master/Linux/tmux/sim-tmux.conf` 无插件依赖

*******************

> 开启鼠标选择与复制
```conf
    set -g mouse on
```

1. 按住Shift即可照常使用鼠标选中文本
1. 在顶部或底部的tab列表区域可用滚轮快速切换tab

*******************
### 开启panel日志记录

```conf
# 设置大的话 tmux内存占用会高
set -g history-limit 3000
# 需要手动建好目录 mkdir -p ~/.cache/tmux/logs 
# 利用新建的时候追加hook来将历史保存到日志文件，所以新建的panel才会生效
set-hook -g after-new-window 'pipe-pane -o "exec cat >>$HOME/.cache/tmux/logs/#{session_name}-#{window_index}-#{pane_index}.log"'
set-hook -g after-split-window 'pipe-pane -o "exec cat >>$HOME/.cache/tmux/logs/#{session_name}-#{window_index}-#{pane_index}.log"'
```

使用cli的 coding agent 又想保留多点日志，所以就配置将panel的内容保存到log文件里，但是还需要配和 logrotate 防止日志占用无限增长。

**配置 logrotate**

在 `~/.config/logrotate/` 或直接用 `sudo` 在 `/etc/logrotate.d/` 下建一个配置文件（推荐用户级目录，避免权限问题）：

```bash
mkdir -p ~/.config/logrotate
```

写入 `~/.config/logrotate/tmux`：

```text
/home/xxx/.cache/tmux/logs/*.log {
    size 50M
    rotate 5
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

关键参数解释：

*   **`size 50M`**：单个日志文件超过 50MB 就触发轮转。你可以根据磁盘空间调整，比如 `100M` 或 `20M`。
*   **`rotate 5`**：最多保留 5 份归档（加上当前正在写的，总共 6 个文件）。旧归档会被自动删除。
*   **`compress` + `delaycompress`**：归档时用 gzip 压缩，节省磁盘。`delaycompress` 让最近一份归档暂不压缩，方便你快速查看刚刚滚动的日志。
*   **`copytruncate`**：**这是关键**。它先复制当前日志文件，然后把原文件截断为 0。`cat >>` 的写入句柄仍然指向原文件，所以会继续往同一个路径追加，不会丢日志（极小时间窗口内可能有极少量丢失，对 tmux 输出溯源影响可忽略）。

**定时执行**

`logrotate` 通常由系统的 cron 或 systemd timer 每天触发一次，但**按大小轮转需要更频繁的检查**。可以加一个用户级 cron 任务，每小时检查一次：

```bash
crontab -e
# 然后加入
0 * * * * /usr/sbin/logrotate -s ~/.cache/logrotate.status ~/.config/logrotate/tmux
```

* `-s ~/.cache/logrotate.status`：指定状态文件，记录上次轮转信息，避免和系统级 logrotate 冲突。

**验证配置**

先干跑（debug 模式）确认语法和匹配路径正确：

```bash
logrotate -d ~/.config/logrotate/tmux
```

确认输出里显示会处理 `~/.cache/tmux/logs/` 下的 `.log` 文件，且没有报错。然后可以强制跑一次看看效果（跑的时候需要手动指定 -s 否则会用系统级别/var/lib/logrotate.status 然后报错没权限）
并且注意 -f 参数会 忽略所有触发条件，无条件执行一次轮转，不管文件多大。

```bash
logrotate -f -s ~/.cache/logrotate.status ~/.config/logrotate/tmux
```

之后 `ls -lh ~/.cache/tmux/logs/` 应该能看到原文件被截断变小，同时出现类似 `xxx.log.1` 的归档文件。

************************

## 键绑定
> Prefix 默认是 C-b 也就是 Ctrl b

[tmux: how to bind a key to launch shell command?](https://unix.stackexchange.com/questions/283759/tmux-how-to-bind-a-key-to-launch-shell-command)

- `bind-key {key} {action}`
    - `bind-key -T root {key} {action}` 无需prefix 即可触发key

> action
- send-keys
    - 例如 `bind-key -T root F9 send-keys 'cola' Enter` F9即可在Tmux内的panel运行 git-cola
- run-shell
- source 和 source-file
- select-pane 切换panel
- select-window 切换 window
- switch-client 切换 session
- split-window 拆分当前window出新的panel

************************

# TPM插件管理
- [Tmux Plugin Manager](https://github.com/tmux-plugins/tpm) `查看Readme下载安装`
> `git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm`

`prefix I` 安装新增的插件 

- [tmux-plugins list 插件列表](https://github.com/tmux-plugins/list)
- [参考: 保存和恢复 Tmux 会话 ](https://liam.page/2016/09/10/tmux-plugin-resurrect/)
- tmux-fingers (效率神器：快速复制)
- extrakto (模糊搜索提取)
- tmux-logging (记录会话)
- [tmux-modal](https://github.com/whame/tmux-modal) 快速操作切换和创建 window panel

## tmux-resurrect

> [tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect)  
> [tmux-continuum](https://github.com/tmux-plugins/tmux-continuum)  

prefix c-s 保存会话
prefix c-r 加载历史会话

## maglev
> [Github](https://github.com/caiogondim/maglev)

## copycat
> [Github](https://github.com/tmux-plugins/tmux-copycat)  

使用: `prefix /` 可用 less 一样的方式搜索

************************

# Advanced 
[Github wiki: Advanced use](https://github.com/tmux/tmux/wiki/Advanced-Use)

- `tmux display-popup -E "echo '任务已完成！按回车关闭'; read"` 发送通知弹窗

************************

# Tips 
> [bash: append_path: command not found when open tmux](https://superuser.com/questions/1590651/bash-append-path-command-not-found-when-open-tmux)

`set-option -g default-command '/bin/bash'` 追加到 tmux.conf 即可解决，如果使用 zsh 则是 /usr/bin/zsh
