\# iConnect — Cross\-Site Intranet Networking System

A pure centralized relay\-based virtual LAN tool for cross\-site networking\. All device traffic is relayed through the Core server without P2P hole punching, adapting to multi\-layer NAT, weak network, and port\-blocked environments\.

## Architecture

```Plain Text
Core Server (Public IP, Single TCP Port)
   │
   ├── Client A (OpenWrt Router, Remote Intranet)
   ├── Client B (Linux Server, Remote Intranet)
   └── Client C (OpenWrt Router, Remote Intranet)

Traffic Rule: Client A → Core → Client B, direct connections between clients are prohibited

```

## Installation Guide

### 1\. Server \(x86\_64\)

**Compatibility**: Most Linux x86_64 distributions (binaries use musl static linking, no system GLIBC dependency)

**Firewall Requirements**: Only open TCP port 1993 \(Networking\)

```Plain Text
# 1. Download and extract the server installation package
tar xzf iconnect-server-v1.1.2-x86_64.tar.gz

# 2. Interactive installation (customizable network name, secret key and port)
sudo bash install.sh

# 3. The service starts automatically after installation and outputs connection information

```

**Post\-installation Services**

|Service|Port|systemd Command|
|---|---|---|
|iconnectd \(Core\)|1993|`systemctl start/stop iconnectd`|

### 2\. x86\_64 Client \(Linux Server / Virtual Machine\)

```Plain Text
# 1. Download and extract the client installation package
tar xzf iconnect-client-v1.1.2-x86_64.tar.gz

# 2. Non-interactive command line installation
sudo bash install.sh ServerIP 1993 NetworkName NetworkKey

# Or interactive installation
sudo bash install.sh

```

Manage client service via `systemctl start/stop iconnectd`\. Virtual IP is automatically assigned by built\-in DHCP\.

### 3\. aarch64 Client \(OpenWrt / ARM64 Linux\)

Execute all commands on your OpenWrt / ARM64 Linux device

```Plain Text
# 1. Download and extract the client installation package
tar xzf iconnect-client-v1.1.2-aarch64.tar.gz

# 2. Command line installation
sh install.sh ServerIP 1993 NetworkName NetworkKey

# Or interactive installation
sh install.sh

```

Manage client service via `/etc/init.d/iconnect start/stop`\.

### 4\. Firewall Configuration

|Port|Protocol|Direction|Description|
|---|---|---|---|
|1993|TCP|Inbound|Core network service for client connection|

```Plain Text
# UFW Firewall
sudo ufw allow 1993/tcp

# firewalld
sudo firewall-cmd --add-port=1993/tcp --permanent
sudo firewall-cmd --reload

```

## Retrieve Network Key and Configuration

The installation script writes configuration into the systemd service file\. You can retrieve the network key and settings using:

```Plain Text
# View service startup arguments (includes network name, secret, virtual subnet, port)
cat /etc/systemd/system/iconnectd.service

# View runtime logs for connection details
journalctl -u iconnectd -n 50

# View assigned virtual IP and peer status
iconnect-cli peer list
iconnect-cli route list

```

The connection information required for client installation \(Server IP, port, network name, network secret\) is printed on screen when the server installation completes\. Please save it for later use\.

## Port Description

|Port|Service|Description|
|---|---|---|
|1993|Core Network|Client connection port|

## Directory Structure

```Plain Text
iconnect/
├── README.md
├── .cargo/                   # musl static linker configuration
│   └── config.toml
├── deploy/                   # Deployment scripts and configurations
│   ├── install-server.sh     # One-click server installation script
│   ├── install-client.sh     # One-click client installation script
│   ├── build-all.sh          # Source build script (musl static)
│   ├── Dockerfile.build      # Fixed build environment image
│   ├── proxy.py              # Web proxy (optional)
│   ├── reset-pwd.py          # Password reset script (optional)
│   └── iconnect.db           # Database template
├── dist/packages/            # Compiled installation packages
├── iconnectd/                # Core source code (Rust)
├── iconnect-web/             # Web dashboard source code (Rust + Vue), optional component
└── android/                  # Android client project (Kotlin + VpnService)

```

## Core Features

- **Pure Centralized Relay**: 100% of traffic relayed via Core server, no P2P transmission

- **Single Port Operation**: Only one TCP port \(1993\) needs to be opened

- **Weak Network Compatibility**: No NAT hole punching required, supports multi\-layer route penetration

- **Automatic DHCP IP Allocation**: Virtual IP assigned automatically once clients connect

- **Cross\-Platform**: Linux x86_64 / OpenWrt aarch64, both use musl static linking

- **CLI Management**: Manage and monitor via command line

- **Lightweight**: Adaptable to low\-spec OpenWrt routers

## Platform Support

|Platform|Architecture|Support Status|
|---|---|---|
|Linux x86_64 (musl static)|x86_64|Server + Client|
|Linux ARM64 / OpenWrt (musl static)|aarch64|Client Only|
|Other Linux x86_64|x86_64|Client Only|
|**Android (API 24+, VpnService)**|**arm64-v8a**|**Client (auto IP)**|

## Android Client

The Android client is built on the Rust core with a JNI integration layer and VpnService — **no root required**.

- **Auto virtual IP**: DHCP allocates an IP from the server subnet automatically; no manual configuration needed
- **System VPN integration**: standard VpnService, Android 7.0+ (API 24)
- **Features**: static IP, subnet proxying (proxy CIDR), foreground service

### Installation

Download `iConnect-android-<version>-arm64-v8a.apk` from
[Releases](https://github.com/hkear/iConnect/releases) and install.

### Usage

1. Open the app and fill in:
   - **Server IP / Port** (default 1993)
   - **Network name / Network secret** (must match the server)
   - **Virtual IP** (leave empty = auto-assigned from server)
   - **Proxy CIDRs** (optional: lets other nodes reach your local LAN through this device)
2. Tap **Connect** and accept the system VPN prompt
3. On success, the assigned virtual IP is shown; you can now reach other nodes
   (e.g. `ping 10.0.0.2`)

### Quick Import of Connection Info

Connection info (server IP, network name, secret) can be grabbed from an already-deployed OpenWrt device:

```bash
# SSH into any OpenWrt device in the mesh, view the iConnect startup args
cat /etc/init.d/iconnect
# or view the running args
ps w | grep iconnectd | grep -v grep
```

Copy the output, then tap **"Paste connection info"** in the app — the server
address, network name and secret are parsed and filled in automatically.

### Build from source

```bash
# 1. Prerequisites: Android NDK r26d, rustup target add aarch64-linux-android, JDK 17, Gradle 8.7+
export NDK_HOME=/path/to/android-ndk-r26d

# 2. Compile the core .so (debug or release)
bash deploy/build-android.sh release   # outputs target/.../release/libiconnectd.so

# 3. Build the APK
cd android && gradle assembleRelease
# outputs android/app/build/outputs/apk/release/app-release.apk
```

> Note: `.cargo/config.toml` uses the `${NDK_HOME}` env var for Android
> cross-compilation; target is `aarch64-linux-android`, minSdk 24.

## Management Commands

```Plain Text
# Service management
systemctl start/stop/status iconnectd

# View logs
journalctl -u iconnectd -f
tail -f /var/log/iconnectd.log

# Device status query
iconnect-cli peer list
iconnect-cli route list

```

## Documentation

- [CLI Command Manual](dist/packages/docs/CLI.md)

## License

Secondary development based on EasyTier v2\.6\.4, inheriting the upstream MPL\-2.0 license\.
