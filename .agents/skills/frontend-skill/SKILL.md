# Frontend Skill

Use this skill to create polished websites, landing pages, and web apps.

## When to use
- Creating landing pages or marketing sites
- Building single-page web apps
- Creating interactive prototypes with strong visual design

## Implementation

### Default stack
- **Vite + React** unless another framework is specified
- Use Tailwind CSS or CSS Modules for styling
- No generic card-grid layouts — create visually distinctive designs

### Visual design principles
- Strong hero section with clear value proposition
- Proper visual hierarchy (typography, spacing, color)
- Responsive design (mobile-first)
- Avoid lorem ipsum — use meaningful Japanese copy
- No stock photos placeholders — use CSS shapes, gradients, or SVG illustrations

### Workflow
1. `npm create vite@latest web-demo -- --template react`
2. `cd web-demo && npm install`
3. Build the landing page in `src/App.jsx`
4. Run `npm run build` and fix any errors
5. Provide the preview command: `npm run dev`

### Page sections to include for Japanese landing pages
- ヒーロー (Hero) — headline + CTA button
- 課題・悩み (Pain points)
- サービス内容 (Service details)
- 料金 (Pricing)
- よくある質問 (FAQ)
- お問い合わせ (Contact CTA)

### Validation checklist
- [ ] `npm run build` completes without errors
- [ ] Page renders correctly on mobile (375px) and desktop (1280px)
- [ ] All Japanese text displays without garbled characters
- [ ] CTA buttons are clearly visible
- [ ] No broken links or missing assets
