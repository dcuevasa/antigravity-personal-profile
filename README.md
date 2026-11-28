# Personal Profile & Voice Manager Plugin

A generalist, multi-profile Antigravity plugin implementing **Progressive Disclosure** to store, sync, and reuse user profiles, public web links, and channel/audience writing styles across conversations. Safe to share publicly on GitHub thanks to `.gitignore` isolation of private profile data.

## Features

- **Generalist & Multi-Profile**: Supports multiple isolated profiles (different people or different personas such as `academic` vs. `industry`) via `skills/personal-profile/references/profiles/registry.json`.
- **Progressive Disclosure**: Uses a `trigger: model_decision` conditional rule (`rules/user_profile.md`) so zero profile details bloat context until a conversation asks about the user or asks to write in their voice.
- **Live Web Sync**: Syncs updates from Websites, GitHub, Google Scholar, ORCID, LinkedIn, and Google Drive using `references/profiles/<id>/sources.md`.
- **Multi-Channel & Audience Voice**: Manages style and tone rules across Papers, Emails, WhatsApp, LinkedIn, Instagram, and Website copy in `references/profiles/<id>/styles_and_tones.md`.
- **Safe to Share Online**: `.gitignore` excludes `skills/personal-profile/references/profiles/*` (except `.gitkeep` and `registry.example.json`), shipping only the generic engine and blank templates (`references/templates/`).

## Quick Start for New Users

1. Install the plugin in `~/.gemini/config/plugins/personal-profile/` (or `.agents/plugins/personal-profile/`).
2. Ask Antigravity: *"Create my personal profile from [website/GitHub/resume]"* or *"Switch active profile to..."*.
3. Ask Antigravity anytime to sync from your links, update a bio/project, or draft a post/message in your voice for a specific audience.
