# ▶️ Bygg og kjør lokalt

## 🧰 Forutsetninger

- Git og GitHub-konto med tilgang til Navikt.
- Node.js (versjonen avhenger av appen du skal starte). Det er lurt å bruke en node­manager som [Mise](https://mise.jdx.dev/) for å bytte versjoner.
- npm (følger med Node)
- [GitHub Personal Access Token (PAT)](https://github.com/navikt/aksel?tab=readme-ov-file#tilgang-til-github-package-registry), tokenet må settes i variabelen `NPM_AUTH_TOKEN`. Husk å aktivere SSO for Navikt!
- SSH-nøkkel for å kunne pushe til repoet.

## 🚀 Kom i gang

Klon repoet

> **Merk:** Bytt ut `[repository-name]` med navnet på ditt repository.

```bash
git clone https://github.com/navikt/[repository-name]
cd [repository-name]
```

Installer avhengigheter

```bash
npm install
```

Start utviklingsserveren

```bash
npm run dev
```

Applikasjonen kjører nå på [http://localhost:3000](http://localhost:3000). Husk å sjekke `basePath` for appen din i repoet!
