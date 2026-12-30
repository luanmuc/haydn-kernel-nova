# 0004 · SukiSU-Nova main 在 5.4 上的 clocksource 字段兼容

- 状态：active
- 创建日期：2026-12-30
- 目标：`KernelSU` 子模块（SukiSU-Nova `main`）
- 上游仓库与分支：`SukiSU-Nova/SukiSU-Nova` / `main`
- 当前固定 commit：`4d2be92086794b33afad813e7e032dab99a97623`
- 补丁文件：`0004-ksu-uapi7-cpu-spoof-5.4.patch`
- Patch SHA256：`08f6d2077ee8199616551711b6dc925529346a4657558fe630621133af3d21c3`

## 现象

5.4 内核编译 `extension/cpu_spoof.c` 时报 `struct clocksource` 没有 `vdso_clock_mode` 成员。

## 根因

5.4 的 `struct clocksource` 还没有 `vdso_clock_mode` 字段，该字段在较新内核才引入。

## 补丁思路

5.5 以下跳过对 `curr_clocksource->vdso_clock_mode` 的写入，其他 vDSO 时钟模式和 CPU 伪装逻辑不变。

## 验证

- 静态检查：`./scripts/apply-nova-patches.sh --check` 通过。
- 编译验证：待云端构建结果。
- 真机验证：待出包后验证 CPU 伪装功能。

## 退役条件

上游为无 `vdso_clock_mode` 字段的旧内核提供兼容层，且进入固定 commit 后退役。
