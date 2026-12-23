---
title: "Plugin: condition-generic"
description: Führt einen Shell-Befehl aus und besteht nur, wenn dieser Befehl mit Status 0 endet.
---

Führt einen Shell-Befehl aus und besteht nur, wenn dieser Befehl mit Status 0 endet. Nutze es, um Releases über eigene Branch-Prüfungen, den Repository-Zustand oder externe Validierungslogik abzusichern.

## Installation

```bash
semrel plugin install @semrel/condition-generic
```

`semrel plugin install` lädt die Binärdatei nach `.semrel/plugins/` herunter und aktualisiert `.semrel.lock`. Committe `.semrel.lock`, um die Version für dein Team festzuschreiben.

## Konfiguration

```yaml
version: 1
plugins:
  - uses: @semrel/condition-generic
    args:
      command: 'test "$SEMREL_BRANCH" = "main"'
```

## Umgebungsvariablen

| Name | Erforderlich | Standard | Beschreibung |
| --- | --- | --- | --- |
| `SEMREL_PLUGIN_COMMAND` | ja | `—` | Shell-Befehl, der mit Status 0 enden muss, damit die Bedingung erfüllt ist. |

## Release-Kontextvariablen

Das Plugin selbst liest nur `SEMREL_PLUGIN_COMMAND`, aber der von ihm ausgeführte Befehl erbt den vollständigen semrel-Release-Kontext:

- `SEMREL_VERSION`
- `SEMREL_TAG_NAME`
- `SEMREL_NEXT_VERSION`
- `SEMREL_CURRENT_VERSION`
- `SEMREL_BUMP`
- `SEMREL_BRANCH`
- `SEMREL_TAG_PREFIX`
- `SEMREL_CHANGELOG`
- `SEMREL_DRY_RUN`

## Verhalten

Mit `command: 'test "$SEMREL_BRANCH" = "main"'` ist die Bedingung auf `main` erfüllt; auf jeder anderen Branch liefert `VerifyConditions` einen Fehler und semrel bricht die Release ab.

## Quelle

- [SemRels/condition-generic](https://github.com/SemRels/condition-generic)
