# AGENTS.md

## Purpose

This repository is for a Japanese live demo showing how to use Codex Web to create:
1. An editable PowerPoint deck
2. A polished website

## General rules

- Explain results in Japanese.
- Prefer small, reviewable changes.
- Create source files as well as final artifacts.
- Run build or validation commands before finishing.
- Put final outputs in an `outputs/` folder when possible.

## PowerPoint workflow

When creating or editing PowerPoint files:

- Use the `slides` skill.
- Use PptxGenJS.
- Do not use python-pptx for authoring unless only inspecting a deck.
- Create editable PowerPoint-native text, shapes, and charts where practical.
- Deliver both:
  - `.pptx`
  - source `.js`
- Validate the deck by rendering or checking layout where possible.

## Website workflow

When creating a website:

- Use the `frontend-skill`.
- Prefer a Vite + React implementation unless another framework is requested.
- Create a visually strong landing page, not a generic card grid.
- Use clear Japanese copy.
- Run `npm install` and `npm run build`.
- Provide the local preview command at the end.

## Image workflow

When creating visual assets:

- Use the `imagegen` skill only when raster images are useful.
- Save final project assets into the repository, not only a temporary location.
