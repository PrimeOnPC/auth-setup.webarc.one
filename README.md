# auth-setup — Authentication in 5 Minutes. Free.

> A complete, production-ready auth system for Next.js — including 
> 3 OAuth providers, type-safe ORM, pre-built UI components, 
> and full documentation. Free forever.

🔗 **Live demo + docs:** [auth-setup.webarc.one](https://auth-setup.webarc.one)  
💬 **Community:** [Discord](https://discord.gg/HpapBe885J)  
📖 **Full Docs:** [auth-setup.webarc.one/docs](https://auth-setup.webarc.one/docs)

---

## Why This Exists

Setting up authentication from scratch is the same painful 
process every single project. OAuth configs, database schemas, 
session handling, protected routes, UI components — it takes 
days to get right.

**auth-setup does it once, correctly, so you don't have to.**

Clone it. Configure your `.env`. Ship.

---

## What's Included

- 🔐 **BetterAuth** — the most comprehensive auth framework for Next.js
- 🌐 **3 OAuth Providers** — Google, GitHub, and X/Twitter out of the box
- 🗄️ **Prisma + PostgreSQL** — type-safe database layer, migrations ready
- 🎨 **Pre-built UI Components** — login, register, OAuth buttons, all styled
- 📖 **Full Documentation** — 10-section step-by-step guide
- 🤖 **AI-assisted setup** — automate configuration with AI
- 💬 **Discord community** — support and help when you get stuck

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| Auth | BetterAuth |
| Language | TypeScript |
| Database | PostgreSQL |
| ORM | Prisma |
| Styling | Tailwind CSS |

---

## Quick Start

Get running in under 5 minutes:

**1. Clone the repo**
```bash
# Option A — Clone directly
git clone <repository-url>
cd auth-setup

# Option B — Use as GitHub Template
# Click "Use this template" above, then clone your copy
```

**2. Install dependencies**
```bash
npm install
```

**3. Set up environment variables**
```bash
cp .env.example .env.local
# Fill in your values — see docs for details
```

**4. Run database migrations**
```bash
npx prisma migrate deploy
```

**5. Start dev server**
```bash
npm run dev
# Visit http://localhost:3000
```

That's it. Full auth system running locally in 5 minutes.

---

## Environment Variables

```env
# Database
DATABASE_URL=

# BetterAuth
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# GitHub OAuth
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

# X / Twitter OAuth
TWITTER_CLIENT_ID=
TWITTER_CLIENT_SECRET=
```

Full setup guide at [auth-setup.webarc.one/docs](https://auth-setup.webarc.one/docs)

---

## Documentation Sections

1. Quick Start
2. Prerequisites
3. Environment Variables
4. Database Setup
5. OAuth Providers
6. Customization
7. Adding Features (protected routes, roles)
8. Deployment
9. Troubleshooting
10. External Docs

---

## Built By

**Parth Singh** — Full-stack developer & indie maker  
Part of the [WebArc.One](https://webarc.one) ecosystem.

🌐 [webarc.one](https://webarc.one) · 
🐦 [@parthfullstack](https://x.com/parthfullstack) · 
💼 [LinkedIn](https://linkedin.com/in/parthfullstack)

---

## Repo Topics

`nextjs` `typescript` `authentication` `betterauth` `prisma` 
`postgresql` `oauth` `tailwindcss` `starter-template` 
`open-source` `boilerplate` `nextjs-template`
