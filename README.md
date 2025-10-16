# Claude Code Documentation

This directory contains documentation optimized for Claude Code, providing comprehensive guidance for Shopify theme development.

## Purpose

The `.shopify-claude-docs` directory mirrors the `.cursor` directory structure but is specifically optimized for Claude Code with:

- Claude-native tool integrations (Shopify MCP, TodoWrite, Read/Edit/Write)
- Markdown format (.md instead of .mdc)
- Clear file pattern associations
- Task tracking guidance for complex workflows
- Living documents that evolve with the project

## Difference from .cursor Directory

| Aspect               | .cursor                    | .shopify-claude-docs                 |
| -------------------- | -------------------------- | ------------------------------------ |
| **Format**           | .mdc with YAML frontmatter | .md with readable sections           |
| **Target**           | Cursor IDE                 | Claude Code                          |
| **Tool Integration** | Cursor-specific            | Shopify MCP, TodoWrite, native tools |
| **Organization**     | prompts/, rules/           | workflows/, standards/               |
| **Maintenance**      | Independent                | Independent                          |

Both directories coexist - use whichever matches your development environment.

## Directory Structure

```
.shopify-claude-docs/
├── README.md                   # This file
├── workflows/                  # Task-oriented guides for common operations
│   ├── fix-breaking-changes.md
│   ├── fix-accessibility-issue.md
│   ├── get-breaking-changes.md
│   ├── update-translations.md
│   └── update-schema-translations.md
├── standards/                  # Coding standards and best practices
│   ├── META.md                 # Living documents philosophy
│   ├── liquid.md               # Liquid syntax standards
│   ├── javascript.md           # JavaScript patterns and conventions
│   ├── css.md                  # CSS/BEM standards
│   ├── html.md                 # HTML standards
│   ├── sections.md             # Section development
│   ├── blocks.md               # Theme blocks development
│   ├── snippets.md             # Snippet patterns
│   ├── assets.md               # Asset management
│   ├── schemas.md              # Schema configuration
│   ├── locales.md              # Locale standards
│   ├── localization.md         # Localization patterns
│   ├── templates.md            # Template standards
│   ├── theme-settings.md       # Theme settings
│   └── accessibility/          # ARIA/WCAG compliance rules
│       ├── accordion.md
│       ├── breadcrumb.md
│       ├── carousel.md
│       ├── cart-drawer.md
│       ├── color-contrast.md
│       ├── color-swatch.md
│       ├── combobox.md
│       ├── disclosure.md
│       ├── dropdown-navigation.md
│       ├── modal.md
│       ├── product-card.md
│       ├── product-filter.md
│       ├── sale-price.md
│       ├── slider.md
│       ├── switch.md
│       ├── tab.md
│       └── tooltip.md
└── examples/                   # Template examples
    ├── section-example.liquid
    ├── snippet-example.liquid
    ├── block-text.liquid
    └── block-group.liquid
```

## How to Use

### For Workflows

When you need to perform a specific task:

1. Check the [workflows/](workflows/) directory for relevant guides
2. Workflows provide step-by-step instructions with tool integration
3. Multi-step workflows include TodoWrite checklists for progress tracking

**Example:** Need to fix breaking changes after a Shopify update?
→ See [workflows/fix-breaking-changes.md](workflows/fix-breaking-changes.md)

### For Standards

When writing code:

1. Reference the [standards/](standards/) directory for coding conventions
2. Standards apply based on file patterns (documented in each file)
3. Accessibility standards in [standards/accessibility/](standards/accessibility/) for ARIA/WCAG compliance

**Example:** Writing Liquid code?
→ See [standards/liquid.md](standards/liquid.md) for syntax patterns

### For Examples

When implementing new components:

1. Check [examples/](examples/) for working templates
2. Examples follow all documented standards
3. Use as starting points for new development

## Claude Discovery

Claude automatically discovers and uses documentation in this directory based on:

- **File patterns** - Standards specify which files they apply to
- **Context** - Relevant docs are surfaced when working with specific file types
- **References** - Documentation cross-references guide to related standards

No manual action required - Claude will reference appropriate documentation automatically.

## Living Documents Philosophy

All documentation in this directory follows the **living documents** principle:

### What This Means

- Documents evolve with the project
- Updates happen proactively when patterns are discovered
- Documentation reflects actual practices, not just aspirations
- Examples come from real implementations

### When to Update

See [standards/META.md](standards/META.md) for comprehensive update triggers and process.

**Quick triggers:**

- Discovered a better pattern → Update relevant standard
- Fixed bug caused by unclear docs → Clarify documentation
- Hit undocumented edge case → Add to documentation
- Found new tool or technique → Share in appropriate doc

### How Updates Work

1. Make the improvement while working
2. Update the relevant documentation immediately
3. No separate documentation phase needed

## Shopify MCP Integration

Many workflows leverage Shopify MCP tools for enhanced functionality:

### Available Tools

- `learn_shopify_api` - Load Shopify API context (Liquid, Admin, etc.)
- `validate_theme` - Validate Liquid files against Shopify standards
- `introspect_graphql_schema` - Query Shopify GraphQL schema
- `validate_component_codeblocks` - Validate Polaris components

### Usage Pattern

Most Liquid-related workflows start with:

```
1. Initialize Shopify API: learn_shopify_api(api: "liquid")
2. Perform work with enhanced context
3. Validate changes: validate_theme(files modified)
```

See individual workflow files for specific MCP tool usage.

## Contributing to Documentation

Following the living documents principle, update documentation when you:

1. **Discover new patterns** while implementing features
2. **Fix documentation bugs** that caused confusion
3. **Hit edge cases** not covered in current docs
4. **Learn from errors** that docs could prevent
5. **Adopt new tools** or techniques worth sharing

See [standards/META.md](standards/META.md) for detailed guidance.

## Getting Started

1. Browse [workflows/](workflows/) for task-specific guides
2. Reference [standards/](standards/) when writing code
3. Check [examples/](examples/) for template starting points
4. Update docs proactively as you discover improvements

The documentation is designed to be discovered contextually by Claude - you don't need to memorize locations or reference docs manually.
