# 0006 · SukiSU-Nova main 补回完整 SUSFS 后端

- 状态：active
- 创建日期：2026-12-31
- 目标：`KernelSU` 子模块（SukiSU-Nova `main`）
- 上游仓库与分支：`SukiSU-Nova/SukiSU-Nova` / `main`
- 当前固定 commit：`4d2be92086794b33afad813e7e032dab99a97623`
- 补丁文件：`0006-ksu-uapi7-susfs-full.patch`

## 现象

`main` 分支已移除 `CONFIG_KSU_SUSFS` Kconfig 与内核侧 SUSFS 集成，但 haydn 内核树仍保留 SUSFS v2.4.0 的 `fs/susfs.c` 与各 VFS/LSM 钩子。测试分支打开 `CONFIG_KSU_SUSFS=y` 后需要 KSU 侧补回接口与命令派发。

## 内容

- 补回 `KernelSU - SUSFS` Kconfig 菜单与全部子功能开关。
- 补回 `selinux/selinux.c` 中的 SUSFS SID 缓存与判断接口，以及 `rules.c` / `sepolicy.c` 的刷新与跟踪调用。
- 补回 `supercall/supercall.c` 的 `ksu_handle_sys_reboot()`，支持 userspace 通过 reboot magic 下发 `CMD_SUSFS_*` 命令。
- 补回 `hook/setuid_hook.c` 的 SUSFS setresuid 处理、`syscall_event_bridge.c` 的 init `no_su` 标记、`pkg_observer.c` 的 uid 过滤表刷新、`core/init.c` 的 `susfs_init()`、`dispatch.c` 的 sdcard monitor 启动。
- 将 `policy/app_profile.c` 的 `disable_seccomp()` 导出为 `ksu_disable_seccomp()` 供 SUSFS 路径复用。

## 验证

- 本地 `drivers/kernelsu/`、`fs/susfs.o`、`fs/open.o`、`fs/stat.o`、`kernel/sys.o`、`kernel/reboot.o` 编译通过。
- 云端完整 Image 与真机 SUSFS 功能待验证。

## 退役条件

上游 `main` 重新提供 SUSFS Kconfig 与内核接口后退役。
