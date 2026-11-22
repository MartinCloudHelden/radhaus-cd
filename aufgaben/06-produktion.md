# Aufgabe 6: Freigabe und Produktion

⏱ ca. 25 Minuten · [Zurück zur Übersicht](../README.md)

## Ziel

Der letzte Schritt: **Continuous Delivery**. Nach Staging bleibt die Pipeline stehen, bis ein Mensch zustimmt. Erst dann geht es in Produktion. Wer wann freigegeben hat, wird automatisch protokolliert – der **Audit-Trail**.

„Produktion“ ist in dieser Übung eine Statusseite auf **GitHub Pages**, die zeigt, welche Version und welches Image gerade live sind. Das Skript `scripts/statusseite.sh` erzeugt sie.

## Teil A: Einstellungen (einmalig)

1. **Environment `production` mit Freigabe anlegen:** **Settings → Environments → New environment**, Name `production`. Haken bei **Required reviewers**, dich selbst eintragen. **Prevent self-review** muss **aus** bleiben – du arbeitest allein. **Save protection rules**.
2. **GitHub Pages einschalten:** **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Teil B: Zwei neue Jobs in `cd.yml`

1. Job **`freigabe`**:
   - startet nach `staging`,
   - gehört zum Environment `production`,
   - hat nur einen Step, der z. B. „Freigabe erteilt für $GITHUB_SHA“ ausgibt.
2. Job **`produktion`**:
   - startet nach `freigabe`,
   - gehört zum Environment **`github-pages`** – das verlangt GitHub für Pages-Deployments,
   - hat die Rechte `contents: read`, `pages: write` und `id-token: write`,
   - führt diese Steps aus:
     1. Code holen,
     2. Image-Namen festlegen (wie in `build`),
     3. `bash scripts/statusseite.sh "$IMAGE"` – erzeugt den Ordner `public/`,
     4. den Ordner `public/` mit `actions/upload-pages-artifact` (Version `v5`) hochladen,
     5. ihn mit `actions/deploy-pages` (Version `v5`) veröffentlichen.

## Teil C: Ausrollen

1. Committe `cd.yml`. Der Lauf bleibt bei `freigabe` stehen: **Waiting for review**.
2. Öffne den Lauf, klicke **Review deployments**, wähle `production`, schreibe einen Kommentar, **Approve and deploy**.
3. Öffne die Adresse, die beim Job `produktion` angezeigt wird. Steht dort Version **1.0.0**?
4. Und jetzt das Wichtigste – eine echte Änderung: Ändere per Branch und PR in `shop/__init__.py` die Version auf **`1.1.0`**. Merge den PR und verfolge den ganzen Weg bis zur Statusseite.

## Geschafft, wenn …

- der komplette Lauf `test` → `build` → `staging` → `freigabe` → `produktion` grün ist,
- die Statusseite Version **1.1.0** und ein Image mit dem passenden Commit-SHA zeigt,
- unter **Deployments** (rechts auf der Startseite) `production` und `github-pages` stehen – und beim Klick darauf, wer freigegeben hat.

## Fragen zum Nachdenken

- Wo genau sieht ein Prüfer später, **wer wann** die Version 1.1.0 freigegeben hat?
- Was müsste man ändern, damit aus Continuous Delivery **Continuous Deployment** wird?
- Die Statusseite zeigt das Image, das in Staging getestet wurde. Warum ist das wichtig?

<details>
<summary>Tipp 1: Environment mit URL</summary>

Für `produktion` kann das Environment zusätzlich eine URL bekommen, die dann im Lauf angezeigt wird:

```yaml
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
```

Dafür braucht der Deploy-Step die `id: deployment`.

</details>

<details>
<summary>Tipp 2: Die beiden Pages-Actions</summary>

```yaml
      - uses: actions/upload-pages-artifact@v5
        with:
          path: public
      - id: deployment
        uses: actions/deploy-pages@v5
```

[GitHub: Pages mit eigenem Workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) · [actions/deploy-pages](https://github.com/actions/deploy-pages)

</details>

<details>
<summary>Tipp 3: Gerüst</summary>

```yaml
  freigabe:
    needs: staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: echo "Freigabe erteilt für $GITHUB_SHA"

  produktion:
    needs: freigabe
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    permissions:
      contents: read
      pages: write
      id-token: write
    steps:
      - uses: actions/checkout@v7
      - name: Image-Namen festlegen
        run: # wie in build
      - name: Statusseite erzeugen
        run: bash scripts/statusseite.sh "$IMAGE"
      # Tipp 2
```

</details>

<details>
<summary>Tipp 4: Der Lauf wartet nicht auf meine Freigabe</summary>

- Heißt das Environment im Workflow genau `production` – so wie in den Einstellungen?
- Ist unter **Settings → Environments → production** ein **Required reviewer** eingetragen und gespeichert?
- Ist das Repository **öffentlich**? Freigaben in privaten Repositories gibt es nur mit GitHub Enterprise.

</details>

## Doku

- [GitHub: Environments und Required Reviewers](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
- [GitHub: Deployments freigeben](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)
- [GitHub: Pages mit eigenem Workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
