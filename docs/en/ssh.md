# Enable SSH

## How to Enable SSH?

1. Administrator account logs into Lazycat client, go to 'Search system settings' -> 'Open the system settings' -> 'Basic Settings'

2. Scroll down to find **Enable SSHD** 

   Set root user password and enable the option
   

![image.png](https://lzc-playground-1301583638.cos.ap-chengdu.myqcloud.com/guidelines/1279/be016c8f-5914-4f9a-b480-086b5ea151fd.png "image.png")

![image.png](https://lzc-playground-1301583638.cos.ap-chengdu.myqcloud.com/guidelines/1279/a0c1c0d0-2ca7-445d-9c1f-0ee7aa416ae1.png "image.png")


3. Execute `ssh root@{LCMD_name}.heiyu.space` in your preferred terminal

4. cat /data/README.md to view data disk related file descriptions


::: tip Using Public Key to Login SSH

After lzcos v1.3.2+ version, the root user's home directory will be adjusted to permanent storage.

If you need to use public key login, you can use ssh-copy-id root@xxx.heiyu.space on your computer to automatically add the local public key to LCMD.

If there's no ssh-copy-id command on your computer, you can manually add the public key to the ~/.ssh/authorized_keys file after SSH login
:::


Due to technical reasons, it's impossible to provide a normal LCMD platform while the underlying system can be arbitrarily modified, so it's not suitable for directly installing system software to provide services.
The main purposes of SSH are:

1. Observe and audit system behavior
2. High-risk network operations such as [nmtui](./network-config.md)
3. Troubleshoot system issues and configure custom kernel modules as described below. To run a separate software environment long term, use [LightOS](./advanced-lightos.md). If you need Docker, use [Docker in LightOS](./dockerd-support.md).

## Configure kernel modules {#custom-kernel-modules}

Starting with LZCOS v1.6.4, Microserver administrators can sign in over SSH as `root` to configure modules to load at LZCOS startup and set driver blacklists. The paths below are on the Microserver host, and the configuration persists across device reboots.

### Load a system-provided module at startup

You can load a `.ko` module shipped with the running kernel by name, without copying the module file. Run the commands for the module you need on the Microserver host.

If VoWiFi requires `esp4`, run the following commands.

```bash
mkdir -p /lzcsys/var/modules-load.d
printf '%s\n' esp4 > /lzcsys/var/modules-load.d/esp4.conf
```

If k3s requires `br_netfilter`, run the following commands.

```bash
mkdir -p /lzcsys/var/modules-load.d
printf '%s\n' br_netfilter > /lzcsys/var/modules-load.d/br_netfilter.conf
```

Use one module name per line in each `.conf` file and omit the `.ko` suffix. Reboot the Microserver, reconnect over SSH, and run `lsmod` to check that the module loaded. If it is missing, run `journalctl -b -u systemd-modules-load.service` to check the module loading logs for this boot. If the feature is compiled directly into the kernel, there is no module to load and `lsmod` will not list it.

### Optional custom modules

To load a `.ko` file that you built or obtained separately, first run `uname -r` to find the kernel release. Place a file that is compatible with that release and meets the kernel's signature requirements directly in `/lzcsys/var/kernel/modules/<kernel-release>/`. Add the module name to the startup load list as shown above and reboot the Microserver. If loading fails, use `journalctl -k -b` to check for kernel messages about version or signature issues. If an upgrade changes the kernel release, place a compatible module in the directory for the new release.

### Restrict driver autoloading by device alias

1. Create a `.conf` file in `/lzcsys/var/modprobe.d/` using standard `modprobe.d` syntax. For example, add `blacklist my_driver`, where `my_driver` is the module name.
2. Reboot the Microserver. For a hot-pluggable device that normally triggers autoloading of the driver, connect it after LZCOS is ready. Run `lsmod` to verify that the driver is still absent.
3. To restore the default behavior, remove the blacklist rule and reboot the Microserver again.

The blacklist applies when LZCOS attempts to load a driver automatically through the driver's own device alias. Other modules can still load the driver as a dependency, and already loaded drivers continue running. The initramfs and base system boot stages use their own module loading policies.
