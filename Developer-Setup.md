## Getting Started

To run the project locally:

1. `git clone git@github.com:SiloCityLabs/filameter.com.git`
2. `cd filameter.com`
3. Copy `.env.example` and create `.env.local` and update values
4. `pnpm install` to install missing packages
5. `pnpm run dev`
6. Open [http://localhost:3000](http://localhost:3000) in your browser to view the website.

## Editing the Website

You can modify the main content of the site by editing the following files:

- app/pages.tsx: The main landing page of the website.

- app/layout.tsx: The layout file for shared elements like headers or footers.

The project auto-updates changes as you edit.

## Deployment

This website is hosted on GitHub Pages. To deploy updates create a PR, commit and push. When merged into master github actions will automatically build and deploy.

## Features

- **Optimized Performance**: Uses [next/font](https://nextjs.org/docs/basic-features/font-optimization) for automatic font optimization.

- **Modern Framework**: Built with the power of Next.js and React.
