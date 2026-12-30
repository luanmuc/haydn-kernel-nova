# 0002 · SukiSU-Nova main 在 5.4 上的 fsnotify 回调兼容

- 状态：active
- 创建日期：2026-12-30
- 目标：`KernelSU` 子模块（SukiSU-Nova `main`）
- 上游仓库与分支：`SukiSU-Nova/SukiSU-Nova` / `main`
- 当前固定 commit：`4d2be92086794b33afad813e7e032dab99a97623`
- 补丁文件：`0002-ksu-uapi7-pkg-observer-5.4.patch`
- Patch SHA256：`d1d15168b582c0fb8a2501e3200cd672a827b8074fc5a7f7fc8645163e0f5e90`

## 现象

5.4 内核编译 `manager/pkg_observer.c` 时报 `fsnotify_ops` 没有 `handle_inode_event` 字段。

## 根因

5.4 的 fsnotify 回调接口是 `handle_event(group, inode, mask, data, data_type, file_name, cookie, iter_info)`，尚未引入新版 `handle_inode_event` 字段。

## 补丁思路

5.9 以下改用 `handle_event` 回调，转发到现有的 `ksu_handle_inode_event()`，事件过滤逻辑不变。

## 验证

- 静态检查：`./scripts/apply-nova-patches.sh --check` 通过。
- 编译验证：待云端构建结果。
- 真机验证：待出包后验证 packages.list 监听和管理器状态。

## 退役条件

上游为 5.4 / 无 `handle_inode_event` 内核提供兼容层，且进入固定 commit 后退役。
