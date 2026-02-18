# Copilot Instructions

## Project Overview

This is a CSS starter kit for Microsoft designers. It provides Fluent Design System tokens as CSS custom properties, a modern CSS reset, and an example HTML file demonstrating usage.

## Architecture

- `variables.css` — Local overrides and custom design tokens as CSS custom properties. Designers use this to explore and customize values on top of the canonical Fluent tokens (from `@fluentui/tokens` or `@fluentui/web-components`). Includes sections for custom tokens and dark mode overrides.
- `reset.css` — Browser-normalizing CSS reset. Do not add design tokens here.
- `example.html` — Living reference showing token usage in context. Update when adding new token categories.
- `copilot-instructions.md` / `claude.md` — AI assistant instruction files (root-level). Keep their content identical.

## Key Conventions

### Always use Fluent Design System tokens — never raw values

Fluent tokens come from the [`@fluentui/tokens`](https://www.npmjs.com/package/@fluentui/tokens) or [`@fluentui/web-components`](https://www.npmjs.com/package/@fluentui/web-components) packages. Use `var(--tokenName)` for all colors, spacing, typography, borders, and shadows. Never hard-code hex colors, pixel sizes, or font stacks directly in styles.

```css
/* Correct */
color: var(--colorBrandBackground);
padding: var(--spacingHorizontalM);
font-size: var(--fontSizeBase300);

/* Wrong */
color: #0078d4;
padding: 12px;
font-size: 14px;
```

### Token naming follows Fluent conventions

- Colors: `color{Category}{Variant}` (e.g., `colorBrandBackground`, `colorNeutralForeground1`, `colorStatusDangerBorder`)
- Spacing: `spacing{Direction}{Size}` (e.g., `spacingHorizontalM`, `spacingVerticalL`)
- Typography: `fontSize{Base|Hero}{N}`, `fontWeight{Name}`, `lineHeight{Base}{N}`, `fontFamily{Name}`
- Borders: `borderRadius{Size}` (e.g., `borderRadiusMedium`)
- Shadows: `shadow{N}` (e.g., `shadow4`, `shadow16`)

### Adding new tokens

Add custom or override tokens to the `/* Custom Tokens */` section in `variables.css`. Follow Fluent naming conventions. For canonical Fluent tokens, prefer importing from `@fluentui/tokens` rather than redefining them.

### Dark mode

`variables.css` includes a `prefers-color-scheme: dark` media query section and a `.dark-theme` class for manual toggling. Override light-mode token values in these sections rather than creating new token names.

### Keep instruction files in sync

When updating `copilot-instructions.md` (root-level), mirror the same changes to `claude.md`. Both files serve identical purposes for different AI assistants.
