# Fern Leigh Dev Portfolio

This is the repository for my personal portfolio website, built with Next.js (App Router), React, and TypeScript. The site showcases my projects, experience, and approach to software development and quality assurance.

## Overview

This portfolio is a reflection of my skills and values as a software engineer. It is actively maintained to reflect my latest work and engineering practices, with a strong focus on quality, accessibility, and user experience.

The live site can be found at [https://www.fern-leigh.dev](https://www.fern-leigh.dev).

## Getting Started

To get a local copy up and running, follow these steps.

### Prerequisites

- Node.js (`>=24.12.0`)
- Yarn

### Installation

1. Clone the repo:
   ```sh
   git clone https://github.com/aurorastormbutterfly/fern-leigh-dev.git
   ```
2. Install dependencies:
   ```sh
   yarn install
   ```
3. Set up your environment variables by creating a `.env.local` file in the root of the project with your Firebase service account credentials:
   ```
   GOOGLE_APPLICATION_CREDENTIALS=<path to your service account json>
   ```
4. Run the development server:
   ```sh
   yarn dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser to see the result.

5. *(Optional)* To run the Playwright E2E tests locally, install the Playwright browsers first:
   ```sh
   yarn playwright install
   yarn test:e2e
   ```

## Pages and Features

### Home Page

An overview of my background, core expertise, and links to the Engineering Lab, LinkedIn, and GitHub in a responsive bento grid layout.

### About Page

Gives a glimpse into my professional ethos and personal interests, featuring:

- **Flip Cards:** Interactive cards that flip on click or keypress, supporting keyboard navigation and respecting `prefers-reduced-motion`.
- **Fern Illustrations:** Branded fern graphics integrated into the card components.

### Professional Experience Page

An interactive timeline of career roles with expandable experience cards and a downloadable CV.

### Portfolio Page (Engineering Lab)

Showcases personal and learning projects:

- **Firestore-Backed Projects:** Project data is fetched on the server from Cloud Firestore using `firebase-admin` inside a Next.js App Router Server Component (`src/app/portfolio/page.tsx`) and statically prerendered at build time for fast page loads and SEO.

## Accessibility

Accessibility is a core principle of this project:

- **Semantic HTML:** Uses landmark elements like `<main>`, `<header>`, and `<nav>` to structure pages clearly.
- **Keyboard Navigation:** All interactive elements, including flip cards, expandable cards, theme toggle, and navigation, are fully operable via keyboard.
- **Reduced Motion:** Respects `prefers-reduced-motion` for animations and transitions.
- **ARIA Attributes:** Uses appropriate ARIA attributes and roles for screen reader context.
- **Alt Text:** All images include descriptive alt text.
- **Automated A11y Checks:** Every page is scanned with `@axe-core/playwright` during E2E runs in CI.

## CI/CD Pipeline

The project uses GitHub Actions (`.github/workflows/CI.yml`) and Firebase App Hosting:

1. **Trigger:** Runs on push or pull request to `staging` and `main`.
2. **Testing:** Runs unit tests (Jest) and cross-browser E2E + accessibility tests (Playwright across Chromium, Firefox, WebKit, Mobile Chrome, and Mobile Safari).
3. **Firebase Credentials:** Injects the Firebase service account from GitHub Secrets so E2E tests can render Firestore-backed pages.
4. **Promotion to Production:** Pushing to `staging` deploys to the Firebase App Hosting staging backend for preview. Once CI passes, the `Promote to Production` job waits for manual approval, then pushes `staging` to `main` to trigger the production Firebase App Hosting rollout.

Both the `staging` and `production` Firebase App Hosting backends live in the same Firebase project and share the Cloud Firestore database.

## Testing Strategy

- **Unit Tests (`yarn test`):** Written with Jest and React Testing Library, covering individual components and pages in isolation.
- **End-to-End Tests (`yarn test:e2e`):** Written with Playwright using Page Object Models (`src/__tests__/e2e/poms/`), verifying navigation, interactive components, links, buttons, and axe-core accessibility across desktop and mobile viewports.

## Environment Variables

- `GOOGLE_APPLICATION_CREDENTIALS`: Path to the Firebase Admin service account JSON file used to query Firestore.
- `SHOW_PLACEHOLDER`: Optional feature flag checked in `RootLayout` (`src/app/layout.tsx`). When set to `"true"`, displays a placeholder page instead of the main site.
