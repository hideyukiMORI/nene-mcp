# Test de fumée du catalogue

Vérifiez la configuration MCP avant d'exposer les outils d'écriture.

## 1. About uniquement

```bash
unset NENE_MCP_TOOLS_JSON
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

Attendu : un seul outil, `nene_mcp_about`.

## 2. Avec catalogue

```bash
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getHealthCheck","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

Attendu : `statusCode` et `body` JSON dans le contenu structuré.

## 2b. Nombre d'outils (catalogue partiel)

Après `tools/list`, confirmez que **tous** les outils métier attendus par votre équipe sont présents, et pas seulement l'outil health :

```bash
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp \
  | php -r '$d=json_decode(stream_get_contents(STDIN),true); foreach($d["result"]["tools"] as $t){ if($t["name"]!=="nene_mcp_about") echo $t["name"],PHP_EOL; }'
```

Si des outils d'inventaire ou d'écriture manquent dans cette liste, les agents ne peuvent pas les appeler : corrigez `tools.json` et redéployez la configuration MCP avant d'annoncer que « MCP est en service ». Voir l'[exemple de pont nativement Bearer](/fr/howto/bearer-native-bridge-example).

## 3. Harnais d'automatisation

Depuis le dépôt nene-mcp :

```bash
tools/ft-runner.sh smoke /path/to/tools.json
tools/ft-runner.sh write-failclosed /tmp/ft-write
```

## Échecs fréquents

| Symptôme | Cause probable |
| --- | --- |
| Erreur `tools/list` au démarrage | Chemin du catalogue invalide ou fichier de catalogue manquant |
| Connexion HTTP refusée | Application arrêtée ou URL de base erronée |
| Erreur de nom dupliqué | Deux outils avec le même `name` (v0.1.3+) |
| HTTP 401 sur un outil de lecture | GET protégé par Bearer — définir `NENE_MCP_BEARER_TOKEN` ([exemple nativement Bearer](/fr/howto/bearer-native-bridge-example)) |
| HTTP 401 sur un outil de modification, sans erreur JSON-RPC liée au Bearer | `safety: read` sur un POST/PUT — utiliser `write` ou définir `NENE_MCP_BEARER_TOKEN` ([safety vs méthode](/fr/howto/write-tools-bearer#libelle-safety-vs-methode-http)) |
| L'agent signale un « outil manquant » | Catalogue partiel déployé — vérifier le nombre d'outils (§2b) |
