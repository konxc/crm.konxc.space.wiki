# Getting Started untuk Developer

## Quick Start

### Requirements
- Node.js 20+
- pnpm 9+
- Turso account (untuk database)

### Installation

```bash
git clone https://github.com/konxc/digital-workspace-ecosystem.git
cd digital-workspace-ecosystem
pnpm install
```

### Setup Environment

Copy `.env.example` ke `.env`:

```bash
cp .env.example .env
```

Edit `.env` dengan konfigurasi kamu:
- `DATABASE_URL` - Turso database URL
- `DATABASE_AUTH_TOKEN` - Turso auth token
- `SESSION_SECRET` - Random secret untuk session

### Run Database Migrations

```bash
pnpm run db:push
```

### Start Development Server

```bash
pnpm run dev
```

Akses di http://localhost:5173

## Tech Stack

- **Frontend**: SvelteKit 5 + Svelte 5 Runes
- **Database**: Turso (libSQL/PostgreSQL)
- **ORM**: Drizzle ORM
- **Auth**: Lucia v3
- **Styling**: Tailwind CSS 4
- **i18n**: Paraglide JS

## Project Structure

```
src/
├── routes/           # Pages & API routes
├── lib/
│   ├── components/  # Reusable components
│   ├── server/      # Server-side utilities
│   │   ├── auth.ts  # Lucia auth
│   │   └── db/      # Database schema
│   └── docs.ts      # Documentation registry
├── design-system/   # CSS design tokens
└── app.css          # Global styles
```

## Development Guidelines

### Code Style
- Follow Svelte 5 Runes syntax (`$state`, `$derived`, `$effect`)
- TypeScript strict mode enabled
- ESLint + Prettier configured

### Git Workflow
- Create feature branches from `main`
- Commit messages follow conventional commits
- PR ke `main` after review

## Need Help?

- GitHub Issues: Create issue
- Documentation: `/docs` folder
- Community: Coming soon