# St Margaret Web App - Frontend Guide

## Overview

This is the frontend web application for St Margaret. It is currently in its early stage -- the foundation is set up and ready for development, but no custom pages or components have been built yet.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI Library | React 19 |
| Language | TypeScript (strict mode) |
| Styling | Tailwind CSS v4 |
| Build Tool | Turbopack (built into Next.js) |
| Fonts | Geist Sans & Geist Mono |

---

## Getting Started

### Prerequisites

- Node.js 18+ installed
- Git installed
- A code editor (VS Code recommended)

### Setup

```bash
# Clone the repo
git clone https://github.com/Paschal20/st-margaret-webapp.git
cd st-margaret-webapp

# Install dependencies
npm install

# Start the dev server
npm run dev
```

The app will be available at **http://localhost:3000**.

### Other Commands

```bash
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint checks
```

---

## Project Structure

```
st-margaret-webapp/
  design/              # Design assets (Figma exports, mockups, etc.)
  public/              # Static assets (images, icons)
  src/
    app/               # Pages and routes (App Router)
      layout.tsx       # Root layout (fonts, metadata, body wrapper)
      page.tsx         # Home page (currently default starter)
      globals.css      # Global styles + Tailwind config
    components/        # Reusable UI components (to be created)
    lib/
      api.ts           # HTTP API client (ready to use)
      types.ts         # Shared TypeScript types
```

---

## What's Set Up

### API Client (`src/lib/api.ts`)

A ready-to-use HTTP client that talks to a REST API backend:

```typescript
import { api } from "@/lib/api";

// Examples:
const users = await api.get<User[]>("/users");
const result = await api.post<Recipe>("/recipes", { body: newRecipe });
await api.delete(`/recipes/${id}`);
```

The backend URL is configured via environment variable:
```
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080/api
```

### TypeScript Types (`src/lib/types.ts`)

Generic response types are defined and ready:

```typescript
interface ApiResponse<T> {
  data: T;
  message?: string;
}

interface PaginatedResponse<T> {
  data: T[];
  total: number;
  page: number;
  pageSize: number;
}
```

Domain-specific types (User, Recipe, Event, etc.) will be added as features are built.

### Styling

Tailwind CSS v4 is configured. Use utility classes directly in components:

```tsx
<div className="flex items-center gap-4 p-6 bg-white rounded-lg shadow">
  <h1 className="text-2xl font-bold">Title</h1>
</div>
```

Dark mode is supported via `dark:` variants.

---

## Current State

The app currently shows the **default Next.js welcome screen**. This is the starting point -- all custom UI will be built from here.

---

## Roadmap / Planned Features

| Phase | What | Status |
|---|---|---|
| 1 | Project setup & deployment | Done |
| 2 | Design system & shared components | Next |
| 3 | Core pages (Home, Dashboard, etc.) | Pending |
| 4 | API integration & data fetching | Pending |
| 5 | Authentication & user management | Pending |
| 6 | Additional features & polish | Pending |

---

## Design Collaboration

Design files (Figma exports, mockups, color palettes, etc.) go in the `design/` folder. Supported file types: `.fig`, `.sketch`, `.psd`, `.ai`, `.xd`, `.svg`, `.png`, `.jpg`.

---

## Deployment

The app is deployed on **Vercel** (auto-deploys from the `master` branch on GitHub).

Live URL: https://st-margaret-webapp.vercel.app

---

## Contributing

1. Create a new branch from `master`
2. Make your changes
3. Run `npm run lint` to check for issues
4. Commit and push
5. Open a pull request

---

## Questions?

Reach out to the team on the group chat.
