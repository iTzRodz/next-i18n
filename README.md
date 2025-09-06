# Next.js Internationalization (i18n) Project

A comprehensive Next.js application demonstrating internationalization implementation using `next-i18next`. This project was developed as part of a **Rocketseat** educational class to showcase best practices for building multilingual web applications.

## 🌐 Features

- **Multi-language Support**: English and Portuguese locales
- **SSG/SSR Compatible**: Works with both Static Site Generation and Server-Side Rendering
- **Type-safe**: Built with TypeScript for better development experience
- **Modern Stack**: Next.js 15 with React 19
- **Styling**: Tailwind CSS for responsive design
- **Developer Experience**: ESLint for code quality and Turbopack for faster builds

## 🚀 Getting Started

### Prerequisites

- Node.js (version 18 or higher)
- npm, yarn, pnpm, or bun

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd i18n-next
```

2. Install dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
```

3. Start the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## 🌍 Internationalization Setup

This project uses [`next-i18next`](https://github.com/i18next/next-i18next) for internationalization:

- **Default Locale**: English (`en`)
- **Supported Locales**: English (`en`), Portuguese (`pt`)
- **Translation Files**: Located in `public/locales/[locale]/`

### Adding New Translations

1. Add your translation keys to the appropriate JSON files in `public/locales/`
2. Use the `useTranslation` hook in your components:

```typescript
import { useTranslation } from "next-i18next";

export default function MyComponent() {
  const { t } = useTranslation("common");

  return <h1>{t("welcome")}</h1>;
}
```

## 📁 Project Structure

```
├── public/
│   └── locales/           # Translation files
│       ├── en/            # English translations
│       └── pt/            # Portuguese translations
├── src/
│   ├── pages/             # Next.js pages
│   └── styles/            # Global styles
├── next-i18next.config.js # i18n configuration
└── next.config.ts         # Next.js configuration
```

## 🛠️ Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build the application for production
- `npm run start` - Start the production server
- `npm run lint` - Run ESLint for code quality checks

## 📚 Learning Resources

This project was created as part of a **Rocketseat** educational class. For more learning content about React, Next.js, and modern web development, visit [Rocketseat](https://rocketseat.com.br/).

## 🔗 Useful Links

- [Next.js Documentation](https://nextjs.org/docs)
- [next-i18next Documentation](https://github.com/i18next/next-i18next)
- [i18next Documentation](https://www.i18next.com/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

## 📄 License

This project is for educational purposes as part of Rocketseat's curriculum.
