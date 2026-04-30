# my-next-app

A Next.js web application with TypeScript and Tailwind CSS.

## Prerequisites

- **Node.js** v18 or later
- **npm** v9 or later

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run the development server:**
   ```bash
   npm run dev
   ```

3. **Open the app:**
   Navigate to [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
my-next-app/
├── src/
│   └── app/
│       ├── globals.css    # Global styles
│       ├── layout.tsx    # Root layout
│       └── page.tsx       # Home page
├── public/                # Static assets
├── package.json          # Dependencies
├── tsconfig.json         # TypeScript config
├── tailwind.config.js    # Tailwind config
├── postcss.config.mjs    # PostCSS config
└── next.config.mjs      # Next.js config
```

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)