# Modèle de sécurité

nene-mcp part du principe qu'il est utilisé comme **pont MCP de développement local** vers une URL de base de confiance. Le modèle de menace porte surtout sur les erreurs de configuration et de catalogue.

Pour les **limites d'une adoption commerciale** (outil de développement ou passerelle de production), voir [Usage commercial et périmètre de production](/explanation/commercial-use-and-scope).

## Valeurs par défaut

| Contrôle | Comportement |
| --- | --- |
| Outils d'écriture | Refusés (fail-closed) sans `NENE_MCP_BEARER_TOKEN` |
| Redirections HTTP | Désactivées (`follow_location = 0`) : empêche les SSRF vers des hôtes internes via des redirections |
| Noms d'outils en double | Rejetés au chargement du catalogue (v0.1.3+) |
| Valeur `safety` invalide | Rejetée au chargement du catalogue : doit être `read` ou `write` (v0.1.7+) |
| Secrets | Bearer uniquement dans l'env ; jamais dans le catalogue ni dans `nene_mcp_about` |
| Journal HTTP sur stderr | Facultatif (`NENE_MCP_LOG=stderr`) ; méthode, chemin, statut et durée uniquement — ni Bearer ni corps |
| Erreurs JSON-RPC | Messages sans information sensible ; aucune trace de pile sur stdout |

## Considérations relatives au SSRF

- Les chemins du catalogue sont ajoutés à l'URL de base configurée
- Les URL absolues dans les chemins du catalogue produisent des requêtes mal formées vers l'hôte de base, et non des appels vers un hôte arbitraire
- Le suivi des redirections a été désactivé à la suite d'un constat de l'essai sur le terrain 3 (FT3)

## Responsabilités de l'opérateur

- Ne placez jamais de jeton Bearer dans git ni dans le JSON du catalogue
- Figez la version du paquet pour les essais proches de la production
- Relisez les entrées `safety: write` avant de partager la configuration MCP
- `nene_mcp_about` peut inclure `catalogPath` (chemin de `tools.json` dans le système de fichiers) pour aider l'opérateur à déboguer : ce n'est pas un secret, mais omettez le chemin du catalogue dans les configurations MCP partagées si sa divulgation pose problème
- Faites correspondre `safety` à la méthode HTTP et à l'authentification OpenAPI : ne marquez pas `read` un POST protégé par Bearer ([write-tools-bearer](/howto/write-tools-bearer#libelle-safety-vs-methode-http))

## Signalement

Voir le `SECURITY.md` du dépôt ; les implémenteurs doivent aussi lire la [politique de sécurité](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md).

Un essai sur le terrain sur trois comprend une revue de sécurité (`N % 3 == 0`, où `N` est le numéro du FT).

## Voir aussi

- [Outils d'écriture & Bearer](/howto/write-tools-bearer)
- [Essais sur le terrain](/contributing/field-trials)
