# 0005 · SukiSU-Nova main 在 5.4 上的 SELinux policy 兼容

- 状态：active
- 创建日期：2026-12-30
- 目标：`KernelSU` 子模块（SukiSU-Nova `main`）
- 上游仓库与分支：`SukiSU-Nova/SukiSU-Nova` / `main`
- 当前固定 commit：`4d2be92086794b33afad813e7e032dab99a97623`
- 补丁文件：`0005-ksu-uapi7-selinux-5.4.patch`
- Patch SHA256：`a359babebdaade36de7cab82f5caa3a7ef0f847f671d65ed2549fbcd29f6beeb`

## 现象

5.4 内核下 `selinux/rules.c` 无法编译：`struct selinux_state` 没有 `policy_mutex` / `policy`，且 5.4 没有 `struct selinux_policy` 动态 policy 架构。

## 根因

5.4 的 SELinux 策略保存在 `selinux_state.ss->policydb`，使用 `policy_rwlock` 保护；main 分支按 5.10+ 的 `struct selinux_policy` 实现编写。`feature/selinux_hide.c` 也依赖 5.10+ 的内核内部函数签名。

## 补丁思路

- 5.10 以下 `apply_kernelsu_rules()` / `handle_sepolicy()` 直接操作 `selinux_state.ss->policydb`，沿用 builtin-new 的 `policy_rwlock` / `stop_machine` 路径。
- 5.10 以下跳过 `ksu_dup_sepolicy` / `ksu_destroy_sepolicy`。
- 5.10 以下将 `feature/selinux_hide.c` 编译为空桩（该功能依赖 5.10+ 的 policy 参数化内部函数）。

## 验证

- 静态检查：`./scripts/apply-nova-patches.sh --check` 通过。
- 编译验证：待云端/本地构建结果。
- 真机验证：待出包后验证 root 与 sepolicy 规则；SELinux hide 在 5.4 上不可用。

## 退役条件

上游恢复对 5.4 SELinux policy 结构的兼容，且进入固定 commit 后退役。
