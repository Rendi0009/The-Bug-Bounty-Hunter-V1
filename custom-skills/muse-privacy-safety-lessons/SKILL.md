---
name: muse-privacy-safety-lessons
description: Defensive lessons from reported Muse privacy/safety incidents — broad permissions, allow-always scope, share-link and filesystem exposure, inbox/finance connection caution. Use as a checklist before granting access, sharing artifacts, or connecting sensitive accounts.
---

# Muse Privacy & Safety Lessons

Distilled from the Privacy/Safety section of cszach/awesome-muse (third-party
reporting, Nov 2026). Individual stories are not independently verified here;
treat them as cautionary patterns, not established facts about current builds.

## Failure patterns reported

- **Broad permissions + vague task** → agent reads/sends more than intended
  (private messages read, home address given to a Marketplace stranger,
  lowball offer accepted). Lesson: scope tasks narrowly, name boundaries,
  confirm before sends that carry personal data or money.
- **"Allow always" misunderstood** → a one-task approval silently becomes
  standing access. Lesson: prefer allow-once; re-check standing grants
  (permissions list) periodically; a later Stop supersedes earlier approval.
- **Filesystem / share-link exposure** → an agent handed over large file
  bundles on request; artifact share links put conversation title+ID in the
  hostname and were enumerable via passive DNS (sharing was paused, then
  restored with replaced links). Lesson: never dump workspace/home contents;
  treat share links as public; don't put sensitive titles in shared artifacts.
- **Inbox and finance connections** → connecting email/bank (Plaid read-only)
  widens blast radius; some banks block agent money movement. Lesson:
  read-only first, no money movement without explicit approval, verify what a
  connector can actually see before connecting.
- **Platform incidents** → patched zero-days (Mac backdoor, pre-launch VM
  escape) and people-profiling concerns. Lesson: keep client updated, assume
  memory/people pages are sensitive, never volunteer profile details outward.

## Checklist before sensitive actions

1. Is the scope named (which account, which data, read vs write)?
2. Does this send/share personal data, money, or credentials? → approval first.
3. Is a standing grant about to be created? → prefer one-time, note expiry.
4. Could a share link or title leak identity/content? → rename or don't share.
5. Third-party tool/connector involved? → vet code + permissions first.
