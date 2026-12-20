---
name: free-deploy-sites-reference
description: Free-tier static/site deployment options (Cloudflare Pages, Vercel, Render, Netlify) and their limits. Reference for publishing user sites.
---
# Free deploy reference
Cloudflare Pages: static, generous bandwidth, custom domain. Vercel: Next.js friendly, hobby limits, commercial use restricted on free. Netlify: static + forms/functions credits. Render: web services sleep on free, slow cold start.
Workflow: build locally, check output size/env vars, deploy preview first, verify live URL, set custom domain only with user decision. Guardrails: never put secrets in client code/repo, no paid plan/card without explicit user decision, check current free limits live before promising (they change).
