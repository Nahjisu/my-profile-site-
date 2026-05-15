# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-file static profile website — no build step, no package manager.

- **Entry point**: `index.html` (the only source file)
- **Styling**: Tailwind CSS via CDN (`https://cdn.tailwindcss.com`), configured inline in a `<script>` block at the top of `<head>`
- **Fonts**: Google Fonts — Inter + Noto Sans KR, loaded via `<link>`
- **JS**: Vanilla JS at the bottom of `<body>` (no framework, no bundler)

## Running the site

```bash
open index.html          # macOS — opens in default browser
```

For features that require HTTP (e.g. external image loading from picsum.photos), use VS Code's **Live Server** extension or any local HTTP server:

```bash
npx serve .              # requires Node.js
python3 -m http.server   # built-in Python alternative
```

## File structure inside `index.html`

| Section | ID / tag | Notes |
|---|---|---|
| Tailwind config | `<script>` in `<head>` | Custom colors, fonts, keyframes |
| Custom CSS | `<style>` in `<head>` | Hover effects, `.reveal`, `.dot-bg`, `.gradient-text` |
| Navigation | `<header id="navbar">` | Sticky, hamburger menu, desktop nav links |
| Hero | `<section id="hero">` | 2-column layout: text left, circular photo right |
| About | `<section id="about">` | Bio text + skill stack tags |
| Projects | `<section id="projects">` | 3-card grid |
| Contact | `<section id="contact">` | Email display + `mailto:` button |
| Footer | `<footer>` | Copyright + scroll-to-top |
| Scripts | `<script>` at end of `<body>` | Hamburger toggle, scroll navbar, Intersection Observer |

## Color system

All colors are applied via Tailwind utilities or raw `style` attributes matching this palette:

| Role | Value |
|---|---|
| Main background | `#0f172a` |
| Card background | `#1e293b` |
| Accent | `#6366f1` (indigo-500) |
| Accent hover | `#818cf8` (indigo-400) |
| Body text | `#f1f5f9` |
| Muted text | `#94a3b8` |

## Key custom CSS classes

- `.reveal` — starts invisible (`opacity:0, translateY(28px)`); Intersection Observer adds `.visible` to animate in
- `.dot-bg` — radial-gradient dot pattern used in the Hero background
- `.gradient-text` — indigo gradient applied to the name via `background-clip: text`
- `.skill-tag` — About section pill; has `translateY(-4px)` hover lift
- `.project-card` — Project card; hover adds `translateY(-6px)` + indigo border glow
- `.nav-link` — Desktop nav item; `::after` pseudo-element animates an underline on hover/active

## Content customization

| What to change | Where |
|---|---|
| Name, intro text | `#hero` and `#about` section text nodes |
| Profile photo | `<img src="...">` inside `#hero` — replace the `picsum.photos` URL |
| Skill tags | `.skill-tag` spans inside `#about` |
| Project cards | Each `<article>` inside `#projects` (3 total) |
| Email address | `mailto:` href and display text (appears in `#navbar`, `#contact`) |
