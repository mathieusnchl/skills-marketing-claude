# Skills marketing pour Claude

7 skills en français pour créer des contenus, des pubs et des offres avec Claude.

## Installer

### Option 1 : donner le lien à Claude

Dans une nouvelle conversation, coller ce message :

> Récupère les 7 skills de https://github.com/mathieusnchl/skills-marketing-claude (un dossier par skill, avec un fichier SKILL.md). Télécharge les fichiers d'origine sans les résumer, lis-les, dis-moi en une ligne ce que fait chacun, puis propose-les-moi pour que je les enregistre dans mes skills.

Claude propose les skills, puis il faut enregistrer chacun d'eux. Donner le lien ne suffit pas à les installer.

### Option 2 : importer les fichiers

1. Ouvrir le dossier [`zip`](zip) et télécharger le fichier du skill voulu.
2. Dans les réglages de Claude, ouvrir la partie Skills et importer le fichier.
3. Recommencer pour chaque skill.

Commencer par `hooks-et-formats-ads` : quatre autres skills s'appuient dessus.

## Les skills

| Skill | À quoi il sert | Outils à connecter |
|---|---|---|
| [hooks-et-formats-ads](hooks-et-formats-ads/SKILL.md) | Hooks, structures de texte, formats de pubs, règles de légende, passe anti-IA | Aucun |
| [offre-irresistible](offre-irresistible/SKILL.md) | Construire ou auditer une offre | Aucun |
| [analyse-concurrentielle](analyse-concurrentielle/SKILL.md) | Comprendre comment un concurrent trouve ses clients | Apify, Claude in Chrome |
| [social-carrousel](social-carrousel/SKILL.md) | Carrousels Instagram et LinkedIn | Google Drive, Muapi (facultatif) |
| [social-reel-video](social-reel-video/SKILL.md) | Reels et vidéos courtes | Google Drive, Muapi (facultatif) |
| [ai-video-muapi](ai-video-muapi/SKILL.md) | Vidéos générées par IA | Muapi (payant), Google Drive, Claude in Chrome |
| [packshot-to-4k-creative](packshot-to-4k-creative/SKILL.md) | Créas publicitaires 4K à partir d'une photo produit | Muapi (payant), Google Drive, Claude in Chrome |

Chacun utilise ses propres comptes et ses propres crédits. Les prix et limites des outils cités datent de décembre 2026.

## Sources

Certains skills adaptent ou reprennent des idées de projets sous licence MIT :

- [alexsmedile/hormozi-skills](https://github.com/alexsmedile/hormozi-skills), pour offre-irresistible
- [dansugc/reverse-engineer-marketing](https://github.com/dansugc/reverse-engineer-marketing), pour analyse-concurrentielle
- [blader/humanizer](https://github.com/blader/humanizer) et insta-kit d'Antoine Blanco, pour la passe anti-IA
- [vyralcontent/content-skills](https://github.com/vyralcontent/content-skills), pour le hook en 3 couches
- [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills), pour la direction motion

Les autres sources sont citées dans chaque skill.
