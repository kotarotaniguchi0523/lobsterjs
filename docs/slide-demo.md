:::slide
# lobster.js

A slide presentation, powered by Markdown
:::

:::slide Features
## What makes this special?

- Write slides in plain Markdown
- CSS-only animations — no JavaScript frameworks
- Keyboard navigation built in
- Every lobster.js syntax works inside slides
:::

:::slide Code
## Code blocks work too

```typescript
import { loadMarkdown } from './lobster.js';

await loadMarkdown('./slides.md', document.getElementById('deck'));
```
:::

:::slide Syntax
## The syntax is simple

Each slide is wrapped in a `:::slide` block:

```markdown
:::slide Title
# Your content here

- Lists, images, tables — everything works
:::
```
:::

:::slide CSS
## CSS does all the heavy lifting

- `scroll-snap` for slide-by-slide scrolling
- `@property` for gradient transitions
- Individual transforms for entry animations
- Container Queries for responsive slides
- Zero JavaScript animation code
:::

:::slide
## Thank you

Built with **lobster.js** — Markdown for the modern web
:::
