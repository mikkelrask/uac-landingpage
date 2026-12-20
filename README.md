# UAC Launch Control Docs

Documentation site for [UAC Launch Control](https://github.com/mikkelrask/uaclaunchcontrol) — a cross-platform Doom source port launcher.

Built with [Astro](https://astro.build) + [Starlight](https://starlight.astro.build).

## 🚀 Project Structure

```
.
├── public/              # Static assets (images, favicons)
├── src/
│   ├── assets/          # Page assets
│   ├── content/
│   │   └── docs/        # Documentation pages (Markdown and MDX)
│   └── content.config.ts
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## 🧞 Commands

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm ci`            | Installs dependencies                            |
| `npm run dev`                | Starts local dev server at `localhost:4321`      |
| `npm run build`              | Build your production site to `./dist/`          |
| `npm run preview`            | Preview your build locally, before deploying     |
| `npm run astro -- ...`          | Run CLI commands like `astro add`, `astro check` |

## 📖 Content

This documentation covers:

- **Getting Started** — Installation and first-time setup
- **Guides** — Protocol creation/sharing, managed imports, linked libraries, source ports and base games
- **Reference** — Settings, theming, keyboard shortcuts, UAC Registry
- **For Developers** — Architecture, API, building from source

## License

See the main [UAC Launch Control repository](https://github.com/mikkelrask/uaclaunchcontrol) for license information.

## Updating the guides

Use the current application source and UI as the reference. Keep Getting Started focused on Quick Setup, task guides focused on later actions/recovery, and Settings as the control reference. Player pages should explain Registry benefits and consent; protocol/API details belong in For Developers.

Add new pages to the sidebar in `astro.config.mjs`, preserve existing page URLs where possible, and verify internal fragments as well as page links. Screenshots in `public/` should show the current app and have descriptive alt text. Build with `npm run build` before publishing. Release notes load from GitHub at runtime and do not need a copied changelog here.
