---
name: openhotbee-image
description: 用 OpenHotbee 生成图片：参考一张封面复刻版式（封面复刻）、按内置 120 款样式生成小红书封面、把商品实拍图变成整套带货素材、生成中文排版海报、封面诊断，以及自由提示词生图。用户要“做封面”“复刻这个封面”“给商品出一套图”“做张海报”“看看这张封面有什么问题”时使用。
---

# OpenHotbee · AI 生图

接口：`POST /api/v1/images/generations`，同步返回，结果包含可直接下载的图片地址。按张计费（1K/2K/4K 与模型档位价格不同，以实例 `/api/v1/pricing` 为准）。

## 前置条件

- `OPENHOTBEE_BASE_URL`、`OPENHOTBEE_API_KEY`
- 需要参考图时，先上传：`POST /api/upload`（multipart，字段名 `file`，支持 JPG/PNG/WebP），返回 `asset.id`；也可以直接传公网图片地址（见各模式的 `*ImageUrl` 字段）。

## 五种模式

| mode | 用途 | 必填 | 可选 |
|---|---|---|---|
| `cover.replicate` | 参考一张封面，换成自己的标题 | `title`（≤30 字）、`referenceAssetId` 或 `referenceImageUrl` | `subtitle`、`brand`、`ownAssetId` / `ownImageUrl` |
| `cover.generate` | 按内置样式生成小红书封面 | `title`、`styleId` | `subtitle`、`brand`、`ownAssetId` / `ownImageUrl` |
| `ecommerce.set` | 商品实拍图 → 整套素材 | `productAssetId` 或 `productImageUrl` | `presets[]`、`sellingPoints[]`、`productName`、`scene`、`sizeText`、`ratio`（默认 1:1） |
| `poster` | 中文排版海报 | `topic`（≤24 字） | `subtitle`、`keyInfo[]`（≤4 条）、`tone`、`brand`、`ratio` |
| `generic` | 自由提示词 | `prompt` | `ratio` |
| `cover.diagnose` | 封面诊断（不生图） | `assetId` 或 `imageUrl` | `title`（封面上的标题文字） |

通用参数：`model`（`standard` 标准版 / `premium` 精细版）、`size`（`1K` / `2K` / `4K`）、`count`（1–4）。封面类固定输出 3:4。

### 封面样式 id

用 `GET /api/image/options` 拉取全部样式（`styles[]`，含 `id`、`name`、`category`、`layout`、`palette`），共 8 类 120 款。常用：`big-type`（大字报）、`checklist`（清单勾选）、`number-hero`（数字冲击）、`magazine`（杂志封面）、`minimal-white`（极简白）、`morandi`（莫兰迪）、`black-gold`（黑金）、`hand-diary`（手写日记）、`price-tag`（价格标签）、`warning-sign`（警告标志）、`grid-notes`（网格笔记）；每种带 `-warm` / `-cool` 后缀的是暖调 / 冷调版本。

### 电商修图预设 id

`main` 白底主图、`scene` 场景合成、`model` 模特展示、`detail` 细节特写、`selling` 卖点标注、`compare` 对比图、`size` 尺寸信息、`promo` 促销氛围、`angles` 多角度、`enhance` 清晰度增强、`color` 色彩校正、`cutout` 抠图换底。不传 `presets` 时默认出 `main, scene, detail, selling, compare, promo` 六张。

## 调用示例

```bash
# 小红书封面：大字报样式
curl -s -X POST "$OPENHOTBEE_BASE_URL/api/v1/images/generations" \
  -H "Authorization: Bearer $OPENHOTBEE_API_KEY" -H "Content-Type: application/json" \
  -d '{"mode":"cover.generate","styleId":"big-type","title":"3 个让效率翻倍的小习惯","subtitle":"第 2 个很多人不知道","size":"2K","count":2}'

# 商品套图：公网商品图 → 白底主图 + 场景图 + 卖点标注
-d '{"mode":"ecommerce.set","productImageUrl":"https://example.com/product.jpg","presets":["main","scene","selling"],"sellingPoints":["可折叠","承重强"],"size":"2K"}'
```

命令行等价：

```bash
npx -y github:ljhOfGithub/openhotbee image --mode cover.generate --style big-type --title "3 个让效率翻倍的小习惯"
npx -y github:ljhOfGithub/openhotbee image --mode cover.replicate --reference cover.png --title "我的标题"
```

## 响应结构

```jsonc
{
  "ok": true,
  "mode": "cover.generate",
  "images": [{ "id": "ast_…", "url": "/files/ast_…", "width": 1536, "height": 2048, "demo": false }],
  "prompt": "实际使用的完整提示词…",          // 复刻/套图模式下也可以回传给用户看
  // ecommerce.set 额外返回：
  "prompts": [{ "preset": "main", "name": "白底主图", "prompt": "…" }],
  "sellingPoints": ["…"], "product": { "name": "…", "sellingPoints": ["…"], "audience": "…", "scene": "…" },
  // cover.diagnose 返回：
  "score": 72, "heuristics": { "width": 300, "height": 400 }, "issues": [{ "aspect": "分辨率", "problem": "…", "suggestion": "…" }]
}
```

`url` 是相对路径，下载时拼上 `$OPENHOTBEE_BASE_URL`，并带上 `Authorization` 头：`curl -H "Authorization: Bearer $KEY" -o out.png "$BASE/files/ast_…"`。

## 呈现结果时

- 给出图片下载地址，并用一句话说明每张图用了什么版式 / 预设。
- `images[].demo === true` 或提示词以「演示」开头：实例未配置生图模型，返回的是占位图，必须说明。
- 封面诊断：先给总分，再列需要改进的点和建议；`issues` 里的 `aspect` 是维度（分辨率 / 画幅 / 标题 / 信息层级 …）。
- 标题文字是要求模型“逐字渲染”的，但生图模型仍可能写错字，提醒用户发布前检查文字。

## 错误处理

- `400`：缺标题 / 样式 id 不存在 / 图片不是 JPG、PNG、WebP。
- `402`：积分不足；`502 IMAGE_ERROR`：生图服务报错，可重试一次。
- `503`：实例未配置生图模型（演示模式下不会报错，而是返回占位图）。
