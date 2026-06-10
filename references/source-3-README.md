# 247AI App UI Kit

This UI kit turns the design-system tokens into a runnable browser workspace for future product concepts. It models a premium operational interface rather than a static style board.

## Structure

- `index.html`: browser entry that loads React, ReactDOM, Babel, `../../colors_and_type.css`, and the modular JSX components
- `components/App.jsx`: application shell composition
- `components/Sidebar.jsx`: left-rail navigation and audit CTA
- `components/AssistantsList.jsx`: queue / automation system rail
- `components/ChatArea.jsx`: main operational workspace
- `components/MessageBubble.jsx`: message and event row treatment
- `components/InputBar.jsx`: composer and quick actions

## Usage Workflow

1. Open `index.html`.
2. Reuse the shell when you need a grounded 247AI product baseline.
3. Swap copy, cards, and modules for the target vertical while keeping the token, spacing, and hierarchy language intact.

## Design Notes

- dark theme is the canonical starting point
- the interface should feel executive and operational, not social or playful
- olive should remain the commitment color, not a decorative background
- message, note, and queue modules should map to real workflow activity

## Source Basis

The kit is inferred from the captured marketing references, especially the legal-vertical systems artwork and the premium CTA/header treatment. It is intentionally framed as an operational workspace for audits, follow-up, and conversion visibility because those are the strongest evidenced product roles in the package.
