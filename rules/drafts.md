# Draft 隔离

Draft 用于隔离文件。任何一个 Draft 都应可以无感删除。Draft状态的规则不具有约束效力。

## 命名与边界

- 文件用 `x.draft.y`[^1]，保留扩展名。
- 目录、Git 分支及仓库名以 `.draft` 结尾[^2]。

## 隔离 
- `rules/`下的Draft无需遵守和用`rules/meta.md`解释
- 对于任意一个Draft，其不得被**外部文件**提及[^3]。
- 每个 Draft 相互独立，嵌套的 Draft 有独立边界。

## 注
- Draft 内可以引用自身及正式内容。
- 普通 Git 提交祖先关系不视为 Draft 引用
- Draft 之间需要互引时，可合并为目录形式。[^4]

[^1]:如 `memory.draft.md`

[^2]:如 `research.draft/`、`review.draft`

[^3]: **外部文件**包括其他 Draft ，不包括issue、discussion等，文档链接、代码导入、构建、测试、配置和工作流中的直接或间接依赖均在此范围内。隔离约束的是**持久引用和依赖**。

[^4]: 如`m1.draft/` 下放 `gate.md`、`evidence.md`。边界是目录本身，目录内文件互引不算外部引用；跨目录仍按外部对待。
