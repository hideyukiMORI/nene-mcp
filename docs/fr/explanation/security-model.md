# Security model

nene-mcp suppose un **pont MCP de développement local** vers une URL de base de confiance. Le modèle de menace porte surtout sur les erreurs de configuration et de catalogue.

## Defaults

| Control | Behavior |
| --- | --- |
| Write tools | Refusés (fail-closed) sans `NENE_MCP_BEARER_TOKEN` |
| HTTP redirects | Désactivées (`follow_location = 0`) : empêche les SSRF internes par redirection |
| Duplicate tool names | Rejetés au chargement du catalogue (v0.1.3+) |
| Secrets | Bearer uniquement dans l'env ; jamais dans le catalogue ni dans `nene_mcp_about` |
| JSON-RPC errors | Messages sûrs ; aucune trace de pile sur stdout |

## SSRF considerations

- Les chemins du catalogue sont ajoutés à l'URL de base configurée
- Les URL absolues dans les chemins du catalogue produisent des requêtes mal formées vers l'hôte de base, et non des appels vers un hôte arbitraire
- Suivi des redirections désactivé à la suite d'un constat du FT3

## Operator responsibilities

- Ne placez jamais de jeton Bearer dans git ni dans le JSON du catalogue
- Figez les versions Packagist pour les essais proches de la production
- Relisez les entrées `safety: write` avant de partager la configuration MCP

## Reporting

Voir le `SECURITY.md` du dépôt et la [politique de sécurité](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md) destinée aux implémenteurs.

Fréquence des revues de sécurité en essai sur le terrain : chaque FT où `N % 3 == 0`.

## Related

- [Write tools & Bearer](/howto/write-tools-bearer)
- [Field trials](/contributing/field-trials)
