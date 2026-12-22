# Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `NENE_MCP_API_BASE_URL` | Yes | URL de base REST (par ex. `http://localhost:8080`) |
| `NENE_MCP_TOOLS_JSON` | No | Chemin absolu vers le JSON du catalogue d'outils |
| `NENE_MCP_BEARER_TOKEN` | Pour les outils d'écriture | Jeton Bearer pour les endpoints protégés |

## NENE2 aliases

Acceptés par souci de compatibilité :

| nene-mcp | Alias |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## Behavior notes

- Sans `NENE_MCP_TOOLS_JSON` → seul `nene_mcp_about` est listé
- Chemin de catalogue invalide → `tools/list` échoue avec une erreur JSON-RPC
- Le Bearer n'est jamais renvoyé dans les réponses des outils ni dans les journaux sur stdout

## Example (Cursor)

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json"
}
```
