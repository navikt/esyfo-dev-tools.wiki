# Nærmeste leder

Suggestion for how we build our own new master source for narmesteleder relations
We want to:

- Receive new relations registered using the original methods (Altinn, sykemelding, endpoint in team-sykemelding narmesteleder application)
- Accept relations from frontends or LPS to our own app, and feed those back to the current system.
- Be able to sever link to current system once all dependants have transitioned to the new.

![Narmesteleder Uml diagram](images/narmesteleder-sequence.png)

## Work with diagram made with PlantUml

[Source file to diagram](diagrams/narmesteleder-sequence.puml)

We use [PlantUml](https://plantuml.com) to define a diagram through code.
To work with plantUml and get quick previews, it is recommended to install a plugin for your editor of choice.
There are plugins for Intellij and VS Code available at least.

In order to generate an image for the diagram specified in the .puml file, run the command

```bash
 docker run --rm \
  -v "$(pwd)":/workspace \
  -w /workspace \
  plantuml/plantuml narmesteleder-sequence.puml
```
