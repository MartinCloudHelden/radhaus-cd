# Aufgabe 3: Image scannen

⏱ ca. 15 Minuten · [Zurück zur Übersicht](../README.md)

## Ziel

Das Image enthält nicht nur unseren Code, sondern auch fremde Bibliotheken. Bevor es irgendwohin geht, prüft der Scanner **Trivy** sie auf bekannte Schwachstellen (CVEs). Findet er eine hohe oder kritische Lücke, für die es schon eine Lösung gibt, stoppt die Pipeline – **Shift Left**.

## Aufgabe

1. Ergänze im Job `build` **nach** dem Bauen einen Step mit der Action `aquasecurity/trivy-action` in Version **`v0.36.0`**. Sie ist von einem Drittanbieter – binde sie deshalb per **Commit-SHA** ein, wie am Dienstag in Aufgabe 5.
2. Stelle die Action so ein, dass sie
   - das eben gebaute Image prüft (`image-ref`),
   - nur **Bibliotheken** prüft, nicht die Betriebssystem-Pakete (`vuln-type: library`),
   - nur **`CRITICAL`** und **`HIGH`** meldet,
   - nur Lücken meldet, für die es schon eine **behobene Version** gibt,
   - den Step **rot** macht, wenn sie etwas findet.
3. Der Lauf wird **rot**. Lies im Log die Tabelle: Welche Bibliothek, welche Version, welche CVE – und ab welcher Version ist die Lücke behoben?
4. Behebe das Problem, indem du in `requirements.txt` die Version anhebst – auf die **aktuelle** Version der Bibliothek. Danach muss der Scan grün sein.

## Geschafft, wenn …

- der erste Lauf am Trivy-Step mit einer Tabelle gescheitert ist,
- nach deiner Änderung `test` und `build` grün sind und Trivy keine Funde mehr meldet.

## Fragen zum Nachdenken

- Warum wird nur gemeldet, was schon eine Lösung hat (`ignore-unfixed`)?
- Wir prüfen hier bewusst nur Bibliotheken. Was würde passieren, wenn auch Betriebssystem-Pakete des Basis-Images geprüft würden – und wie geht man damit in echt um?

<details>
<summary>Tipp 1: Den Commit-SHA finden</summary>

Öffne [github.com/aquasecurity/trivy-action/releases](https://github.com/aquasecurity/trivy-action/releases), suche **v0.36.0** und klicke auf den kurzen Commit-Hash links. Auf der Commit-Seite steht der volle, 40-stellige SHA.

</details>

<details>
<summary>Tipp 2: Die Einstellungen</summary>

Alle Einstellungen stehen in der [README der Action](https://github.com/aquasecurity/trivy-action#inputs). Gesucht sind: `image-ref`, `vuln-type`, `severity`, `ignore-unfixed`, `exit-code`. Auf die Umgebungsvariable `IMAGE` greifst du in `with:` über den Kontext `env` zu: `${{ env.IMAGE }}`.

</details>

<details>
<summary>Tipp 3: Gerüst</summary>

```yaml
      - name: Image scannen
        uses: aquasecurity/trivy-action@<sha> # v0.36.0
        with:
          image-ref: ${{ env.IMAGE }}
          vuln-type: library
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          exit-code: '1'
```

</details>

<details>
<summary>Tipp 4: Welche Version ist aktuell?</summary>

Die aktuelle Version einer Python-Bibliothek findest du auf [pypi.org](https://pypi.org/project/urllib3/). Trage sie in `requirements.txt` exakt ein, z. B. `urllib3==X.Y.Z`. Der Test-Job installiert sie mit – so prüft die Pipeline gleich mit, ob der Shop mit der neuen Version noch funktioniert.

</details>

## Doku

- [aquasecurity/trivy-action](https://github.com/aquasecurity/trivy-action)
- [Trivy: Schwachstellen-Scan](https://trivy.dev/latest/docs/scanner/vulnerability/)
- [GitHub: Sichere Nutzung von Drittanbieter-Actions](https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions)
