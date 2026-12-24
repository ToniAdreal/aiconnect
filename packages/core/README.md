# @tensorpass/aiconnect

The core of AI Connect. Through the AI Wallet browser extension or the TensorPass app for iPhone and
Android, it runs a site's AI chat, a search bar that answers or an AI mode on each visitor's own
ChatGPT, Claude, Gemini or OpenRouter account, so the site pays for no model and holds no provider key.
The visitor connects once, and the site's tools run in the page, where the visitor approves each call.

```bash
npm install @tensorpass/aiconnect
```

Every site needs its TensorPass site key, which turns on the free answers, Sign in with TensorPass,
the verified account and analytics. Create the site in the
[TensorPass dashboard](https://tensorpass.app/dashboard), then pass the key it gives you:

```ts
import { AiConnect } from '@tensorpass/aiconnect';

const client = new AiConnect({ siteKey: 'tpk_...' });
```

An admin panel or a back office passes `freeAnswers: false`, since its questions carry the site's own
data. Its visitors bring their own account, and the site's tools still run.

The package also holds the guards (`@tensorpass/aiconnect/guards`), tool approval with its modes Ask
and Allow (`@tensorpass/aiconnect/approval`), the tools a site reads from its own MCP server
(`@tensorpass/aiconnect/mcp`), the approval token a site's server signs and checks
(`@tensorpass/aiconnect/approval-token`), the policy, checking and reading of files a visitor attaches
(`@tensorpass/aiconnect/attachments`), the answer callback (`@tensorpass/aiconnect/callback`) and the
connection to a local model (`@tensorpass/aiconnect/local-connection`).

Docs: https://tensorpass.app/docs. JavaScript quickstart: https://tensorpass.app/docs/quickstart/javascript.

Apache License 2.0. The names AI Connect, AI Wallet and TensorPass and the TensorPass mark are not licensed.
