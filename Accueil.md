<p align="center"><img src="https://raw.githubusercontent.com/Prince-des-Lilas-III/cpanel-mcp-fr/main/assets/logo/mcp-banner-1280x640.svg" alt="MCP" width="560"></p>

> [!IMPORTANT]
> **Projet non officiel.** Ce projet est indépendant et n'est aucunement affilié à cPanel, L.L.C. ni à o2switch. Il n'est ni approuvé, ni sponsorisé, ni pris en charge par ces sociétés. Pour toute question sur ce connecteur, ouvrez une *issue* sur ce dépôt plutôt que de contacter leur support.

**Serveur [MCP](https://modelcontextprotocol.io) pour cPanel, conçu pour la sécurité et en lecture seule par défaut.** Il permet à un assistant IA (Claude, etc.) de consulter votre hébergement — domaines, certificats SSL, bases MySQL, fichiers, dépôts Git, comptes et messages e-mail, zone DNS, journaux d'erreurs — via l'API officielle de cPanel (UAPI) et IMAP. **Rien n'est modifié tant que vous n'activez pas l'écriture**, et ensuite chaque modification est validée par vous (ou, si vous le choisissez, seules les modifications simples se font sans demande) et inscrite dans un historique.

🇬🇧 [Read in English](Home)

## Pourquoi un serveur MCP cPanel de plus ?

- **Lecture seule par défaut.** À l'installation, aucun outil ne crée, ne modifie ni ne supprime quoi que ce soit : les outils de lecture sont marqués `readOnlyHint` et les boîtes mail sont ouvertes en lecture seule (lire un message ne le marque pas comme lu). Les outils d'écriture et le terminal n'apparaissent que si vous les activez, assistant par assistant, et chaque modification porte une raison et va dans l'historique (voir [Outils d'écriture](Droits-et-panneau#outils-décriture-v2-désactivés-par-défaut)).
- **Seulement ce que votre hébergeur permet.** Au démarrage, le serveur teste chaque fonction de cPanel sur *votre* compte et ne propose que les outils qui y fonctionnent. Les hébergeurs désactivent ou personnalisent souvent des fonctions (o2switch par exemple) : vous n'aurez jamais un outil voué à échouer. `capabilities_get` indique ce qui a été détecté et pourquoi.
- **Les secrets restent hors de la conversation.** Le jeton d'API et les mots de passe des boîtes mail restent sur votre machine (variables d'environnement et fichier de paramétrage local). Les fichiers sensibles ne sont jamais listés ni lus (`.env`, tout ce qui contient `secret`, `.ssh`, clés, `wp-config.php`, `.htpasswd`…), les chemins ne peuvent pas sortir du dossier personnel, la lecture est limitée en taille, les clés privées SSL ne sont pas exposées et le contenu des pièces jointes n'est pas renvoyé.
- **Votre jeton reste sur votre machine.** Le serveur tourne en local (stdio).

## Démarrage rapide

Il faut Node.js 20.19 ou plus récent et un jeton d'API cPanel (Sécurité › Gérer les jetons d'API). Le paquet n'est pas encore sur npm : installez-le depuis GitHub, puis ajoutez-le à Claude Code :

```bash
git clone https://github.com/Prince-des-Lilas-III/cpanel-mcp-fr.git
cd cpanel-mcp-fr && npm ci && npm run build
claude mcp add cpanel --scope user \
  -e CPANEL_HOST=votreserveur.o2switch.net \
  -e CPANEL_USERNAME=votre_utilisateur_cpanel \
  -e CPANEL_API_TOKEN=VOTRE_JETON \
  -- node "$PWD/dist/index.js"
```

Autres assistants (Claude Desktop, Cursor, VS Code…) et étapes détaillées : [Installation](Installation-FR). Assistants dans un navigateur (claude.ai, ChatGPT…) : [mode distant](Mode-distant).

## Documentation

| Page | Contenu |
|---|---|
| [Installation](Installation-FR) | Prérequis, jeton, configuration du client, boîtes mail, dépannage |
| [Mode distant](Mode-distant) | Installer le connecteur sur un serveur, protections, connexions, dépannage |
| [Outils](Outils) | Arbre complet des outils et fonctions cPanel utilisées |
| [Droits et panneau](Droits-et-panneau) | Panneau de gestion, espace de travail, écritures, terminal, protection du connecteur |
| [Configuration](Configuration-FR) | Profils d'outils, variables d'environnement, détection, notes par hébergeur |
| [Développement](Developpement) | Tests et feuille de route |
| [Exemple de configuration](https://github.com/Prince-des-Lilas-III/cpanel-mcp-fr/blob/main/docs/config.example.json) | Fichier de paramétrage complet |
| [Journal des versions](https://github.com/Prince-des-Lilas-III/cpanel-mcp-fr/blob/main/CHANGELOG.md) | Ce qui change à chaque version (en anglais) |
| [Politique de sécurité](https://github.com/Prince-des-Lilas-III/cpanel-mcp-fr/blob/main/.github/SECURITY.md) | Signaler une faille |

## Sécurité

- **Contrôles HTTP** (`http_*`, `security_headers_get`, `ssl_tls_get`, `diagnostics_site_get`, `diagnostics_performance_get`, `website_snapshot_*`) : le serveur ne contacte que les domaines du compte (et leur `www.`), en http/https sur les ports 80/443, jamais une adresse IP ; chaque adresse est vérifiée **au moment de la connexion** et les plages privées, locales, link-local (métadonnées cloud), NAT d'opérateur et réservées sont refusées : un assistant manipulé ne peut pas se servir du serveur pour atteindre des machines internes (SSRF, DNS rebinding). Les redirections sont revérifiées à chaque étape (5 au plus) et une redirection qui quitte le compte n'est pas suivie. Délai de 10 s, 512 Ko lus, nombre de requêtes limité par appel ; valeurs des cookies masquées et aucune donnée envoyée hormis une requête simple.
- **Journaux d'accès** (`logs_access_analyze`) : les adresses IP des visiteurs sont des données personnelles (RGPD). Elles sont anonymisées (dernière partie retirée) avant d'arriver à l'IA, les paramètres d'adresse sont retirés par défaut, et les lignes brutes ne sont jamais renvoyées.
- Le contenu des e-mails n'est pas fiable : un message peut contenir du texte écrit pour manipuler une IA. Les résultats des outils le signalent ; vérifiez ce que l'assistant propose avant d'agir.
- Les boîtes sont ouvertes avec IMAP `EXAMINE` (lecture seule) : aucun changement d'indicateur, aucun déplacement, aucune suppression.
- Utilisez un jeton dédié avec une date d'expiration, et révoquez-le quand vous n'utilisez plus le serveur.
- En mode distant, voir [Ce qui protège votre cPanel](Mode-distant#ce-qui-protège-votre-cpanel).

## Licence

MIT — projet non officiel, aucunement affilié à cPanel, L.L.C. ni à o2switch, et non approuvé par ces sociétés. cPanel® est une marque déposée de cPanel, L.L.C. Le nom o2switch appartient à son propriétaire. Ces noms ne sont cités que pour indiquer la compatibilité. Le logo « MCP » du dossier `assets/logo/` appartient à l'auteur du projet.
