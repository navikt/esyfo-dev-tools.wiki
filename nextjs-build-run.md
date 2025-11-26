# ▶️ Build and run locally

## 🧰 Prerequisites

- Git & GitHub account with access to Navikt.
- Node.js (version depends on the app you want to start). It is good to use a node manager like fnm to switch versions.
- npm (included with Node)
- [GitHub Personal Access Token (PAT)](https://github.com/navikt/aksel?tab=readme-ov-file#tilgang-til-github-package-registry), token must be set in the variable `NPM_AUTH_TOKEN`. Remember to enable SSO for Navikt!
- ssh key to be able to push to the repo.

## 🚀 Get started

Clone the repository

> **Note:** Replace `[repository-name]` with the name of your repository.

```bash
git clone https://github.com/navikt/[repository-name]
cd [repository-name]
```

Install dependencies

```bash
npm install
```

Start development server

```bash
npm run dev
```

The application is now running at [http://localhost:3000](http://localhost:3000). Remember to check the base path of your app in the repo!
