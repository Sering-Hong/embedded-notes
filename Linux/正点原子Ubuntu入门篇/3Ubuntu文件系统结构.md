---
tags:
  - Linux
  - Ubuntu
  - 文件系统
status: 已完成
---

# Ubuntu 文件系统结构

## 一、根目录 `/`

根目录是整个 Linux 文件系统的起点，**一切目录和文件都从这里开始**。Linux 采用单根倒置树形结构，不像 Windows 有 C:、D: 等多个盘符。

```
/
├── bin/
│   └── ls, cp, mv, rm, cat, chmod...   用户基础命令（→ /usr/bin）
├── boot/
│   ├── vmlinuz                         内核镜像
│   ├── initrd.img                      初始内存盘
│   └── grub/                           GRUB 引导配置
├── dev/
│   ├── sda, sda1                       硬盘及分区
│   ├── null                            空设备（丢弃写入）
│   ├── zero                            零设备（输出无限 \0）
│   ├── random                          随机数生成器
│   └── tty                             终端设备
├── etc/
│   ├── passwd                          用户账户信息
│   ├── shadow                          加密密码
│   ├── group                           用户组信息
│   ├── fstab                           文件系统挂载表
│   ├── hosts                           本地域名解析
│   ├── hostname                        主机名
│   └── apt/                            APT 软件源配置
├── home/
│   └── user/
│       ├── Desktop/                    桌面
│       ├── Documents/                  文档
│       ├── Downloads/                  下载
│       └── .bashrc                     用户 shell 配置
├── lib/                                共享库文件（→ /usr/lib）
├── media/
│   └── username/device/                可移动设备自动挂载
├── mnt/                                手动临时挂载点
├── opt/
│   ├── google/chrome/                  第三方软件示例
│   └── myapp/
├── proc/                               虚拟文件系统（内存中，不占磁盘）
│   ├── cpuinfo                         CPU 信息
│   ├── meminfo                         内存使用情况
│   ├── [pid]/                          各进程信息目录
│   ├── version                         内核版本
│   └── loadavg                         系统负载
├── root/                               root 用户主目录（非 /home/root）
├── sbin/                               系统管理命令（→ /usr/sbin）
│   ├── reboot                          重启
│   ├── shutdown                        关机
│   ├── fdisk                           磁盘分区
│   └── mount                           挂载文件系统
├── srv/                                对外服务数据（Web、FTP 等）
├── sys/                                设备虚拟文件系统（内存中，不占磁盘）
│   ├── class/                          按类型分类的设备
│   ├── block/                          块设备（硬盘）
│   └── devices/                        设备层次结构
├── tmp/                                临时文件（重启后可能清空）
├── usr/                                用户级程序与数据（通常体积最大）
│   ├── bin/                            用户命令
│   ├── lib/                            库文件
│   ├── local/bin/                      编译安装的本地程序
│   ├── local/lib/
│   ├── share/                          共享数据（文档、man 手册等）
│   ├── src/                            源代码
│   └── include/                        C/C++ 头文件
└── var/                                运行时可变数据
    ├── log/                            系统日志（syslog, auth.log...）
    ├── cache/                          应用缓存
    ├── lib/                            应用运行时状态
    ├── tmp/                            跨重启的临时文件
    ├── spool/                          邮件/打印队列
    └── www/                            Web 服务器默认根目录
```

## 二、各目录详解

### `/bin` — 用户基础命令

存放系统启动和日常使用所必需的**基本二进制可执行文件**，所有用户都可以执行。

| 常用命令 | 作用 |
|---------|------|
| `ls` | 列出目录内容 |
| `cp` | 复制文件 |
| `mv` | 移动/重命名文件 |
| `rm` | 删除文件 |
| `cat` | 查看文件内容 |
| `mkdir` | 创建目录 |
| `chmod` | 修改文件权限 |
| `bash` | 命令解释器 |

> [!tip]
> 在 Ubuntu 中，`/bin` 实际是指向 `/usr/bin` 的符号链接。

---

### `/boot` — 启动引导文件

存放系统启动时所需的核心文件。

```
/boot/
├── vmlinuz        # Linux 内核镜像
├── initrd.img     # 初始内存盘镜像（挂载根文件系统前使用）
├── grub/          # GRUB 引导加载器配置
│   └── grub.cfg   # 启动菜单配置
└── config-*       # 内核配置文件
```

