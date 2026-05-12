# Slides Skill

Use this skill to create, edit, and enhance PowerPoint presentations.

## When to use
- Creating new PowerPoint (.pptx) files
- Editing existing slides
- Adding charts, shapes, and visual elements to presentations

## Implementation

### Tool: PptxGenJS
Always use PptxGenJS (npm package `pptxgenjs`) for creating PowerPoint files.

```bash
npm install pptxgenjs
```

### Workflow
1. Write a JavaScript file that uses PptxGenJS to generate the deck
2. Run `node <filename>.js` to produce the `.pptx` output
3. Deliver both the `.js` source and the `.pptx` output
4. Save outputs to the `outputs/` folder

### Slide structure
- Use 16:9 aspect ratio by default (`layout: 'LAYOUT_WIDE'`)
- Create editable PowerPoint-native elements (text boxes, shapes, charts)
- Do NOT use images for text content — use native text objects
- Check for text overflow after generation

### Validation checklist
- [ ] File opens in PowerPoint/LibreOffice without errors
- [ ] All text is editable (not rasterized)
- [ ] Slide count matches spec
- [ ] Japanese text renders correctly (use font `'Yu Gothic'` or `'Meiryo'`)
- [ ] No content overflows slide boundaries

### Example skeleton
```javascript
const pptx = require('pptxgenjs');
const pres = new pptx();
pres.layout = 'LAYOUT_WIDE';

const slide = pres.addSlide();
slide.addText('タイトル', {
  x: 1, y: 1, w: 8, h: 1.5,
  fontSize: 36,
  bold: true,
  fontFace: 'Yu Gothic'
});

pres.writeFile({ fileName: 'outputs/presentation.pptx' });
```
