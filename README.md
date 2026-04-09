# infrontwebs-site

> Company website for **InFrontWebs** — AI automation & cloud infrastructure consulting firm, registered in the UK.

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![Static Export](https://img.shields.io/badge/Deploy-Static_Export-0A66C2?style=flat-square&logo=vercel&logoColor=white)](https://nextjs.org/docs/app/building-your-application/deploying/static-exports)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

**Live site:** [infrontwebs.com](https://infrontwebs.com)

---

## About InFrontWebs

InFrontWebs is a UK-registered consulting firm specialising in:

- **AI automation** — end-to-end workflow automation using LLMs, computer vision, and generative AI
- **Video pipeline engineering** — automated media production systems at scale
- **Cloud infrastructure** — RunPod GPU orchestration, GitHub Actions CI/CD, serverless architecture

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Deployment | Static export (zero server cost) |
| Hosting | CDN / static host |

---

## Project Structure

```
infrontwebs-site/
├── app/
│   ├── layout.tsx           # Root layout, metadata, fonts
│   ├── page.tsx             # Homepage
│   ├── services/page.tsx    # Services & expertise
│   ├── projects/page.tsx    # Portfolio / case studies
│   └── contact/page.tsx     # Contact page
├── components/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── Hero.tsx
│   └── ServiceCard.tsx
├── public/                  # Static assets
├── next.config.js           # output: 'export' for static build
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm or pnpm

### Installation

```bash
git clone https://github.com/InFrontWebs/infrontwebs-site.git
cd infrontwebs-site
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production Build

```bash
npm run build
```

This generates a fully static `out/` directory ready to deploy to any CDN or static host.

---

## Deployment

The site uses Next.js static export (`output: 'export'`), producing a CDN-deployable `out/` folder with no server-side runtime dependency. Deploy anywhere — Cloudflare Pages, GitHub Pages, S3 + CloudFront, or any static host.

---

## License

MIT — see [LICENSE](LICENSE)

---

Built by [InFrontWebs](https://infrontwebs.com) · Bangladesh
