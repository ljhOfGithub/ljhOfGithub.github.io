---
name: openhotbee-account-analysis
description: 采集一个账号近 N 条作品并生成拆解报告：数据概览、账号定位、选题系统、标题公式、脚本结构、传播机制、避开的做法，并附带可复用的“方法论提示词”。用户给出账号主页链接或一批同账号视频链接，想学某个账号怎么做内容、要“拆账号”“学这个号”“用它的方法写新选题”时使用。
---

# OpenHotbee · 账号解析与方法论学习

接口：`POST /api/v1/analysis/account`，同步返回完整报告（需要逐条转写，通常 10–60 秒）。

## 前置条件

同 `openhotbee-video-parse`：需要 `OPENHOTBEE_BASE_URL` 和 `OPENHOTBEE_API_KEY`。

## 何时使用

- 用户贴出账号主页链接：“拆一下这个号”“分析这个账号的选题/标题/脚本”
- 用户给了一批视频链接，想合并当成一个账号分析（多链接模式）
- 用户想“学这个账号的方法写新选题”

## 调用方式

账号主页模式（自动采集近 N 条）：

```bash
curl -s -X POST "$OPENHOTBEE_BASE_URL/api/v1/analysis/account" \
  -H "Authorization: Bearer $OPENHOTBEE_API_KEY" -H "Content-Type: application/json" \
  -d '{"text":"https://www.douyin.com/user/XXXX","count":20}'
```

多链接模式（每行一条视频链接，以第一条的作者作为账号）：

```bash
-d '{"links":["https://www.bilibili.com/video/BV…","https://www.bilibili.com/video/BV…"]}'
```

命令行等价：`npx -y github:ljhOfGithub/openhotbee account "https://www.douyin.com/user/XXXX" --count 20`

费用：`10 + 每条作品 1 积分`（以实例的 `/api/v1/pricing` 为准）。

## 响应结构（关键字段）

```jsonc
{
  "ok": true,
  "report": {
    "account": { "nickname": "…", "fans": 123456, "signature": "…", "platformLabel": "抖音" },
    "overview": { "collectedCount": 12, "transcribedCount": 12, "failedCount": 0,
                  "avgCollectRate": 0.953, "avgShareRate": 0.174, "avgCommentRate": 0.064 },
    "topVideos": [{ "title": "…", "like": 143000, "collect": 231000, "collectRate": 1.615, "topic": "AI科技" }],
    "topicDistribution": [{ "label": "AI科技", "count": 8, "ratio": 0.67, "audience": "…", "value": "…", "painPoint": "…" }],
    "positioning": { "audience": "…", "problem": "…", "promise": "…", "emotionalValue": "…", "followReason": "…", "summary": "…" },
    "topicInsights": { "commonGround": ["…"], "transferableFormulas": ["…"], "advice": ["…"] },
    "titleSystem": { "formulas": [{ "formula": "数字承诺+反差颠覆", "template": "…", "count": 3, "examples": ["…"] }], "taboos": ["…"] },
    "scriptSystem": { "opening": [{ "label": "结果开场", "count": 6 }], "middle": [...], "ending": [...], "formulas": ["…"] },
    "propagation": { "mechanism": "收藏驱动", "summary": "…" },
    "motivation": { "like": ["…"], "collect": ["…"], "share": ["…"], "comment": ["…"] },
    "avoidList": ["…"], "moat": ["…"],
    "llmEnriched": false, "isDemo": false, "notes": ["…"]
  },
  "videos": [{ "title": "…", "transcriptText": "口播全文…", "stats": { "like": 1 } }],
  "methodPrompt": "# 一、账号概况 …",   // 可直接粘贴给任何大模型的“学习提示词”
  "learningPrompt": "…只回复“已学完”…"  // 两步学习用的版本
}
```

## 标准工作流

1. **先报告**：按「账号定位 → 选题系统 → 标题公式 → 脚本结构 → 传播机制 → 避开的做法」的顺序给结论，每部分引用 1–2 条样本标题或数据佐证。
2. **再给可复用公式**：`titleSystem.formulas`、`scriptSystem.formulas`、`topicInsights.transferableFormulas` 用列表列出，用户最常拿走的就是这些。
3. **区分可复制与不可复制**：`moat`（个人气质、原始粉丝、圈层语言）只能借结构，不要照搬；`avoidList` 是这个账号刻意避开的做法。
4. **生成新选题时**，两种做法任选：
   - 自己来：把 `methodPrompt` 原文作为系统提示，再给出用户主题，要求输出「选题方向 / 标题 / 三段脚本（冲突→过程→结果）/ 互动设计」。
   - 让实例来（需要实例配置了大模型）：`POST /api/v1/analysis/topics`，body `{"jobId":"上一步返回的 jobId","theme":"主题"}`，返回 `{ topics: [{ direction, title, script: { conflict, process, result }, interactions: { likeReason, savePoint, shareReason, commentEntry } }] }`。
5. 如实说明降级：`llmEnriched=false` 表示报告是规则分析，没有大模型解读；`isDemo=true` 表示演示数据；`notes` 里有原因。

## 错误处理

- `400`：贴了单条视频链接 → 改用账号主页链接，或改用多链接模式。
- `503 BILI_RISK_CONTROL`：B 站对匿名访客限制了 UP 主作品列表，改用多链接模式，让用户粘贴该 UP 主的多条视频链接。
- `402`：积分不足，费用 = 10 + 作品数。
