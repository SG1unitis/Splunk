# Splunk Lab — détection Windows et supervision

Home lab : collecte Windows, normalisation CIM, détection, alertes, API REST, Deployment Server et supervision. Ce n'est pas une architecture de production.

## Architecture

```mermaid
flowchart LR
    D[DC01 10.0.0.5<br/>AD, DNS, Sysmon, Universal Forwarder] -->|TCP 9997| S[SPLUNK01 10.0.0.20<br/>Splunk Enterprise 10.4.1]
    S -.->|Deployment Server, port 8089| D
    P[pfSense 10.0.0.1] --- D
    W[Client Windows 10.0.0.10<br/>pas encore collecté]
```

Sources collectées depuis DC01 dans `index=windows` : Security, Sysmon, PowerShell/Operational (`XmlWinEventLog`). Data Models : `Endpoint.Processes`, `Authentication`.

## Contenu

```text
configs/      apps Splunk (collecte, sortie, index, alertes proposées)
detections/   SPL des quatre détections
spl/          contrôles de supervision
api/          exemples REST
docs/         détections, exploitation et points ouverts
evidence/     captures du lab
```

- [Détections : couverture, limites, tests à rejouer](docs/detections.md)
- [Exploitation et points ouverts](docs/exploitation.md)

## Preuves

| Capture | Ce qu'elle montre |
|---|---|
| [Ingestion](evidence/01-ingestion-windows-multisources.png) | trois sources de DC01 |
| [CIM](evidence/02-cim-endpoint-processes-tstats.png) | `tstats` sur `Endpoint.Processes` |
| [btool](evidence/03-btool-effective-outputs.png) | configuration effective de sortie |
| [Deployment Server](evidence/04-deployment-server-sc-windows-dc.png) | Server Class ciblant DC01 |
| [Alerte](evidence/05-det001-trigger-history.png) | déclenchement de la première version de DET-001 |
| [Supervision](evidence/06-platform-health-dashboard.png) | fraîcheur, forwarder, erreurs, file, débit |

## Limites connues

La plateforme du lab ignorait près de la moitié des recherches planifiées au moment des captures : les alertes ne sont pas fiables tant que ce point n'est pas traité.
