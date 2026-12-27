# vibe-unpack 可借鉴学习内容索引

本索引基于 Grok 推荐的 7 个完整开源项目扫描生成，列出对当前 vibe-unpack 项目最有学习价值的具体文件和模式。

生成时间：$(date)

---

## 1. KKKKhazix/khazix-skills （最高优先级）

**仓库**：https://github.com/KKKKhazix/khazix-skills  
**Stars**：~18k+  
**与我们的相关性**：极高（leader skill 几乎就是在做“把一句话模糊想法变成结构化任务书”）

### 最值得学习的文件
- `leader/SKILL.md`  
  - 把“模糊想法”拆成可执行、可验收的任务书  
  - 包含“执行型 vs 探索型”分流逻辑  
  - 非常严格的“不要让执行者再回来问”的原则  
  - 防作弊、基线数字、暗卷验收等机制  
  - 字符上限控制（≤4000 字符）

- `leader/references/anatomy.md`（如果存在）  
  - 任务书的标准六节结构规格

### 可直接借鉴点
- 极致克制的输出风格（只给三样东西）
- “法 vs 情报”区分（必须 vs 建议）
- 明确的“防五种死法”机制（作弊、幻觉、失忆、一条道走到黑、静默事故）
- “我替领导拍的板”这一节的设计（把假设和决策显性化）
- 调研 → 提问（≤5 个）→ 写书 的三步流程

---

## 2. oil-oil/vibe-hub-skill

**仓库**：https://github.com/oil-oil/vibe-hub-skill  
**与我们的相关性**：很高（专门把模糊口语需求转成专业可执行需求）

### 最值得学习的文件
- `skills/vibehub/SKILL.md`  
  - 把不够准确的口语描述改成可直接发给 Agent 的专业需求
  - 主动指出当前场景里最值得认识的术语 + 通俗解释

### 可直接借鉴点
- “模糊表达 → 精确需求”的转换模板
- 术语解释 + 链接的附带机制
- 保持原意的同时提升可执行性的写作手法

---

## 3. Pluviobyte/rnskill （蜗牛学长推荐）

**仓库**：https://github.com/Pluviobyte/rnskill  
**Stars**：~1k  
**与我们的相关性**：中高（大量真实世界可执行 Skill 的写法样本）

### 值得关注的内容
- 整个仓库的 Skill 定义风格（把“该环节怎么做、什么能做不能做、质量标准”写得极度清晰）
- 12 层内容创作 Skill 的分层方式（选题、下载、动画、质检等）
- 对抖音/TikTok 具体场景的适配写法

### 可借鉴点
- Skill 的“边界声明”写法（什么能做、坚决不能做什么）
- 质量标准如何被写进 Skill 里（可验证性）
- 真实创作者工作流的拆解粒度

---

## 4. alchaincyf/huashu-skills （内容创作工厂）

**仓库**：https://github.com/alchaincyf/huashu-skills  
**与我们的相关性**：中（可作为“模糊想法 → 内容生产流程”的案例）

### 值得关注
- huashu-agent-swarm、huashu-article-edit 等目录
- 多个 agent 协同处理内容生产的模式

---

## 5. freestylefly/canghe-skills

**仓库**：https://github.com/freestylefly/canghe-skills  
**与我们的相关性**：中（全链路素材/发布/格式 Skill）

### 值得关注
- 素材准备 → 发布 → 格式处理 的完整链路拆解
- 对“非技术用户”友好的 Skill 表述方式

---

## 6. lijigang/ljg-skills

**仓库**：https://github.com/lijigang/ljg-skills  
**与我们的相关性**：中低（写作与思考类）

### 值得关注
- 写作/思考类 Skill 的结构
- 如何把“思考过程”变成可复用的 Skill

---

## 7. foryourhealth111-pixel/Vibe-Skills （大型参考库）

**仓库**：https://github.com/foryourhealth111-pixel/Vibe-Skills  
**Stars**：2k+  
**与我们的相关性**：中（可作为 Skill 写法的百科全书）

### 值得关注（挑选性阅读）
- `bundled/skills/speckit-clarify/`（结构化澄清 workflow）
- `bundled/skills/brainstorming/`
- `bundled/skills/create-plan/`
- `bundled/skills/vibe/`（VCO 本身）
- 各种高质量 Skill 的 frontmatter 写法和描述风格

### 可借鉴点
- 大量不同领域的 Skill frontmatter 示例
- 如何把复杂流程包装成一个可直接调用的 Skill
- 现有“澄清类”Skill 的实现方式（可与我们做差异化）

---

## 总体借鉴建议（给 vibe-unpack）

1. **最高优先级**（马上可以改）
   - 学习 khazix leader 的“法 vs 情报”“防作弊”“我替领导拍的板”机制
   - 学习 vibe-hub-skill 的“模糊口语 → 专业需求”转换模板
   - 加强我们输出里的“可验证标准”和“边界声明”

2. **中优先级**（结构与风格）
   - 参考 rnskill 对“能做/不能做/质量标准”的极致清晰写法
   - 参考 khazix 的极致克制输出（少即是多）

3. **差异化定位**（必须守住）
   - 我们是**最上游**：模糊感觉 → 清晰需求
   - khazix leader 是**中游**：清晰目标 → 可执行任务书
   - 各种创作 Skill 是**下游**：已有明确需求后的执行模块

不要去重复造 khazix leader 或 rnskill 那种执行层的东西，要持续强调我们是“需求雕塑师”。

---

## 后续行动建议

- 先重点阅读：
  - khazix-skills/leader/SKILL.md
  - vibe-hub-skill/skills/vibehub/SKILL.md
- 再挑选 rnskill 里 3-5 个写得最好的 Skill 细读
- Vibe-Skills 里只挑 speckit-clarify、brainstorming、create-plan 这几个看

需要我现在就开始帮你分析上面这些关键文件，并输出具体的优化建议吗？
