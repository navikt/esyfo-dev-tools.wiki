# Nærmeste leder

Forslag til hvordan vi bygger vår egen nye masterkilde for nærmeste-leder-relasjoner.
Vi ønsker å:

- Motta nye relasjoner som registreres gjennom de eksisterende metodene (Altinn, sykemelding, endepunktet i team-sykemelding sin narmesteleder-applikasjon)
- Ta imot relasjoner fra frontender eller LPS i vår egen app og sende dem tilbake til dagens system.
- Kunne kutte koblingen til dagens system når alle avhengigheter er over på det nye.

![Narmesteleder Uml diagram](images/narmesteleder-sequence.png)

## Jobb med diagram laget i PlantUML

[Source file to diagram](diagrams/narmesteleder-sequence.puml)

Vi bruker [PlantUML](https://plantuml.com) til å beskrive diagrammet som kode.
For å jobbe med PlantUML og få raske forhåndsvisninger anbefales det å installere et plugin i favoritteditoren din.
Det finnes i hvert fall plugins for IntelliJ og VS Code.

For å generere et bilde av diagrammet som er definert i .puml-filen, kjør kommandoen

```bash
 docker run --rm \
  -v "$(pwd)":/workspace \
  -w /workspace \
  plantuml/plantuml narmesteleder-sequence.puml
```
