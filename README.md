# Edith

**Edith** is an early-stage, open-source project exploring a simpler way for creators to find video editors and for editors to find creator opportunities. The goal is to make collaboration and hiring easier, especially for short-form and social video work.

> **Project status:** Early stage. Features and setup are still evolving. We do not currently publish verified user, download, or usage numbers.

## What it includes

The current React application has pages and flows for:

- Creator and editor discovery (`/find-editors` and `/find-creators`)
- Account signup and login
- Profile setup
- Contact, about, careers, blog, and editor application pages
- Firebase Authentication and Firestore integration

The project is built with React, TypeScript, Vite, React Router, Firebase, and Tailwind CSS. The repository is a work in progress; review the code and Firebase configuration before using it in production.

## Screenshots

Screenshots have not yet been added to the repository. We plan to add current UI screenshots under `docs/screenshots/` as the product stabilizes. If you contribute screenshots, please avoid including personal information, private data, or credentials.

## Getting started

### Requirements

- Node.js (a current LTS release is recommended)
- npm
- A Firebase project for authentication and Firestore-backed functionality

### Install and run

```bash
git clone https://github.com/techedstudioscontact-oss/edith.git
cd edith
npm ci
npm run dev
```

Open the local URL printed by Vite in your terminal.

### Firebase setup

The app currently initializes Firebase in `src/lib/firebase.ts`. Before running your own deployment or handling real user data:

1. Create a Firebase project and enable the Firebase services the app uses (Authentication, Firestore, and Analytics).
2. Replace the demo Firebase project configuration in `src/lib/firebase.ts` with your own project configuration.
3. Review and deploy `firestore.rules` for your use case; do not assume demo rules are suitable for production.
4. Restrict Firebase usage and configure authorized domains in the Firebase console.

Firebase web API keys identify a Firebase project and are normally included in client apps; they are not a substitute for security rules. Protect user data with appropriate Firebase security rules and project restrictions.

## Usage

Start the development server, open the app in your browser, and explore the signup/login, profile setup, creator discovery, and editor discovery flows. Some functionality depends on a correctly configured Firebase project. This repository is a starting point, not a hosted service or production-readiness guarantee.

Available scripts:

```bash
npm run dev      # Start the local development server
npm run build    # Type-check and create a production build
npm run lint     # Run ESLint
npm run preview  # Preview a production build locally
```

## Roadmap

- Improve onboarding and creator/editor profiles
- Document deployment and Firebase configuration in more detail
- Add screenshots and accessibility notes
- Explore publishing reusable AI skills and prompts as a separate, clearly documented resource; these are planned and are not currently included as a finished feature of Edith
- Welcome community feedback on the product direction and contribution process

## Contributing

Contributions, bug reports, and thoughtful feature suggestions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. For security-sensitive issues, do not post private information or credentials in a public issue.

## License

Edith is made available under the [MIT License](LICENSE). Third-party dependencies and services remain subject to their own licenses and terms.

## Maintainers

Maintained by [Teched Studios](https://github.com/techedstudioscontact-oss).
