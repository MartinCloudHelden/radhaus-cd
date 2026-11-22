# Zusatz 4: Caching

[Zurück zur Übersicht](../README.md)

## Ziel

Jeder Runner startet leer und lädt alle Python-Pakete neu aus dem Internet. Mit einem **Cache** werden sie zwischengespeichert. Der Schlüssel ist ein Hash der Abhängigkeitsdateien: Ändern sie sich nicht, kommen die Pakete aus dem Cache.

## Aufgabe

1. Schalte in **allen** `setup-python`-Steps (in `ci.yml` und `cd.yml`) den eingebauten **pip-Cache** ein. Der Cache-Schlüssel soll von `requirements.txt` **und** `requirements-dev.txt` abhängen.
2. Starte `CI` zweimal hintereinander (z. B. per kleinem PR). Vergleiche im Log von `setup-python`: Was steht beim ersten, was beim zweiten Lauf?

## Geschafft, wenn …

- im zweiten Lauf im Step `setup-python` „Cache restored“ (o. ä.) steht,
- unter **Actions → Caches** (links in der Seitenleiste) ein pip-Cache auftaucht.

## Fragen zum Nachdenken

- Was ist der Unterschied zwischen einem **Cache** und einem **Artefakt**?
- Warum muss die Pipeline auch **ohne** Cache funktionieren?

<details>
<summary>Tipp</summary>

`actions/setup-python` hat dafür die Einstellungen `cache: 'pip'` und `cache-dependency-path`. Mehrere Dateien gibst du mit einem Muster an, z. B. `requirements*.txt`. [setup-python: Caching](https://github.com/actions/setup-python/blob/main/docs/advanced-usage.md#caching-packages)

</details>
