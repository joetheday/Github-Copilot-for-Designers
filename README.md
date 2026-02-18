# GitHub Copilot for Designers

A starting point for Microsoft designers using GitHub Copilot or Claude Code with Fluent Design System tokens.

## What's Included

This starter kit provides essential files for designers to quickly begin building consistent, accessible interfaces using Fluent Design System principles:

### 📝 Documentation Files

- **`copilot-instructions.md`** - Complete guide for using Fluent tokens with GitHub Copilot
- **`claude.md`** - Same instructions formatted for Claude Code users

Both files include:
- Overview of Fluent Design System tokens
- Token categories (colors, spacing, typography, etc.)
- NPM package installation instructions
- Usage examples and best practices
- Links to official Fluent documentation

### 🎨 CSS Files

- **`reset.css`** - Modern CSS reset that normalizes browser defaults
- **`variables.css`** - Comprehensive design tokens as CSS custom properties, including:
  - Brand and neutral colors
  - Status colors (success, warning, danger, info)
  - Spacing scales (horizontal and vertical)
  - Typography tokens (fonts, sizes, weights, line heights)
  - Border radius values
  - Shadow tokens for elevation
  - Animation durations and easing curves
  - Z-index scale
  - Custom token section for project-specific values

### 📄 Example File

- **`example.html`** - Working HTML example demonstrating how to use the tokens

## Quick Start

1. **Clone this repository**
   ```bash
   git clone https://github.com/joetheday/GitHub-Copilot-for-Designers.git
   ```

2. **Import CSS files in your HTML**
   ```html
   <link rel="stylesheet" href="reset.css">
   <link rel="stylesheet" href="variables.css">
   ```

3. **Use tokens in your CSS**
   ```css
   .my-element {
     color: var(--colorBrandBackground);
     padding: var(--spacingHorizontalM);
     font-family: var(--fontFamilyBase);
   }
   ```

4. **Optional: Install Fluent packages for full token support**
   ```bash
   npm install @fluentui/tokens
   ```

## Using with AI Coding Assistants

- **GitHub Copilot users**: Refer to `copilot-instructions.md`
- **Claude Code users**: Refer to `claude.md`

Both files provide the same comprehensive guidance on Fluent Design System tokens and usage patterns.

## Customization

Edit `variables.css` to:
- Override default Fluent token values
- Add project-specific custom tokens
- Define additional color schemes
- Create custom spacing or sizing scales

The file includes commented sections for:
- Custom tokens
- Dark mode overrides
- Manual dark theme class

## Resources

- [Fluent 2 Design System](https://fluent2.microsoft.design/)
- [Fluent Design Tokens](https://fluent2.microsoft.design/design-tokens)
- [Fluent Color Tokens](https://fluent2.microsoft.design/color-tokens/)
- [Fluent UI Web Components](https://learn.microsoft.com/en-us/fluent-ui/web-components/)
- [@fluentui/tokens on NPM](https://www.npmjs.com/package/@fluentui/tokens)

## Contributing

Feel free to open issues or submit pull requests to improve this starter kit.

## License

See [LICENSE](LICENSE) file for details.
