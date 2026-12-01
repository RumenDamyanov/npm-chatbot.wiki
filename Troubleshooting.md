# 🩺 Troubleshooting

## The request never returns

A live call to a host that does not connect will wait on the HTTP client. Tests must use a mock. The xAI host is `api.x.ai`.

## A provider SDK is missing

Install the peer dependency for that provider. OpenAI, xAI, DeepSeek, Meta, and Ollama use the `openai` package. Anthropic uses `@anthropic-ai/sdk`. Google uses `@google/generative-ai`.

## Node.js is too old

Use 22.23.4+, 24.22.1+, or 26.12.1+. Node.js 18 and 20 are not supported.

## The model name is rejected

Set `model` to an id that provider still accepts, or omit it and use the default on [AI Models](AI-Models).
