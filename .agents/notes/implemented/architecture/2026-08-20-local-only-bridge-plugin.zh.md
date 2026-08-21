# Agent Note: 本地维护的桥接插件（不发布 npm）

Status: implemented

[English](2026-08-20-local-only-bridge-plugin.md) | 中文

## 问题

`@yuxianglin/dsh-bridge-browser` 是作者本地自研自维护的插件。任何 agent 或工具都不得尝试把它发布到 npm、通过 registry 更新来升级它，或把它当作有版本的对外依赖来对待。

## 决策

- 桥接包保持**不发布**：`private: true`，绝不执行 `npm publish`。
- `web` profile 以**本地 `link:` 依赖**方式安装，指向
  `~/workspace/AI/Harness/work/dsh-browser/packages/browser/bridge-browser`
  （真源是本地 workspace checkout）。
- 升级/重载路径完全在本地：改源码 → `pnpm build`（tsc + tsdown）→ 如需运行中的服务重载则重启 `dsh web`。
- 重新编译产出当前 `lib/`（如 `lib/index.js`）；npm registry 状态与该包的更新无关，不应被用来判断它的新旧。
- 未来若要发布，必须经过显式决策：去掉 `private`、对官方 registry 执行 `npm adduser`（本地 `.npmrc` 指向 npmmirror 且不带凭据）、并确认 `files`/`exports` 清单。

## 替代方案

**发布到 npm 并按普通依赖使用。** 已否决：作者本地维护此插件，不希望承担 registry 发布、版本管理和外部消费者的负担。

## 验证

- `npm view @yuxianglin/dsh-bridge-browser` → registry 返回 "Not found"。
- `package.json` → `"private": true`，`"version": "0.0.2"`。
- `~/.dsh/profiles/web/package.json` → 以
  `link:/Users/gank/workspace/AI/Harness/work/dsh-browser/packages/browser/bridge-browser` 安装。
