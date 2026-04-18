# @kognito/tokens

Kognito Platform design tokens for **Tailwind CSS v4** — colors, typography, and layout spacing.

## Install

```bash
npm install @kognito/tokens
# or via GitHub
npm install github:your-org/kognito-tokens
```

## Usage

In your project's entry CSS file (e.g. `globals.css`):

```css
@import "tailwindcss";
@import "@kognito/tokens";          /* tokens + base reset */
```

Tokens only (no base styles):

```css
@import "tailwindcss";
@import "@kognito/tokens/tokens";
```

---

## Tokens

### Colors — Gray (Charcoal)

| Class                    | Value     |
|--------------------------|-----------|
| `bg-charcoal-950`        | `#121212` |
| `bg-charcoal-900`        | `#1a1a19` |
| `bg-charcoal-800`        | `#343332` |
| `bg-charcoal-700`        | `#4d4d4c` |
| `bg-charcoal-600`        | `#676665` |
| `bg-charcoal-300`        | `#b3b3b2` |
| `bg-charcoal-200`        | `#d1d1d1` |
| `bg-charcoal-100`        | `#ededed` |
| `bg-charcoal-75`         | `#f3f3f3` |
| `bg-charcoal-50`         | `#f9f9f9` |

Works with all Tailwind color utilities: `bg-*`, `text-*`, `border-*`, `ring-*`, etc.

### Colors — Primitives

| Class         | Value     |
|---------------|-----------|
| `bg-k-white`  | `#ffffff` |
| `bg-k-black`  | `#000000` |

### Colors — Blue (Crayola)

| Class           | Value     |
|-----------------|-----------|
| `bg-blue-50`    | `#e5f2ff` |
| `bg-blue-500`   | `#007bff` |
| `bg-blue-600`   | `#0063cc` |
| `bg-blue-800`   | `#003166` |

### Typography

| Class              | Font family                         |
|--------------------|-------------------------------------|
| `font-sans-jp`     | IBM Plex Sans JP (primary UI font)  |
| `font-sans`        | IBM Plex Sans                       |
| `font-archivo`     | Archivo                             |

> Fonts are served via Google Fonts. Add the `<link>` tag to your `index.html`:
>
> ```html
> <link rel="preconnect" href="https://fonts.googleapis.com">
> <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
> <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+JP:wght@300;400;500;600&family=IBM+Plex+Sans:wght@300;400;500;600&family=Archivo:wght@400;500;600;700&display=swap" rel="stylesheet">
> ```

### Spacing — Layout Structure

| Class                       | Value  | Usage                         |
|-----------------------------|--------|-------------------------------|
| `w-icon-nav` / `ml-icon-nav`| 68px   | Left icon navigation rail     |
| `w-side-menu`               | 240px  | Collapsible side menu panel   |
| `h-header`                  | 46px   | Top tab bar height            |
| `h-breadcrumb`              | 40px   | Breadcrumb row height         |

---

## Requirements

- Tailwind CSS v4 (`>=4.0.0`)
