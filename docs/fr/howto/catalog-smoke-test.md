# Test smoke du catalogue

Vérifiez la configuration MCP avant d'exposer les outils d'écriture.

## 1. About-only

```bash
unset NENE_MCP_TOOLS_JSON
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

Attendu : un seul outil, `nene_mcp_about`.

## 2. Avec catalogue

```bash
export NENE_MCP_TOOLS_JSON=/CHEMIN/ABS/docs/mcp/tools.json
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getHealthCheck","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

Attendu : `statusCode` et `body` JSON dans le contenu structuré.

## 2b. Nombre d'outils (catalogue partiel)

Après `tools/list`, confirmez que **tous** les outils métier attendus sont présents, et pas seulement l'outil health. Voir l'[exemple de pont nativement Bearer](/fr/howto/bearer-native-bridge-example).

## 3. Harness d'automation

```bash
tools/ft-runner.sh smoke /path/to/tools.json
tools/ft-runner.sh write-failclosed /tmp/ft-write
```

## Échecs fréquents

| Symptôme | Cause |
| --- | --- |
| Erreur `tools/list` au démarrage | Chemin du catalogue invalide ou fichier de catalogue manquant |
| Connexion refusée | Application arrêtée ou URL de base erronée |
| Nom dupliqué | Deux outils avec le même `name` |
| HTTP 401 sur un outil de lecture | GET protégé par Bearer — définir `NENE_MCP_BEARER_TOKEN` |
| Outil manquant | Catalogue partiel déployé — vérifier le nombre d'outils (§2b) |
