# Zensical Modern theme for Mkdocs Material

A port of the [Zensical](https://zensical.org/) "Modern" theme back to [Mkdocs Material](https://squidfunk.github.io/mkdocs-material/).

Features a softer aesthetic with blurred headers, rounded sidebars, pill-style navigation, and Lucide icons.

> [!WARNING]
> This project is **not affiliated with, endorsed by, or supported by** MkDocs, MkDocs Material (squidfunk), or Zensical. It is an independent community project. You use it at your own risk.

---

## Purpose
Mkdocs Material is now in maintenance mode, and [the team has moved on to the development of **Zensical**](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/): a new static site generator to replace Mkdocs & Mkdocs Material.

I really like the new Zensical theme, however Zensical itself is not quite feature parity yet with Mkdocs Material, so I backported the new Zensical Modern theme to Mkdocs/Mkdocs Material.

## Caveats
- Not everything from Mkdocs Material is supported in the new theme. I haven't tested the Blog feature for example.
- This was entirely vibe coded using Claude Code - use at your own risk.
- Things might be broken or not function as expected: Feel free to fork this repo and make your own updates/modifications.

## Installation

**From GitHub:**
```bash
# Using uv
uv add git+https://github.com/nathancatania/mkdocs-material-modern.git

# Using pip
pip install git+https://github.com/nathancatania/mkdocs-material-modern.git
```

---

## Usage

```yaml
# mkdocs.yml
theme:
  name: material-modern

plugins:
  - search
```

Most MkDocs Material configuration options *should* work as expected:

```yaml
theme:
  name: material-modern

  palette:
    - scheme: default
      primary: indigo
      toggle:
        icon: material/weather-sunny
        name: Switch to dark mode
    - scheme: slate
      primary: indigo
      toggle:
        icon: material/weather-night
        name: Switch to light mode

  features:
    - navigation.tabs
    - navigation.sections
    - navigation.top
    - search.highlight
```

---

## Visual Differences

| Element    | Modern                  | Classic Material         |
| ---------- | ----------------------- | ------------------------ |
| Header     | Blurred transparent     | Solid primary color      |
| Sidebar    | Rounded floating drawer | Full-height solid        |
| Navigation | Pill-button links       | Traditional text links   |
| Icons      | Lucide (stroke-based)   | Material Design (filled) |
| Overall    | Softer, lower contrast  | Bold Material Design     |

---

## Icons

Both Material Design and Lucide icons are available:

```yaml
# In page frontmatter
icon: material/rocket-launch
icon: lucide/rocket
```

---

## Development

**Prerequisites:** Node.js 18+, Python 3.8+

```bash
# Install dependencies
npm install

# Build assets
npm run build

# Watch mode
npm run watch
```

---

## License

MIT License - see source files for full copyright notices.

This theme is built on [MkDocs Material](https://github.com/squidfunk/mkdocs-material) by Martin Donath, and [Zensical Modern UI](https://github.com/zensical/ui/tree/master) by the Zensical team
