# OPPO Pad 5 解锁 BL 综合教程

> 适用机型：OPPO Pad 5（OPD2506）
> 目标版本：ColorOS 16.0.9.400

## 目录

- [原理](#原理)
- [所需清单](#所需清单)
- [操作步骤](#操作步骤)
- [注意事项](#注意事项)

---

## 原理

强开 OPPO 没有的 **Fastboot 模式**，再进行和一加类似的解锁流程。

利用 **CVE-2026-43499** 漏洞，通过 **GhostLock** 对天玑 9400 提权并获得 root 权限（配合 KernelSU 持久化），然后借助 root 权限将修改过的 `lk.img` 刷入**另一槽位**，引导到该槽位后即可进入 Fastboot 模式，最终执行解锁。

---

## 所需清单

### 所需设备

| 设备        | 说明               |
| ---------- | ---------------- |
| 电脑        | 安装好 adb / fastboot 工具 |
| OPPO Pad 5 | 目标平板            |
| 数据线       | 支持数据传输的 USB 线  |

### 所需软件

| 软件            | 用途        |
| -------------- | ---------- |
| adb 调试桥 / fastboot | 执行命令、刷机解锁 |

### 所需文件

| 文件                    | 链接                                             |
| --------------------- | ---------------------------------------------- |
| GhostLock.apk         | [文件 密码0000](https://wwats.lanzouu.com/iO4VH441m5bi) |
| `lk.img`              | [文件 密码0000](https://wwats.lanzouu.com/i74bA441md1g) |
| ColorOS 16.0.9.400 全量包 | [夸克网盘分享](https://pan.quark.cn/s/2551627397dd#/list/share) |

> 另需 **KernelSU** 安装包（用于 root 持久化，若 GhostLock 流程已内置可跳过）。

---

## 操作步骤

### 1. 检查并降级系统版本

确认平板系统版本为 **ColorOS 16.0.9.400**；如果不是，请使用上述全量包（ColorOS 助手）降级到此版本。

> ⚠️ **务必先备份重要数据**，并在平板端以「本地安装」方式刷入 9.400 全量包。

> ⚠️ 刷入后尽量少做操作，**尤其不要设置锁屏密码**！

### 2. 推送文件到平板

> 将 `path\to\` 替换为你电脑上实际存放文件的路径。

```bash
adb push path\to\lk.img /data/local/tmp/lk.img
```

GhostLock.apk 与 KernelSU 安装包可直接通过 `adb install` 安装，或拷贝到平板后用文件管理器安装。

### 3. 安装 GhostLock 与 KernelSU 并提权

1. 在平板上安装好 **GhostLock** 与 **KernelSU**。
2. 打开 GhostLock，点击「执行」触发提权（**可能会重启**，重启后开机再执行一次）。
3. 打开 KernelSU，确认其已运行在 **越狱模式**。
4. 回到电脑终端，进入 adb shell 并获取 root（记得在KernelSU给shell权限）：

```bash
adb shell
```

```bash
su
```

> 验证是否拿到 root：`id` 应输出 `uid=0(root)`。

### 4. 查看当前槽位

```bash
getprop ro.boot.slot
```

记录输出（通常为 `_a` 或 `_b`），下一步要刷入**相反**的槽位。

### 5. 刷入 lk.img 到相反槽位

>确认本地安装更新完成，显示立即重启
> 将 `[slot]` 替换为与当前槽位**相反**的槽位：例如上一步输出 `_a`，这里就填 `b`。

```bash
blockdev --setrw /dev/block/by-name/lk_[slot]
dd if=/data/local/tmp/lk.img of=/dev/block/by-name/lk_[slot]
```

刷入成功提示：

```text
15592+1 records in
15592+1 records out
7983184 bytes (7.6 M) copied, 0.293 s, 26 M/s
```

### 6. 切换槽位

系统本地更新完成，进入「系统更新」页面点击重启，让系统从**已刷入 lk.img 的槽位**启动。

### 7. 验证 fastboot 模式

执行以下命令进入 fastboot：

```bash
adb reboot bootloader
```

若平板停留在第一屏，并显示英文小字 **fastboot mode**，则说明刷入成功。

### 8. 执行解锁

进入 fastboot 后执行解锁，平板连续点按**音量上**：

```bash
fastboot flashing unlock
```

---

## 注意事项

1. **备份数据**：降级和刷机前务必备份重要数据。
2. **锁屏密码**：安装全量包期间不要设置锁屏密码。
3. **槽位相反**：`lk.img` 必须刷入与当前槽位**相反**的槽位。
4. **版本匹配**：必须使用 ColorOS 16.0.9.400 版本，其他版本可能导致 `lk.img` 不兼容。

> ⚠️ **免责声明**：解锁 BL 会导致设备失去保修，并可能存在变砖风险，操作前请谨慎评估，一切后果自负。