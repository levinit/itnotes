# Linux 文件权限管理

# 基本权限管理

## 权限说明

查看基本权限信息，以 `ls -l /etc/hosts` 为例：

```text
-rw-r--r--. 1 root root 65 Mar 12 03:24 /etc/hosts
```



其中 `-rw-r--r--.` 共 11 位，按顺序说明如下：

### 第 1 位：文件类型

Linux 文件类型定义可参考 `/usr/include/linux/stat.h` 或 `/usr/include/x86_64-linux-gnu/bits/stat.h`：

| 标识 | 类型 | 占用存储空间 | 备注 |
| --- | --- | --- | --- |
| `-` | 普通文件（regular file） | 是 | 文本、二进制等 |
| `d` | 目录（directory） | 是 | 存放目录项 |
| `l` | 符号链接（symbolic link） | 是 | 指向其他文件或目录 |
| `s` | 套接字（socket） | 否 | 本地进程间通信 |
| `b` | 块设备（block device） | 否 | 如硬盘、分区 |
| `c` | 字符设备（character device） | 否 | 如终端、键盘、鼠标 |
| `p` | 命名管道（FIFO / named pipe） | 否 | 遵循先进先出（FIFO），读取后数据即清除 |



### 第 2–10 位：基本权限（属主 / 属组 / 其他）

每 3 位为一组，依次代表**读（`r`）**、**写（`w`）**、**执行（`x`）**；无对应权限时显示 `-`。

- **第 2–4 位**：文件属主权限（`u`，user）。*若设置 SUID，第 4 位会显示为 `s` 或 `S`。*
- **第 5–7 位**：文件属组权限（`g`，group）。*若设置 SGID，第 7 位会显示为 `s` 或 `S`。*
- **第 8–10 位**：其他用户权限（`o`，others）。*若设置 SBIT，第 10 位会显示为 `t` 或 `T`。*

