# Ollama Studio — AI Script Builder

This replaces the Chess AI Coach website with a mobile-first script builder that connects to an Ollama server.

## Important iPhone limitation
This is an iPhone-friendly browser client. **It does not run Ollama on iOS.** Ollama must run on a supported computer or server reachable from your iPhone.

## Connect safely
1. Install Ollama on a supported computer/server and start it.
2. Pull a coding model suitable for that host, for example `ollama pull qwen2.5-coder:7b`.
3. For iPhone access, put the server behind a private authenticated HTTPS gateway or VPN.
4. Configure that gateway to forward Ollama API routes and allow this site's origin through CORS.
5. Open the site, choose Connection settings, enter the HTTPS base URL, test, and save.

**Never expose an unauthenticated Ollama API directly to the public internet.** The standard Ollama API does not provide user authentication by itself. Do not store secrets in this client.

## Features
- Project/script generation, debugging, explanation, tests, defensive code review
- Model discovery via `/api/tags`; generation via `/api/chat`
- Responsive mobile UI, browser-local history, copy and Markdown export
- Request timeout and connection diagnostics
- Safe prompt policy; no code execution or unrestricted shell access

## Test
Requires Node.js 20+:
```sh
npm test
npm run check
```

## Deployment
GitHub Pages can host this static client; it does not host Ollama or your model. Enable Pages in repository Settings if the workflow does not automatically activate.

## Security boundaries
Generated code is untrusted and is never executed by this site. Review output before use. Browser-local history is not a secure vault. A prompt policy is not a security boundary; use server-side authentication, access control, rate limits, HTTPS, and human review.