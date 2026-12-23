---
title: Linux文件系统
date: 2018-12-15 11:14:54
tags: 
    - 基础
categories: 
    - Linux
---

💠

- 1. [IO](#io)
    - 1.1. [IO中断](#io中断)
    - 1.2. [DMA](#dma)
    - 1.3. [零拷贝](#零拷贝)
- 2. [文件管理](#文件管理)
    - 2.1. [查找文件](#查找文件)
        - 2.1.1. [find](#find)
    - 2.2. [查看文件](#查看文件)
        - 2.2.1. [stat](#stat)
        - 2.2.2. [file](#file)
        - 2.2.3. [tree](#tree)
        - 2.2.4. [ls](#ls)
        - 2.2.5. [wc](#wc)
        - 2.2.6. [cat](#cat)
        - 2.2.7. [less](#less)
        - 2.2.8. [tail](#tail)
        - 2.2.9. [head](#head)
        - 2.2.10. [ldd](#ldd)
    - 2.3. [比较文件内容](#比较文件内容)
        - 2.3.1. [diff](#diff)
        - 2.3.2. [meld](#meld)
        - 2.3.3. [VsCode](#vscode)
    - 2.4. [文件变更命令](#文件变更命令)
        - 2.4.1. [rename](#rename)
        - 2.4.2. [chown](#chown)
        - 2.4.3. [chgrp](#chgrp)
        - 2.4.4. [ln](#ln)
        - 2.4.5. [cp](#cp)
        - 2.4.6. [rm](#rm)
        - 2.4.7. [mv](#mv)
        - 2.4.8. [文件的分割与合并](#文件的分割与合并)
        - 2.4.9. [监控文件变更](#监控文件变更)
    - 2.5. [默认字符编码](#默认字符编码)
- 3. [磁盘](#磁盘)
    - 3.1. [硬件管理](#硬件管理)
    - 3.2. [文件系统](#文件系统)
        - 3.2.1. [ext3 ext4](#ext3-ext4)
        - 3.2.2. [Btrfs](#btrfs)
        - 3.2.3. [Tmpfs](#tmpfs)
        - 3.2.4. [NTFS](#ntfs)
        - 3.2.5. [FUSE](#fuse)
    - 3.3. [安装系统时基本分区](#安装系统时基本分区)
    - 3.4. [设备列表](#设备列表)
    - 3.5. [常用命令](#常用命令)
        - 3.5.1. [dd](#dd)
        - 3.5.2. [truncate](#truncate)
        - 3.5.3. [mount](#mount)
        - 3.5.4. [fdisk](#fdisk)
        - 3.5.5. [fsck](#fsck)
        - 3.5.6. [df](#df)
        - 3.5.7. [du](#du)
- 4. [日志](#日志)
    - 4.1. [Systemd](#systemd)
    - 4.2. [应用日志](#应用日志)
- 5. [DFS](#dfs)
    - 5.1. [Samba](#samba)
        - 5.1.1. [搭建匿名Samba服务器](#搭建匿名samba服务器)
- 6. [Tips](#tips)
    - 6.1. [善用*shrc文件](#善用shrc文件)
    - 6.2. [善用alias](#善用alias)
    - 6.3. [desktop文件](#desktop文件)

💠 2026-12-22 16:08:57
****************************************

# IO

对于一次Network IO (这里我们以read举例)，它会涉及到两个系统对象: 
- 调用这个 IO 的 用户线程 (process/thread) 
- 系统内核(kernel) 

当一次 read 操作发生时，它会经历两个阶段：
1. `等待数据准备` (Waiting for the data to be ready)
1. `将数据从内核缓存中拷贝到用户缓存(用户进程)中` (Copying the data from the kernel to the process)

记住这两点很重要，因为这些 IO Model 的区别就是在两个阶段上各有不同的情况。对于常见的网络通信场景：网卡复制到内核空间再复制到用户空间

同步和异步的概念描述的是用户线程与内核的交互方式  
阻塞和非阻塞的概念描述的是用户线程调用内核IO操作的方式  

## IO中断

## DMA

## 零拷贝
> [Wiki](https://en.wikipedia.org/wiki/Zero-copy)  

> [什么是零拷贝？](https://www.xiaolincoding.com/os/8_network_system/zero_copy.html)  
> [零拷贝(Zero-copy) 浅析及其应用](https://www.cnblogs.com/rickiyang/p/13265043.html)  

用户态IO
mmap + write
sendfile
sendfile + DMA gather copy
splice
写时复制
缓冲区共享

| 拷贝方式 | CPU拷贝 | DMA拷贝|	系统调用| 上下文切换
|:---|:---|:---|:---|:---|
|传统方式(read + write)        | 2 | 2 | read / write |4|
|内存映射(mmap + write)        | 1 | 2 | mmap / write |4|
|sendfile                    | 1 | 2 | sendfile     |2|
|sendfile + DMA gather copy  | 0 | 2 | sendfile     |2|
|splice                      | 0 | 2 | splice       |2|

************************

# 文件管理
> Linux中认为万物皆文件

- `cd - ` 跳转到上一个目录
- `cd !$` 把上个命令的参数作为cd参数使用。

> [用文件头标识判断文件类型](https://blog.mythsman.com/post/5d301940976abc05b345469f/)`而不是Windows那样默认以文件后缀来判断`  

- [yazi](https://github.com/sxyazi/yazi)

## 查找文件

> silversearcher-ag `快速搜索文件的内容`

### find
- `find . -name "*.txt"` 查找当前目录的txt后缀的文件
- `sudo find / -name a.java` 全盘查找
- `find -type f -name README.md` 默认当前目录查找
    - d 文件夹 f 普通文件 l 符号链接文件 b 块设备 c 字符设备 p 管道文件 s 套接字
- `find . -mmin -30` 查找最近30分钟修改的文件

- **exec** 嵌入一个命令
    1. 找到所有pdf移动到指定目录 `find . -name "*.pdf" -exec mv {} /home/test \;`
    1. 把当前目录下面的file（不包括目录)，移动到/opt/shell 
        - `find .  -type f  -exec mv {}   /opt/shell   \;`
        - `find .  -type f  |  xargs  -I  '{}'  mv  {}  /opt/shell`
    1. 解压目录下所有zip文件 `find . -name "*.zip" -exec unzip  {}  \;`

**实践**
1. 递归删除目录下所有run后缀的文件 `find . -name "*.run"  | xargs rm -f`
    - 递归当前文件夹下所有 log 找到 ERROR日志 `find -name "*.log" | xargs grep ERROR`
1. 查找文件内容 `find etc/  |xargs grep -i java`

**fzf**

**locate**
> 预先建立数据库，依此查询 速度较快，但是有时效问题

**Anything**
> 图形化 搜索文件 工具，也是预先建立数据库

**Synapse**
> 搜索文件 启动应用等功能

************************

## 查看文件
### stat
- 查看文件详细信息 `stat filename `

### file
- file a.txt 查看文件类型
    - -i 输出文件的MIME类型
        - `file -b --mime-type filename | sed 's|/.*||'` 获取MIME短名称
    - -F "#" 修改输出分隔符

### tree
- 展示目录结构
    - -p 匹配
    - -h 可读的显示文件大小
    - -F 和ls一样
    - -L 目录深度

### ls
- `参数`
    - `i` 详情 
    - `a` 全部包含隐藏文件 <> `A` 不显示当前目录和上级目录 `.` `..` 
    - `l` 使用较长格式列出信息 详细信息
    - `h` 人类可阅读
    - `F` 标明文件夹,文件,可执行文件 
    - `w` 100 限制输出每行的字符长度 0 则是无限制 和 l 共用就则无视该限制
    - `R` 递归显示所有子文件夹
    - `r` 逆序
    - `B` 不列出以〜结尾的隐含条目
    - `t` 按修改时间从顶至下,一般不单用,和 g|l 结合一起用
    - `c` 按ctime(创建时间)一般是文件夹,文件则是修改时间排列
        - 和 lt|gt 一起用 即 `ls -clt` 同上的排列顺序
    - `S` 按文件大小逆序展示
- `执行ls -l 命令后的输出`
    1. 输出类型：d 目录 l 软链接 b 块设备 c 字符设备 s socket p 管道 - 普通文件
    1. 输出权限信息：r 读权限 w 写权限 x 执行权限
        - rwx有三个，是因为 `拥有者，所属用户组 其他用户` 代表的rwx权限
        - ![权限输出图](https://dn-anything-about-doc.qbox.me/linux_base/3-10.png/logoblackfont)
        - ![权限计算图](https://dn-anything-about-doc.qbox.me/linux_base/3-14.png/logoblackfont)
        - `chmod 700 文件` 就是只设置拥有者具有读写权限
        - 加减权限操作 `chmod go-rw 文件` `g group` `o others` `u user` `+- 增减权限`
    1. 硬链接数 一般你可以理解成子目录数（对于普通文件，总是1，对于目录来说，为对应目录的 _下一级子目录的个数_ +2 (+2是由于 . 和 .. 的原因））
    1. 最后是归属用户和用户组, 大小, 最后修改日期

- `ls -lFh` 列出所有文件的详细信息, 并且文件大小是人类可阅读的

> 改进版
- exa
- [lsd](https://github.com/lsd-rs/lsd)

### wc
- `wc [-lmw] ` 参数说明： -l :多少行-m:多少字符 -w:多少字
- cat mul.sh | wc -l
- wc -l mul.sh

### cat
- 类似的还有 nl more less most(支持多文件)

带行号输出 `cat -n file` 或者 `nl file`但是空行不会编号, 除非这样: `nl -b a file`

> 改进版
- bat 
- nl [参考: 每天一个linux命令(11)：nl命令](http://www.cnblogs.com/peida/archive/2012/11/01/2749048.html#/)

### less
- 该命令的导航是和Vi体系一样的, 建议打开大文件使用less或者more 如果用vim,文件全加载到内存了  
- 诸多软件使用到了分页, 怀疑就是借助less实现的, 因为快捷键一模一样, 例如 man命令, 各个软件的-h, git的log 等等..优点很多
- [ less命令简介](https://blog.csdn.net/caihaijiang/article/details/6113419)
- h 查看帮助文档 z/b 上下翻页 g/G 文件首/尾 
- F 监听文件

- 当打开多个文件时 `:n`和`:p` 表示 next pre　也就是　下一个，上一个文件

> [syntax-highlighting](https://unix.stackexchange.com/questions/90990/less-command-and-syntax-highlighting)  
> [Make the less Command More Powerful](https://www.topbug.net/blog/2016/09/27/make-gnu-less-more-powerful/)

1. install  source-highlight
1. append to  *sh.rc
    ```sh
    # sh 在不同的系统 路径和名字都有可能不一样
    export LESSOPEN="| /usr/bin/source-highlight-esc.sh %s"
    export LESS=' -R'
    ```

**环境变量**

存储了less搜索操作的历史 LESSHISTFILE=~/.lesshst

### tail
- tail命令用于输入文件中的尾部内容。tail命令默认在屏幕上显示指定文件的末尾10行。 来自: http://man.linuxde.net/tail

- `--retry`：即是在tail命令启动时，文件不可访问或者文件稍后变得不可访问，都始终尝试打开文件。此选项需要与选项“——follow=name”连用； 
- `-c或——bytes=`：输出文件尾部的N（N为整数）个字节内容； 
- `-f或；--follow`：显示文件最新追加的内容。“name”表示以文件名的方式监视文件的变化。“-f”与“-fdescriptor”等效； 
- `-F`：与选项“-follow=name”和“--retry"连用时功能相同； 
- `-n或——line=`：输出文件的尾部N（N位数字）行内容。 
- `--pid=<进程号>`：与“-f”选项连用，当指定的进程号的进程终止后，自动退出tail命令； 
- `-q或——quiet或——silent`：当有多个文件参数时，不输出各个文件名； 
- `-s<秒数>或——sleep-interal=<秒数>`：与“-f”选项连用，指定监视文件变化时间隔的秒数；
- `-v或——verbose`：当有多个文件参数时，总是输出各个文件名；

```
    tail file （显示文件file的最后10行） 
    tail +20 file （显示文件file的内容，从第20行至文件末尾） 
    tail -c 10 file （显示文件file的最后10个字符）
```

### head  
- 查看文件头部, 默认前十行 使用 -n 指定行数

### ldd
查看二进制执行文件依赖的动态库

************************

## 比较文件内容
> [阮一峰: 读懂diff](http://www.ruanyifeng.com/blog/2012/08/how_to_read_diff.html)

> [egoist/godiff: Fast native diff viewer](https://github.com/egoist/godiff)  

### diff
> [参考博客 linux下比较两个文本文件的不同](http://www.cnblogs.com/chenjianhong/archive/2012/09/26/4144940.html)

`diff a b` 输出的 < 表示a转为b文件时要删除的行 > 表示要增加的行

### meld
> [Github: meld](https://github.com/GNOME/meld)

> 可用于 git svn 查看差异  
> 选两个或三个文件去查看差异，完成patch补入  

### VsCode
code --diff 

************************

kdiff3
vimdiff

## 文件变更命令
### rename
`rename命令的使用(基于perl)`
- `rename "s/.html/.php/" * ` //把.html 后缀的改成 .php后缀
- `rename "s/$/.txt/" *  `   //把所有的文件名都以txt结尾
- `rename "s/.txt//" *  `   //把所有以.txt结尾的文件名的.txt删掉
- `rename "s/AA/aa/" * `  //把文件名中的AA替换成aa
- `rename "s/ - 副本/_bak/" *` 将文件`-副本`结尾改成`_bak`结尾

### chown
- `chown [-R] 账号名称 文件或目录`
- `chown [-R] 账号名称:用户组名称 文件或目录`

### chgrp
- 更改文件所属用户组 `chgrp group file`
    - -R 递归子目录
    
### ln
- `ln path path` 默认创建硬链接
- `ln -s 源文件或目录 目标绝对路径` 生成软链接（快捷方式）

硬链接： 只能链接文件，原始路径下文件删除后，能通过硬链接访问到原文件 即文件没有真正删除，只是引用数减一  
软链接： 相当于快捷方式，原始文件或目录删除后，软链接也会失效  

### cp
- cp   `cp -ri 目录或正则 目录` 目录所有文件复制过去
    - a 该选项通常在拷贝目录时使用。它保留链接、文件属性，并递归地拷贝目录，其作用等于dpR选项的组合。
    - d 拷贝时保留链接。
    - f 删除已经存在的目标文件而不提示。
    - i 和f选项相反，在覆盖目标文件之前将给出提示要求用户确认。回答y时目标文件将被覆盖，是交互式拷贝。
    - p 此时cp除复制源文件的内容外，还将把其修改时间和访问权限也复制到新文件中。
    - r 若给出的源文件是一目录文件，此时cp将递归复制该目录下所有的子目录和文件。此时目标文件必须为一个目录名。
    - l 不作拷贝，只是链接文件。

> [progress](https://github.com/Xfennec/progress)`cp mv等命令执行时，输出 进度提示,剩余耗时`

### rm
- rm  `rm -rf 目录` 不提示性删除
    - f 忽略不存在的文件，从不给出提示。
    - r 指示rm将参数中列出的全部目录和子目录均递归地删除。
    - i 进行交互式删除(y/n的询问)。 

> 特别注意 rm -rf link 文件时, 如果只是想删除link文件 那么就不要在link文件后加上 / 例如:  
> `rm -rf linkDir/ ` 这个命令是将 link到的目录下的文件全部删除而不是 删除link文件本身 

### mv
- mv `mv 目录或正则 目录` 移动
    - I 交互方式操作。如果mv操作将导致对已存在的目标文件的覆盖，此时系统询问要求用户回答y或n，这样可以避免误覆盖文件。
    - f 禁止交互操作。在mv操作要覆盖某已有的目标文件时不给任何指示，指定此选项后，i选项将不再起作用。

### 文件的分割与合并
> [参考: 文件过滤分割与合并](http://man.linuxde.net/sub/%e6%96%87%e4%bb%b6%e8%bf%87%e6%bb%a4%e5%88%86%e5%89%b2%e4%b8%8e%e5%90%88%e5%b9%b6)

> 分割

- split
    1. 指定行数分割 `split -l 300 log.txt newfile`
    1. 指定文件大小 `split -b 500m log.txt newfile`

> 合并

1. 最简单就是 `cat file1 file2 > result`

### 监控文件变更
> 原理是通过监听文件变更时发出的 signal

- 借助 inotify-tool 包更容易使用
    - inotifywait
    - inotifywatch

- 持续监听某目录变更 `inotifywait -mrq --timefmt '%d/%m/%y %H:%M' --format '%T %w%f%e' -e modify,delete,create,attrib /home/kcp/test/git-test`

************************

## 默认字符编码
> 查看当前编码  locale 或者 echo $LANG

1. 修改编码 `/etc/profile` 
```sh
LC_ALL="zh_CN.UTF-8"
export LANG="zh_CN.UTF-8"
```

************************

# 磁盘
> [Linux系统基本目录结构](/Linux/Base/LinuxDirectoryStructure.md)

> [参考: 在 Linux 上检测硬盘上的坏道和坏块 ](https://linux.cn/article-7961-1.html)  

- bleachbit 应用占用磁盘 清理

## 硬件管理
- CrystalDiskMark
- [KDiskMark](https://github.com/JonMagon/KDiskMark)

> smartmontools 
- 检测健康状况 `smartctl -Hc /dev/sda9`
- 查看全部信息 `smartctl -a /dev/sda`
  - `Total_LBAs_Written` 累计写入量，再结合每日大致的写入量，即可预估SSD的理论剩余写入寿命

## 文件系统
> [参考: Linux 文件系统剖析](https://www.ibm.com/developerworks/cn/linux/l-linux-filesystem/index.htmlQ)
> [参考: 详解NTFS文件系统](http://www.blogfshare.com/detail-ntfs-filesys.html)
> [参考: 使用 FUSE 开发自己的文件系统](https://www.ibm.com/developerworks/cn/linux/l-fuse/)

> [spacedrive](https://github.com/spacedriveapp/spacedrive)  

### ext3 ext4 
> [第 4 章 Linux ext 文件系统](https://brinnatt.com/primary/%E7%AC%AC-4-%E7%AB%A0-linux-ext-%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F/)  

- 简单来说是依据分区大小得到最大inode数，通常 16k空间一个inode（可通过 mkfs.ext4 -i 参数指定, 默认值在 `/etc/mke2fs.conf` 有定义），例如 10G空间 640K个inode
- inode数量 = 分区大小字节 / inode_ratio 
    - inode_ratio 默认16K 含义为 bytes/inode 比例
    - inode_size ext3 默认128 ext4 默认256 这个值越大，inode占用的空间就越大
- 大量小文件时，可以考虑降低inode_ratio值，但是会导致实际存放文件的空间减小，反之亦然

### Btrfs
> [Btrfs - ArchWiki](https://wiki.archlinux.org/title/Btrfs)  

> [Btrfs - Manjaro](https://wiki.manjaro.org/index.php/Btrfs)`Manjaro25开始使用Btrfs替换ext4作为默认选项, 但是仍可以手动选择 ext4, xfs。`  

- btrfs check /dev/sda1 但是需要非挂载的分区，如果是系统分区，只能从U盘启动新系统用U盘内的btrfs工具来check 和 repair

快照管理
- btrfs subvolume list /
- ls -l /path/to/snapshot
- btrfs subvolume delete /path/to/snapshot
- 以及使用 btrfs-snapshot，snapper  工具进行自动清理

空间管理

- 物理设备总大小 ` sudo btrfs filesystem usage -T / `
- 文件系统层面剩余（用户可用） ` sudo btrfs filesystem usage -g / `  或者 `btrfs device usage /` 看 Unallocated
- 查看分区实际容量情况 btrfs filesystem df / ， 会和 df / 差异很大，因为btrs自己做了压缩和元数据管理
    - 快占用满时可以通过balance优化空间占用 btrfs balance start / 但是很耗时，可以加过滤条件只处理使用率低的块
        - `-dusage=<percent>` ： 只处理使用率低于指定百分比的数据块组。
        - `-musage=<percent>` ： 只处理使用率低于指定百分比的元数据块组。
        - `-susage=<percent>` ： 只处理使用率低于指定百分比的系统块组（需要 -f 选项）。
- 当大量创建小文件时，会先出现报错空间不足 实际上还有空间的问题，因为 metadata区满了
    - 防备手段 把最后 2 GiB 留成 unallocated，专供 metadata 紧急扩展 ` sudo btrfs filesystem resize 1:-2G / `

- sudo btrfs balance start -dusage=50 /  # 整理数据块：把那些使用率低于 50% 的数据块合并，多余的退还给未分配池
- sudo btrfs balance start -musage=50 /  # 整理元数据块：确保元数据块紧凑

> 故障恢复
- btrfs scrub start -B /mnt/repair
- btrfs scrub status /mnt/repair

### Tmpfs 
> 虚拟内存文件系统 [wiki](https://wiki.archlinux.org/index.php/Tmpfs)

手动创建挂载tmp文件系统： `mount -t tmpfs -o size=100m tmpfs /mnt/tmp`

### NTFS

如果Linux系统突然断电， 文件系统可能损坏或者处于 脏状态 dirty state。
- nftsix /dev/sdXn 如果还是不行就加 -d 参数 强制清除脏标记

### FUSE
Filesystem in Userspace

FUSE（Filesystem in Userspace）是一个用户空间文件系统框架，允许开发者在用户态实现功能完备的文件系统。FUSE通过提供简化的API库，支持非特权用户安全创建和挂载文件系统，无需深入内核模块编程知识，显著降低了开发门槛。FUSE可将网络资源（如SSH）映射为本地文件系统，并支持Java等多种编程语言绑定。

FUSE于Linux 2.6.14内核版本开始被官方支持，其设计理念源自LUFS、UserFS等早期用户空间文件系统，但通过可执行文件形式简化了调试流程。


在传统架构中，编写文件系统（如 ext4、NTFS）必须写进 Linux 内核，一旦出错整个系统就会崩溃（Kernel Panic）。而 FUSE 允许开发者在普通的用户空间用任何语言（Python、Go、Java、C）编写文件系统逻辑，只要把数据包装成“文件夹和文件”的模样即可。

> FUSE 创意应用场景大盘点
- 把“网络云盘”伪装成“本地硬盘”（最实用） 这是 FUSE 最成功的商业与开源应用。它能将远程的无限网络存储，直接挂载为本地电脑里的一个物理盘符，读写云端文件就像读写本地硬盘一样流畅。
- 无感知的“绝密隐形保险箱”（隐私安全）在用户空间内，FUSE 可以在文件被写入磁盘的前一毫秒对其进行拦截和魔改。
- 跨国/跨网“文件任意门” SSHFS：通过 SSH 协议将千里之外的服务器目录瞬间挂载到本地。它的底层正是基于 FUSE。有了它，你不需要用 ftp 软件，本地的开发工具（如 VS Code、GoLand）可以直接双击打开服务器上的代码进行实时编写和保存。
- 把“吃灰的社交软件”变成“无限免费网盘”很多社交软件或代码托管平台提供了无限的附件上传或存储空间，极客们利用 FUSE 将这些平台的 API 封装成了硬盘。


卸载命令: fusermount3 -u /mnt/fs1

************************

> [/tmp临时目录定期清理机制](https://cloud-atlas.readthedocs.io/zh-cn/latest/linux/redhat_linux/systemd/tmp_directory_cleanup_periodically.html)

安装系统时，如果没有将/tmp指定独立的分区，将会在/分区下建立 tmp 目录，此时会有一个隐患 当系统段时间大量创建tmp文件时**可能导致 / 分区满掉**，从而导致整个系统hang住。  
例如Java中使用EasyExcel大量导出Excel时，会用临时文件落盘避免Java进程的内存OOM的问题, 当并发大量文件导出时容易引起tmp目录占满。  

> systemd 方式来定期清理tmp [Configuration of Temporary Files with systemd-tmpfiles](https://www.baeldung.com/linux/systemd-tmpfiles-configure-temporary-files)

例如：解决上述Excel临时文件的问题，最好是随用随删，该机制可作为兜底策略
- Java应用中指定临时文件目录为 /tmp/excel-tmp
- 新建配置文件 `/etc/tmpfiles.d/excel-tmp.conf`
```ini
    d /tmp/dir_clean 0755 baeldung baeldung 10s
```
- 执行 `sudo systemd-tmpfiles --clean` 将删除最后修改时间超过当前时间10s的文件 **可以加入cron**
- 问题： 如果文件被打开，持续写入中，时间超过了10s这个时候是否会被删除？
    - 如果进程占用在写入，不会被清除, 打开的句柄关掉后就不会修改文件的修改时间了，就会到期删除

************************

## 安装系统时基本分区
- / 根目录, 操作系统安装的目录
- /home 普通用户的主目录分配路径
- /boot 系统引导目录

********************
## 设备列表
- /dev/random 产生随机数的设备

**********************
## 常用命令
1. 将虚拟磁盘镜像格式化为指定的文件系统 `sudo mkfs.ext4 virtual.img`
1. 查看支持的文件系统 `ls -l /lib/modules/$(uname -r)/kernel/fs`
1. [重命名USB磁盘挂载分区卷标](http://wiki.ubuntu.org.cn/%E9%87%8D%E5%91%BD%E5%90%8DUSB%E7%A3%81%E7%9B%98%E6%8C%82%E8%BD%BD%E5%88%86%E5%8C%BA%E5%8D%B7%E6%A0%87)

> 格式化分区
1. 格式化为ext4 `mkfs -t ext4 /dev/sdc1`

### dd
> [使用 dd 命令进行硬盘 I/O 性能检测 ](https://linux.cn/article-6104-1.html)

- 例如创建一个空4G文件: `dd if=/dev/zero of=/testfile bs=1024k count=4096`
- 创建全0填充文件，标准输出后计算MD5 `dd if=/dev/zero bs=1M count=1024 | md5sum`

### truncate 

创建一个 5G 全0文件 `truncate -s 5G test.file` 注意：它创建的是稀疏文件（sparse file），不是真的写入 5G 个零。
- ls -lh test.file      # 显示 5G
- du -h test.file       # 实际磁盘占用通常是 0 或 4K

- 真分配并写零，慢 dd if=/dev/zero of=test.file bs=1M count=5120
- 真分配块但不一定写零，快 fallocate -l 5G test.file

> 截断一个进程持有的超大日志文件，但是保留部分日志（可选）

- 先把末尾 10000 行导出到临时文件 tail -n 10000 /usr/local/apisix/logs/access.log > /tmp/access_tail.log
- 截断原文件 `truncate -s 0 /usr/local/apisix/logs/access.log` 关键一步
- 把保留的末尾内容写回（此时原文件为空，顺序不会乱） cat /tmp/access_tail.log >> /usr/local/apisix/logs/access.log

如果保险起见的话，还可以先找这个日志文件的句柄模式。 lsof xxx.log 看 FD 列附近是否有 a（append）

> 非 append 模式的写入者会带来风险：

风险一：写入偏移量不重置，产生空洞文件  

如果进程以 O_WRONLY 或 O_RDWR 打开文件，但没有 O_APPEND，它会维护自己的文件偏移量。truncate -s 0 把文件大小归零，但进程手里的偏移量还是旧值（比如 13G）。下一次写入时，内核会把数据写到偏移量 13G 的位置，中间 0 到 13G 的区域变成空洞。

风险二：写入失败或数据错乱

某些情况下，非 append 写入者截断后继续写，可能触发 SIGBUS 或写入错误（取决于文件系统和映射方式）。如果是 mmap 方式写日志，截断后访问映射区域会直接 SIGBUS，进程崩溃。Nginx/APISIX 的 access log 是 write() 系统调用，不是 mmap，所以这个风险较低，但其他日志采集器或自定义写入者有可能。

风险三：多写入者偏移不一致

如果还有别的进程以非 append 方式写同一个文件，截断后各写入者的偏移量不同，日志会互相覆盖或错位。

**只读进程不受影响**  
grep、tail -f、cat 这类只读打开的文件，截断后它们读到的就是空文件或新内容。tail -f 可能停止输出新行（取决于 coreutils 版本），但不会造成数据损坏或空间不释放。

### mount
- `mount [options] [source] [directory] `
- `mount [-o [操作选项]] [-t 文件系统类型] [-w|--rw|--ro] [文件系统源] [挂载点]`
- 查看已挂载信息 `mount`

- 挂载这个镜像到 /mnt ：`mount -o loop -t ext4 virtual.img /mnt`
- 只读方式挂载 `mount -o loop --ro virtual.img /mnt`
- 卸载挂载的磁盘 `sudo umount /mnt`

> 设置自动挂载某分区 (root身份运行命令)
1. `blkid` 查看设备详情, 找到要挂载的硬盘的 UUID 以及 文件系统类型
1. `vim /etc/fstab` 在文件中添加, 记得要 先创建该目录 `/media/kcp/Data1`
    - `UUID=42168DE83BC5EDAD /media/kcp/Data1 ntfs defaults 0 1` 类似配置
    - `mount -a` 切记要先用该命令测试下该文件是否正确, 如果有错误, 系统关机后就开不了机了(但是可以使用U盘进系统 修改该文件)

> 一个分区挂载到多个目录
- 挂载分区到目录A sudo mount /dev/sda1 /mnt/partition
- 创建新目录B sudo mkdir /mnt/newdir
- 绑定分区到目录B sudo mount --bind /mnt/partition /mnt/newdir
- 结果： /mnt/partition /mnt/newdir 访问的是一个分区

### fdisk
- 查看磁盘分区表信息 ：`sudo fdisk -l `

### fsck
> check and repair a Linux filesystem

当系统突然断电而导致文件系统不一致时, 可使用该命令进行修复, 例如:`fsck.ext4 -vy /dev/sdaXX`

### df 
> 报告文件系统磁盘空间使用情况 

- -h 可读性 human readable
- -i 查看inodes索引情况，大量小文件创建时也会导致inode空间耗尽，可按需使用 xfs jfs 等无限inode文件系统
- -T 查看挂载文件系统的类型信息
- -a 所有文件系统
- -l 只显示本地文件系统

> 如果留意到 `/分区` Avail空间明显小于Size减去Used  
- 是因为 ext2/3/4 文件系统默认预留了5%的空间给root用户，为了防止普通用户写满磁盘后影响到root用户系统级应用数据落盘，从而引发系统故障  
- 所以如果home目录单独分了区，就可以取消改设定，如果只有一个分区 / 就不建议删除保留设置。  
    ```sh
        # 查看分区的块情况
        sudo tune2fs -l /dev/sda8
        # 设置保留块比例为0%
        sudo tune2fs -m 0 /dev/sda8
    ```

- duf 现代化 df
- pydf

### du
- `du -sh 目录` 查看磁盘占用总大小 h 自动搭配单位（human read ）
- `du --max-depth` 一级子目录使用情况
- `du -sm * | sort -n` 统计当前目录大小 并按大小(mib)排序 `-sk`则是换算成kib
- `du -m | cut -d "/" -f 2` 看第二个`/`字符前的文字

- 案例： 获取当前目录最大的6个目录或文件 `du -hsx * | sort -rfh | head -6` 
    - -hsx – （-h）更易读的格式，（-s）汇总输出，（-x）跳过其他文件系统的文件
    - sort – 对文本文件按行排序 （-r）将比较的结果逆序输出，（-f）忽略大小写 -h 可读
    - head – 输出文件的前几行

> 改进版
- [ncdu](https://dev.yorhel.nl/ncdu)
- [dust](https://github.com/bootandy/dust)
- [gdu](https://github.com/dundee/gdu)

************************

# 日志
> 基本都在 `/var/log` 下

- last 查看用户最后登录时间
- logrotate 日志处理工具（切分，压缩，邮件通知等功能）

## Systemd
> 通常使用 journalctl 查询 Systemd 的日志

> 查看日志
- 当次启动日志 `journalctl -xe` 
- 内核模块的日志 `journalctl -u systemd-modules-load.service`

1. `-r` 滚动到最后的日志
1. `-b -1` 查看相对启动次日志 0标识当前 
1. `--since "2015-01-10"` 
1. `--until "2015-01-11 03:00"`

> 清理日志
- `journalctl --vacuum-time=1w` 只保留1周日志
    -  路径：/var/log/journal

## 应用日志
> [处理Apache日志的Bash脚本](http://www.ruanyifeng.com/blog/2012/01/a_bash_script_of_apache_log_analysis.html)

************************

# DFS
分布式文件系统（Distributed File System），类似的还有NAS（Network Attached Storage）。

> [happyfish100/fastdfs](https://github.com/happyfish100/fastdfs)  

## Samba 
服务器消息块（Server Message Block）是一种通用的文件共享协议，通常用于Windows系统。

> [Manjaro使用Samba实现局域网内跨系统文件共享 - 简书](https://www.jianshu.com/p/b0fcf29a857a)  

### 搭建匿名Samba服务器

1. /etc/samba/smb.conf
    ```ini
        [global]
        workgroup = WORKGROUP       
        #所要加入的工作组或者域
        netbios name = Manjaro      
        #用于在 Windows 网上邻居上显示的主机名
        security = user             
        #定义安全级别
        map to guest = bad user     
        #将所有samba系统主机所不能正确识别的用户都映射成guest用户
        dns proxy = no              
        #是否开启dns代理服务

        [share]                    
        #共享显示的目录名 注意每级目录samba用户都要有权限 最简单就放最高层级的目录上
        path = /share
        #实际共享路径
        browsable = yes             
        #共享的目录是否让所有人可见
        writable = yes              
        #是否可写
        guest ok = yes              
        #是否允许匿名(guest)访问,等同于public
        create mask = 0777          
        #客户端上传文件的默认权限
        directory mask = 0777       
        #客户端创建目录的默认权限
        #注意共享文件在系统本地的权限不能低于以上设置的共享权限。
    ```
1. smbpasswd -a share #共享显示的目录名
1. pdbedit -L 查看所有Samba用户
1. chmod 777 -R /share
1. systemctl restart smb nmb
1. 测试可用性 smbclient //192.168.0.10/share

************************

# Tips
- 清空文件内容 `true > a.txt ` 
- `cat ~/.ssh/id_rsa.pub | xsel -b` 将文件复制到剪贴板

## 善用*shrc文件
> 注意加载顺序 /etc/profile -> ~/.*shrc `各种sh的rc文件` bash zsh ash

## 善用alias

```sh
    if [ -f ~/.bash_aliases ]; then
        . ~/.bash_aliases
    fi
```
- 在`~/.bashrc`添加这段，然后在 `.bash_aliases` 文件中设置别名
    - 例如 ： `alias Kg.notes='cd ~/Documents/Notes/Code_Notes/'` 
    - 更改文件后，想当前终端就生效就 `source ~/.bashrc` 不执行命令就重启终端即可
> 注意_
> 你会发现 当前用户 下 Kg.notes 是正常运行的, 但是 sudo Kg.note 就会报错说找不到命令  
> 神奇的是 配置一个别名 `alias sudo='sudo '` 就可以解决这个问题了 [stackoverflow](https://askubuntu.com/questions/22037/aliases-not-available-when-using-sudo)
> 官方说明如下_
```
    The first word of each simple command, if unquoted, is checked to see if it has an alias. If so, that word is replaced by the text of the alias. 
    The characters ‘/’, ‘$’, ‘`’, ‘=’ and any of the shell metacharacters or quoting characters listed above may not appear in an alias name. 
    The replacement text may contain any valid shell input, including shell metacharacters. The first word of the replacement text is tested for aliases, 
    but a word that is identical to an alias being expanded is not expanded a second time. This means that one may alias ls to "ls -F", for instance, 
    and Bash does not try to recursively expand the replacement text. If the last character of the alias value is a space or tab character, 
    then the next command word following the alias is also checked for alias expansion. 
```
- 如[我的配置文件](https://github.com/Kuangcp/Configs/tree/master/Linux/init) `将配置文件分类放`
    - K.h就能显示出每个命令的说明 其实现脚本： [python3脚本](https://github.com/Kuangcp/Script/blob/master/python/show_alias_help.py) 
    - 在别名文件目录时, 建立链接就可以用了 `ln -s `pwd`/.bash_aliases ~/.bash_aliases` 

*************************

## desktop文件
> [freedesktop](https://www.freedesktop.org/wiki/)

```conf
	[Desktop Entry] #每个desktop文件都以这个标签开始，说明这是一个Desktop Entry文件
	Version = 1.0 #标明Desktop Entry的版本（可选）
	Name = Firefox #程序名称（必须），这里以创建一个Firefox的快捷方式为例
	GenericName = Web Browser #程序通用名称（可选）
	Comment = A Web Browser #程序描述（可选）
	Exec = firefox %u #程序的启动命令（必选），可以带参数运行,当下面的Type为Application，此项有效
	Icon = firefox #设置快捷方式的图标 svg(更好) png
	Terminal = false #是否在终端中运行（可选），当Type为Application，此项有效
	Type = Application #desktop的类型（必选），常见值有“Application”和“Link”
	Categories = GNOME;Application;Network; #注明在菜单栏中显示的类别（可选）
```
- 如要将快捷方式放在启动菜单内 只需将 desktop 文件复制到 `/usr/share/applications/`(全局) 或者 `~/.local/share/applications`(单个用户) 目录下
    - 注意：Exec和Icon的值，目录不能有空格 等特殊字符
    - Exec 如果路径错误，Start菜单不会出现这个desktop
- 重点在于 Exec 和 Icon 的值，Exec 仅相当于当前用户执行 Exec的命令，如果发现应用启动异常只能去脚本或二进制文件调试，通常是环境变量差别

> 排查环境变量和启动时的日志问题

```sh
# 收集运行输出
Exec=sh -c '/home/kcp/Application/IDE/DataGrip-2026.1.2/bin/datagrip.sh 2>&1 | tee /tmp/idea_launch.log'
# 检查环境变量
Exec=sh -c 'env > /tmp/desktop_env.log; /home/kcp/Application/IDE/DataGrip-2026.1.2/bin/datagrip.sh'
```
