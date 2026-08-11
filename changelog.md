# Changelog

## v1.2.0 (2026-08-07)

### Android 客户端支持 🎉

- **Rust 内核 + JNI + VpnService**:无需 root,Android 7.0+(API 24)可用
- **自动获取虚拟 IP**:DHCP 从服务器网段自动分配,无需手动配置
- **支持**:静态 IP、子网代理(proxy CIDR)、前台服务常驻
- **粘贴连接信息自动填写**:复制 OpenWrt 启动参数一键导入
- **Release APK 精简至 15MB**(debug 版 482MB → release 15MB)

### 修复与改进

- Android release 使用独立 `android-release` profile(`panic = "unwind"`),
  避免内核 panic 导致整个 App 崩溃(debug 与 release 行为一致)
- 修复 `getAssignedIp` 返回 CIDR 后缀(`/24`)导致崩溃
- 修复两阶段连接中内核被重复启动导致 DHCP IP 变化、数据面不通
- 修复断开连接时 VPN 图标残留(直接 stopService + NativeCore.stop 双保险)

### 构建

- `deploy/build-android.sh` 支持 `check / debug / release` 三种模式
- Android 交叉编译通过 target 专属环境变量配置(NDK clang.exe 直连)

### Linux / OpenWrt 安装包发布 (2026-08-11)

- 新增三个安装包,版本统一为 v1.2.0,与 Android 客户端一致:
  - `iconnect-server-v1.2.0-x86_64.tar.gz`(服务端,含 Web 管理面板 embed)
  - `iconnect-client-v1.2.0-x86_64.tar.gz`(Linux 客户端)
  - `iconnect-client-v1.2.0-aarch64.tar.gz`(OpenWrt / ARM 客户端)
- 全部 musl 静态链接 + stripped,单文件部署,安装脚本支持 OpenWrt / Debian / Ubuntu / CentOS

## v1.1.2 (2026-06-30)

- 修复合并冲突,重新打包安装包
- 移除默认 Web 面板,新增连接信息获取指南

## v1.1.1

- 客户端/服务端 musl 静态链接构建
- 单端口 1993 中心化组网

## v1.1.0

- 基于 EasyTier v2.6.4 二次开发(MPL-2.0)
- 纯中心化转发、无 P2P、适配弱网
