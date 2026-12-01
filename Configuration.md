# ⚙️ Configuration

`new Chatbot(config)` takes a `ChatbotConfig`. The provider name selects the client. Leave `model` unset to use the default for that provider.

```typescript
const chatbot = new Chatbot({
  provider: 'anthropic',
  apiKey: process.env.ANTHROPIC_API_KEY,
  model: 'claude-haiku-4-5',
});
```

`ConfigurationValidator` checks the config before a request is sent. Invalid provider settings throw from that validator rather than from a missing `ValidationException` type.

See [AI Models](AI-Models) for the default name of each provider.
