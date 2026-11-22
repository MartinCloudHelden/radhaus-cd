# Aufgabe 4: Image in die Registry

⏱ ca. 10 Minuten · [Zurück zur Übersicht](../README.md)

## Ziel

Bisher existiert das Image nur auf dem Runner – und der wird nach dem Job gelöscht. Damit Staging und Produktion es nutzen können, kommt es in eine **Registry**. Wir nutzen die GitHub Container Registry (**GHCR**, `ghcr.io`). Der Login klappt mit dem automatischen `GITHUB_TOKEN` – ganz ohne selbst angelegtes Passwort.

## Aufgabe

Erweitere den Job `build`:

1. Gib **nur diesem Job** zusätzlich das Recht, Pakete zu schreiben (`packages: write`). `contents: read` braucht er weiterhin.
2. Ergänze **nach** dem Scan zwei Steps:
   1. Anmelden an `ghcr.io` mit der Action `docker/login-action` (Version `v4`). Benutzername ist die Person, die den Lauf ausgelöst hat, Passwort ist das `GITHUB_TOKEN`.
   2. Das Image pushen: `docker push "$IMAGE"`.

## Geschafft, wenn …

- der Job `build` grün ist und im Log `docker push` mit einem `digest: sha256:…` endet,
- auf der Startseite deines Repositorys rechts unter **Packages** das Paket `radhaus-cd` auftaucht.

## Fragen zum Nachdenken

- Warum steht der Push **nach** dem Scan?
- Warum bekommt nur `build` das Recht `packages: write` und nicht der ganze Workflow?
- Das Image hat jetzt einen Tag (den SHA) und einen Digest (`sha256:…`). Was ist der Unterschied?

<details>
<summary>Tipp 1: <code>permissions</code> für einen einzelnen Job</summary>

`permissions:` kann auch direkt unter einem Job stehen. Dann gilt es **nur** für diesen Job und **ersetzt** die Angabe von oben – deshalb musst du `contents: read` dort wiederholen. [GitHub: `jobs.<job_id>.permissions`](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idpermissions)

</details>

<details>
<summary>Tipp 2: Login-Action</summary>

```yaml
      - name: Bei GHCR anmelden
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
```

Das `GITHUB_TOKEN` musst du nicht anlegen – GitHub erzeugt es für jeden Lauf. [GitHub: Docker-Images veröffentlichen](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images)

</details>

## Doku

- [GitHub: Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [docker/login-action](https://github.com/docker/login-action)
