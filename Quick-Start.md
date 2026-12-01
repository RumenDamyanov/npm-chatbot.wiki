# ⚡ Quick Start

```typescript
import { Chatbot } from '@rumenx/chatbot';

const chatbot = new Chatbot({
  provider: 'openai',
  apiKey: process.env.OPENAI_API_KEY,
});

const reply = await chatbot.chat('Hello');
console.log(reply.content);
```

Pass `model` only when you do not want the provider default. Those defaults are listed on [AI Models](AI-Models).

The long provider samples live in the repository `examples/` directory and on [Examples](Examples).
