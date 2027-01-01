# project-coach 使用示例

以下示例均假设：Agent 已加载 `project-coach` skill，且当前会话工作目录就是要讲解的项目根目录。

## 场景一：只跑本地，先不写飞书

**用户请求：**

> 用 project-coach 给当前这个项目做一套源码教学文档，只生成本地，先不写飞书。

**等效参数：**

- `PROJECT_ROOT` = 当前会话工作目录（默认）
- `FEISHU_PUBLISH` = `NEVER`
- `FEISHU_TARGET_NODE` = 留空

**预期行为：**

1. Agent 递归扫描真实源码形成台账，按子系统内聚动态划分 N 章。
2. 在 `learnCoach/` 下生成 2N+1 份 `.xml` 正本、`预览.html`、`质量报告.md`、`scripts/`、`build/`。
3. 本地核验全部 PASS。
4. 因为 `NEVER`，**不询问、不连接任何外部服务**，清理项目外临时残留后直接结束。
5. 最终汇报：`learnCoach/` 绝对路径、N、纳入/排除统计、`预览.html` 与 `质量报告.md` 位置、本地自检结果与零改动自证。

## 场景二：本地验收通过后，询问是否写飞书（默认）

**用户请求：**

> 帮我把这个项目源码讲明白，做成系统的教学课，生成完整的源码教学文档。

**等效参数（全部默认）：**

- `PROJECT_ROOT` = 当前会话工作目录
- `FEISHU_PUBLISH` = `ASK`
- `FEISHU_TARGET_NODE` = 留空

**预期行为：**

1. 与场景一相同的本地生成与验收流程。
2. 本地全 PASS 后，Agent 主动询问：

   > 是否需要连接飞书文档，并将本次生成的教学文档写入飞书？

3. 用户回答「不需要」：不连接、不写入，清理临时残留后结束。
4. 用户回答「需要」：进入飞书分支，在飞书个人空间 `my_library` 根下新建或复用「项目名」目录节点，其下挂 2N+1 篇子文档。

## 场景三：直接写飞书并指定知识库节点

**用户请求：**

> 用 project-coach 给这个项目生成源码教学并直接写入飞书，目标知识库节点是 https://example.feishu.cn/wiki/<节点>，不要问我，直接执行。

**等效参数：**

- `PROJECT_ROOT` = 当前会话工作目录
- `FEISHU_PUBLISH` = `ALWAYS`
- `FEISHU_TARGET_NODE` = `https://example.feishu.cn/wiki/<节点>`

**预期行为：**

1. 本地生成与验收（全 PASS）。
2. 不询问，直接进入飞书分支。
3. 在 `FEISHU_TARGET_NODE` 指向的知识库节点下：
   - 确保存在且仅存在一个标题为「项目名」的知识库子节点（纯目录容器）。
   - 在其下创建/复用 2N+1 篇直接子文档（导学首页 + N 理论 + N 源码），线上标题与本地 `<title>` 逐字一致。
4. 两遍法写入：第一遍建骨架拿真实 URL 写入 `learnCoach/build/doc_registry.json`；第二遍填正文，把本地相对 `.xml` 链接全部替换为真实飞书 URL。
5. 线上回读核验结构与内容；若连接器不支持原生 Mermaid 画板，允许降级为带 `mermaid` 标注的代码块，并在 `质量报告.md` 与回复中显式声明。

## 场景四：指定绝对路径的 PROJECT_ROOT

**用户请求：**

> 用 project-coach 给 `D:\projects\knowledge-engine` 这个项目做源码教学，只生成本地。

**等效参数：**

- `PROJECT_ROOT` = `D:\projects\knowledge-engine`
- `FEISHU_PUBLISH` = `NEVER`

**预期行为：** 所有相对路径相对 `D:\projects\knowledge-engine` 解析，交付物落在 `D:\projects\knowledge-engine\learnCoach\`。

## 核验交付物

无论哪个场景，生成后都可做以下抽查（对应 `质量报告.md` 与 `build/` 中的核验产物）：

1. 打开 `learnCoach/预览.html`，从导学首页进入，验证导航可点、章节交错有序。
2. 打开任一源码篇 `.xml`，检查每个代码块正上方是否有 `<p>出处：<code>相对路径</code></p>`，且路径属于本章归属文件。
3. 用 `learnCoach/scripts/` 中的核验脚本重跑，确认所有检查项 PASS、项目其余文件零改动。
