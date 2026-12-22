# Security model

nene-mcp part du principe qu'il est utilisé comme **pont MCP de développement local** vers une URL de base de confiance. Le modèle de menace porte surtout sur les erreurs de configuration et de catalogue.

## Defaults

| Contrôle | Comportement |
| --- | --- |
| Outils d'écriture | Refusés (fail-closed) sans `NENE_MCP_BEARER_TOKEN` |
| Redirections HTTP | Désactivées (`follow_location = 0`) : empêche les SSRF vers des hôtes internes via des redirections |
| Noms d'outils en double | Rejetés au chargement du catalogue (v0.1.3+) |
| Secrets | Bearer uniquement dans l'env ; jamais dans le catalogue ni dans `nene_mcp_about` |
| Erreurs JSON-RPC | Messages sans information sensible ; aucune trace de pile sur stdout |

## SSRF considerations

- Les chemins du catalogue sont ajoutés à l'URL de base configurée
- Les URL absolues dans les chemins du catalogue produisent des requêtes mal formées vers l'hôte de base, et non des appels vers un hôte arbitraire
- Le suivi des redirections a été désactivé à la suite d'un constat de l'essai sur le terrain 3 (FT3)

## Operator responsibilities

- Ne placez jamais de jeton Bearer dans git ni dans le JSON du catalogue
- Figez la version du paquet pour les essais proches de la production
- Relisez les entrées `safety: write` avant de partager la configuration MCP

## Reporting

Voir le `SECURITY.md` du dépôt et la [politique de sécurité](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md) destinée aux implémenteurs.

Un essai sur le terrain sur trois comprend une revue de sécurité (`N % 3 == 0`, où N est le numéro du FT).

## Related

- [Outils d'écriture & Bearer](/howto/write-tools-bearer)
- [Essais sur le terrain](/contributing/field-trials)
