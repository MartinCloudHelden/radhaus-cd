# Lösungsweg: Radhaus geht live

Dieser Branch zeigt den Endstand nach allen Aufgaben und Zusatzaufgaben. Die YAML-Bausteine stehen bereits vollständig in den Aufgaben – hier geht es um die **Einstellungen**, die **typischen Fehler** und die **Antworten** für die Nachbesprechung.

| Datei / Einstellung | Aufgabe |
|---|---|
| `.github/workflows/cd.yml` | 2–5, Z2 |
| `requirements.txt` (`urllib3==2.8.0`) | 3 |
| Environment `production` mit Required reviewer, Pages-Quelle „GitHub Actions“ | 5 |
| `shop/__init__.py` (`1.1.0`) | 5 |
| `.github/workflows/rollback.yml` | Z1 |

Die SHAs gehören zu `actions/setup-python` v7.1.0, `aquasecurity/trivy-action` v0.36.0 und `docker/login-action` v4.8.0 (Stand 20.11.2026). Die offiziellen `actions/*` bleiben beim Major-Tag – so wie am Dienstag besprochen.

## Aufgabe 1: Ankommen

- Dockerfile: zwei Stufen, Laufzeit als Benutzer `1000`, `pip` wird im Laufzeit-Image entfernt.
- Smoke Test: `/health` antwortet, Versandkosten bei 50,00 € sind 0,00 €.
- `requirements.txt`: `urllib3==1.26.4`.

## Aufgabe 2: Image bauen und ablegen

Ergebnis: Lauf `test` → `build` grün, unter **Packages** liegt `radhaus-cd` mit dem 40-stelligen Commit-SHA als Tag.

**Typische Fehler:** Tabs statt Leerzeichen; Step **Image-Namen festlegen** abgetippt statt kopiert (Großbuchstaben im Namen); `permissions` falsch eingerückt.

**Für die Nachbesprechung:**

- SHA statt `latest`: eindeutig einem Code-Stand zugeordnet, Rollback möglich. `latest` ändert sich ständig.
- `packages: write` nur für `build`: Least Privilege.
- Bezug zur Theorie: Das Image ist das **eine** Artefakt, das später nach Staging und Produktion geht – *Build once, deploy many*.

## Aufgabe 3: Image scannen

Erster Lauf rot: Trivy meldet für `urllib3` 1.26.4 acht Lücken mit Schweregrad HIGH (Stand 21.11.2026), jede mit eigener Fixed Version – von 1.26.5 (CVE-2021-33503) bis 2.8.0 (CVE-2026-97687, CVE-2026-97689). Die Steps `Bei GHCR anmelden` und `Image pushen` werden übersprungen. Die genaue Liste kann sich ändern, wenn neue CVEs bekannt werden.

**Typischer Fehler:** nur auf die Fixed Version der ersten Zeile anheben (`1.26.5`). Dann bleiben sieben Funde, der Scan ist weiter rot. Grün wird es erst mit der höchsten Fixed Version – am einfachsten mit der aktuellen Version.

```diff
-urllib3==1.26.4
+urllib3==2.8.0
```

(2.8.0 war am 20.11.2026 aktuell – jede aktuelle Version ohne bekannte HIGH/CRITICAL-Lücke ist richtig.)

**Für die Nachbesprechung:**

- Scan vor Push = Shift Left: Das unsichere Image erreicht die Registry nie.
- `ignore-unfixed`: Lücken ohne verfügbares Update würden die Pipeline dauerhaft blockieren. Sie gehören in die Risikobewertung, nicht ins Gate.
- Lücke ohne Update am Freitag: Risikoentscheidung mit verantwortlicher Person – nicht ausrollen oder bewusst und dokumentiert mit Ablaufdatum akzeptieren (`.trivyignore`).

## Aufgabe 4: Staging mit Smoke Test

Ergebnis: drei Jobs grün, im Log „✅ Smoke Test bestanden“, unter **Deployments** steht `staging`. Der Image-Name in `build` und `staging` ist identisch.

**Typischer Fehler:** Job `staging:` zu tief oder zu flach eingerückt – er muss auf derselben Ebene stehen wie `build:`.

**Für die Nachbesprechung:**

- Die Tests in `test` prüfen Funktionen im Code. Der Smoke Test prüft das **fertige, gestartete Image** von außen – inklusive Dockerfile, Abhängigkeiten und Konfiguration.
- Kein Neubau für Staging: Was getestet wird, ist bitgenau das, was später live geht.
- `packages: read` reicht, weil Staging das Image nur herunterlädt.

## Aufgabe 5: Freigabe und Produktion

Einstellungen:

| Wo | Was |
|---|---|
| Settings → Environments → `production` | Required reviewers: eigener Account, Prevent self-review: aus |
| Settings → Pages | Source: GitHub Actions |

Ergebnis: Lauf wartet bei `freigabe`, nach **Approve and deploy** läuft `produktion`. Die Statusseite zeigt erst 1.0.0, nach der Änderung 1.1.0 und den passenden Commit-SHA.

**Für die Nachbesprechung:**

- **Audit-Trail:** im Lauf beim Job `freigabe` („Approved by …“ mit Kommentar und Zeit) und unter **Deployments → production**.
- **Continuous Deployment:** Required reviewer entfernen (oder Job `freigabe` streichen) – dann geht jeder grüne Stand automatisch live.
- **Funktionstrennung:** In der Übung gibt man sich selbst frei. Im Betrieb: **Prevent self-review** einschalten, damit eine zweite Person zustimmen muss.

Warum zwei Jobs? `actions/deploy-pages` soll in das Environment `github-pages` deployen. Die menschliche Freigabe hängt deshalb an einem eigenen Job im Environment `production` davor.

## Zusatz 1: Rollback

Siehe `.github/workflows/rollback.yml`. Kernpunkte:

```yaml
on:
  workflow_dispatch:
    inputs:
      commit:
        description: 'Voller Commit-SHA der Version, die wieder live gehen soll'
        required: true
# ...
      - uses: actions/checkout@v7
        with:
          ref: ${{ inputs.commit }}
      - name: Image-Namen festlegen
        env:
          COMMIT: ${{ inputs.commit }}
        run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}:${COMMIT}" >> "$GITHUB_ENV"
```

- Kein Neubau: Das Image ist bitgenau das, was damals getestet und gescannt wurde. Ein Neubau könnte andere Abhängigkeiten oder ein anderes Basis-Image ziehen.
- Datenbank: Code lässt sich zurückrollen, Daten nicht ohne Weiteres. Migrationen müssen abwärtskompatibel sein.
- Die Eingabe wird über `env:` übergeben, nicht direkt in `run:` eingesetzt – Schutz vor Skript-Injection.
- Bezug zur Prüfung: Das ist der technische Teil des Wiederherstellungskonzepts (Auslöser, Ablauf, Zuständigkeit, Kommunikation, Nachbereitung).

## Zusatz 2: SBOM

```yaml
      - name: SBOM erzeugen
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          image-ref: ${{ env.IMAGE }}
          format: cyclonedx
          output: sbom.cdx.json
      - uses: actions/upload-artifact@v7
        with:
          name: sbom
          path: sbom.cdx.json
```

In der Datei steht unter `components` ein Eintrag `"name": "urllib3"` mit `"version": "2.8.0"`.
