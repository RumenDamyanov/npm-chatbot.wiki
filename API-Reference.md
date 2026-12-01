# 📚 API

The public entry is `@rumenx/chatbot`.

| Export | Role |
| --- | --- |
| `Chatbot` | Sends a message and can stream a reply |
| `ConfigurationValidator` | Checks provider config |
| `ErrorHandler` | Normalizes provider failures |
| `MessageFilterMiddleware` | Local message filter |
| `ContentModerationService` | Moderation helper |
| `VERSION` | Package version string |

Construct `Chatbot` with a config object. It is not constructed with a model class the way the PHP package is.

```typescript
import { Chatbot } from '@rumenx/chatbot';

const chatbot = new Chatbot({
  provider: 'openai',
  apiKey: process.env.OPENAI_API_KEY,
});
```
