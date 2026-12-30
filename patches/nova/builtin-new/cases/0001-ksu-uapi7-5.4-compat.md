# 0001 · SukiSU-Nova main 在 5.4 上的 seccomp cache 兼容

- 状态：active
- 创建日期：2026-12-30
- 目标：`KernelSU` 子模块（SukiSU-Nova `main`）
- 上游仓库与分支：`SukiSU-Nova/SukiSU-Nova` / `main`
- 当前固定 commit：`4d2be92086794b33afad813e7e032dab99a97623`
- 补丁文件：`0001-ksu-uapi7-5.4-compat.patch`
- Patch SHA256：`779cb67874f264b5682ed95950aeb2587fab43c4082dcfaa581669b926f6f8dc`

## 现象

5.4 内核编译 `infra/seccomp_cache.c` 时报 `SECCOMP_ARCH_NATIVE_NR` 未定义。

## 根因

`main` 的 seccomp action cache 只存在于带该特性的较新内核；5.4 的 `struct seccomp_filter` 没有 `cache` 字段，直接套用新结构体还会越界。

## 补丁思路

5.11 以下把 `ksu_seccomp_clear_cache` / `ksu_seccomp_allow_cache` 改为空操作；5.11+ 保持上游原逻辑。

## 验证

- 静态检查：`./scripts/apply-nova-patches.sh --check` 通过。
- 编译验证：待云端构建结果。
- 真机验证：待出包后验证 UAPI 7（安装 Zygisk Next 1.5.4）。

## 退役条件

上游为 5.4 / 无 seccomp cache 内核提供兼容层，且进入固定 commit 后退役。
