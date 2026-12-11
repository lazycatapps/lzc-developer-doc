# 开启 SSH

## 如何开启 SSH?

1. 管理员账户登录懒猫客户端，搜索'系统设置' -> 进入'系统设置' -> '基本信息'

2. 下拉找到**开启SSHD** 

   设定root用户密码并开启选项
   

![image.png](https://lzc-playground-1301583638.cos.ap-chengdu.myqcloud.com/guidelines/1279/020f110e-2a7a-4a72-a7ab-4263c06834eb.png "image.png")

![image.png](https://lzc-playground-1301583638.cos.ap-chengdu.myqcloud.com/guidelines/1279/abb22a5b-d31c-4d4d-9e48-36cf5557c6b2.png "image.png")


3. 在您喜欢的终端执行`ssh root@{微服名称}.heiyu.space`

4. cat /data/README.md 查看数据盘相关文件说明


::: tip 使用公钥登录ssh

lzcos v1.3.2+版本后，root用户的家目录会调整为永久存储，

若您需要使用公钥登录，可以在电脑上使用ssh-copy-id root@xxx.heiyu.space自动把本地公钥添加到微服中。

若电脑上没有ssh-copy-id命令，可以ssh登录后，手动把公钥添加到~/.ssh/authorized_keys文件
:::


技术原因无法做到在底层系统被任意修改的前提下提供正常的微服平台，因此不适合用来直接安装系统软件提供服务。
ssh主要的目的是

1. 观察审计系统行为
2. [nmtui](./network-config.md)等高风险网络操作
3. 临时排查系统问题和配置下文的自定义内核模块。如果需要长期运行独立的软件环境，请使用 [LightOS](./advanced-lightos.md)。如果需要使用 Docker，请在 [LightOS 中使用 Docker](./dockerd-support.md)。

## 配置内核模块 {#custom-kernel-modules}

从 LZCOS v1.6.4 起，微服管理员可通过 SSH 以 `root` 身份配置随 LZCOS 启动加载的模块，也可配置驱动黑名单。以下路径位于微服宿主系统，配置会跨整机重启保留。

### 开机加载系统自带模块

当前内核随附的 `.ko` 模块可直接按名称加载，无需复制模块文件。以下命令在微服宿主系统执行，按需选择对应模块。

如果 VoWiFi 需要 `esp4`，执行：

```bash
mkdir -p /lzcsys/var/modules-load.d
printf '%s\n' esp4 > /lzcsys/var/modules-load.d/esp4.conf
```

如果 k3s 需要 `br_netfilter`，执行：

```bash
mkdir -p /lzcsys/var/modules-load.d
printf '%s\n' br_netfilter > /lzcsys/var/modules-load.d/br_netfilter.conf
```

`.conf` 文件每行填写一个模块名，省略 `.ko` 后缀。配置后重启整台微服，重新通过 SSH 登录并运行 `lsmod` 检查模块是否已加载。若未加载，运行 `journalctl -b -u systemd-modules-load.service` 查看本次启动的模块加载日志。如果该功能直接编译进内核，则无需加载模块，`lsmod` 也不会列出该项。

### 可选：添加自备模块

若需加载自行编译或另行取得的 `.ko` 文件，先执行 `uname -r` 查询内核版本。将与该版本兼容且符合内核签名要求的文件直接放入 `/lzcsys/var/kernel/modules/<内核版本>/`，再按上文将模块名写入开机加载清单并重启整台微服。若加载失败，可用 `journalctl -k -b` 检查内核报告的版本或签名问题。升级后若内核版本变化，请将兼容模块放入新版本对应的目录。

### 限制驱动按设备别名自动加载

1. 在 `/lzcsys/var/modprobe.d/` 下创建 `.conf` 文件，使用标准 `modprobe.d` 语法。例如写入 `blacklist my_driver`，其中 `my_driver` 是要屏蔽的模块名。
2. 重启整台微服。对于可热插拔的设备，可在 LZCOS 就绪后接入通常会触发该驱动自动加载的设备，然后用 `lsmod` 检查该驱动是否仍未加载。
3. 如需恢复默认行为，删除添加的黑名单规则，再重启整台微服。

黑名单作用于 LZCOS 按驱动自身设备别名触发的自动加载。其他模块仍可将该驱动作为依赖加载，已加载的驱动会继续运行。initramfs 和底层系统启动阶段各自使用其模块加载策略。
