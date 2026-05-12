# Imagegen Skill

Use this skill to generate images for use in presentations and websites.

## When to use
- Creating hero images for landing pages
- Generating slide background graphics
- Producing icons, illustrations, or decorative visuals
- When raster images add more value than CSS/SVG alternatives

## Implementation

### Approach
Use the DALL-E image generation capability to create images.

### Workflow
1. Describe the image clearly (style, content, dimensions)
2. Generate the image
3. Save to a project assets folder (e.g., `assets/images/`)
4. Reference the saved path in the HTML or JS source

### Guidelines
- Prefer square (1:1) or landscape (16:9) aspect ratios
- Use consistent visual style across all images in a project
- For Japanese content, avoid images with text (use CSS/HTML text instead)
- Save final assets into the repository — not just a temporary URL

### Output locations
- Web projects: `web-demo/src/assets/`
- Presentation projects: `ppt-demo/assets/`
- Shared assets: `outputs/assets/`
