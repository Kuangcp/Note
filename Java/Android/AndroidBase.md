---
title: Android基础
date: 2023-12-19 15:01:26
tags: 
categories: 
---

💠

- 1. [Android](#android)
    - 1.1. [adb](#adb)
- 2. [Tips](#tips)
    - 2.1. [抓包调试](#抓包调试)
    - 2.2. [Android和Linux传输文件](#android和linux传输文件)

💠 2026-11-23 10:14:31
****************************************
# Android 
> [developer.android.google.cn](https://developer.android.google.cn/)

1. [apktool](https://bitbucket.org/iBotPeaches/apktool/overview)

> [RoutineMiku/apkstart: Windows 上的安卓应用运行器：双击 APK 即装，应用以独立窗口与桌面图标运行，自持 QEMU 运行时](https://github.com/RoutineMiku/apkstart)  

## adb
> Android Debug Bridge

> [Android 调试桥 (adb)](https://developer.android.com/studio/command-line/adb) | [Arch Wiki: Android Debug Bridge](https://wiki.archlinux.org/title/Android_Debug_Bridge)

- adb version
- adb devices 查看连接的设备 `前提安卓要开启开发者adb调试 和 确认授权的弹窗提示`
- adb pull 手机存储绝对路径 电脑绝对路径 `从手机拉文件到pc`
- adb push 电脑绝对路径 手机存储绝对路径


# Tips
## 抓包调试


## Android和Linux传输文件
- Termux 安装ssh
- adb 
- ftp webdav 协议互访问
