# 📡 Streaming

Streaming is available for the remote providers. Read the chunks from the chatbot stream API instead of waiting for the full string.

```typescript
for await (const chunk of chatbot.chatStream('Explain sitemaps briefly')) {
  if (chunk.type === 'content') {
    process.stdout.write(chunk.content);
  }
}
```

If a provider call fails, the error is raised from the stream. Do not point tests at the live API. Inject a mock client the way the package tests do.

The repository sample is `examples/streaming-example.ts`.
