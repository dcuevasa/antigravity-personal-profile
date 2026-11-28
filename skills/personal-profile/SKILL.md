---
name: personal-profile
description: >-
  Generalist multi-profile manager that stores, syncs, and applies personal
  profiles, public web presence (Website, LinkedIn, GitHub, ORCID, Google
  Scholar, cloud folders), and communication styles/tones across channels
  (papers, emails, WhatsApp, LinkedIn, Instagram, website posts) and audiences.
  Use whenever the user asks about their profile, wants to create or switch
  profiles, wants to sync or update their info or style rules, or wants to draft
  content tailored to a specific platform and audience.
---

# Personal Profile & Voice Manager

A generalist, multi-profile progressive-disclosure manager. Each profile lives in its own isolated subdirectory under `references/profiles/<profile-id>/` (ignored by Git via `.gitignore` for safe public sharing of the plugin).

## Directory Layout

- [references/profiles/registry.json](./references/profiles/registry.json) — Tracks `"activeProfile"` and all registered profiles.
- `references/profiles/<profile-id>/`:
  - `identity_and_bio.md` — Bio, contact info, education, roles, projects, publications, tech stack, and availability.
  - `sources.md` — Canonical URLs/IDs, sync methods, and optional downstream sync targets.
  - `styles_and_tones.md` — Channel-specific styles (Papers, Emails, WhatsApp, LinkedIn, Instagram, Website) and Audience Tone Matrix.
- [references/templates/](./references/templates/) — Blank starter templates used when creating a new profile.

## Mode 1: Resolve Active Profile & Read Context On-Demand

1. Read [references/profiles/registry.json](./references/profiles/registry.json) to find `"activeProfile"` (unless the user explicitly asks to use another registered `<profile-id>` for the current request).
   - If `registry.json` does not exist yet (e.g., on a fresh install), guide the user or create their first profile using Mode 2.
2. Read only the file(s) needed inside `references/profiles/<profile-id>/`:
   - Bio, links, CV, or project details -> `identity_and_bio.md`
   - Drafting or rewriting communication -> `styles_and_tones.md`
   - Official links or sync instructions -> `sources.md`

## Mode 2: Create, Switch, List, or Delete Profiles

- **List profiles**: Read `references/profiles/registry.json` and show all profile IDs, display names, descriptions, and which one is active.
- **Create a new profile** (e.g., for another person or a separate persona like `academic`, `industry`, or `consulting`):
  1. Choose a lowercase kebab-case `<profile-id>`.
  2. Copy the three files from `references/templates/` (`identity_and_bio.md`, `sources.md`, `styles_and_tones.md`) into `references/profiles/<profile-id>/`.
  3. Populate them from user-provided info, files, or public URLs (Website, GitHub, LinkedIn, ORCID, Google Scholar).
  4. Add the profile entry to `references/profiles/registry.json` and ask (or set, if requested) whether to switch `"activeProfile"` to `<profile-id>`.
- **Switch active profile**: Update `"activeProfile"` in `references/profiles/registry.json` to the requested `<profile-id>`.
- **Delete a profile**: Only delete a profile directory and its `registry.json` entry if the user explicitly confirms; if it was `"activeProfile"`, switch `"activeProfile"` to another remaining profile (or prompt the user).

## Mode 3: Sync a Profile from Live Public Sources & Cloud Folders

When the user asks to sync or refresh a profile (defaults to `"activeProfile"`):

1. Read `references/profiles/<profile-id>/sources.md` to get all registered URLs, IDs, and downstream targets.
2. Fetch current information from each listed source:
   - **Websites, GitHub, Google Scholar, ORCID**: Use `search_web` (and/or the `browser` subagent when dynamic DOM rendering is needed).
   - **Cloud folders (e.g., Google Drive)**: Use the corresponding CLI/skill (such as `gdrive`) if installed and configured.
   - **LinkedIn**: Use `search_web` first; invoke `browser` or ask for user-exported text if login/rendering is required.
3. Compare newly discovered roles, repositories, publications, citations, or bio updates against `references/profiles/<profile-id>/identity_and_bio.md`.
4. Present a concise diff or apply updates directly if requested, and update `Last Synced` in `sources.md` and `updatedAt` in `registry.json`.
5. Propagate updates to any **Downstream Sync Target** listed in `sources.md` if applicable.

## Mode 4: Update Profile Facts or Style/Tone Rules

When the user says *"remember that I..."*, *"update my profile with..."*, or *"change my tone for WhatsApp/LinkedIn/etc."*:

1. Resolve the target profile via `registry.json` (defaults to `"activeProfile"`).
2. Edit the appropriate file inside `references/profiles/<profile-id>/`:
   - Facts, roles, projects, publications, links -> `identity_and_bio.md`
   - New public source URL or sync target -> `sources.md`
   - Channel formatting, greetings, hashtags, or audience tone -> `styles_and_tones.md`
3. Confirm the exact updated section to the user with a clickable `file://` link.

## Mode 5: Draft Content Across Channels & Audiences

1. Resolve the target profile via `registry.json` and read `references/profiles/<profile-id>/styles_and_tones.md`.
2. If `styles_and_tones.md` delegates the requested channel to a specialized skill (for example, a dedicated academic paper or email drafting skill) and that skill is installed, route to it while supplying verified profile context from `identity_and_bio.md` when needed.
3. For channels handled directly (e.g., WhatsApp, LinkedIn, Instagram, Website/Portfolio posts), combine the channel rules + Audience Tone Matrix in `styles_and_tones.md` with verified facts from `identity_and_bio.md`—never inventing metrics, roles, or publications.
