---
name: apipudding-image
description: Generate images via apipudding API (Nano Banana models). Use when asked to create infographics, charts, information graphics, diagrams, or any visual content. Supports a wide range of visual styles from cartoon to realistic. Trigger phrases: "generate image", "create infographic", "make a chart", "draw a diagram", "generate a picture", "信息图", "生成图片", "画一个", "帮我画".
metadata:
  version: "1.1"
---

# apipudding-image

Generate images using apipudding.com's Nano Banana models via their REST API.

## Configuration

```bash
APIPUDDING_API_KEY=sk-xxxx   # Required
APIPUDDING_API_URL=https://new.apipudding.com/v1
```

## Image Size & Aspect Ratio

**默认比例：竖版 9:16**（手机屏幕比例，适合微信公众号）

如需其他比例：
- 横版风景比例：`16:9`
- 方版：`1:1`

在 prompt 中指定，如：`vertical infographic, 9:16 portrait layout`

## API 调用（防重复扣费）

### ⚠️ 重要：避免重复扣费

当 API 超时时（curl 返回 exit code 28/35/56），**服务器可能已经在处理**，此时立即重试会导致重复扣费。

**正确做法：**
1. 超时后等待 **至少 30 秒** 再重试
2. 连续超时不要连续重试超过 2 次
3. 每次生成间隔至少 10 秒

### 标准调用流程

```bash
# 1. 设置变量
API_KEY="sk-tJJ1dnARh2GtQFmZmA9s5dAI9VqwIX8Cz3rlv8TqFeuWVfvY"
API_URL="https://new.apipudding.com/v1"

# 2. 生成图片（600秒超时）
curl -s --max-time 600 -X POST "$API_URL/messages" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "[官逆C]Nano banana pro(大香蕉)",
    "max_tokens": 8192,
    "messages": [{"role": "user", "content": "YOUR PROMPT"}]
  }' > /tmp/image_response.json

# 3. 检查是否成功
if [ $? -eq 0 ] && [ -s /tmp/image_response.json ]; then
  echo "SUCCESS"
else
  echo "FAILED - wait 30s before retry"
  sleep 30
fi
```

### 超时处理

```bash
# 超时退出码：28 (curl timeout), 35 (SSL error), 56 (recv error)
# 这些都可能是服务器已经在处理，请求已扣费

# 不要立即重试！
sleep 30

# 重试时使用不同的保存文件名，避免覆盖未处理完的响应
```

## 解析返回图片

```python
import re, base64, json

with open('/tmp/image_response.json') as f:
    data = json.load(f)

text = data['content'][0]['text']
match = re.search(r'data:image/(\w+);base64,([A-Za-z0-9+/=]+)', text)
if match:
    img_data = base64.b64decode(match.group(2))
    with open('/tmp/output.png', 'wb') as f:
        f.write(img_data)
    print(f'Saved: {len(img_data)} bytes')
```

## 上传到图床

```bash
curl -s -X POST "https://imageproxy.zhongzhuan.chat/api/upload" \
  -F "file=@/tmp/output.png"
```

## Prompt 模板

```
draw a [类型] card: title [标题], subtitle [副标题], hand-drawn illustration style, minimalist design, 9:16 portrait layout, Chinese content
```

### 示例

**知识卡片：**
```
draw a knowledge card: title 知识变现四步法, subtitle 做事→记录→分享→变现, hand-drawn illustration style, minimalist design, 9:16 portrait layout, Chinese content
```

**信息图：**
```
vertical infographic, 9:16 portrait layout, modern minimalist design, hand-drawn style, Chinese text, clean white background with accent colors
```

## 可用模型

| 模型 | 质量 | 推荐用途 |
|------|------|---------|
| `[官逆C]Nano banana pro(大香蕉)` | 最佳 | 知识卡片、信息图 |
| `[官逆C]Nano banana pro-2k` | 2K | 高清需求 |
| `[官逆C]Nano banana pro-4k` | 4K | 最高质量 |
| `[官逆C]Nano banana(小香蕉)` | 标准 | 快速草稿 |

## 错误处理

| 错误 | 原因 | 处理 |
|------|------|------|
| 401 | API key 无效 | 检查 key |
| 403 | 余额不足 | 充值 |
| 420/429 | 限流 | 等待后重试 |
| 520 | 服务器错误 | 等待 30s 重试 |
| 超时 (28/35/56) | 处理中 | **等待 30s**，不要立即重试 |

## 保存位置

- 临时文件：`/tmp/apipudding_*.png`
- 上传后返回图床 URL
