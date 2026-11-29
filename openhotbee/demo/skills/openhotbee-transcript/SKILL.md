---
name: openhotbee-transcript
description: 批量提取多条视频/笔记的口播文案，以及批量查询播放量、点赞、评论等互动数据。用户给出一批视频链接想要“把文案都提出来”“做个表格对比播放量”时使用。
---

# OpenHotbee · 批量提取文案 / 批量查询播放量

两个批量接口都是同步的，按条计费，失败的那一条会自动退还对应积分。

## 前置条件

同 `openhotbee-video-parse`：需要 `OPENHOTBEE_BASE_URL` 和 `OPENHOTBEE_API_KEY`。

## 批量提取文案

```bash
curl -s -X POST "$OPENHOTBEE_BASE_URL/api/v1/transcripts" \
  -H "Authorization: Bearer $OPENHOTBEE_API_KEY" -H "Content-Type: application/json" \
  -d '{"texts":["https://www.douyin.com/video/…","https://www.bilibili.com/video/BV…"]}'
```

- 最多 50 条，自动去重；每行可以是分享文本。
- 费用按平台：抖音 / B 站 2 积分，视频号 7，小红书 10（以实例定价为准）。

响应：

```jsonc
{
  "ok": true, "status": "succeeded",          // 有失败项时为 "partial"，对应积分已退还
  "failedCount": 0,
  "items": [
    { "input": "原始输入", "ok": true, "url": "标准链接", "platform": "抖音", "title": "…", "author": "…",
      "kind": "video", "text": "口播全文…", "source": "stt", "sourceLabel": "来自视频音频，经转写和整理",
      "note": "未配置语音转写服务…",        // 没拿到口播时说明原因，text 为作品文案
      "isDemo": false },
    { "input": "…", "ok": false, "error": "作品不存在或已删除" }
  ]
}
```

## 批量查询播放量

```bash
curl -s -X POST "$OPENHOTBEE_BASE_URL/api/v1/play-counts" \
  -H "Authorization: Bearer $OPENHOTBEE_API_KEY" -H "Content-Type: application/json" \
  -d '{"texts":["https://www.douyin.com/video/…","https://www.bilibili.com/video/BV…"]}'
```

响应 `items[]`：`{ ok, url, title?, play, like, comment, collect, share, checkedAt }`。
小红书和视频号通常不公开播放量，`play` 为 `null`，呈现时写“未公开”，不要写 0。

## 呈现结果时

- 用户要文案：按条输出「标题 / 作者 / 文案」，可整理成 Markdown；询问或按上下文决定是否保存到多维表（见 `openhotbee-tables`）。
- 用户要数据：输出表格（标题、播放、点赞、评论、收藏、转发），并指出最高和最低的一条。
- `source` 为 `description` 或 `none` 时说明“没有拿到口播，这里是作品文案”。
- 有 `failedCount > 0` 时列出失败项和原因，并说明积分已退还。

命令行等价：

```bash
npx -y github:ljhOfGithub/openhotbee transcript "链接1" "链接2"
npx -y github:ljhOfGithub/openhotbee playcount "链接1" "链接2"
```

## 错误处理

- `400 INVALID_INPUT`：整批里混入了账号主页链接或不支持的链接，服务端会在扣费前拒绝，去掉后再提交。
- `402`：积分不足，按条数估算费用后告知用户。
