# Suburbia

[![Next.js](https://img.shields.io/badge/Next.js-15-blue?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61dafb?logo=react)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-3d-black?logo=three.js)](https://threejs.org/)
[![Prismic](https://img.shields.io/badge/Prismic-CMS-5163ba?logo=prismic)](https://prismic.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38bdf8?logo=tailwindcss)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Suburbia** is a modern, interactive web application built with Next.js 15, React 19, Three.js, GSAP, and Prismic CMS. It features advanced 3D graphics, smooth animations, and a customizable content structure powered by Prismic Slices.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Scripts](#scripts)
- [Prismic Integration](#prismic-integration)
- [Customization](#customization)
- [Development Workflow](#development-workflow)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Features

- ⚡️ **Next.js 15** with Turbopack for blazing fast builds and HMR
- 🎨 **React 19** for modern UI development
- 🛹 **Three.js** & **@react-three/fiber/drei** for immersive 3D scenes and interactions
- 🎬 **GSAP** for high-performance, timeline-based animations
- 📰 **Prismic CMS** with Slice Machine for flexible, slice-based content modeling
- 💅 **Tailwind CSS** (with fluid-tailwind) for responsive, scalable design
- 🧩 Modular, slice-based content architecture
- 🧪 TypeScript, ESLint, and full type safety
- 🚀 Optimized for performance and SEO

---

## Tech Stack

- **Framework:** [Next.js](https://nextjs.org/) 15
- **UI:** [React](https://react.dev/) 19, [Tailwind CSS](https://tailwindcss.com/)
- **3D/Animation:** [Three.js](https://threejs.org/), [@react-three/fiber](https://docs.pmnd.rs/react-three-fiber/getting-started/introduction), [GSAP](https://greensock.com/gsap/)
- **CMS:** [Prismic](https://prismic.io/) with [Slice Machine](https://prismic.io/slice-machine)
- **Linting/Formatting:** ESLint, TypeScript
- **Package Manager:** [pnpm](https://pnpm.io/)

---

## Project Structure

```
.
├── .next/                  # Next.js build output
├── customtypes/            # Prismic custom type definitions
├── public/                 # Static assets (images, fonts, etc.)
├── src/                    # Application source code
│   ├── components/         # React components
│   ├── pages/              # Next.js pages (if using pages directory)
│   ├── app/                # Next.js app directory (if using app router)
│   ├── prismicio.ts        # Prismic client setup
│   └── ...                 # Other source files
├── tailwind.config.ts      # Tailwind CSS configuration
├── slicemachine.config.json# Prismic Slice Machine config
├── package.json            # Project metadata and scripts
├── pnpm-lock.yaml          # pnpm lockfile
└── README.md               # Project documentation
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [pnpm](https://pnpm.io/) (recommended for this project)
- [Prismic account](https://prismic.io/) and repository

### Installation

```sh
pnpm install
```

### Environment Variables

Create a `.env.local` file in the root directory and add your Prismic repository details:

```env
NEXT_PUBLIC_PRISMIC_REPOSITORY_NAME=your-repo-name
NEXT_PUBLIC_PRISMIC_ENVIRONMENT=your-environment
```

### Running the Development Server

```sh
pnpm dev
```

Visit [http://localhost:3000](http://localhost:3000) to view the app.

---

## Scripts

- `pnpm dev` — Start the development server with Turbopack
- `pnpm build` — Build the application for production
- `pnpm start` — Start the production server
- `pnpm lint` — Run ESLint
- `pnpm slicemachine` — Launch Prismic Slice Machine UI

---

## Prismic Integration

- All Prismic configuration is managed in [`src/prismicio.ts`](src/prismicio.ts).
- Custom types and slices are defined in the `customtypes/` directory.
- Use the Slice Machine UI (`pnpm slicemachine`) to model content and push changes to Prismic.

---

## Customization

- **3D Scenes:** Edit or add Three.js scenes in `src/components/` or a dedicated `src/3d/` directory.
- **Slices:** Create new slices in Prismic Slice Machine and map them to React components.
- **Styling:** Customize Tailwind settings in [`tailwind.config.ts`](tailwind.config.ts).
- **Animations:** Use GSAP for advanced timeline-based animations in your components.

---

## Development Workflow

1. Clone the repository and install dependencies.
2. Set up your Prismic repository and configure environment variables.
3. Run `pnpm slicemachine` to model your content.
4. Start the dev server with `pnpm dev`.
5. Build and deploy with `pnpm build` and `pnpm start`.

---

## Contributing

Contributions are welcome! Please open issues and pull requests for bug fixes, features, or documentation improvements.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a pull request

---

## Troubleshooting

- **Prismic API errors:** Check your environment variables and repository permissions.
- **3D/GSAP issues:** Ensure browser compatibility and check the console for errors.
- **Build errors:** Make sure all dependencies are installed and up to date (`pnpm install`).
- **Slice Machine issues:** Restart the Slice Machine UI and check your Prismic credentials.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---