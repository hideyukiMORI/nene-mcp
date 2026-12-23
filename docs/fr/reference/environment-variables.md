# Variables d'environnement

| Variable | Obligatoire | Description |
| --- | --- | --- |
| `NENE_MCP_API_BASE_URL` | Oui | URL de base REST (par ex. `http://localhost:8080`) |
| `NENE_MCP_TOOLS_JSON` | Non | Chemin absolu vers le JSON du catalogue d'outils |
| `NENE_MCP_BEARER_TOKEN` | Pour les outils d'écriture | Token Bearer pour les endpoints protégés |

## PME / opérateurs de staging (facultatif)

| Variable | Valeur par défaut | Description |
| --- | --- | --- |
| `NENE_MCP_HTTP_TIMEOUT_SEC` | `10` | Délai d'expiration du flux HTTP en secondes (`1`–`120` ; les valeurs invalides sont ramenées à `10`) |
| `NENE_MCP_TLS_CA_FILE` | non définie | Chemin absolu vers un bundle de CA au format PEM pour les URL de base `https://` (CA internes ou de staging) |
| `NENE_MCP_LOG` | non définie | Définir à `stderr` pour journaliser sur **stderr** une ligne sans donnée sensible par appel HTTP (méthode, chemin, statut, durée ; jamais le Bearer ni les corps) |

Voir la [liste de contrôle d'adoption pour les PME](/fr/explanation/smb-adoption-checklist).

## Alias NENE2

Acceptés par souci de compatibilité :

| nene-mcp | Alias |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## Notes sur le comportement

- Sans `NENE_MCP_TOOLS_JSON` → seul `nene_mcp_about` est listé
- Chemin de catalogue invalide → `tools/list` échoue avec une erreur JSON-RPC
- Le token Bearer n'apparaît jamais dans les réponses des outils ni dans les journaux
- `NENE_MCP_LOG=stderr` n'écrit jamais sur stdout (le flux JSON-RPC reste propre)

## Exemple (Cursor)

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_HTTP_TIMEOUT_SEC": "30",
  "NENE_MCP_LOG": "stderr"
}
```

## Exemple (staging HTTPS + CA privée)

```json
"env": {
  "NENE_MCP_API_BASE_URL": "https://staging-api.example.internal",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "from-secret-store",
  "NENE_MCP_TLS_CA_FILE": "/etc/ssl/certs/internal-ca.pem",
  "NENE_MCP_HTTP_TIMEOUT_SEC": "45",
  "NENE_MCP_LOG": "stderr"
}
```
