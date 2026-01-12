# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pnpm dev      # Start development server
pnpm build    # Build for production
pnpm preview  # Preview production build
pnpm check    # Run svelte-check and TypeScript type checking
```

## Tech Stack

- **Svelte 5** with TypeScript
- **Vite 7** as build tool
- **Tailwind CSS 4** with the Vite plugin (`@tailwindcss/vite`)
- **Lucide Svelte** for icons

## Architecture

This is a single-page landing application (not SvelteKit):
- Entry: `src/main.ts` mounts `App.svelte` to `#app`
- Static assets in `public/` are served from root

## Styling

Tailwind 4 uses CSS-based configuration in `src/app.css` with `@theme` directive:
- Custom colors: `primary`, `secondary`, `surface`, `background`, `text`, `border`, `indicator-*`
- Custom fonts: `font-primary` (Geist)
- Use theme tokens via Tailwind classes: `bg-surface`, `text-primary`, `border-border-subtle`, etc.
