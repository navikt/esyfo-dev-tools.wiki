# Beste praksis for Pull Requests

Vi bruker [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) som arbeidsmetodikk for endringer.

## Beskrivelse

Alle Pull Requests (PR) skal ha en tydelig beskrivelse som forklarer **hva** som er endret og **hvorfor** endringen er gjort. Dette gjør det enklere for andre å gjennomgå koden.

- **Hold PR-ene små:** Forsøk å holde endringene så små og fokuserte som mulig, samtidig som de leverer verdi. Store endringer er vanskeligere å reviewe og øker risikoen for feil.
- **Semantiske commits:** Vi oppfordrer til bruk av [Conventional Commits](https://www.conventionalcommits.org/) for å skape en ryddig og lesbar historikk.

## Sjekkliste før merge

- [ ] Koden bygger
- [ ] Koden er forståelig
- [ ] Tester er oppdatert/lagt til
- [ ] Ingen linting-feil
