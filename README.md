# Tiangge — ECD100 example marketplace

Tiangge is a multi-seller online marketplace built step by step as the instructor's demo for **ECD100: E-Commerce with Digital Marketing**. Shoppers buy from many shops in one cart, sellers run their own shops, and an admin runs the platform.

| Folder | What it is | Stack |
| --- | --- | --- |
| `web/` | Storefront, seller and admin pages | Next.js, React, Tailwind CSS |
| `api/` | REST API | Laravel, Sanctum, MySQL |
| `mobile/` | Shopper app | React Native with Expo |
| `docs/` | Concept, architecture, wireframes, milestone notes | Markdown, Mermaid |

## Milestones

Each milestone matches a course topic and is tagged in Git, so you can check out the project exactly as it was demoed:

```bash
git checkout m02-architecture
```

| Tag | Topic | What it adds |
| --- | --- | --- |
| `m01-concept` | 1 | [Concept](docs/01-concept.md): users, business model, sitemap |
| `m02-architecture` | 2 | [Architecture](docs/02-architecture.md), data model draft, repo skeleton |

Later tags (wireframes, storefront, API, payments, mobile, PWA, dashboards, deployment, marketing) are added as the course goes on.

## Run it locally

```bash
# web
cd web && npm install && npm run dev      # http://localhost:3000

# mobile (scan the QR code with Expo Go)
cd mobile && npm install && npx expo start
```

The API setup arrives in milestone 5.
