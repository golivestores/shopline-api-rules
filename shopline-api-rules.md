---
name: shopline-api-rules
description: Shopline Admin OpenAPI 深度避坑指南 — 路径双段不一致、wrapper 异步、字段类型方向不对称、批量改状态食谱、不存在的 endpoint、JWT payload 解码、产品创建默认、Shopify ↔ Shopline 对照。Use when calling Shopline Admin OpenAPI for products/files/orders/customers/inventory work that goes beyond the basics in ed-shopline-theme-rules §11. Distinct from ed-shopify-api-rules — Shopline is a separate platform.
---

# shopline-api-rules

Shopline **Admin OpenAPI** 实战深度避坑指南。

> **本 skill 是 `ed-shopline-theme-rules` 的补充**：
> - 基础（base URL 格式 / `Authorization: Bearer` header / `SHOPLINE_DOMAIN` `SHOPLINE_TOKEN` 等环境变量 / Custom App 创建步骤 / token 安全红线 / 8 条高频踩点速览）见 `ed-shopline-theme-rules §11`。
> - **本 skill 只装更深的内容**：路径表完整版、wrapper / 字段方向不对称细节、产品创建隐藏默认、批量操作食谱、不存在的 endpoint、JWT payload 结构、Shopify ↔ Shopline 对照表、rate limit 实测。

适用于 `{handle}.myshopline.com`（**不是** `shoplineapp.com`，那是另一家平台，不同 endpoint / 不同 auth）。

---

## 两个 Shopline 平台，别混

