# 🛡️ Security

Two pieces ship with the package:

- `MessageFilterMiddleware` filters profanity, aggression, and links before a message is sent.
- `ContentModerationService` can call the OpenAI moderation API and apply local rules.

Both are optional. A chatbot without them still sends the message you pass to `chat()`.

```typescript
import { MessageFilterMiddleware } from '@rumenx/chatbot';

const filter = new MessageFilterMiddleware();
```

See `examples/message-filter-example.ts` and `examples/content-moderation-example.ts`.