> [!warning]
> 误操作此目录可能导致系统无法启动，非必要不要修改。

---

### `/cdrom` — 光盘挂载点

Ubuntu 特有的目录，用于自动挂载插入的光盘。挂载后内容在此目录下查看。

---

### `/dev` — 设备文件

Linux 中**一切皆文件**，硬件设备也以文件形式存在于此。

| 设备文件 | 说明 |
|---------|------|
| `/dev/sda` | 第一块 SCSI/SATA 硬盘 |
| `/dev/sda1` | 第一块硬盘的第一个分区 |
| `/dev/tty` | 当前终端 |
| `/dev/null` | 空设备（丢弃所有写入，读取返回 EOF） |
| `/dev/zero` | 零设备（写入无限的 `\0`） |
| `/dev/random` | 随机数生成器 |

---

### `/etc` — 系统配置文件

存放**全局系统配置**，几乎所有服务和程序的配置都在这里。

| 文件/目录 | 说明 |
|----------|------|
| `etc/passwd` | 用户账户信息 |
| `etc/shadow` | 用户密码（加密存储） |
| `etc/group` | 用户组信息 |
| `etc/hostname` | 主机名 |
| `etc/hosts` | 本地域名解析 |
| `etc/fstab` | 文件系统挂载表（开机自动挂载） |
| `etc/network/` | 网络配置 |
| `etc/apt/` | APT 软件源配置 |
| `etc/systemd/` | systemd 服务管理配置 |

---

### `/home` — 普通用户主目录

每个普通用户都有一个对应的子目录，如 `/home/alice`。用户自己的文件、配置都放在这里。

```
/home/user/
├── Desktop/      # 桌面
├── Documents/    # 文档
├── Downloads/    # 下载
├── Music/        # 音乐
├── Pictures/     # 图片
├── Videos/       # 视频
└── .bashrc       # 用户 shell 配置
```

> [!note]
> `~` 是当前用户主目录的简写，如 `cd ~` 等价于 `cd /home/user`。

---

### `/lib` — 共享库文件

存放 `/bin` 和 `/sbin` 中程序所需的**共享库**和**内核模块**。

```
/lib/
├── x86_64-linux-gnu/   # 64位系统库文件
├── modules/            # 内核模块 (.ko 文件)
└── libc.so.6           # C 标准库
```

> [!tip]
> 类似于 Windows 中的 `.dll` 文件。`/lib` 在 Ubuntu 中通常指向 `/usr/lib`。

---

### `/media` — 可移动设备挂载点

系统**自动挂载**可移动设备时使用的目录。插入 U 盘、移动硬盘后，通常在 `/media/用户名/设备名` 下查看。

---

### `/mnt` — 临时挂载点

供管理员**手动挂载**外部文件系统使用，通常为空目录。

```bash
# 示例：手动挂载 NFS 共享
sudo mount -t nfs 192.168.1.100:/share /mnt
```

---

### `/opt` — 第三方软件目录

存放**手动安装的第三方软件**，不随系统包管理器管理。

```
/opt/
├── google/           # Google Chrome
├── teamviewer/       # TeamViewer
└── myapp/            # 自己安装的应用
```

> [!tip]
> 与 `/usr/local` 类似，但 `/opt` 适合完整的软件包，`/usr/local` 适合编译安装的程序。

---

### `/proc` — 进程与内核虚拟文件系统

**不存在于磁盘上**，是内核在内存中动态生成的虚拟文件系统，提供系统运行时信息。

| 文件 | 说明 |
|------|------|
| `/proc/cpuinfo` | CPU 信息 |
| `/proc/meminfo` | 内存使用情况 |
| `/proc/[pid]/` | 每个进程的信息目录 |
| `/proc/version` | 内核版本 |
| `/proc/loadavg` | 系统负载 |

```bash
# 常用操作
cat /proc/cpuinfo          # 查看 CPU 信息
cat /proc/meminfo          # 查看内存信息
ls /proc/ | grep -E '^[0-9]+$'   # 列出所有进程 PID
```

---

### `/root` — root 用户主目录

超级用户 `root` 的主目录，与普通用户不同，不放在 `/home` 下。

