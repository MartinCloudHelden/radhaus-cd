# Aufgabe 5: Staging mit Smoke Test

⏱ ca. 15 Minuten · [Zurück zur Übersicht](../README.md)

## Ziel

Bevor etwas in Produktion geht, läuft es in einer produktionsnahen Umgebung: **Staging**. In unserer Übung startet der Job das Image **aus der Registry** auf dem Runner und prüft mit einem **Smoke Test**, ob der Shop überhaupt lebt. Das Skript dafür ist fertig: `scripts/smoke-test.sh`.

Wichtig: Es wird **nicht neu gebaut**. Staging nutzt genau das Image, das in Aufgabe 4 gescannt und gepusht wurde.

## Aufgabe

Ergänze in `cd.yml` einen Job **`staging`**, der

1. erst nach `build` startet,
2. zum **Environment** `staging` gehört,
3. die Rechte `contents: read` und `packages: read` hat,
4. diese Steps ausführt:
   1. Code holen (für das Skript),
   2. Image-Namen festlegen – derselbe Step wie in `build`,
   3. bei `ghcr.io` anmelden – derselbe Step wie in `build`,
   4. `bash scripts/smoke-test.sh "$IMAGE"`.

Das Environment `staging` musst du nicht vorher anlegen – GitHub legt es beim ersten Lauf automatisch an.

## Geschafft, wenn …

- der Lauf `test` → `build` → `staging` grün ist,
- im Log von `staging` „✅ Smoke Test bestanden“ steht,
- auf der Startseite deines Repositorys rechts unter **Deployments** der Eintrag `staging` erscheint.

## Ausprobieren

Was passiert, wenn der Shop kaputt ist? Mach einen Branch, in dem du in `shop/server.py` die Zeile mit `"/health"` in `"/healthz"` änderst. Öffne einen PR. Die Tests in `CI` werden rot – der Fehler kommt gar nicht erst bis Staging. Schließe den PR wieder.

## Fragen zum Nachdenken

- Warum braucht `staging` nur `packages: read`?
- Wodurch unterscheidet sich ein Smoke Test von den Tests im Job `test`?

<details>
<summary>Tipp 1: Environment am Job</summary>

Ein Job gehört zu einem Environment, wenn du `environment: staging` direkt unter den Job schreibst – auf derselben Ebene wie `runs-on`. [GitHub: Environments verwenden](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)

</details>

<details>
<summary>Tipp 2: Gerüst</summary>

```yaml
  staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    permissions:
      contents: read
      packages: read
    steps:
      - uses: actions/checkout@v7
      - name: Image-Namen festlegen
        run: # wie in build
      - name: Bei GHCR anmelden
        # wie in build
      - name: Smoke Test
        run: bash scripts/smoke-test.sh "$IMAGE"
```

</details>

<details>
<summary>Tipp 3: Was macht das Skript genau?</summary>

`scripts/smoke-test.sh` startet das Image mit `docker run`, wartet, bis `/health` antwortet, und fragt dann `/versand?wert=50.00` ab – die Versandkosten müssen 0,00 € sein. Scheitert etwas, gibt es das Container-Log aus und endet mit Fehlercode 1. Am Ende wird der Container wieder entfernt. Lies das Skript – es ist kommentiert.

</details>

## Doku

- [GitHub: Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
- [curl: Optionen `--fail` und `--retry`](https://curl.se/docs/manpage.html)