- **`myshopline.com`** — 现行全球版，docs 在 [developer.shopline.com](https://developer.shopline.com)。**几乎一定是你要的**。
- **`shoplineapp.com`** — 老香港版，docs 在 `open-api.docs.shoplineapp.com`。不同 auth / 不同 endpoint。**不要看错文档**。

本 skill 全部针对 `{handle}.myshopline.com`。

---

## JWT Payload（本地解码看 `exp`，仅此用途）

后台 API 访问令牌是 HS512 签名 JWT，**不是**不透明字符串。payload 结构：

```json
{
  "appId": 0,
  "appKey": "<your app key>",
  "exp": <unix timestamp>,
  "iss": "ysoul",
  "sellerId": "<seller id>",
  "storeId": "<store id>",
  "timestamp": <ms creation time>,
  "version": "V2"
}
```

可以 `base64.urlsafe_b64decode` 中间段在**本地**看 expiry / store ID / app key。`iss: "ysoul"` 是 Shopline 内部代号，无意义。

> **红线**（见 `ed-shopline-theme-rules §11.3`）：解码出的 payload 也不能 echo / 写日志 / 贴对话——signature 段拿到一样能用 token。本节"可解码"只为**本地排障验 `exp` 还有多久过期**，不要输出到任何持久位置。

后台 token 在 UI 里默认被点点遮住，店面 token 是明文显示——**两者都是同一格式的 JWT**，masking 只是 UX 选择，不要因此假设后台 token 有不同结构。

---

## Path 双段不一致 — 单资源操作必须**不**双段

`/products/products.json` 这种"双段"只用于 **list 和 create**。GET-by-id / UPDATE / DELETE **不双段**。

| 操作 | Path | 实测 |
|---|---|---|
| List | `/admin/openapi/{ver}/products/products.json`（**双段**） | ✓ |
| Create | `POST /admin/openapi/{ver}/products/products.json`（**双段**） | ✓ |
| Get by id | `GET /admin/openapi/{ver}/products/{id}.json`（**不双段**） | ✓ |
| Delete | `DELETE /admin/openapi/{ver}/products/{id}.json`（**不双段**） | ✓ |
| Update | `PUT /admin/openapi/{ver}/products/{id}.json`（**不双段**） | ✓ |
| List files | `/admin/openapi/{ver}/files/files.json`（**双段**） | ✓ |
| Delete file | `DELETE /admin/openapi/{ver}/files/{id}.json`（**不双段**） | ✓ |

写 URL helper 时**不要**用 `f"/{resource}/{resource}.json"` 一刀切——DELETE / GET-by-id 会静默 404 `{"errors":"url not found"}`。**按 operation 分别拼**。

---

## Wrapper 不对称 — products 包，files 平

**Products 必须 wrapper**：

```json
POST /products/products.json
{ "product": { "title": "...", ... } }
```

**Files 不要 wrapper**：

```json
POST /files/files.json
{ "original_source": "https://...", "content_type": "IMAGE" }
```

错误信号：
- 缺 wrapper → `body.product.X: required`
- 多 wrapper → `body: The required property 'X' is missing from the object`

**PUT 也要 wrapper，且是 partial update**：`PUT /products/{id}.json` 体 `{"product": {"status": "draft"}}` 只改 status，title / images / variants / tags 都不动。**不需要**回传完整 product。

---

## Product 创建的隐藏默认（很容易踩）

`POST /products/products.json` 只传 `{"product":{"title":"x"}}` 会拿回一个填了一堆默认值的完整 product：

| 字段 | 默认值 | 注意 |
|---|---|---|
| `status` | `"draft"` | **前台不可见**，要 `"active"` 才上架 |
| `published_scope` | `"web"` | 已默认设好，不用主动传 |
| `published_at` | now | **draft 状态也填了** —— 误导 |
| `product_type` | `"NORMAL"` | **是 enum**，不是自由字符串，别期望 `"Bag"` 等 |
| `vendor` | `null` | 用 null，不要空字符串 |
| `tags` | `null` | 同上 |
| variants | 自动建一个默认 variant | option1..option5、inventory_policy=deny、taxable=true、inventory_tracker=false |
| `id` | 长数字字符串如 `16075145483885048024121235` | **不是 GID**（Shopify 风格的 `gid://...` 在 Shopline 不存在） |

**想创建后立刻前台可见**：创建时显式 `status: "active"`，不需要单独 publish 步骤。

---

## 字段方向不对称（输入 ≠ 输出）

### `tags`

- **输入（POST / PUT）**：必须 **JSON array** `["a", "b"]`。传逗号字符串 `"a,b"` 会 `body.product.tags: Invalid type. Expected Array but got String`。
- **输出（GET response）**：变成**逗号字符串** `"a,b"`。

**自己的代码里永远归一化 array ↔ string**，不要假设 round-trip 对称。

### `images`

- **输入**：`images: [{ "src": "https://...", "alt": "..." }]`
- **输出**：每张图新增 `id`（Shopline 内部数字串），且 `src` 可能被**改写**成 Shopline CDN URL（`img-va.myshopline.com/...`），import 完成后才换。

---

## Variant 最多 5 个 option（Shopify 是 3）

Variants 字段是 `option1` / `option2` / `option3` / `option4` / **`option5`**。从 Shopify 代码移植要注意更大的 fan-out。

---

## 图片 / 文件上传 — **只接受 URL，不接受二进制**

`/files/files.json` **没有**二进制上传 endpoint。实测：

- `multipart/form-data` → 400 `body: The required property 'original_source' is missing`
- base64 `data:` URL → 500 `Data too long for column 'original_url' at row 1`（Shopline 漏了一句 MySQL 错误，泄漏了 `original_source` 是定长 VARCHAR）

**唯一上传方式**：给 Shopline 一个公开可访问的 URL，让它自己抓：

```http
POST /admin/openapi/v20240601/files/files.json
Authorization: Bearer <jwt>
Content-Type: application/json

{ "original_source": "https://example.com/image.jpg", "content_type": "IMAGE", "alt": "..." }
```

HTTP 200 返回 `{"id": "...", "alt": "...", "content_type": "IMAGE"}`。**响应不含新 URL**——要拿 Shopline CDN URL 得 `GET /files/files.json` 按 `id` 查。

### 捷径：跳过 `/files` 直接 inline 到 product

不必单独 POST 到 `/files`。直接把 `images: [{src: "https://anywhere/image.jpg"}]` 塞到 product create payload，Shopline 自己会：

1. 在 product 创建期间 fetch URL
2. 字节存到 `img-va.myshopline.com/image/store/{storeId}/...`
3. 之后 GET 返回新 CDN URL

**所以最简管线就是一次 `POST /products/products.json` 带 images inline**。独立 `/files` 只在你想"先传图后续随便挂哪个 product"时才需要。

### 对"自托管图片"的影响

- 源图在公开 CDN（Shopify / S3 / GitHub raw）→ 把 URL 直接传给 Shopline。
- 源图只在本地 → 必须先推到公开位置（如 commit 到公开 repo 用 `raw.githubusercontent.com/...`）。**没有直接二进制上传的逃生通道**。

---

## 批量改状态食谱（"全店下架" / "全店上架"）

常见运维需求：软启动前先下架、错导入后回滚、临时暂停店铺。Shopline **没有** bulk endpoint，必须逐个 product 改。下面这个 recipe 在 `v20240601` 实测端到端。

**概念**：
- `status: "active"` = 前台可见
- `status: "draft"` = 前台隐藏但数据保留

`draft` 是**软删除**，完全可逆（再翻回 `active`）。**不要用 `DELETE`** 除非你确认要永久删——商品、variants、CDN 上图片**全部抹掉、无回收站**。

**三步**：

1. **分页列商品**（Shopline 是 1-indexed `page` + `limit` ≤ 250）：

   ```
   GET /admin/openapi/{ver}/products/products.json?limit=250&page=1
   GET /admin/openapi/{ver}/products/products.json?limit=250&page=2
   ...
   ```

   `products: []` 或 `len(items) < limit` 时停。

2. **逐个翻 status**：

   ```http
   PUT /admin/openapi/{ver}/products/{id}.json
   Authorization: Bearer <token>
   Content-Type: application/json

   {"product": {"status": "draft"}}
   ```

   返回 200 + 完整 product。partial-update 语义，其他字段不动。

3. **验**：重新列一遍按 status 计数。

**Python 完整食谱**（无第三方依赖）：

```python
import json, time, urllib.request, ssl
TOKEN, SHOP, VER = "<jwt>", "<handle>.myshopline.com", "v20240601"
base = f"https://{SHOP}/admin/openapi/{VER}"
ctx, hdr = ssl.create_default_context(), {"Authorization": f"Bearer {TOKEN}"}

def req(method, path, body=None):
    r = urllib.request.Request(f"{base}/{path}", method=method,
        headers={**hdr, "Content-Type": "application/json"} if body else hdr,
        data=json.dumps(body).encode() if body else None)
    with urllib.request.urlopen(r, timeout=30, context=ctx) as resp:
        return json.loads(resp.read())

# 1. paginate
all_products, page = [], 1
while True:
    items = req("GET", f"products/products.json?limit=250&page={page}").get("products") or []
    if not items: break
    all_products += items
    if len(items) < 250: break
    page += 1

# 2. flip every active product
to_flip = [p for p in all_products if p.get("status") == "active"]
print(f"flipping {len(to_flip)} of {len(all_products)} to draft")
for p in to_flip:
    req("PUT", f"products/{p['id']}.json", {"product": {"status": "draft"}})
    time.sleep(0.1)  # 10 req/s,远低于 ~20 req/s 上限

# 3. verify
again = req("GET", "products/products.json?limit=250").get("products") or []
print({s: sum(1 for p in again if p.get("status") == s)
       for s in {p.get("status") for p in again}})
```

**反向**完全对称：把 `"draft"` 换成 `"active"`，filter 换成 `status == "draft"`。

**为什么不用 DELETE？** `DELETE /admin/openapi/{ver}/products/{id}.json`（单段）确实有效，但**永久**删除商品 + variants + `img-va.myshopline.com` 上的图。**没有回收站、不能恢复**。"临时下架" 永远用 status flip，**不要** DELETE。

**Rate limit 实测**：7 个串行 PUT 在 ~10 req/s 全过、无 429。文档上限 ~20 req/s/token。几百 product 时 sleep ~50ms 或加 429 retry。

---

## 不存在的 endpoint（别浪费时间找）

Shopline 的 OpenAPI surface **比 Shopify 窄**。下面这些 path 都试过 `v20240601` 一律返 404 `{"errors":"url not found"}`：

- `shop/shop.json`、`shop.json`、`shops/shops.json` —— **没有 shop info endpoint**。不存在 Shopify 那种 `/admin/api/{ver}/shop.json`。API 拿不到 `email` / `shop_owner` / `myshopify_domain` / plan / currency / country code。
- `merchant/merchant.json`、`account/account.json`、`seller/seller.json`、`sellers/sellers.json` —— 也没有 seller-account endpoint。
- `store/store.json` —— 返回**不同**的错误（`"script tag data not found:store"`），说明 `/store/...` 实际是 script_tags resource group 在找名叫 "store" 的项。总之不是 shop-info。

**绕开**：本地 decode Custom App JWT，payload 里有 `sellerId` / `storeId` / `appKey` / `exp` —— **能从程序拿到的唯一店铺身份**。其他（登录 email / 店铺显示名 / 货币设置）只能 admin UI 看。

**确认存在**的非 products/files endpoint：

- `GET /admin/openapi/{ver}/storefront_access_tokens.json` —— 列店面 API token 及其 scopes，用于审计已经放出过哪些匿名前台访问。

---

## 新店 / 无主题店 storefront 返 HTTP 436

刚建的店 `https://{handle}.myshopline.com/products/{handle}` 经常返回 **HTTP 436**（非标 status code）。商品**确实**创建了、在 admin 里可见，但 storefront 渲染被两个 gate 拦：

1. **主题已安装并发布**（admin → 在线商店 → 主题 → 选主题 → 发布）
2. **店铺已上线**（出 "未上线" / draft 模式）

**不影响 API**。API 创建的商品会在主题发布后自动出现在前台。**别在 API 侧花时间 debug 436**。

---

## 错误信息偶尔泄漏后端细节

实测见过 500 直接返 `MySQL Error 1406 (22001): Data too long for column 'original_url' at row 1`。**双刃**：

- 有用 —— 推断出后端 schema（如 `original_source` 是定长 VARCHAR，进一步排除 base64 data URL 可行性）
- 安全担忧 —— Shopline 不总是清洗错误信息

**你的代码里**别依赖 parse 这些 message，将来版本可能会清掉。

---

## 推荐 scopes 配置

`ed-shopline-theme-rules §11.1` 给 Claude Code Helper 应用建议"全勾"——对日常开发是对的（避免缺 scope 反复返工）。

**生产集成想最小化 scope** 时按用例配：

| 用例 | 必需 scopes |
|---|---|
| 产品镜像 / 同步 | `read_products`, `write_products`；可选 `read_files` `write_files`（单独 `/files` 上传时） |
| 订单 webhook 处理 | `read_orders`, `write_orders` |
| 库存/价格批量调整 | `read_products`, `write_products`, `read_inventory`, `write_inventory` |
| 客户数据导出 | `read_customers` |

---

## Shopify ↔ Shopline 速查（心智切换）

| 操作 | Shopify | Shopline |
|---|---|---|
| Auth | OAuth required（post-2026）`shpca_*` token、`X-Shopify-Access-Token` header | Custom App = JWT、`Authorization: Bearer ...`、3 年 |
| List products | `GET /admin/api/{ver}/products.json`（REST）或 `products`（GraphQL） | `GET /admin/openapi/{ver}/products/products.json` |
| Create product | `productSet` GraphQL，必带 `productOptions` | `POST /products/products.json` 带 `{"product":{...}}` |
| Image upload | `stagedUploadsCreate` → POST GCS → `productSet.files[].originalSource` | `images: [{src: "https://..."}]` inline，Shopline 自己抓 |
| Publish | `publishablePublish(input: [{publicationId: "gid://shopify/Publication/..."}])` | `status: "active"` 在 create payload 里 |
| 创建后是否前台可见 | 默认 unpublished | 默认 `draft`，要 `status: "active"` |
| Variant options | 最多 3（option1..option3） | 最多 5（option1..option5） |
| ID 格式 | `gid://shopify/Product/1234567` | 数字串 `1607514548...` |
| tags 输入 | comma-string 或 array 都行 | array required（string 报错） |
| tags 输出 | array | comma-string |
| URL 版本段 | `/admin/api/{ver}/...` | `/admin/openapi/{ver}/...`（注意 `openapi` 段） |

---

## Rate Limits

实测 ~20 req/s/token，持续 refill。加基础 429 retry。**没有** Shopify 那种 points bucket 复杂模型。

---

## 验证版本 / 日期

上述所有发现以 `v20240601` API 在 `*.myshopline.com` Custom App 上验证于 **2026-05**。Shopline 季度推新版本——升级版本号时回看这份 skill 确认坑还在不在。
