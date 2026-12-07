# Contributing to Edith

Thanks for your interest in contributing. Edith is an early-stage project, so discussion and small, focused contributions are especially useful.

## Before you start

- Check existing issues and pull requests to avoid duplicate work.
- For a substantial feature, open an issue first to discuss the approach.
- Never include passwords, API credentials, private user data, or other secrets in issues or pull requests.

## Development setup

1. Fork the repository and clone your fork.
2. Install dependencies with `npm ci`.
3. Configure your own Firebase project as described in the README; do not use production or another person's credentials.
4. Run `npm run dev` to start the development server.

## Making a change

- Keep pull requests focused and explain the user need they address.
- Follow the existing TypeScript and React patterns.
- Update documentation when setup or behavior changes.
- Run `npm run lint` and `npm run build` before submitting when possible.
- Include screenshots for visual changes, ensuring they contain no personal or sensitive information.

## Pull requests

Describe the change, how you tested it, and any Firebase setup or configuration needed. A maintainer may ask for revisions or additional context before merging.

By contributing, you agree that your contributions will be licensed under the repository's MIT License.
