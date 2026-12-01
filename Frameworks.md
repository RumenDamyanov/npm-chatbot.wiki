# 🧩 Frameworks

The package does not ship a framework plugin. Use it from a route or a server action.

## 🚂 Express

```typescript
import express from 'express';
import { Chatbot } from '@rumenx/chatbot';

const chatbot = new Chatbot({
  provider: 'openai',
  apiKey: process.env.OPENAI_API_KEY,
});

const app = express();
app.use(express.json());

app.post('/chat', async (req, res) => {
  const reply = await chatbot.chat(String(req.body.message ?? ''));
  res.json({ reply });
});
```

A React sample is in the repository README under "Using with React". The component calls your own HTTP route. It does not import a provider key into the browser unless you choose to.
