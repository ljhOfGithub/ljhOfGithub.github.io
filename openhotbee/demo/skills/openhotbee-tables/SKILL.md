---
name: openhotbee-tables
description: 读写 OpenHotbee 多维表：创建多维表（可从账号管家、评论掘金、封面复刻、电商工厂等模板复制）、增删字段、批量写入记录、分页查询、看板分组统计，以及把解析/评论/生图任务的结果一键写入表。用户想把采集结果“存成表”“记录下来”“导出对比”“用表格管理账号/评论/素材”时使用。
---

# OpenHotbee · 多维表

多维表（base）包含若干数据表（table），每张表有带类型的字段（field）和记录（record）。记录以字段 id 为键存储；接口同时返回 `fields`，按 `fields[].id → name` 映射即可还原成表格。写入时**直接用字段名作键**，服务端会自动匹配，不存在的列会自动创建字段。

## 前置条件

同 `openhotbee-video-parse`：需要 `OPENHOTBEE_BASE_URL` 和 `OPENHOTBEE_API_KEY`。

## 核心接口

| 目的 | 方法与路径 | 说明 |
|---|---|---|
| 列出我的多维表 | `GET /api/v1/bases` | 返回 `items[]`，含 `tables[]` 概要 |
| 新建（可复制模板） | `POST /api/tables/bases` `{"name":"…","templateId":"account-manager"}` | 模板 id：`blank`、`account-manager`、`comment-mining`、`cover-replica`、`ecommerce-factory` |
| 读取表结构 | `GET /api/tables/bases/{baseId}` | 返回 `base` 和 `tables[]`（含 `fields`、`views`） |
| 查询记录 | `GET /api/v1/tables/{tableId}/records?viewId=&search=&page=1&pageSize=50` | 返回分页 `items[]` 和 `fields[]` |
| 写入记录 | `POST /api/v1/tables/{tableId}/records` `{"rows":[{ "字段名": 值 }]}` | 一次最多 5000 条；自动建字段 |
| 导出 CSV | `GET /api/v1/tables/{tableId}/records/export` | 带 `Authorization` 头下载 |
| 任务结果入库 | `POST /api/tables/tables/{tableId}/records/from-job` `{"jobId":"job_…"}` | 把解析/评论/生图任务的结果按模板字段写入 |
| 改记录 / 删记录 | `PATCH /api/tables/records/{id}`、`DELETE /api/tables/records/{id}` | |
| 加字段 | `POST /api/tables/tables/{tableId}/fields` `{"name":"状态","type":"select","options":{"options":["待定","已排期"]}}` | 类型：text、longtext、number、select、multiselect、date、url、image、checkbox |

> 标 `/api/v1/` 的路径是给 API Key 用的开放接口；其余 `/api/tables/...` 同时接受 API Key 或网页登录态。

## 典型流程

**1. 把账号解析结果沉淀到「账号管家」**

```bash
BASE_ID=$(curl -s -X POST "$OPENHOTBEE_BASE_URL/api/tables/bases" -H "Authorization: Bearer $OPENHOTBEE_API_KEY" \
  -H "Content-Type: application/json" -d '{"templateId":"account-manager","name":"对标账号库"}' | jq -r .base.id)
TABLE_ID=$(curl -s "$OPENHOTBEE_BASE_URL/api/tables/bases/$BASE_ID" -H "Authorization: Bearer $OPENHOTBEE_API_KEY" | jq -r '.tables[] | select(.name=="作品库") | .id')
curl -s -X POST "$OPENHOTBEE_BASE_URL/api/tables/tables/$TABLE_ID/records/from-job" \
  -H "Authorization: Bearer $OPENHOTBEE_API_KEY" -H "Content-Type: application/json" -d '{"jobId":"job_…"}'
```

`from-job` 会按任务类型自动映射：视频/账号解析 → 作品库字段（标题、链接、点赞、收藏、口播文案…）；评论采集 → 评论库字段（评论内容、意图、IP 属地…）；生图 → 我的封面 / 素材产出。

**2. 直接写入自己的表**

```json
{ "rows": [
  { "标题": "我用AI把周报时间从2小时压到10分钟", "链接": "https://…", "点赞": 120000, "收藏": 98000, "内容方向": "AI科技", "状态": "待拆解" },
  { "标题": "…", "点赞": "3.5万" }
]}
```

数字字段会自动解析 `"3.5万"`、`"1,200"` 这类写法；多选字段传数组。

**3. 查询与汇总**

`GET .../records` 支持按视图（`viewId`）取数据，看板视图会额外返回 `groups[]`（按分组字段聚合）。需要统计时直接拉全量（`pageSize=500`，翻页）自行汇总，或用网页端「字段统计」。

## 呈现结果时

- 写入后告诉用户写进了哪个多维表的哪张表、共几条，并给出网页地址：`$OPENHOTBEE_BASE_URL/base/{baseId}`。
- 查询时把 `data` 按字段名还原成表格再输出，空值显示为「—」。
- 用户没有现成的表时，推荐用对应模板新建（账号 → `account-manager`，评论 → `comment-mining`，封面 → `cover-replica`，商品 → `ecommerce-factory`）。

## 错误处理

- `403 FORBIDDEN`：这个表属于别的账号。
- `400`：一次超过 5000 条，或字段类型不匹配（例如往数字字段写纯文字，该值会被存成空）。
