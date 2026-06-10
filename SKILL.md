# 247AI Design System Workspace

This workspace packages the captured 247AI brand evidence into a reusable Open Design design system for future landing pages, product surfaces, audits, and operational UI concepts. The package is grounded in the uploaded brand brief and two visual references rather than invented theme directions.

## Product Overview

247AI is an AI automation and systems business focused on operational efficiency, lead capture, follow-up automation, and revenue optimisation. The strongest evidence in this workspace points to a premium law-firm offer: AI systems that improve enquiry response, consultation conversion, recovery workflows, and management visibility.

Primary source-backed capabilities surfaced in the references:

- enquiry capture and lead intake
- automated SMS and email follow-up
- lead qualification and scoring
- abandoned enquiry recovery
- consultation reminders and no-show recovery
- conversion dashboard and source attribution

Primary UI surfaces this package supports:

- premium landing pages for vertical offers
- operational dashboards
- audit and pipeline views
- messaging and follow-up workspaces
- compact executive modules for conversion visibility

## Source Context

There are no linked GitHub repositories or local code folders in this project. The design system is therefore built from the local evidence already inside the workspace:

- [context/source-context.md](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/context/source-context.md)
- [assets/design-md-v1.md](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/assets/design-md-v1.md)
- [assets/logo-247ai-landing-reference.png](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/assets/logo-247ai-landing-reference.png)
- [assets/law-firm-systems-reference.png](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/assets/law-firm-systems-reference.png)

## Package Contents

- [DESIGN.md](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/DESIGN.md): canonical system rules for brand, color, type, spacing, components, motion, voice, and anti-patterns
- [colors_and_type.css](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/colors_and_type.css): reusable CSS tokens, type stacks, spacing tokens, and primitive UI classes
- [SKILL.md](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/SKILL.md): agent-facing reusable skill entry for future projects
- [ROADMAP.md](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/ROADMAP.md): implementation checklist and suggested next expansions
- [context/provenance/notes.md](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/context/provenance/notes.md): provenance and evidence notes
- [assets/](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/assets): preserved brand references and copied baseline design brief
- [preview/](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/preview): focused review cards for colors, type, spacing, components, and assets
- [ui_kits/app/](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/ui_kits/app): runnable browser UI kit that composes a 247AI workspace surface

## Preview Manifest

- `preview/colors-primary.html`: inspect the core dark foundation, olive CTA accent, text hierarchy, and semantic states
- `preview/colors-theme-light.html`: inspect the optional light translation of the same palette for proposals and print-adjacent layouts
- `preview/colors-theme-dark.html`: inspect the canonical dark theme balance across background, surfaces, borders, and action color
- `preview/typography-specimens.html`: inspect display serif, UI sans, body sans, mono numerics, and headline/body rhythm
- `preview/spacing-tokens.html`: inspect spacing scale behavior in stacked section rhythm and card padding
- `preview/spacing-radius.html`: inspect corner-radius hierarchy from fields to panels to pill CTAs
- `preview/spacing-shadows.html`: inspect the restrained depth model and surface separation
- `preview/components-buttons.html`: inspect primary, secondary, utility, and status-driven action treatments
- `preview/components-inputs.html`: inspect form fields, audit capture controls, response-time filters, and notes modules
- `preview/brand-assets.html`: inspect preserved source-backed brand imagery from `assets/` and their intended role in future artifacts

Keep this list synchronized with the actual `preview/` directory whenever previews are added, renamed, or removed.

## Reuse Workflow

1. Read [README.md](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/README.md) for the package overview and preview map.
2. Read [DESIGN.md](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/DESIGN.md) to understand the tone, layout posture, component language, and anti-patterns.
3. Bind [colors_and_type.css](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/colors_and_type.css) into any prototype or deck before styling new screens.
4. Review `preview/` to calibrate color, type, density, and brand-asset usage quickly.
5. Inspect [ui_kits/app/index.html](/Users/jonnydunseath/Library/Application%20Support/Open%20Design/namespaces/release-stable/data/projects/ds-brand-md-247ai-design-system/ui_kits/app/index.html) and its components when you need a grounded workspace shell rather than a blank canvas.

## Design System Highlights

- premium legal-operations posture without slipping into generic “AI agency” visuals
- strong dark-theme default for high-trust, executive-facing surfaces
- restrained olive accent that carries CTA and status authority
- editorial serif display paired with clean operational sans text
- reusable modules tailored to enquiry capture, follow-up, conversion, and pipeline recovery

## Suggestions For Next Improvements

- capture a real production site stylesheet or application codebase to replace inferred light-theme and component states with source-exact tokens
- preserve any final logo exports, favicon, installer icon, or brand font files under `assets/`, `build/`, or `fonts/` once available
- add vertical-specific preview cards for law-firm dashboards, audit forms, and conversion reporting if those product surfaces become canonical

## Provenance

Formalized by Open Design from candidate a15a3071-b933-4bff-bc45-477622af6d16.
