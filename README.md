# NoteHub (Zustand and SEO)

The NoteHub notes app with state management in Zustand and SEO optimization.

**Live demo:** [08-zustand-indol-sigma.vercel.app](https://08-zustand-indol-sigma.vercel.app)

## Features

- Separate page for creating a note (`/notes/action/create`)
- The note draft is saved in a Zustand store with `persist`, so it stays after a page reload
- Page titles, descriptions and Open Graph tags with `generateMetadata`
- Filtering by tag, note preview in a modal window, search and pagination

## Tech stack

Next.js (App Router), TypeScript, Zustand, TanStack Query, Axios, CSS Modules

## Getting started

```bash
git clone https://github.com/kskarina/08-zustand.git
cd 08-zustand
npm install
```

Create a `.env.local` file in the project root:

```text
NEXT_PUBLIC_NOTEHUB_TOKEN=your_notehub_token
```

Then run `npm run dev` and open [http://localhost:3000](http://localhost:3000).

## Author

Karina Strupinska – [GitHub](https://github.com/kskarina) · [LinkedIn](https://www.linkedin.com/in/karina-strupinska/)
