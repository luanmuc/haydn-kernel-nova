# 0003 · SukiSU-Nova main 在 5.4 上的 seccomp 结构体兼容

- 状态：active
- 创建日期：2026-12-30
- 目标：`KernelSU` 子模块（SukiSU-Nova `main`）
- 上游仓库与分支：`SukiSU-Nova/SukiSU-Nova` / `main`
- 当前固定 commit：`4d2be92086794b33afad813e7e032dab99a97623`
- 补丁文件：`0003-ksu-uapi7-seccomp-filter-5.4.patch`
- Patch SHA256：`0990631940444bf4cb1efd13faeafa232f62246d233d59f6fb3c82e7dac65545`

## 现象

5.4 内核编译 `policy/app_profile.c` 时报 `struct seccomp` 没有 `filter_count` 成员；链接阶段还缺少 `seccomp_filter_release`。

## 根因

5.4 的 `struct seccomp` 只有 `mode` 和 `filter`，也没有导出的 `seccomp_filter_release()`。

## 补丁思路

5.11 以下用 `put_seccomp_filter(tsk)` 封装等价的 filter 释放逻辑，并跳过 `filter_count` 清零；5.11+ 保持上游原逻辑。

## 验证

- 静态检查：`./scripts/apply-nova-patches.sh --check` 通过。
- 编译验证：待云端构建结果。
- 真机验证：待出包后验证 root 提权和 seccomp 相关行为。

## 退役条件

上游为 5.4 / 无 `filter_count` 内核提供兼容层，且进入固定 commit 后退役。
