# UX/UI Skills

A curated collection of UX/UI design skill packs for AI coding agents (Claude Code, Codex, Cursor, OpenCode, and others).

Each entry under [`sources/`](sources/) is a vendored copy of an upstream repository, kept in its original layout so its `SKILL.md`, references, scripts, and examples continue to work as published. See [SOURCES.md](SOURCES.md) for provenance, pinned commits, and license details.

## Contents

| Folder | Upstream | Focus |
| --- | --- | --- |
| [`ceorkm-mobile-app-ui-design`](sources/ceorkm-mobile-app-ui-design) | [ceorkm/mobile-app-ui-design](https://github.com/ceorkm/mobile-app-ui-design) | Polished mobile UI/UX: design process, industry conventions, typography, color, spacing |
| [`awesome-skills-mobile-app-design`](sources/awesome-skills-mobile-app-design) | [awesome-skills/mobile-app-design](https://github.com/awesome-skills/mobile-app-design) | Mobile design standards: iOS HIG, Material Design, accessibility, React Native performance |
| [`wshobson-agents-ui-design`](sources/wshobson-agents-ui-design) | [wshobson/agents — `plugins/ui-design/skills`](https://github.com/wshobson/agents/tree/main/plugins/ui-design/skills) | 9 skills: visual foundations, interaction, responsive/web, iOS/Android/React Native, design systems, accessibility |
| [`ehmo-platform-design-skills`](sources/ehmo-platform-design-skills) | [ehmo/platform-design-skills](https://github.com/ehmo/platform-design-skills) | 450+ platform rules: Apple HIG, Material Design 3, WCAG 2.2 across iOS, iPadOS, macOS, watchOS, visionOS, tvOS, Android, Web |
| [`expo-skills`](sources/expo-skills) | [expo/skills](https://github.com/expo/skills) | Official Expo skills, including design system, native UI, Expo UI, animation, and router |
| [`raintree-technology-hig-doctor`](sources/raintree-technology-hig-doctor) | [raintree-technology/hig-doctor](https://github.com/raintree-technology/hig-doctor) | HIG audits: 75 checks across 14 frameworks plus HIG reference skills |
| [`draftbit-mobile-taste-skill`](sources/draftbit-mobile-taste-skill) | [draftbit/mobile-taste-skill](https://github.com/draftbit/mobile-taste-skill) | Six-skill mobile suite: taste, redesign, design system, navigation planning, design review |

## Using a skill

Point your agent at the relevant `SKILL.md`. Most packs also include a `references/` folder with deeper guidance and `scripts/` or `examples/` where applicable.

Common entry points:

- `sources/ceorkm-mobile-app-ui-design/SKILL.md`
- `sources/awesome-skills-mobile-app-design/SKILL.md`
- `sources/wshobson-agents-ui-design/skills/*/SKILL.md`
- `sources/ehmo-platform-design-skills/skills/*/SKILL.md`
- `sources/expo-skills/plugins/expo/skills/*/SKILL.md`
- `sources/raintree-technology-hig-doctor/skills/*/SKILL.md`
- `sources/draftbit-mobile-taste-skill/skills/*/SKILL.md`

## Updating

Each upstream is pinned to a commit recorded in [SOURCES.md](SOURCES.md). To refresh a source, re-clone it, replace the matching folder under `sources/`, and update the commit SHA in `SOURCES.md`.

## Licensing

These are third-party works, copied here with their original license files where the upstream provides one. See [SOURCES.md](SOURCES.md) before redistributing. In particular, two upstreams do not ship a license file; treat those copies as reference-only unless the author grants permission.
