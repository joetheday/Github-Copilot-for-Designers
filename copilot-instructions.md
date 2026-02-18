# GitHub Copilot Instructions for Designers

This document provides guidance for designers using GitHub Copilot to work with Fluent Design System tokens and CSS.

## Overview

This starter kit includes CSS files that follow Microsoft Fluent Design System patterns and provide a foundation for building consistent, accessible interfaces.

## Fluent Design System Tokens

### About Fluent Tokens

Fluent Design System uses design tokens - named variables for design values such as colors, sizes, typography, spacing, etc. Tokens enable a consistent design language and can be easily themed or switched for dark/light mode.

### Using Fluent Tokens via NPM

To use official Fluent tokens in your project:

```bash
npm install @fluentui/tokens
```

Or for Web Components:

```bash
npm install @fluentui/web-components
```

### Token Categories

Fluent tokens are organized into several categories:

#### **Color Tokens**
- **Brand colors**: Primary brand colors for key UI elements
  - `colorBrandForegroundLink`
  - `colorBrandBackground`
- **Neutral colors**: Background and foreground colors for general UI
  - `colorNeutralBackground1Rest`
  - `colorNeutralForeground1`
  - `colorSubtleBackgroundHover`
- **Status colors**: Success, warning, error, and info colors
  - `colorStatusSuccessBackground`
  - `colorStatusWarningForeground`
  - `colorStatusDangerBackground`

#### **Spacing Tokens**
- Consistent spacing scale for margins, padding, and gaps
  - `spacingHorizontalXS` (4px)
  - `spacingHorizontalS` (8px)
  - `spacingHorizontalM` (12px)
  - `spacingHorizontalL` (16px)
  - `spacingHorizontalXL` (20px)

#### **Typography Tokens**
- Type ramp for consistent typography hierarchy
  - `fontFamilyBase` - Default font family (Segoe UI)
  - `fontSizeBase100` - Caption (10px)
  - `fontSizeBase200` - Body (12px)
  - `fontSizeBase300` - Body (14px)
  - `fontSizeBase400` - Body (16px)
  - `fontSizeBase500` - Subtitle (20px)
  - `fontSizeBase600` - Title (24px)
  - `fontWeightRegular` (400)
  - `fontWeightSemibold` (600)
  - `fontWeightBold` (700)
  - `lineHeightBase100` - Tight (14px)
  - `lineHeightBase200` - Snug (16px)
  - `lineHeightBase300` - Normal (20px)

#### **Border Radius Tokens**
- Consistent corner radii
  - `borderRadiusNone` (0)
  - `borderRadiusSmall` (2px)
  - `borderRadiusMedium` (4px)
  - `borderRadiusLarge` (6px)
  - `borderRadiusXLarge` (8px)
  - `borderRadiusCircular` (9999px)

#### **Shadow Tokens**
- Elevation shadows for depth
  - `shadow2`
  - `shadow4`
  - `shadow8`
  - `shadow16`
  - `shadow28`
  - `shadow64`

## File Structure

### `reset.css`
A modern CSS reset that normalizes browser defaults and provides a clean foundation for styling.

### `variables.css`
CSS custom properties (variables) file where you can:
- Add your own custom design tokens
- Override Fluent tokens for your specific project needs
- Define project-specific values that aren't covered by Fluent

## Usage in CSS

Reference tokens using CSS custom properties:

```css
.my-button {
  background-color: var(--colorBrandBackground);
  color: var(--colorNeutralForegroundOnBrand);
  padding: var(--spacingHorizontalM) var(--spacingHorizontalL);
  font-family: var(--fontFamilyBase);
  font-size: var(--fontSizeBase400);
  font-weight: var(--fontWeightSemibold);
  border-radius: var(--borderRadiusMedium);
  box-shadow: var(--shadow2);
}

.my-button:hover {
  background-color: var(--colorBrandBackgroundHover);
}
```

## Best Practices

1. **Use semantic tokens**: Prefer semantic alias tokens (e.g., `colorBrandBackground`) over raw values
2. **Maintain consistency**: Stick to the token system for all spacing, colors, and typography
3. **Theme-aware**: Tokens automatically adapt to light/dark themes when properly configured
4. **Custom tokens**: Add custom tokens to `variables.css` when Fluent tokens don't cover your needs
5. **Accessibility**: Fluent tokens are designed with accessibility in mind - use them to ensure contrast ratios

## Resources

- [Fluent 2 Design System](https://fluent2.microsoft.design/)
- [Fluent Design Tokens Documentation](https://fluent2.microsoft.design/design-tokens)
- [Fluent Color Tokens](https://fluent2.microsoft.design/color-tokens/)
- [Fluent UI Web Components](https://learn.microsoft.com/en-us/fluent-ui/web-components/)
- [@fluentui/tokens on NPM](https://www.npmjs.com/package/@fluentui/tokens)
- [@fluentui/web-components on NPM](https://www.npmjs.com/package/@fluentui/web-components)

## Getting Started

1. Import the CSS files in your HTML:
```html
<link rel="stylesheet" href="reset.css">
<link rel="stylesheet" href="variables.css">
```

2. Optionally install Fluent packages for full token access:
```bash
npm install @fluentui/tokens
```

3. Start using tokens in your CSS!

## Customization

Edit `variables.css` to:
- Override default Fluent values
- Add project-specific tokens
- Create custom color schemes
- Define additional spacing or sizing scales

Remember: Changes to `variables.css` won't affect the core Fluent tokens unless you explicitly override them.
