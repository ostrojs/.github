# Contributing to OstroJS

Thank you for considering contributing to **OstroJS**! Contributions of all kinds—bug reports, feature requests, documentation improvements, and pull requests—are welcome across all repositories in the `ostrojs` organization.

## Code of Conduct

This project and everyone participating in it is governed by the [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Getting Started

1. Fork the target repository on GitHub (e.g., `https://github.com/ostrojs/<repo>`).
2. Clone your fork locally:
   ```bash
   git clone https://github.com/<your-username>/<repo>.git
   cd <repo>
   ```
3. Ensure you are running **Node.js >= 22**, then install dependencies:
   ```bash
   npm install
   ```

## Development & Testing

- Run the test suite:
  ```bash
  npm test
  ```
- Build the package:
  ```bash
  npm run build
  ```
- Please ensure all new code is written in clean TypeScript, includes unit tests, and maintains **100% test coverage** (statements, branches, functions, and lines).

## Pull Request Process

1. Create a descriptive branch from the repository's default branch (e.g., `feat/my-feature` or `fix/issue-123`).
2. Keep changes focused and well-tested.
3. Update documentation or `README.md` if your change affects public APIs.
4. Open a Pull Request with a clear summary of the changes and link any related issues.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
