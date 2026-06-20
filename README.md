# Learning Dashboard

This project is a high-fidelity student dashboard prototype built with Next.js App Router, Supabase, Tailwind CSS, Framer Motion, and Lucide React.

## Architecture

- The homepage is a server component that fetches course data from Supabase before rendering.
- The dashboard shell is a client component so the motion transitions, sidebar highlight, and progress bars can animate smoothly.
- When Supabase credentials are missing or the query fails, the app falls back to seeded demo data and shows a visible notice instead of breaking the page.
- Loading and error states are handled with route-level `loading.tsx` and `error.tsx` files.

## Environment

Create a `.env.local` file with:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`

## Notes

- The UI is intentionally dark, responsive, and bento-grid based.
- Progress bars animate with transforms rather than width changes to avoid layout shifts.
- Sidebar highlighting uses Framer Motion `layoutId` for a snappy shared-element effect.This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
