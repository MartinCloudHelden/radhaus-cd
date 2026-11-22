# Zusatz 3: Dependabot

[Zurück zur Übersicht](../README.md)

## Ziel

Die veraltete Bibliothek aus Aufgabe 3 hätte gar nicht erst so alt werden müssen. **Dependabot** schlägt Updates automatisch als Pull Request vor – und deine Pipeline prüft sie. Diesmal für drei Dinge: Python-Pakete, das **Basis-Image** im Dockerfile und die Actions.

## Aufgabe

Lege `.github/dependabot.yml` an. Dependabot soll **wöchentlich** prüfen:

1. Python-Pakete (`requirements.txt`),
2. das Basis-Image im `Dockerfile`,
3. die GitHub Actions in deinen Workflows.

## Geschafft, wenn …

- unter **Insights → Dependency graph → Dependabot** drei Einträge ohne Fehler stehen,
- falls es Updates gibt: Pull Requests von `dependabot[bot]` erscheinen und `CI` daran läuft.

## Fragen zum Nachdenken

- Ein Dependabot-PR für das Basis-Image ist grün. Reicht das, um ihn zu mergen? Was prüft die Pipeline – und was nicht?

<details>
<summary>Tipp: Namen der Ökosysteme</summary>

`pip`, `docker` und `github-actions` – jeweils mit `directory: "/"` und `schedule.interval: weekly`. [GitHub: Dependabot-Optionen](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference)

</details>
