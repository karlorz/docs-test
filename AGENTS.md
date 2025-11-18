# Project Overview

This is a documentation website built with [Docusaurus](https://docusaurus.io/), a modern static website generator using React. The project is structured to serve documentation pages, blog posts, and custom pages.

- **`docs/`**: Contains the markdown files for the documentation. The sidebar is automatically generated from the folder structure within this directory.
- **`blog/`**: Contains markdown files for blog posts.
- **`src/`**: Contains custom pages, React components, and CSS.
- **`docusaurus.config.js`**: The main configuration file for the Docusaurus site. It defines the site's title, theme, navigation, and plugins.
- **`package.json`**: Defines the project's dependencies and scripts.

# Building and Running

## Installation

Install the necessary dependencies using `yarn`:

```bash
yarn
```

## Local Development

To start the local development server:

```bash
yarn start
```

This will open a browser window with the live-reloading website.

## Building

To build the static site for production:

```bash
yarn build
```

The output will be in the `build/` directory.

## Deployment

The project can be deployed to GitHub Pages using the following command:

```bash
USE_SSH=true yarn deploy
```

# Development Conventions

This project follows the standard Docusaurus project structure and conventions.

- **Content:** Content is written in Markdown (`.md` or `.mdx`).
- **Styling:** Custom styling is done in `src/css/custom.css`.
- **Components:** Custom React components are located in `src/components/`.
- **Pages:** Custom pages are created in `src/pages/`.
