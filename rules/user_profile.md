---
name: user-profile-and-voice
trigger: model_decision
description: >-
  Canonical identity, background, accomplishments, public links (Website, GitHub,
  Google Scholar, ORCID, LinkedIn, Drive), and communication styles/tones (papers,
  emails, WhatsApp, LinkedIn, Instagram, website posts) for the active user
  profile. View this rule whenever a task asks about who the user is, requires
  their bio/CV/links/research/stack, involves switching or managing profiles, or
  drafts content in the user's personal voice for any platform or audience.
---

# User Profile & Voice Context (Multi-Profile Progressive Disclosure)

When a task requires information about the user or requires writing in their personal voice for a specific platform or audience:

1. **Resolve the Active Profile**:
   - Read `skills/personal-profile/references/profiles/registry.json` inside this plugin directory (`~/.gemini/config/plugins/personal-profile/` or `.agents/plugins/personal-profile/`) to identify `"activeProfile"` (or select a specific profile if the user named one in their prompt).
   - If `registry.json` does not exist yet, activate the `personal-profile` skill (`skills/personal-profile/SKILL.md`) to initialize a new profile from `references/templates/`.
2. **Load Only the Needed Reference File(s) from `skills/personal-profile/references/profiles/<activeProfile>/`**:
   - **Identity, Bio, Education, Roles, Projects, Publications & Tech Stack**: `identity_and_bio.md`
   - **Canonical Public Sources & Sync Registry**: `sources.md`
   - **Writing Styles, Channels & Audience Tones**: `styles_and_tones.md`
3. **Manage, Sync, Switch, or Create Profiles**:
   - Follow the workflows in `skills/personal-profile/SKILL.md`.
