---
name: "social-carrousel"
description: "Créer un carrousel (Instagram, LinkedIn) pour un client ou une marque : scénario, direction artistique validée, aperçu HTML puis slides définitives en natif, rangement dans le Google Drive du projet, légende et hashtags."
---

# Carrousel réseaux sociaux

Répondre en français, sauf si le client travaille dans une autre langue.

Ce skill est une base. Les règles établies dans chaque projet (mémoire du projet, charte, ton, interdits, CTA, nommage, rangement Drive) priment toujours sur lui. En cas de conflit, suivre le projet.

Les slides sont produites en natif dans l'espace de travail de Claude, sans Canva. Canva n'intervient qu'à l'étape 9, et seulement si l'utilisateur le demande explicitement.

Principe : valider au plus tôt et au moindre coût. Rien de définitif (génération Muapi, téléchargement de visuels en haute définition, rendu PNG final) avant que le scénario, la direction artistique et l'aperçu HTML soient validés.

## 0. Lire le contexte du projet d'abord
- Avant toute question : lire la mémoire du projet (charte, ton, interdits, CTA en vigueur, nommage et rangement Drive, outils de programmation) et l'outil de suivi éditorial s'il existe (calendrier, base de posts).
- Reprendre les gabarits et scripts de rendu sauvegardés pour ce projet (voir étape 6) plutôt que de tout refaire.
- Ne poser à l'utilisateur que les questions dont la réponse n'y figure pas.

## 1. Cadrer (poser au plus 3 questions, seulement si l'info manque)
- Marque ou client, plateforme (Instagram, LinkedIn), objectif (visibilité, leads, autorité, vente).
- Sujet ou message central, public cible, ton.
- Date de publication prévue : elle sert à nommer le dossier Drive (étape 8). La demander si elle n'est pas donnée.
- Format : Instagram 1080x1350 (4:5), LinkedIn 1080x1350 ou 1080x1080.

## 2. Écrire le scénario
Lire d'abord le skill hooks-et-formats-ads (obligatoire) : hook carrousel et CTA (section 1), structures de copy et squelette carrousel (sections 2 et 2 bis), formats de carrousel organique (section 4), garde-fous (section 5). Ce skill-ci ne recopie pas ces règles : en cas d'écart, hooks-et-formats-ads fait foi, et les règles du projet priment sur les deux.

Structure par défaut en 8 temps (une ou plusieurs slides par temps) :
1. Hook (slide 1) : une promesse ou une question, 8 mots maximum.
2. Second hook (slide 2) : aussi fort que la slide 1, et compréhensible sans elle. Instagram peut remontrer un carrousel non swipé en commençant à la slide 2.
3. Problème : la situation ou la douleur de la cible.
4. Histoire : un vécu, un cas, une anecdote (du client ou du fondateur).
5. Insight : ce que l'histoire révèle.
6. Méthode : les étapes ou la grille de lecture.
7. Solution : ce que la marque apporte.
8. CTA (dernière slide) : un seul appel à l'action, choisi selon la taille du compte :
   - petit compte (moins de ~1 000 abonnés, personne ne commente encore) : contact direct, par exemple appeler, écrire en message ou visiter le lien en bio ;
   - compte avec une audience active : mot-clé à commenter qui déclenche un DM (« Commente VOYAGE »), enregistrer, partager.

Adapter cette structure aux formats liste ou calendrier : hook, puis une idée par slide, puis CTA.

Règles de rédaction :
- Une idée par slide, un titre court plus au plus 25 mots.
- Viser 6 à 10 slides. Jusqu'à 15 pour un format liste ou calendrier.
- Chaque slide doit donner une raison de swiper vers la suivante.
- Écrire un contenu qu'on a envie d'enregistrer et d'envoyer : envois, enregistrements et temps passé comptent parmi les signaux de classement.
- Ne jamais inventer de chiffres, de citations ou de résultats clients : les demander ou les marquer « à confirmer ».
- Présenter le scénario et attendre un feu vert.

## 3. Valider la direction artistique
- Réunir et faire confirmer, idéalement avec des références visuelles : typographies, codes couleurs en hexadécimal, logo et règles d'usage, 2 ou 3 carrousels de référence.
- Chercher d'abord dans la mémoire et le Drive du projet (charte, logo, concepts de carrousel déjà validés) avant de demander.
- Si rien n'existe, proposer 2 directions courtes (typo + palette + ambiance) et laisser l'utilisateur choisir.

## 4. Repérer les visuels (sans rien générer)
Pour chaque slide, choisir la source du visuel, sans encore générer ni télécharger en haute définition :
1. **Images fournies par l'utilisateur ou le client** : toujours en priorité. Respecter le rôle que le projet leur donne (par exemple, photos du fondateur comme preuve d'authenticité plutôt que vitrine).
2. **Pexels** (photos et vidéos libres de droits) : quand un visuel générique suffit ou qu'il faut une vraie photographie professionnelle.
3. **Muapi** : pour les visuels sur mesure qu'aucune banque ne propose. À ce stade, écrire seulement le prompt prévu.

