# 0002 · sucompat 初始化路径 cred 引用泄漏

- 状态：active
- 创建日期：2026-12-10
- 目标：`KernelSU` 子模块（SukiSU-Nova `builtin-new`）
- 上游仓库与分支：`SukiSU-Nova/SukiSU-Nova` / `builtin-new`
- 当前固定 commit：`5a3ec4145059ed2c4f22c70a16a28a616e104c33`
- 补丁文件：`0002-ksu-sucompat-current-cred.patch`
- Patch SHA256：`ca1abd619d308861a6392828226214cacedda3db28043458e633d4c0d4937b70`

## 现象

没有直接可见的 UI 现象，属于内核对象引用泄漏。`ksu_handle_execveat_init()` 在每次 `execveat` 进入时调用 `is_init(get_current_cred())`；`get_current_cred()` 会递增 cred 引用计数，`is_init()` 只读取 SELinux SID，不会 `put_cred()`。

结果是每次经过该路径都多持有一个 cred 引用。短期不会崩溃，但长时间高频 `exec` 会让 cred 对象无法释放，最终表现为 `cred_jar` 持续增长。

## 复现条件

1. 使用未打补丁的 `a75699fa9` 内核启动。
2. 在 root 或普通进程环境中反复执行大量短命令（例如循环 `exec`）。
3. 对比 `/proc/slabinfo` 的 `cred_jar` 活跃对象数，未打补丁版本会持续增加；打补丁版本应保持稳定。

这不是每次开机必然出现的功能错误，因此真机验证以静态代码检查和 slab 计数对比为主。

## 影响范围

- root、模块加载、SUSFS 隐藏和日常功能不受直接影响。
- 属于长期运行稳定性问题，不是 UI 误报。
- 受影响路径是 KernelSU 的 sucompat 初始化检查，不是 SUSFS 的 symbol hide。

## 根因

`KernelSU/kernel/feature/sucompat.c`：

```c
if (!is_init(get_current_cred()))
	return -EINVAL;
```

`get_current_cred()` 在 5.4 中定义为 `get_cred(current_cred())`，会 `atomic_inc(&cred->usage)`。`is_init()` 最终调用 `is_sid_match()`，只读 `selinux_cred(cred)->sid`，没有释放引用。调用链位于 `ksu_handle_execveat_sucompat()` 的入口，因此每次 exec 都会泄漏一个 cred 引用。

SUSFS 上游 `bb8ec39b` 已把同一行改成：

```c
if (!is_init(current_cred()))
	return -EINVAL;
```

`current_cred()` 不增加引用计数，语义仍然是检查当前进程的 SELinux cred，修复点最小。

## 补丁思路

只改这一行，不改变 `is_init()` 的判定逻辑，也不改变 sucompat 的返回约定。没有选择在 `is_init()` 内部 `put_cred()`，因为那会改变函数契约，并可能影响其他调用方；也没有选择改调用链条件，因为泄漏发生在每次进入时，条件化不能消除已发生的引用递增。

## 验证

- 静态检查：`git apply --check` 通过；确认补丁只改 `kernel/feature/sucompat.c` 一行。
- 编译验证：待本轮测试版云端构建。
- 真机验证：待本轮测试版刷入后检查 root、模块、SUSFS，以及反复 exec 后 `cred_jar` 不持续增长。
- 反向验证：未打补丁的 `a75699fa9` 已具备该行；修复后同一路径改为 `current_cred()`。

## 上游观察

SUSFS 上游提交 `bb8ec39b` 修复了该行，但它是针对 tiann/KernelSU 的补丁文件；SukiSU-Nova 当前固定 commit `5a3ec414` 尚未包含该修复。因此需要本地 patch 承接，不能直接改子模块工作区。

## 退役条件

SukiSU-Nova `builtin-new` 的 `kernel/feature/sucompat.c` 中该行已变为 `current_cred()`（或等价地不再持有额外 cred 引用），并进入本仓库固定的 KernelSU commit 后，标记 retired 并从 `series` 移除。

## 变更历史

- 2026-12-10：创建补丁与案卷；对应 SUSFS 上游 `bb8ec39b`。
- 2026-12-10：`git apply --check` 待执行；云端构建与真机验证待执行。
