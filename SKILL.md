---
name: interview-to-draft
description: 用户只有模糊想法时，通过问答挖出观点和素材，输出 content-brief.md 或 article-draft.md。当用户说"我有想法但说不清楚"、"帮我理一理"时使用。
---

# Interview to Draft

## 触发条件

- 用户说"我有想法但说不清楚"、"帮我理一理"
- 用户说"我想写关于XX，但不知道怎么写"
- 用户说"帮我整理一下思路"
- 用户只有一句话的想法，没有完整选题

**不触发：**
- "找选题" → content-topic-radar
- "整理 brief"（已有明确选题）→ content-brief-builder
- "写文章"（已有 brief）→ wechat-article-writer

## 不做什么

- 不做选题搜索（不联网找热点）
- 不做发布
- 不改已有文章

## 执行流程

### Step 1: 判断用户状态

分析用户输入，判断信息充分度：

| 用户状态 | 特征 | 下一步 |
|---------|------|--------|
| 完全空白 | 只有一个领域关键词 | 转介 content-topic-radar |
| 有模糊想法 | 有一句话观点/感受/经历 | 进入访谈 |
| 有明确选题 | 知道写什么、写给谁 | 转介 content-brief-builder |

### Step 2: 访谈

读取 `references/interview-protocol.md`，按三轮访谈法进行：

**第 1 轮：定位（3 个问题）**
1. 你最想说什么？（挖核心观点）
2. 写给谁看？（定目标读者）
3. 希望读者看完做什么？（定写作目的）

**第 2 轮：挖素材（3-5 个问题）**
- 挖个人故事 / 数据 / 反例 / 方法 / 冲突

**第 3 轮：收口（2 个问题）**
- 风险意识 + 查漏补缺

**注意：** 一次问一轮的问题，不要一口气把三轮全问出来。用户回答后先消化再追问。

### Step 3: 判断产出形态

根据访谈收集到的信息充分度：

| 信息充分度 | 产出 | 说明 |
|-----------|------|------|
| 只有观点和方向 | content-brief.md | 信息不够写全文，先整理成 brief |
| 有观点 + 素材 + 结构 | article-draft.md | 信息足够，直接出初稿 |

### Step 4: 输出

**如果产出 content-brief.md：**
- 读取 `_shared/intermediate-format.md` 中 content-brief.md 的格式规范
- 输出到：`content-brief-<关键词>.md`
- 告诉用户下一步可以交给 wechat-article-writer 写正文

**如果产出 article-draft.md：**
- 读取 `_shared/intermediate-format.md` 中 article-draft.md 的格式规范
- 根据内容自动匹配文章预设
- 输出到：`article-draft-<关键词>.md`
- 告诉用户下一步可以交给 adversarial-content-review 审稿

### Step 5: 收集文风样本（首次使用时）

如果用户提供了自己的表达片段或历史文章：
- 提取文风特征写入 `_shared/style-guide.md`
- 后续写作 Skill 自动参考

## Guardrails

- 访谈一轮一轮问，不要一次抛出所有问题
- 核心观点必须够硬（有明确立场），不够就追问
- 读者必须具体，不接受"所有人"
- 至少挖到 2 条可用素材才出 article-draft，否则只出 content-brief
- 不编造素材，用户说不出就用知识推断补位，但标注来源可信度
