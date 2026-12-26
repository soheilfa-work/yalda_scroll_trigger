# Yalda

A Next.js site for **Shab-e Yalda** (شب یلدا), the Persian winter solstice celebration. The repo currently starts from the default Next.js app and already includes Yalda artwork in `public/images`.

## About Shab-e Yalda

Yalda is the longest night of the year. Families gather to stay up, read Hafez, and share fruit, nuts, sweets, and tea. The images in this project cover those familiar scenes:

- Pomegranate and watermelon
- Mixed nuts and dried fruit
- Persian sweets
- Tea samovar
- Divan of Hafez

## Tech stack

- [Next.js](https://nextjs.org) 16 (App Router)
- [React](https://react.dev) 19
- [TypeScript](https://www.typescriptlang.org)
- [Tailwind CSS](https://tailwindcss.com) 4
- ESLint with `eslint-config-next`

## Getting started

Install [Node.js](https://nodejs.org) 20 or later, then install dependencies and start the development server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

Edit `app/page.tsx` to change the home page. The page updates as you save.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```text
yalda/
├── app/
│   ├── layout.tsx      # Root layout, fonts, and metadata
│   ├── page.tsx        # Home page
│   └── globals.css     # Global styles and Tailwind
├── public/
│   └── images/         # Yalda artwork
├── next.config.ts
├── package.json
└── tsconfig.json
```

## Images

Artwork lives in `public/images`. File names include spaces, so encode them when you reference them in URLs:

| File | Subject |
| --- | --- |
| `Persian Yalda Night Celebration Collage.png` | Full Yalda table scene |
| `Glossy Pomegranate Duo with Leaves and Arils.png` | Pomegranates |
| `Glossy Watermelon Duo Sticker.png` | Watermelon |
| `Mixed Nuts and Dried Fruits Bowl.png` | Nuts and dried fruit |
| `Persian Sweets on an Ornate Tray.png` | Sweets |
| `Ornate Persian Tea Samovar Set.png` | Tea samovar |
| `Divan of Hafez Still Life.png` | Hafez, roses, and tea |

Example with Next.js `Image`:

```tsx
import Image from "next/image";

<Image
  src="/images/Glossy%20Pomegranate%20Duo%20with%20Leaves%20and%20Arils.png"
  alt="Pomegranates"
  width={800}
  height={600}
/>
```

## Deploy

Build and run locally:

```bash
npm run build
npm run start
```

You can also deploy the app on [Vercel](https://vercel.com/new). See the [Next.js deployment docs](https://nextjs.org/docs/app/building-your-application/deploying) for other hosts.

## Learn more

- [Next.js documentation](https://nextjs.org/docs)
- [Learn Next.js](https://nextjs.org/learn)
