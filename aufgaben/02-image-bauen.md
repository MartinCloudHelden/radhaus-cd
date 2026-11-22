# Aufgabe 2: Image bauen

⏱ ca. 15 Minuten · [Zurück zur Übersicht](../README.md)

## Ziel

Aus dem getesteten Code wird **genau einmal** ein Container-Image gebaut. Es bekommt als Tag den **Commit-SHA** – so lässt sich jedes Image eindeutig einem Commit zuordnen. Dieses eine Image geht später nach Staging und Produktion: *Build once, deploy many*.

## Aufgabe

Lege die Datei `.github/workflows/cd.yml` an. Der Workflow soll

1. `CD` heißen,
2. bei `push` auf `main` starten und zusätzlich von Hand (`workflow_dispatch`),
3. für den ganzen Workflow nur `contents: read` erlauben,
4. einen Job **`test`** haben – kopiere dafür den Job `test` aus `ci.yml`,
5. einen Job **`build`** haben, der erst nach `test` startet und
   1. den Code holt,
   2. den Image-Namen festlegt – diesen Step bekommst du fertig (siehe unten),
   3. das Image baut: `docker build` mit dem Namen aus `$IMAGE` als Tag und dem Commit-SHA als Build-Argument `GIT_SHA`.

Diesen Step übernimmst du unverändert:

```yaml
      - name: Image-Namen festlegen
        run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}:${GITHUB_SHA}" >> "$GITHUB_ENV"
```

Er schreibt den Image-Namen in die Umgebungsvariable `IMAGE`, die alle folgenden Steps des Jobs kennen. `${GITHUB_REPOSITORY,,}` wandelt `DeinName/radhaus-cd` in Kleinbuchstaben um – Docker erlaubt in Image-Namen keine Großbuchstaben.

Committe direkt auf `main` (oder per PR, wenn du ein Ruleset hast).

## Geschafft, wenn …

- im Tab **Actions** ein Lauf `CD` mit den Jobs `test` → `build` grün ist,
- im Log von `build` am Ende `naming to ghcr.io/…/radhaus-cd:<40-stelliger SHA>` steht.

## Fragen zum Nachdenken

- Warum ist der Commit-SHA ein besserer Tag als `latest`?
- Wo ist das Image jetzt – und was passiert damit, wenn der Job endet?

<details>
<summary>Tipp 1: Der <code>docker build</code>-Befehl</summary>

```bash
docker build --build-arg GIT_SHA="$GITHUB_SHA" --tag "$IMAGE" .
```

Der Punkt am Ende heißt: Baue mit dem `Dockerfile` im aktuellen Verzeichnis. Auf den GitHub-Runnern ist Docker schon installiert. [Docker: `docker build`](https://docs.docker.com/reference/cli/docker/buildx/build/)

</details>

<details>
<summary>Tipp 2: Gerüst</summary>

```yaml
name: CD

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  test:
    # aus ci.yml kopieren

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Image-Namen festlegen
        run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}:${GITHUB_SHA}" >> "$GITHUB_ENV"
      - name: Image bauen
        run: # Tipp 1
```

</details>

## Doku

- [GitHub: Umgebungsvariablen mit `GITHUB_ENV` setzen](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#setting-an-environment-variable)
- [GitHub: Standard-Umgebungsvariablen wie `GITHUB_SHA`](https://docs.github.com/en/actions/reference/workflows-and-actions/variables#default-environment-variables)
