# Gemini API 反向代理 - Cloudflare Worker

一个用于在中国大陆访问 Google Gemini API 的 Cloudflare Worker 反向代理。

## 功能特性

- ✅ 完整代理 Gemini API 所有端点
- ✅ 支持流式响应 (Server-Sent Events)
- ✅ 支持所有 HTTP 方法 (GET, POST, PUT, DELETE 等)
- ✅ 自动处理 CORS 跨域请求
- ✅ 保留原始请求头和响应头
- ✅ 错误处理和友好的错误信息

## 部署步骤

### 1. 安装依赖

```bash
npm install
```

### 2. 登录 Cloudflare

```bash
npx wrangler login
```

### 3. 部署 Worker

```bash
npm run deploy
```

### 4. 配置自定义域名

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 进入 **Workers & Pages**
3. 找到刚刚部署的 `gem_eth` Worker
4. 点击 **Settings** → **Triggers**
5. 在 **Custom Domains** 部分添加你的域名，例如：`gemini-api.your-domain.com`

> **注意**：你的域名必须已经托管在 Cloudflare DNS 上。

## 使用方法

部署并配置域名后，将 Gemini API 的请求地址替换为你的代理地址即可。

### 原始请求地址

```
https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=YOUR_API_KEY
```

### 代理后的地址

```
https://gemini-api.your-domain.com/v1beta/models/gemini-pro:generateContent?key=YOUR_API_KEY
```

### 代码示例

#### Python

```python
import requests

# 使用你的代理域名
PROXY_URL = "https://gemini-api.your-domain.com"
API_KEY = "YOUR_API_KEY"

response = requests.post(
    f"{PROXY_URL}/v1beta/models/gemini-pro:generateContent",
    params={"key": API_KEY},
    json={
        "contents": [{
            "parts": [{"text": "Hello, how are you?"}]
        }]
    }
)

print(response.json())
```

#### JavaScript/Node.js

```javascript
const PROXY_URL = "https://gemini-api.your-domain.com";
const API_KEY = "YOUR_API_KEY";

const response = await fetch(
  `${PROXY_URL}/v1beta/models/gemini-pro:generateContent?key=${API_KEY}`,
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      contents: [{
        parts: [{ text: "Hello, how are you?" }]
      }]
    }),
  }
);

const data = await response.json();
console.log(data);
```

#### cURL

```bash
curl -X POST "https://gemini-api.your-domain.com/v1beta/models/gemini-pro:generateContent?key=YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [{
      "parts": [{"text": "Hello, how are you?"}]
    }]
  }'
```

### 流式响应示例

```javascript
const PROXY_URL = "https://gemini-api.your-domain.com";
const API_KEY = "YOUR_API_KEY";

const response = await fetch(
  `${PROXY_URL}/v1beta/models/gemini-pro:streamGenerateContent?key=${API_KEY}`,
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      contents: [{
        parts: [{ text: "Write a short story" }]
      }]
    }),
  }
);

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  console.log(decoder.decode(value));
}
```

## 本地开发

```bash
# 启动本地开发服务器
npm run dev

# 查看实时日志
npm run tail
```

## 常见问题

### Q: 为什么需要自定义域名？

A: Cloudflare Workers 的默认域名 `*.workers.dev` 在中国大陆可能无法访问。使用自定义域名可以确保正常访问。

### Q: 如何确保我的域名能在中国大陆访问？

A: 确保你的域名：
1. 已托管在 Cloudflare DNS
2. 开启了 Cloudflare 代理（橙色云朵图标）
3. 没有被 ICP 备案问题影响（建议使用 .com 等国际域名）

### Q: 流式响应不工作怎么办？

A: 确保你的请求路径包含 `streamGenerateContent`，代理会自动检测并处理流式响应。

## 许可证

MIT License
