# apipudding API Reference

## Endpoint

```
POST https://new.apipudding.com/v1/messages
```

## Headers

```
Authorization: Bearer <API_KEY>
Content-Type: application/json
```

## Request Body

```json
{
  "model": "[官逆C]Nano banana pro(大香蕉)",
  "max_tokens": 4096,
  "messages": [
    {
      "role": "user",
      "content": "your prompt here"
    }
  ]
}
```

## Response Format

```json
{
  "id": "chatcmpl-xxx",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "![image](data:image/png;base64,BASE64_DATA_HERE)"
    }
  ],
  "stop_reason": "end_turn",
  "model": "gemini-3-pro-image-preview",
  "usage": {
    "input_tokens": 1,
    "output_tokens": 243
  }
}
```

The image is always in `content[0].text` as a markdown image with base64-encoded PNG.

## Rate Limits

Check `X-RateLimit-*` response headers for remaining quota.

## Model Tiers

- **C models** (`[官逆C]`): Standard credit cost
- **E models** (`[官逆E]`): E-tier credit pricing
- **-2k / -4k** suffix: Higher resolution variants

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Empty text response | Prompt too vague | Add specific visual descriptions |
| 401 error | Invalid API key | Verify key starts with `sk-` |
| 422 error | Content policy violation | Remove restricted terms |
| Very small image | `max_tokens` too low | Increase to 4096+ |
| Slow response | Complex prompt | Simplify or use smaller model |
