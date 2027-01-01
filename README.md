# NotesClaim Landing Page

Static marketing site for NotesClaim. Built with Next.js 14 + Tailwind.

## Local dev

```bash
npm install
npm run dev
```

Visit http://localhost:3000

## Deploy

Push to GitHub, connect the repo in [Vercel](https://vercel.com/new). Auto-deploys on every push to `main`.

## Beta signup form

Beta signup is handled by the “Get beta access” email link in the `#join` section of `app/page.tsx`. The navigation and pricing calls to action link to this section.

Clicking “Get beta access” opens the visitor’s email app with a message addressed to `techrunch@hotmail.com` and the subject `Beta access — NotesClaim`. The page does not submit a form or store signup details; no Formspree form ID or backend signup configuration is required. To change the recipient or subject, edit the `mailto:` link in `app/page.tsx`.

## Edit copy

All copy lives in `app/page.tsx`. Edit, commit, push — Vercel redeploys in seconds.

## Structure

- Hero
- vs ChatGPT comparison (the #4 positioning moat)
- Features grid
- Pricing
- Beta signup
- Footer
