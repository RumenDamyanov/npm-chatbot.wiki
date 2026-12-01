# 🧠 AI Models

These names are used when the config omits `model`.

| Provider | Default |
| --- | --- |
| OpenAI | `gpt-5.4-mini` |
| Anthropic | `claude-sonnet-5` |
| Google | `gemini-3.8-flash` |
| Meta | `llama-3.3-70b-instruct` |
| xAI | `grok-4.6` |
| DeepSeek | `deepseek-chat` |
| Ollama | `llama3.3` |

Older ids still work when you set them yourself. The package does not retire a model id unless that provider's client rejects it.

xAI requests go to `https://api.x.ai/v1`, not `api.xai.com`.
