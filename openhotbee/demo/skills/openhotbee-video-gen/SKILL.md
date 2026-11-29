---
name: openhotbee-video-gen
description: 用 OpenHotbee 生成视频：一张首帧图片加描述生成短视频（图生视频）、按分镜逐镜头生成并拼接成片、多份素材批量成片。用户要“把这张图变成视频”“按这个分镜生成”“批量把这些素材做成视频”时使用。
---

# OpenHotbee · AI 视频生成

接口：`POST /api/v1/videos/generations`。默认异步：返回 `jobId` 和 `status`，用 `GET /api/v1/videos/generations/{id}` 轮询；加 `?wait=true` 则同步等待（最长约 2.5 分钟）。按秒计费，失败的镜头按秒退还。

## 前置条件

- `OPENHOTBEE_BASE_URL`、`OPENHOTBEE_API_KEY`
- 首帧图片：先 `POST /api/upload` 上传拿 `assetId`，或直接用 `firstFrameUrl` 传公网图片地址。

## 三种模式

| mode | 说明 | 必填 |
|---|---|---|
| `i2v` | 图生视频，一个镜头 | `assetId`（或 `firstFrameUrl`）、`prompt`、`durationSeconds` |
| `storyboard` | 多镜头 + 自动拼接成片 | `shots[]`，每项 `{ assetId?, prompt, durationSeconds }` |
| `batch` | 多镜头，各自独立出片 | 同上 |

通用参数：`model`（`lite` / `standard` / `pro`）、`resolution`（`480p` / `720p` / `1080p`，取决于模型）、`ratio`（默认 `9:16`）、`generateAudio`（默认 true）。

各模型的时长范围：`lite` 4–10 秒，`standard` 4–15 秒，`pro` 4–30 秒。`pro` 需要每个镜头都有首帧。

## 调用示例

```bash
# 图生视频（异步）
curl -s -X POST "$OPENHOTBEE_BASE_URL/api/v1/videos/generations" \
  -H "Authorization: Bearer $OPENHOTBEE_API_KEY" -H "Content-Type: application/json" \
  -d '{"mode":"i2v","model":"standard","resolution":"720p","ratio":"9:16","durationSeconds":5,
       "assetId":"ast_…","prompt":"镜头缓慢推进，主角抬起头微笑，窗外光线逐渐变亮"}'
# → { "ok": true, "jobId": "job_…", "status": "queued", "pointsCost": 15 }
curl -s -H "Authorization: Bearer $OPENHOTBEE_API_KEY" "$OPENHOTBEE_BASE_URL/api/v1/videos/generations/job_…"
```

分镜示例：

```json
{ "mode": "storyboard", "model": "standard", "resolution": "720p", "stitch": true,
  "shots": [
    { "assetId": "ast_1", "prompt": "开场：主角走进房间，回头看向镜头", "durationSeconds": 4 },
    { "assetId": "ast_2", "prompt": "结尾：主角微笑，镜头拉远", "durationSeconds": 4 }
  ] }
```

命令行等价：

```bash
npx -y github:ljhOfGithub/openhotbee video-gen --mode i2v --frame first.png --prompt "镜头缓慢推进" --seconds 5
```

## 轮询结果

`status`：`queued` → `running` → `succeeded` / `partial` / `failed`。完成后：

```jsonc
{
  "ok": true, "status": "succeeded",
  "resolution": "720p", "ratio": "9:16",
  "shots": [{ "index": 0, "prompt": "…", "durationSeconds": 4, "asset": { "url": "/files/ast_…", "mime": "video/mp4" }, "demo": false }],
  "final": { "url": "/files/ast_…" },        // 拼接成片（仅 storyboard 且开启拼接）
  "failed": []                                 // 失败镜头及原因，对应积分已退还
}
```

下载：`curl -H "Authorization: Bearer $KEY" -o out.mp4 "$BASE/files/ast_…"`。

## 重要约束

- **先确认再生成**：视频按秒计费，提交前先把模型、分辨率、总秒数、每个镜头的描述给用户看一眼并确认。总时长超过 10 秒时，必须先给出完整分镜（镜头序号、画面、时长、镜头运动、是否有音频）让用户确认后再提交。
- `shots[].demo === true`：实例未配置视频服务，返回的是 1 秒静帧演示片，必须说明。
- `status: "partial"`：部分镜头失败，`failed[]` 里有原因，积分已按秒退还。
- `504 VIDEO_TIMEOUT`：生成超时；`502 VIDEO_FAILED`：服务端拒绝（通常是提示词触发内容审核）。

## 费用速算（standard 720p = 3 积分/秒）

5 秒 = 15 积分，10 秒 = 30 积分，30 秒 = 90 积分。lite 480p 为 1 积分/秒，pro 1080p 为 8 积分/秒。以实例 `/api/v1/pricing` 返回为准。
