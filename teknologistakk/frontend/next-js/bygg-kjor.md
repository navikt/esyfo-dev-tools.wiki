# ▶️ Bygg og kjør lokalt

## 🧰 Forutsetninger

- Git & GitHub konto med rettigheter til Navikt.
- Node.js (versjon er avhengig av appen du ønsker å starte). Det er fint å bruke en node manager som fnm, for å bytte versjon.
- npm (følger med Node)
- [GitHub Personal Access Token (PAT)](https://github.com/navikt/aksel?tab=readme-ov-file#tilgang-til-github-package-registry), token må bli satt i variabel `NPM_AUTH_TOKEN`. Husk å legge til SSO til Navikt!
- ssh nøkkel for å kunne pushe til repoet.

## 🚀 Kom i gang

Klon repositoriet

> **Merk:** Erstatt `[repository-name]` med navnet på ditt repository.

```bash
git clone https://github.com/navikt/[repository-name]
cd [repository-name]
```

Installer avhengigheter

```bash
npm install
```

Start utviklingsserver

```bash
npm run dev
```

Applikasjonen kjører nå på [http://localhost:3000](http://localhost:3000). Husk å sjekke base path av appen din i repoet!
