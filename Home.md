> This wiki is a copy of the repository's [`docs/`](https://github.com/denis-coccodi/everise-frontend/tree/main/docs) folder, written again on every merge to `main`. Edit `docs/`, not the wiki. The same pages, in the site's look: [everise.dev/docs/frontend/](https://everise.dev/docs/frontend/).


# Everise frontend

The Angular app of [everise.dev](https://everise.dev), the Everise FC community site, themed after FINAL FANTASY XIV. It talks to the [backend](https://everise.dev/docs/backend/) through `/api`, which the frontend Worker forwards over a service binding.

These pages are the frontend's technical reference. They live in the repository's `docs/` folder, change in the same pull requests as the code, and are served at everise.dev/docs/frontend/. The plain-language [site guide](https://everise.dev/guide/) is built from the same folder (`docs/_guide`), and the [backend docs](https://everise.dev/docs/backend/) from the backend's.

| Page                                      | What it covers                                                  |
| ----------------------------------------- | --------------------------------------------------------------- |
| [Architecture](Architecture)           | Nx layers, libraries, state, API types, code rules              |
| [Website structure](Website-structure) | Every page, its address and who can use it                      |
| [Theme](Theme)                         | The FFXIV look, role tokens, building blocks, where styles live |
| [Accessibility](Accessibility)         | WCAG 2.2 AA rules and how to check a change                     |
| [Development](Development)             | Running locally, commands, the checks before pushing            |
| [Deployment](Deployment)               | The Worker, environments, CI/CD, releases, search engines       |
| [Features](Features)             | How each feature works in the browser, next to its backend page |

![The global feed in dark mode](https://raw.githubusercontent.com/denis-coccodi/everise-frontend/main/docs/screenshots/feed.png)