Règles Pexels :
- L'API Pexels n'accepte plus de nouvelles clés et la recherche sur pexels.com renvoie souvent 403. Trouver les identifiants des photos par recherche web (domaine pexels.com), puis télécharger https://images.pexels.com/photos/ID/pexels-photo-ID.jpeg?w=1600 (vignette basse définition : ?w=400).
- Si le réseau refuse même cela, proposer une sélection de liens par slide et récupérer les fichiers que l'utilisateur dépose dans le Drive ou joint à la conversation.
- Respecter la licence Pexels : pas de revente du fichier tel quel, et ne jamais laisser entendre qu'une personne visible recommande la marque.
- Noter le lien source de chaque visuel Pexels utilisé.

Ne jamais utiliser une image trouvée sur le web hors de ces trois sources.

## 5. Montrer un aperçu HTML de toutes les slides
- Construire un aperçu HTML de tout le carrousel aux bonnes proportions, avec le texte définitif, la typo et la palette validées.
- Visuels : images fournies, vignettes basse définition Pexels, et pour Muapi un bloc qui affiche le prompt prévu. Aucune génération à cette étape.
- Itérer avec l'utilisateur jusqu'à son feu vert. Les corrections se font ici, pas après le rendu final.

## 6. Produire les slides définitives
Uniquement après validation de l'aperçu :
- Générer les visuels Muapi prévus et télécharger les visuels Pexels en haute définition.
- Rendre chaque slide en PNG aux dimensions exactes à partir du même HTML/CSS que l'aperçu (Playwright). Une seule feuille de style pour tout le carrousel.
- Lisibilité mobile : titre 60 px minimum, corps 36 px minimum, contraste fort, marges d'environ 80 px, rien d'important dans les 120 px du bas.
- Nommer les fichiers dans l'ordre : 01.png, 02.png, etc.
- Vérifier soi-même chaque PNG (texte coupé, débordement, contraste, cohérence avec l'aperçu) et corriger avant de livrer.
- Sauvegarder le gabarit HTML/CSS et le script de rendu dans les fichiers du projet : l'espace de travail est effacé entre deux sessions, et un gabarit validé perdu coûte un nouvel aller-retour de direction artistique.

## 7. Écrire la légende
- Structure : hook, corps, appel à l'action cohérent avec le CTA de la dernière slide.
- Inciter à enregistrer.
- Terminer par une ligne de mots-clés SEO séparés par des barres, puis 5 hashtags au maximum (limite Instagram depuis décembre 2025). Règles de légende : hooks-et-formats-ads, section 1.
- Indiquer un moment de publication à tester.
- Passer la légende et les textes des slides à la passe anti-IA (hooks-et-formats-ads, section 5 bis).
- Musique : on peut ajouter une musique au carrousel Instagram pour qu'il apparaisse dans le fil Reels (à tester). Voir l'étape 10 pour le choix de la musique.

## 8. Ranger dans le Google Drive du projet
- Trouver le dossier Drive du projet (search_files). En cas de doute entre plusieurs dossiers, demander à l'utilisateur, sans en créer un au hasard.
- Nommage du sous-dossier : reprendre la nomenclature déjà utilisée dans le projet (regarder les dossiers existants et la mémoire). Seulement si le projet n'en a pas encore : AAAA-MM-JJ - Carrousel - [thème], avec la date de publication prévue.
- Y déposer chaque slide en PNG (create_file, contentMimeType image/png, disableConversionToGoogleType à true, base64Content sous forme de référence sha256:<hash>:<chemin absolu>) et un fichier texte « Légende » (légende, mots-clés, hashtags, sources des visuels).
- Vérifier que tous les fichiers sont dans le dossier, puis donner le lien.
- Si une slide est modifiée après coup, remplacer le fichier dans le même dossier.

## 9. Canva, seulement sur demande explicite
Ne rien faire dans Canva sauf si l'utilisateur le précise. Dans ce cas : ajouter les slides validées à une présentation Canva via le connecteur, une slide par page, et donner le lien.

## 10. Programmer et livrer
- Ne publier nulle part sans validation explicite.
- Si la programmation passe par un outil automatisé (ex. Meta Business Suite) et que le post doit avoir une musique : préparer tout le reste, puis s'arrêter avant la programmation pour que l'utilisateur choisisse lui-même la musique dans l'outil. Reprendre l'automatisation seulement après son choix. Pas de musique libre de droits intégrée, sauf si le projet le demande.
- Livrer : lien du dossier Drive, légende prête à copier, moment de publication.

## 11. Après publication : nettoyer et suivre
- Dans le Drive, ne garder que les versions publiées. Supprimer brouillons, variantes et versions refusées que Claude a déposés. Ranger les médias réutilisables dans le dossier prévu par le projet (banque d'images libres, par exemple).
- Ne jamais supprimer un fichier déposé par l'utilisateur ou le client sans lui demander.
- Mettre à jour l'outil de suivi éditorial du projet s'il existe (statut, date, liens Drive et fil).

## 12. Améliorer ce skill après chaque usage
- Relever ce qui a fait perdre du temps ou des générations, les corrections récurrentes de l'utilisateur, les réglages qui ont bien marché.
- Si un enseignement vaut pour tous les projets, proposer la mise à jour de ce skill (propose_skills, sous forme d'edits). Ne rien proposer s'il n'y a rien de nouveau.
- Les règles propres à un client restent dans la mémoire de ce projet, pas dans ce skill.
