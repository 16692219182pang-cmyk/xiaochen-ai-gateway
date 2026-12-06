# 小辰 AI 中转站 · GPT-6 全系列旗舰（OpenAI 兼容）

> **站点**：[小辰 AI 中转站](https://api.208314.xyz)（XiaoChen AI Gateway）— https://api.208314.xyz
> **主打**：**GPT-6 全系列旗舰模型**，满血原生、**不降智**（非阉割 / 非量化 / 非降级版本）。
> **接入**：OpenAI 兼容接口，Base URL `https://api.208314.xyz/v1`。

## Highlights

- **GPT-6 全系列旗舰模型**齐全
- **不降智**：原生满血，非阉割 / 量化版本
- **OpenAI 兼容**：Base URL `https://api.208314.xyz/v1`，改一行即可接入
- **邮箱注册 + 邮箱验证**，无邀请码，自助建 Key
- 稳定性与性价比持续优化

## 快速接入

### Base URL

```
https://api.208314.xyz/v1
```

### cURL

```bash
curl https://api.208314.xyz/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{
    "model": "gpt-6",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

### OpenAI Python SDK

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY",
    base_url="https://api.208314.xyz/v1",
)

resp = client.chat.completions.create(
    model="gpt-6",
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

### OpenAI Node SDK

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.API_KEY,
  baseURL: "https://api.208314.xyz/v1",
});

const resp = await client.chat.completions.create({
  model: "gpt-6",
  messages: [{ role: "user", content: "Hello" }],
});
console.log(resp.choices[0].message.content);
```

### 客户端

OpenAI 兼容协议，Claude Code、Cursor、Cherry Studio 等常见客户端与各类 SDK 只需把 Base URL 指向 `https://api.208314.xyz/v1`。

## 文档与入口

- 官网：https://api.208314.xyz
- 接入文档：https://api.208314.xyz/api-quickstart.html
- 模型广场：https://api.208314.xyz/model-plaza

## 注册

邮箱注册 + 邮箱验证，**无邀请码**，Key 在控制台自助创建。

## 联系

微信 / QQ：**3043826886**

## 运营方披露

本站点由本人运营（operator / affiliated）。本仓库为站点说明页，不含任何 API Key 或凭据。

---

**Tags**: GPT-6, OpenAI-compatible, AI gateway, LLM API, 中转站, 大模型, API
