# KollGuard Extension for Gemini CLI

Connect **Gemini CLI** directly to your **KollGuard** workspace to inspect security posture, open findings, compliance gaps, recent scans, and issues without leaving your terminal.

## Install
```bash
gemini extensions install https://github.com/Kolltiech/kollguard-gemini-extension
```

## Authentication
Sign in with your KollGuard account via OAuth 2.1 (`mcp:read` read-only scope) when prompted on first use. Nothing in this extension can modify workspace data, send messages, or trigger write actions.

## Example Prompts
- `"What are my open critical findings in KollGuard?"`
- `"Which SOC 2 gaps are largest right now?"`
- `"Summarize last week's security scans."`

## Links
- Website: https://kollguard.com
- Documentation: https://kollguard.com/docs/
- Privacy Policy: https://kollguard.com/privacy/
- Support: hello@kollguard.com
