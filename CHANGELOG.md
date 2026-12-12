# Changelog

## 0.1.1（2026-12-12）

依赖安全补丁（A 批，全部为补丁级，不改动任何业务代码）：通过 `pnpm-workspace.yaml` 的 `overrides` 精确钉版本。

| 包 | 版本 | 公告类型 |
|---|---|---|
| `js-yaml` | 3.15.1 → 3.15.2 | DoS（合并键无上限） |
| `zod` | 4.4.3 → 4.6.7 | 超大对象校验耗尽内存 |
| `ws` | 8.21.0 / 8.22.0 → 8.23.0 | 内存耗尽 DoS |
| `svgo` | 2.8.3 → 2.8.4、4.0.2 → 4.1.0 | `removeScripts` 可留可执行链接 |
| `colord` | 2.9.3 → 2.9.4 | 超长输入解析慢 |
| `postcss-selector-parser` | 6.0.10 / 6.1.4 → 6.1.5 | 选择器解析平方复杂度 |
| `brace-expansion` | 1.1.18 → 1.1.21、2.1.4 → 2.1.7 | 递归展开 DoS |

效果：`pnpm audit` 告警 24 → **9** 条（剩余均为构建期工具链的跨 major 项：`serialize-javascript`、`minimatch`、`glob`、`css-what`，等上游或专项验证）。

验证：`pnpm type-check` 通过；`ASTRO_COMPILER_WASI=1 pnpm build` 除 pagefind 外全部通过。

## 0.1.0（2026-12-12，首个版本）

首个以 **Emberfly** 名义的版本，派生自 [Firefly](https://github.com/CuteLeaf/Firefly) `v6.17.0`（上游提交 `5de25c4`）。

### 变更

- 包名 `firefly` → `astro-theme-emberfly`，版本 `6.17.0` → `0.1.0`
- README 顶部增加派生声明与差异摘要；站点标题 `Firefly` → `Emberfly`，导航标题 → `Emberfly Blog`，站点描述改为 Emberfly 定位
- 移除 `.github/dependabot.yml`：不再自动开依赖版本 PR（日常噪音）；依赖安全更新改用仓库设置（Dependabot alerts / security updates）

### 安全修复

| 包 | 版本 | 公告 | 级别 |
|---|---|---|---|
| `cross-spawn` | 7.0.6 → 7.1.2 | GHSA-w3gc-668g-rf8f（Windows 命令注入） | High |
| `undici` | 8.10.1 → 8.14.1 | 缓存投毒 / 跨用户数据串号 | High |
| `fast-xml-parser` | 5.10.1 → 5.12.1 | GHSA-7cfw-w2rf-f3jc（ReDoS 二次复杂度 DoS） | Medium |
| `terser` | 5.50.0 → 5.51.4 | `sourceMap.content` 源码泄漏 | — |
| `glob` | 13.0.7 → 14.0.9 | GHSA-c6wh-w8c3-cv3g、GHSA-qxr8-q827-836c（`ignore` 模式绕过等） | Medium |

验证：`pnpm type-check` 通过；`ASTRO_COMPILER_WASI=1 pnpm build` 除 pagefind 外全部通过；5 个使用 `glob` 的构建脚本运行正常。

### 已知限制

- 无 AVX2 的机器上无法生成 Pagefind 搜索索引（官方二进制 SIGILL），以 CI `build.yml` 的结果为准。

## 上游同步

上游 Firefly 没有 tag / release，只按提交追踪；安全补丁必跟、新功能需审核。机制见私有工作仓的 `docs/emberfly/UPSTREAM-SYNC.md`。
