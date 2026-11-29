---
name: openhotbee-video-parse
description: 解析一条抖音、B 站、小红书或视频号视频/笔记链接，返回互动数据、口播文案、开场抓手、内容结构、关键信息点和优化建议。用户给出视频链接并想了解“这条内容为什么行”“帮我拆一下这条视频”“提取这条视频的文案/数据”时使用。
---

# OpenHotbee · 视频解析与拆解

把一条视频或笔记拆成可复用的结构。结果来自 OpenHotbee 实例的 `/api/v1/analysis/video`。

## 前置条件

- 实例地址：环境变量 `OPENHOTBEE_BASE_URL`（默认 `http://localhost:8787`）
- API Key：环境变量 `OPENHOTBEE_API_KEY`（`ohb_` 开头，在网页「仪表盘 › API Key」创建）
- 两者都没有时，提示用户先在实例里注册并创建 Key，不要臆造数据。

## 何时使用

- 用户粘贴了一条视频/笔记链接，想要数据、文案或拆解
- 用户说“看看这条视频哪里好 / 为什么爆 / 帮我复盘”
- 需要为后续的账号解析、选题生成准备单条样本

## 调用方式

接口是同步的：服务端会等解析完成再返回（通常 3–20 秒，B 站真实视频需要转写时更久）。

```bash
curl -s -X POST "$OPENHOTBEE_BASE_URL/api/v1/analysis/video" \
  -H "Authorization: Bearer $OPENHOTBEE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"https://www.douyin.com/video/7300000000000000000"}'
```

`text` 可以直接粘贴分享文本（含短链），服务端会自己识别平台并展开短链。

命令行等价：

```bash
npx -y github:ljhOfGithub/openhotbee video "https://www.douyin.com/video/..."
```

## 响应结构（关键字段）

```jsonc
{
  "ok": true,
  "jobId": "job_...",
  "pointsCost": 3,            // 本次扣除的积分
  "report": {
    "platform": "douyin", "platformLabel": "抖音", "kind": "video",   // kind 也可能是 note（图文笔记）
    "title": "…", "canonicalUrl": "https://…",
    "author": { "nickname": "…", "fans": 123456 },
    "stats": { "play": 0, "like": 0, "collect": 0, "share": 0, "comment": 0 },
    "publishedAt": "2026-11-01T00:00:00.000Z", "durationSeconds": 58,
    "tags": ["AI办公"],
    "transcript": { "text": "口播全文…", "source": "subtitle" },   // source: subtitle|caption|note|stt|description|none
    "analysis": {
      "title": { "labels": ["数字承诺", "反差颠覆"], "formula": "…", "strong": true },
      "topic": { "topic": { "label": "AI科技", "audience": "…", "value": "…", "painPoint": "…" } },
      "script": {
        "opening": { "label": "结果开场", "principle": "…" }, "middle": { "label": "信息分层" }, "ending": { "label": "行动收束" },
        "formula": "先说结果 → 分点展开 → 引导行动",
        "openingText": "…", "middleText": "…", "endingText": "…"
      },
      "keyPoints": ["…"], "viralFactors": ["…"], "suggestions": ["…"]
    },
    "commentInsights": { "total": 20, "intents": [{ "label": "求入口", "count": 5 }], "hotWords": [{ "word": "入口", "count": 5 }] },
    "isDemo": true,             // true 表示实例没有接入该平台的数据服务，返回的是演示数据
    "notes": ["未配置大模型：…"]  // 解释降级原因
  }
}
```

## 向用户呈现结果时

1. 先给结论：这条内容的钩子类型、脚本公式、最突出的互动信号（例如“收藏达到点赞一半以上，是资料型内容”）。
2. 再列数据（播放/点赞/收藏/转发/评论）、口播文案、关键信息点和可执行的优化建议。
3. `report.isDemo === true` 时必须明确说明“这是演示数据，实例尚未接入该平台数据服务”，不要当作真实数据分析。
4. `transcript.source === "description"` 或 `none` 时说明没有拿到口播（实例未配置语音转写或视频无口播），拆解基于标题和简介，结论要保守。
5. `notes` 里的降级说明（如未配置大模型）要如实转达。

## 支持的链接

- 抖音：`douyin.com/video/{id}`、`/note/{id}`、`v.douyin.com` 短链、分享文本
- B 站：`bilibili.com/video/BV…`、`b23.tv` 短链、裸 `BV` 号
- 小红书：`xiaohongshu.com/explore/{id}`、`xhslink.com` 短链
- 视频号：`channels.weixin.qq.com/…`、`weixin.qq.com/sph/…`

## 错误处理

- `402 POINTS_INSUFFICIENT`：积分不足，告知用户去充值或签到。
- `400 INVALID_INPUT`：链接类型不对（例如贴了账号主页），换成单条视频链接再试。
- `503 DATA_NOT_CONFIGURED`：实例没有接入该平台的数据服务。
- `504`/`502`：平台接口超时或内容已删除，可换标准链接重试一次。