> 特殊权限位（`s/S`、`t/T`）的含义与用法详见 [2. 特殊权限管理](#2-特殊权限管理)。



**权限范围（所有者分类）**

| 权限范围 | 符号表示 | 说明 |
| --- | --- | --- |
| user | `u` | 文件所属用户（属主） |
| group | `g` | 文件所属用户组（属组） |
| others | `o` | 除属主、属组外的其他用户 |
| all | `a` | 所有用户（等价于 `ugo`） |



**基本权限类型**

| 权限类型 | 符号表示 | 数字表示 | 对文件的作用 | 对目录的作用 |
| --- | --- | --- | --- | --- |
| 读 | `r` | `4` | 读取文件内容 | 列出目录内文件名（`ls`） |
| 写 | `w` | `2` | 修改文件内容 | 在目录内创建、删除、重命名文件（需配合 `x`） |
| 执行 | `x` | `1` | 将文件作为程序/脚本运行 | 进入目录（`cd`）及访问目录内文件元数据 |
| 无权限 | `-` | `0` | 无权限 | 无权限 |

可使用 `stat -c %a <path>` 直接获取八进制数字权限，例如 `stat -c %a /etc/hosts` 返回 `644`。



### 第 11 位：扩展安全标记

- `.`：启用了 SELinux 安全上下文，但未设置扩展 ACL。
- `+`：设置了扩展 ACL（可用 `getfacl` 查看；此时 `ls -l` 第 5–7 位显示的通常是 `ACL_MASK` 有效权限，详见 [4. ACL 权限管理](#4-acl-权限管理)）。
- 空白：未启用 SELinux 且无扩展 ACL。



## 权限修改

`chmod` 修改权限模式，`chown` 修改属主/属组，`chgrp` 修改属组。

三者共用的常见参数：
- `-c` / `--changes`：仅输出发生变更的条目（比 `-v` 更简洁）
- `-v` / `--verbose`：输出所有处理条目的详细信息
- `-R` / `--recursive`：递归处理目录及内部所有内容
- `-h` / `--no-dereference`：作用于符号链接本身而非目标（适用于 `chown` / `chgrp`）
- `--reference=<ref_file>`：参照指定文件/目录的权限或属主进行设置



### `chmod`（修改权限模式）

符号模式语法：`chmod [参数] <权限范围>[+-=]<权限> <文件/目录>`，其中 `+` 增加、`-` 移除、`=` 重设，多条规则用逗号分隔；也支持直接传入 3 位或 4 位八进制数字。

> **条件执行修饰符：大写 `X`**
>
> `X` 不是文件上的特殊权限位（不会出现在 `ls -l` 中），而是 `chmod` 符号模式独有的**条件执行修饰符**，用于区分普通数据文件与目录/脚本：
> - **生效条件**：仅当目标是**目录**，或目标文件**原本已有任意执行位（`u`/`g`/`o` 任一含 `x`）**时，`+X` 才会赋予 `x`；纯文本/数据文件会被自动跳过。
> - **典型场景**：递归开放目录读取或组协作写权限时，使用 `chmod -R a+rX <目录>` 或 `chmod -R g+rwX <目录>`，既保证目录可进入、可执行脚本保留执行位，又不会把普通文件误改成可执行文件。

```shell
chmod -cR g+r /srv
chmod -cR u+w,g+r /srv      # 多条规则用逗号分隔
chmod g=rwx /srv
chmod 775 /srv
chmod -R a+rX /srv          # 递归开放读取，且仅对目录和原有可执行文件加 x
chmod -R g+rwX /srv         # 递归开放组读写，不破坏普通文件权限与 others 权限
```



### `chown`（修改属主与属组）

```shell
# chown [参数] <用户名>[:组名] <文件/目录>（省略组名则属组不变；冒号后留空则同时改为该用户主组）
chown -cR nginx:nginx /srv/
```



### `chgrp`（修改属组）

```shell
# chgrp [参数] <组名> <文件/目录>
chgrp -cR nginx /srv/
```



## 权限掩码 `umask`

`umask` 决定新建文件/目录时默认**屏蔽（遮掉）**哪些权限位。通常用 4 位八进制表示（1 位特殊权限 + 3 位基本权限；写 3 位时默认特殊权限位为 `0`）。

- 新建**目录**的基础最大权限：`777`（`rwxrwxrwx`）
- 新建**普通文件**的基础最大权限：`666`（`rw-rw-rw-`，内核默认不赋予新建文件 `x`）
- 实际生效计算公式：**按位与非** `mode & ~umask`

示例：
- `umask 022`（系统常见默认）：新建目录 `777 & ~022 = 755`（`rwxr-xr-x`），新建文件 `666 & ~022 = 644`（`rw-r--r--`）。
- `umask 002`（团队协作常用）：新建目录 `775`（`rwxrwxr-x`），新建文件 `664`（`rw-rw-r--`）。
- `umask 027`（仅属主读写、同组只读、其他人无权限）：新建目录 `750`，新建文件 `640`。

```shell
umask                       # 以数字形式查看当前掩码，如 0022
umask -S                    # 以符号形式查看“允许保留的权限”，如 u=rwx,g=rx,o=rx

# 设置掩码（注意：umask 的符号模式指定的是“允许保留”的权限，而非遮掉的权限）
umask 022
umask 027
umask u=rwx,g=rx,o=         # 等价于 umask 0027（新建目录 750 / 文件 640）
```



# 特殊权限管理

## 2.1 权限说明

除基本 `rwx` 外，Linux 提供 3 个特殊权限位，共占八进制数字权限的**最前面 1 位**（同样按 `4 + 2 + 1` 相加），并在 `ls -l` 中复用原第 4、7、10 位（三个执行位）展示：

| 权限类型 | 符号表示 | 数字表示 | `ls -l` 显示位置 | 适用对象 | 核心效果 |
| --- | --- | --- | --- | --- | --- |
| **SUID**（Set UID） | `u+s` | `4` | 属主 `x` 位（第 4 位） | 可执行二进制文件 | 其他用户运行该程序时，进程临时获得**文件属主**权限 |
| **SGID**（Set GID） | `g+s` | `2` | 属组 `x` 位（第 7 位） | 可执行文件 / 目录 | 对文件：运行时临时获得**文件属组**权限；对目录：目录下新建文件/子目录自动**继承目录属组** |
| **SBIT**（Sticky Bit，粘滞位） | `o+t` / `+t` | `1` | 其他用户 `x` 位（第 10 位） | 目录 | 目录下用户仅可删除/重命名**自己拥有**的文件（目录属主与 `root` 除外） |

### 大小写 `s/S` 与 `t/T` 的区别

由于特殊权限复用执行位展示，`ls -l` 通过大小写区分该位置原本是否存在基础执行权限 `x`：

- **小写 `s` / `t`**：该位置原本**有 `x`**（例如 `-rwsr-xr-x`、`drwxrwsr-x`、`drwxrwxrwt`），特殊权限与执行/进入权限同时生效。
- **大写 `S` / `T`**：该位置原本**无 `x`**（例如 `-rwSr--r--`、`drwxrwx--T`）。
  - 对文件的 SUID/SGID：缺少 `x` 导致无法直接执行，大写 `S` 通常意味着配置失误或未生效。
  - 对目录的 SBIT：防删机制依然生效，大写 `T` 仅提示 `others` 没有该目录的 `x`（进入）权限。

### 机制与注意点

- **SUID**：典型例子是 `/usr/bin/passwd`（`-rwsr-xr-x`），普通用户借此临时以 `root` 身份修改 `/etc/shadow`。**注意：Linux 内核默认忽略解释型脚本（如 `.sh`、`.py`）上的 SUID/SGID**，仅对编译型二进制可执行文件生效。
- **SGID 作用于目录**：
  - **不会**赋予非组成员进入或写入该目录的权限（用户能否进入/创建仍完全由目录的 `x`/`w` 决定）。
  - 核心价值在于**团队共享协作目录**：设置 `g+s` 后，任何有写权限的成员在其中新建的文件和子目录，其属组都会自动继承该目录的属组（而非落回个人主组），且新建的子目录会自动继承 `g+s`。
- **SBIT（粘滞位）**：仅对目录生效，典型例子是 `/tmp`（`drwxrwxrwt`，`1777`）。即使目录内某个文件的权限是 `777`，非文件属主（除目录属主与 `root` 外）也无法删除或移动它。

## 2.2 权限修改

### 符号模式

```shell
chmod u+s /usr/local/bin/mytool   # -rwxr-xr-x -> -rwsr-xr-x（二进制程序）
chmod g+s /share/proj/libs        # drwxrwxr-x -> drwxrwsr-x（团队共享目录）
chmod +t  /share/public_tmp       # drwxrwxrwx -> drwxrwxrwt（公共防删目录）
chmod +t  /share/private_dir      # drwx------ -> drwx-----T（others 无 x，显示大写 T）

# 移除特殊权限
chmod u-s /usr/local/bin/mytool
chmod g-s /share/proj/libs
chmod -t  /share/public_tmp
```

### 数字模式（4 位八进制）

在原 3 位基本权限前加上特殊权限位（`4=SUID`、`2=SGID`、`1=SBIT`，可叠加）：

```shell
chmod 4755 /usr/local/bin/mytool  # SUID + 755
chmod 2775 /share/proj/libs       # SGID + 775（协作共享目录常用）
chmod 6755 /usr/local/bin/mytool  # 6 = 4+2，同时设置 SUID 和 SGID
chmod 1777 /tmp                   # SBIT + 777（公共临时目录经典配置）
```

> **提示**：使用 3 位数字（如 `chmod 775`）对已带 SGID 的目录重新赋权时，在部分系统/场景下可能影响特殊位；调整已有共享目录权限时，优先使用符号模式（如 `chmod g+rwX`）。

---

# 3. 文件特殊属性与扩展属性

Linux 中存在两套容易混淆的属性机制：

- **文件系统属性（File Attributes）**：由 `chattr` / `lsattr` 管理的底层标志位（如禁止删除、仅追加）。
- **扩展属性（Extended Attributes，简称 `xattr`）**：由 `setfattr` / `getfattr` 管理的自定义 `key=value` 元数据（SELinux 上下文与 POSIX ACL 底层均存储在 `xattr` 中）。

日常运维最常用的是 `chattr` / `lsattr`：

## 3.1 常见文件属性标志

| 属性 | 说明 |
| --- | --- |
| `a` | 仅允许追加内容（append only），不能覆盖修改或删除（常用于日志文件） |
| `A` | 不更新文件的最后访问时间（`atime`），减少磁盘 I/O |
| `i` | 不可变（immutable）：禁止删除、改名、创建链接、修改或新增内容（连 `root` 需先 `-i` 才能改） |
| `d` | 在使用 `dump` 备份时排除该文件/目录 |
| `c` / `s` / `u` | 压缩存储 / 安全清零删除 / 可反删除（**注意：`ext2`/`ext3`/`ext4` 不支持或未实现这三项**） |
| `S` | 同步写入磁盘（类似以 `sync` 方式挂载） |

## 3.2 查看与设置

```shell
# 查看文件/目录属性
lsattr <文件|目录>

# 设置属性：chattr [-R] [+-=]<属性> <文件|目录>
chattr +i /etc/hosts              # 锁定文件，防止被误改或删除
chattr -i /etc/hosts              # 解除锁定
chattr +a /var/log/audit.log      # 仅允许追加写入
```

---

# 4. ACL 权限管理（POSIX ACL）

## 4.1 ACL 介绍

ACL（Access Control List，访问控制列表）用于突破传统 `u`/`g`/`o` 三元权限限制，可为**多个指定用户或用户组**单独授权。

```shell
# ls -l 权限字段末尾出现 '+' 表示存在扩展 ACL（如 drwxr-xr-x+）
ls -l <path>

# 查看完整 ACL 规则
getfacl <path>
```

*未添加扩展 ACL 条目时，文件仅包含基础的“琐碎 ACL（minimal ACL）”，`ls -l` 末尾不显示 `+`。*

ACL 包含四类主体对象：

| 对象 | 对应条目 | 说明 |
| --- | --- | --- |
| user（用户） | `ACL_USER_OBJ` / `ACL_USER` | `ACL_USER_OBJ` 对应传统属主权限；`ACL_USER` 为额外指定用户授权 |
| group（群组） | `ACL_GROUP_OBJ` / `ACL_GROUP` | `ACL_GROUP_OBJ` 对应传统属组权限；`ACL_GROUP` 为额外指定用户组授权 |
| other（其他） | `ACL_OTHER` | 对应传统 `others` 权限 |
| mask（掩码） | `ACL_MASK` | 定义除属主（`ACL_USER_OBJ`）和 `other` 外，所有具名用户、属组及具名组的**最大有效权限上限** |

> **关于 `ACL_MASK` 的关键注意点**：
> 1. 具名用户/组实际生效的权限 = 设定权限与 `mask` 的交集（`getfacl` 会用 `#effective:...` 标出）。
> 2. 对已带扩展 ACL 的文件执行 `chmod g=...` 时，实际修改的是 **`ACL_MASK`** 而非 `ACL_GROUP_OBJ`。
> 3. 使用 `setfacl -m` 添加更高权限条目时，默认会自动拉高 `mask`（除非传入 `-n` / `--no-mask`）。

## 4.2 设置 ACL（`setfacl`）

```shell
setfacl [-bkndRLP] { -m|-M|-x|-X ... } <acl规则> <文件/目录>
```

### 常用参数

- **修改与设置**
  - `-m` / `--modify`：添加或修改 ACL 规则
  - `-M` / `--modify-file`：从文件或标准输入读取规则并修改
  - `-d` / `--default`：设置目录的默认 ACL（目录下新建的文件/子目录自动继承）
  - `-R` / `--recursive`：递归应用于目录及内部文件
  - `--set` / `--set-file=<file>`：用指定规则完全替换现有 ACL
- **删除与清理**
  - `-x` / `--remove`：删除指定 ACL 规则（不可删除基础 `u`/`g`/`o` 三项）
  - `-X` / `--remove-file`：从文件或标准输入读取规则并删除
  - `-b` / `--remove-all`：清除全部扩展 ACL 规则
  - `-k` / `--remove-default`：清除目录的默认 ACL（后续新建文件不再继承，恢复受 `umask` 约束）
- **掩码控制**
  - `--mask`：重新计算有效权限掩码
  - `-n` / `--no-mask`：修改规则时不自动重算 `mask`

### 规则语法与示例

规则格式：`[d[efault]:]<u|g|o|m>:[名称]:<rwx->`
- `d:`（或 `default:`）：仅对目录有效，使后续新建文件/子目录自动继承。
- `名称`：用户名/UID 或组名/GID；**`m`（mask）和 `o`（other）无名称，该段留空**（如 `m::r-x`）。

```shell
setfacl -m u:http:r-- /srv/index.html      # 给 http 用户增加只读权限
setfacl -Rm d:u:admin:rwx /srv             # 目录及后续新建文件均继承 admin 的 rwx
setfacl -m m::r-x /srv/shared              # 限制 mask 上限为 r-x
setfacl -b /srv/shared                     # 清除全部扩展 ACL
```

---

# 5. NFSv4 ACL 权限管理

在挂载 NFSv4 文件系统时，权限由 `nfs4_getfacl` / `nfs4_setfacl` 管理，语法与 POSIX ACL 不同。

## 5.1 查看与设置

当客户端与服务端的 ID 映射域名未配置一致时，直接使用用户名/组名可能触发 `Failed setxattr operation: Invalid argument`，此时可使用数字 UID/GID（或先修复下方 `idmapd` 映射）：

```shell
# 若域名映射未打通，直接使用组名可能报错：Failed setxattr operation: Invalid argument
nfs4_setfacl -R -a A:dfg:admin:RWX /share

# 使用数字 GID 设置（假设 admin 组 GID 为 10001）
nfs4_setfacl -R -a A:dfg:10001:RWX /share

# 查看 NFSv4 ACL
nfs4_getfacl /share
```

## 5.2 常见问题：`chown`/`chgrp` 报 `Invalid argument` 与 `idmapd` 排障

在 NFSv4 目录下执行 `chown` / `chgrp` 若出现类似报错：

```text
chown: changing ownership of 'file1': Invalid argument
```

检查客户端 `systemctl status nfs-idmapd.service` 通常可见：

```text
nss_getpwnam: name 'user1@9' does not map into domain 'localdomain'
```

**原因**：NFSv4 协议默认通过 `user@domain` 字符串传递属主/属组信息。若服务端与客户端的 `Domain` 配置不一致，或本地 NSS/LDAP 无法解析该名称，映射会失败并回退为 `nobody` 或抛出 `Invalid argument`。

**解决方法**：
1. 分别编辑服务端和客户端的 `/etc/idmapd.conf`。
2. 取消 `Domain = ...` 的注释，确保两端域名**完全一致**（例如统一设为 `Domain = mycompany.local`）。
3. 重启映射服务：`systemctl restart nfs-idmapd`（或 `nfs-client.target`），必要时执行 `nfsidmap -c` 清理旧缓存。
