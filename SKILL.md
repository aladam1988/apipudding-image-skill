---
name: apipudding-image
description: Generate images via apipudding API (Nano Banana models). Use when asked to create infographics, charts, information graphics, diagrams, or any visual content. Supports a wide range of visual styles from cartoon to realistic. Trigger phrases: "generate image", "create infographic", "make a chart", "draw a diagram", "generate a picture", "信息图", "生成图片", "画一个", "帮我画".
metadata:
  version: "1.0"
---

# apipudding-image

Generate images using apipudding.com's Nano Banana models via their REST API.

## Configuration

Set these environment variables (or ask user for values):

```bash
APIPUDDING_API_KEY=sk-xxxx   # Required - user's API key
APIPUDDING_API_URL=https://new.apipudding.com/v1  # Optional, default shown
```

**Ask the user for their API key if not set.**

## API Usage

```bash
curl -s -X POST "$APIPUDDING_API_URL/messages" \
  -H "Authorization: Bearer $APIPUDDING_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "[官逆C]Nano banana pro(大香蕉)",
    "max_tokens": 4096,
    "messages": [{"role": "user", "content": "YOUR PROMPT HERE"}]
  }'
```

## Available Models

| Model ID | Description |
|---|---|
| `[官逆C]Nano banana pro(大香蕉)` | Best quality, recommended for infographics |
| `[官逆C]Nano banana pro-2k` | 2K quality |
| `[官逆C]Nano banana pro-4k` | 4K high quality |
| `[官逆C]Nano banana 2` | Standard |
| `[官逆C]Nano banana(小香蕉)` | Fast, good for drafts |
| `[官逆E]Nano banana pro` | Alternative (E-tier credits) |
| `[官逆E]Nano banana pro-4k` | High quality (E-tier credits) |

**Default model**: `[官逆C]Nano banana pro(大香蕉)`

## Response Parsing

The API returns a JSON response. The image is embedded as base64 in a text block:

```bash
# Extract and save the generated image
node -e "
const chunks = [];
process.stdin.on('data', d => chunks.push(d));
process.stdin.on('end', () => {
  const data = JSON.parse(Buffer.concat(chunks).toString());
  const text = data.content.find(c => c.type === 'text');
  if (!text) { console.error('No text content found'); process.exit(1); }
  const match = text.text.match(/data:image\/png;base64,([A-Za-z0-9+\/=]+)/);
  if (!match) { console.error('No base64 image found'); process.exit(1); }
  require('fs').writeFileSync('/Users/mac/Desktop/apipudding_output.png', Buffer.from(match[1], 'base64'));
  console.log('Image saved!');
});
"
```

Full example (save to user's Desktop):

```bash
PROMPT="a clean modern infographic showing global smartphone market share 2024 with pie chart, percentage labels, company logos represented by icons, professional blue and white color scheme, landscape layout"

RESPONSE=$(curl -s -X POST "$APIPUDDING_API_URL/messages" \
  -H "Authorization: Bearer $APIPUDDING_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"model\": \"[官逆C]Nano banana pro(大香蕉)\", \"max_tokens\": 4096, \"messages\": [{\"role\": \"user\", \"content\": \"$PROMPT\"}]}")

echo "$RESPONSE" | node -e "
const chunks = [];
process.stdin.on('data', d => chunks.push(d));
process.stdin.on('end', () => {
  const data = JSON.parse(Buffer.concat(chunks).toString());
  const text = data.content.find(c => c.type === 'text');
  if (!text) { console.error('No text content found'); return; }
  const match = text.text.match(/data:image\/png;base64,([A-Za-z0-9+\/=]+)/);
  if (!match) { console.error('No base64 image found'); return; }
  require('fs').writeFileSync('/Users/mac/Desktop/apipudding_output.png', Buffer.from(match[1], 'base64'));
  console.log('Image saved to /Users/mac/Desktop/apipudding_output.png');
});
"
```

## Infographic Prompt Tips

For best results, include these elements in your prompt:

1. **Type**: "infographic", "chart", "diagram", "poster", etc.
2. **Content**: specific data, labels, text to include
3. **Style**: "modern", "minimalist", "corporate", "playful", "cartoon"
4. **Colors**: specific palette or "blue and white" etc.
5. **Layout**: "landscape", "portrait", "square"
6. **Format details**: "with labels", "numbered steps", "icons for each item"

### Example Infographic Prompts

**Process/Steps infographic:**
```
a clean infographic showing 5 steps of how photosynthesis works,
numbered circles with icons for each step,
light → water absorption → root uptake → leaf conversion → oxygen release,
modern scientific style, green and blue color palette, landscape layout
```

**Comparison infographic:**
```
a side-by-side comparison infographic: working from home vs office,
two columns with icons, pros and cons list for each,
professional corporate style, blue and orange color coding,
landscape A4 layout
```

**Data/Statistics infographic:**
```
modern infographic showing world population data by continent,
bar chart with labeled values, pie chart inset,
flags and icons for each continent,
clean white background with blue accent colors, landscape format
```

**Timeline infographic:**
```
horizontal timeline infographic showing 8 major historical inventions,
dates below each milestone, illustrated icons above,
classic blue and cream color scheme, vintage style, wide format
```

**List infographic:**
```
vertical infographic listing 10 tips for better sleep hygiene,
numbered list with moon/sleep icons, calming purple and dark blue colors,
clean modern design, portrait orientation
```

## Save Location

Always save to the user's Desktop:
```
/Users/mac/Desktop/apipudding_output.png
```

Use a descriptive filename when the user specifies one (e.g., `climate_change.png`, `quarterly_report.png`).

## Error Handling

- **401 Unauthorized**: Check API key is valid
- **422 Unprocessable Entity**: Check prompt content, may violate policy
- **Timeout**: Increase `max_tokens` or simplify prompt
- **No base64 found**: The model may have returned text-only response — try adjusting the prompt to be more visual/image-focused

## Models List (for reference)

To list all available models:
```bash
curl -s "$APIPUDDING_API_URL/models" \
  -H "Authorization: Bearer $APIPUDDING_API_KEY"
```
