# Détections

Planification proposée : toutes les 5 minutes, fenêtre `-6m@m` à `-1m@m` (voir `configs/TA_lab_detections/`).

**Statut :** les versions ci-dessous datent de la révision du 27/12/2026 et **n'ont pas encore été rejouées dans Splunk**. Les tests et captures du lab portent sur les versions précédentes.

## DET-001 — PowerShell encodé (T1059.001, T1027)
- Données : `Endpoint.Processes`.
- Couvre `powershell.exe`, `pwsh.exe`, `-e`, `-ec`, les abréviations de `-EncodedCommand`, la forme `/`, le Base64 entre guillemets.
- Non couvert : binaire renommé, tirets Unicode, encodage fait dans le script.
- Version précédente : test positif (`-EncodedCommand`, alerte déclenchée) et négatif (PowerShell normal).
- À rejouer : `-ec`, `/enc`, `pwsh`, Base64 entre guillemets.

## DET-002 — Force brute (T1110.001)
- Données : `Authentication.Authentication`. 5 échecs ou plus par `user/src/dest` sur la fenêtre.
- Version précédente : test positif avec un utilisateur inexistant. Aucun test négatif.
- À rejouer : 4 échecs (rien) puis 5 (alerte).

## DET-003 — Interpréteur suspect lancé par Explorer (T1059, T1204.002)
- Ne retient que les scripts, les dossiers Temp, Downloads ou Public, les URL et les fenêtres masquées.
- Version précédente : `.bat` lancé depuis Explorer (positif), `notepad.exe` (négatif).
- À rejouer : le `.bat` (alerte) et une console ouverte à la main (rien).

## DET-004 — Password spraying (T1110.003)
- 5 comptes distincts ou plus en échec depuis une même source. **Jamais testée.**
