# لنتعاون — Lets Collaborate

A group habit and accountability app: people commit to the same tasks, see each other's progress, and keep a shared streak alive.

**Status:** analysis phase. There is no application code yet.

## Structure

| Folder | Contents | Status |
|---|---|---|
| [`android/`](android/) | Android app: Kotlin + Jetpack Compose | Not started |
| [`web/`](web/) | Website: Next.js + TypeScript (PWA) | Not started |
| [`desktop/`](desktop/) | Reserved for a desktop app | Undecided |
| [`backend/`](backend/) | Firestore rules and Supabase Edge Functions shared by all clients | Not started |
| [`docs/`](docs/) | Analysis, decisions and user stories (Arabic) | In progress |

Start with the [project map](docs/00%20Start%20Here.md), the [decision log](docs/01%20Decisions.md) and the [user stories](docs/02%20User%20Stories/00%20Index.md).

The notes in `docs/` are written for Obsidian, so their `[[...]]` links do not work on GitHub.

## Secrets

This repository is public. Never commit `.env` files, signing keys or service accounts.