> [!warning]
> 需要 root 权限才能访问。使用 `sudo` 时，`~` 仍指向当前用户的主目录，而非 `/root`。

---

### `/sbin` — 系统管理命令

存放**系统管理**用的二进制文件，通常需要 root 权限才能执行。

| 常用命令 | 作用 |
|---------|------|
| `reboot` | 重启系统 |
| `shutdown` | 关机 |
| `fdisk` | 磁盘分区 |
| `ifconfig` | 网络配置 |
| `iptables` | 防火墙规则 |
| `mount` | 挂载文件系统 |

> [!tip]
> `s` 代表 "superuser"，即管理员专用命令。Ubuntu 中通常指向 `/usr/sbin`。

---

### `/srv` — 服务数据目录

存放系统提供的**服务**（如 Web、FTP）所对外提供的数据。

```
/srv/
├── www/     # Web 服务器数据
└── ftp/     # FTP 服务器数据
```

> [!note]
> 实际使用中，很多发行版（如 Ubuntu）并不常用此目录，Web 数据常放在 `/var/www`。

---

### `/sys` — 系统设备虚拟文件系统

**内存中的虚拟文件系统**，向用户空间暴露内核的设备树信息。比 `/proc` 更结构化。

| 路径 | 说明 |
|------|------|
| `/sys/class/` | 按类型分类的设备（如 net、block） |
| `/sys/block/` | 块设备（硬盘）信息 |
| `/sys/devices/` | 所有设备的层次结构 |
| `/sys/fs/` | 文件系统信息 |

---

### `/tmp` — 临时文件

存放**临时性数据**，部分系统重启后会自动清理。

> [!warning]
> 不要在此存放重要数据。所有用户都有读写权限。

---

### `/usr` — 用户级程序与数据

**第二层级的文件系统**，包含绝大多数用户态程序和数据。体积通常最大。

```
/usr/
├── bin/       # 用户命令（大量可执行文件）
├── lib/       # 库文件
├── local/     # 本地安装的程序（编译安装通常在此）
│   ├── bin/
│   ├── lib/
│   └── share/
├── share/     # 架构无关的共享数据（文档、图片、man 手册等）
├── src/       # 源代码
└── include/   # C/C++ 头文件
```

> [!tip]
> `/usr/local` 是编译安装软件的推荐位置，方便与系统包管理器的文件隔离。

---

### `/var` — 可变数据

存放运行过程中**内容会不断变化**的数据，如日志、缓存、邮件等。

| 子目录 | 说明 |
|-------|------|
| `var/log/` | 系统和应用日志（`syslog`、`auth.log` 等） |
| `var/cache/` | 应用缓存数据 |
| `var/lib/` | 应用运行时状态数据 |
| `var/tmp/` | 跨重启的临时文件 |
| `var/spool/` | 邮件队列、打印队列 |
| `var/www/` | Web 服务器默认根目录 |

```bash
# 常用：查看系统日志
tail -f /var/log/syslog
```

## 三、虚拟文件系统总结

> [!note] 什么是虚拟文件系统？
> 虚拟文件系统**不占用磁盘空间**，存在于内存中，由内核在运行时动态生成。它们提供查看和控制系统内核的接口。

| 虚拟文件系统 | 位置 | 作用 |
|------------|------|------|
| procfs | `/proc` | 进程信息、内核参数 |
| sysfs | `/sys` | 设备驱动信息 |
| devfs | `/dev` | 设备文件 |

## 四、绝对路径与相对路径

### 绝对路径

从根目录 `/` 开始的**完整路径**，在任何位置都能唯一定位一个文件。

```
/home/user/Documents/note.txt
```

### 相对路径

相对于**当前工作目录**的路径。

| 符号 | 含义 | 示例 |
|------|------|------|
| `.` | 当前目录 | `./file.txt`（当前目录下的 file.txt） |
| `..` | 上一级目录 | `../file.txt`（上级目录的 file.txt） |
| `~` | 当前用户主目录 | `~/Documents`（等价于 `/home/user/Documents`） |

```bash
# 示例：假设当前在 /home/user
cd ./Desktop         # 进入 /home/user/Desktop
cd ../etc            # 进入 /etc
cd ~                 # 回到 /home/user
```
