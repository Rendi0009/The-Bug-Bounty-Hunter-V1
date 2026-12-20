# n8n — workflow automation (reference adaptation)

Source: https://github.com/n8n-io/n8n (vetted text-only 14 Dec 2026, README/LICENSE/SECURITY + repo metadata; not installed, no code run).
Repo at vet time: ~214k stars, actively pushed, default branch `master`, ~1 GB repo.

## What it is
Fair-code platform for AI agents + workflow automation: visual node canvas + custom JS/Python code nodes, 1500+ integrations (README claim), 9000+ templates, self-hosted or n8n Cloud. Model-flexible (OpenAI/Anthropic/Google/open-source), human-approval steps, observability/audit (enterprise tiers).

## License — read before use
- NOT OSI open source. Sustainable Use License: use/modify only for own internal business purposes or non-commercial/personal use; redistribution only free + non-commercial.
- Files with `.ee.` in name/dir require a paid n8n Enterprise License.
- Personal self-hosting for own automation fits the free lane; selling/hosting it for others does not.

## Install paths (do NOT run without explicit user instruction)
- Official quick start is `curl -fsSL https://get.n8n.io | sh` (needs Docker) — curl|sh, never run blind; read the script first or use the manual Docker route.
- Manual: `docker volume create n8n_data` + `docker run -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`, editor at http://localhost:5678.
- n8n Cloud is paid — outside free-only rule; self-host is the free path.

## Security guardrails (the important part)
- n8n stores credentials for every connected service in its DB (encrypted with N8N_ENCRYPTION_KEY). Treat the instance like a password vault: strong owner password, 2FA, back up the encryption key separately, never commit workflow exports containing credentials, never share the DB/volume.
- Code nodes (JS/Python) and Execute Command = remote code execution by design for anyone who can edit workflows. Restrict who can create/edit workflows; treat workflow-import from strangers/templates as untrusted code — read every node before activating, especially Code/HTTP/Execute nodes.
- Community nodes are third-party npm packages running with full instance privileges — supply-chain risk. Prefer built-in nodes; vet community node source before installing.
- Webhook triggers expose public endpoints if the instance is internet-facing: keep bound to localhost/LAN or behind auth/reverse proxy, use webhook authentication, never expose the editor publicly without hardening (this class of tool is a known target for credential theft).
- AI/agent nodes can call tools autonomously — put human-approval steps before sends/payments/deletes, cap iterations, and scope API keys per workflow with least privilege.
- Keep updated: n8n has a Vulnerability Disclosure Program (SECURITY.md); automation platforms get critical auth/RCE CVEs, so patch promptly and don't run old versions exposed.

## Fit for our work
- Good candidate later for: scheduled digests/notifications, webhook glue between own services, content pipeline steps (fetch → transform → draft), watch-and-notify jobs — with approval gates before anything outbound.
- Bug bounty: manual-only guardrail still applies. Do NOT point n8n workflows at bounty targets for automated probing/scanning unless the program explicitly allows automation. Fine for own-account bookkeeping/notifications.
- Free-only: self-host only; no cloud plan, no enterprise features, no paid model APIs without explicit approval.
- Before any install: explicit user instruction, decide host (VM vs elsewhere), bind address, credential storage, and backup plan first.
