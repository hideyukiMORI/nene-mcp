# Scope & mission

nene-mcp est un **pont MCP autonome distribué via Composer** pour l’écosystème NeNe et les applications HTTP génériques.

## Mission

Les intégrateurs exécutent `composer require hideyukimori/nene-mcp`, configurent MCP et peuvent se fier au comportement du proxy HTTP en lecture et en écriture **sans lire le code source**.

## In scope

- Serveur MCP JSON-RPC sur stdio (`initialize`, `tools/list`, `tools/call`)
- Catalogues `tools.json` versionnés, compatibles NENE2
- Proxy HTTP vers l'URL de base configurée + les chemins du catalogue
- Outil de métadonnées intégré `nene_mcp_about`
- Outils d'écriture fail-closed, atténuation des attaques SSRF passant par des redirections, validation du catalogue

## Out of scope

- Modifications du cœur du framework NeNe (ouvrir des Issues dans le dépôt NeNe)
- Génération automatique OpenAPI → tools.json (à la charge de l'hôte)
- Transports MCP autres que stdio (mode serveur HTTP/SSE)
- Interface pour les utilisateurs finaux ou localisation des messages d'erreur MCP

## Philosophy

Héritée de [NeNe](https://github.com/hideyukiMORI/NeNe) :

- Petit, explicite, facile à relire
- OpenAPI / le catalogue comme contrat
- Changements pilotés par les Issues, PR ciblées
- MCP sous forme de paquet Composer **de type plugin**, hors du cœur du framework

## Related

- [Architecture](/explanation/architecture)
- [Écosystème](/integrations/ecosystem)
