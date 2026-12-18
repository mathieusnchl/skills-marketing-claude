---
name: "social-reel-video"
description: "Préparer et produire un reel ou une vidéo courte verticale : scénario plan par plan, direction artistique et direction motion validées, aperçu puis montage définitif en natif (ffmpeg + HyperFrames open source pour l'animation), rangement dans le Google Drive du projet, légende et hashtags."
---

# Reel / vidéo courte pour réseaux sociaux (organique)

Répondre en français, sauf si le client travaille dans une autre langue.

Ce skill est une base. Les règles établies dans chaque projet (mémoire du projet, charte, format signature, ton, interdits, CTA, nommage, rangement Drive) priment toujours sur lui. En cas de conflit, suivre le projet.

But : du contenu organique qui arrête le scroll, retient l'audience jusqu'au bout, donne envie d'enregistrer ou de partager, et convertit idéalement.

Articulation avec les autres skills :
- **hooks-et-formats-ads** = le « quoi dire » (hooks, squelettes narratifs, structures de copy, CTA, formats, garde-fous). Lecture obligatoire à l'étape 2. Ce skill-ci ne recopie pas ces règles.
- **ai-video-muapi** = production des plans générés par IA, et pilotage des pubs vidéo à conversion forte.
- Ce skill-ci = le « comment produire » un reel organique : grille, rythme, face caméra, montage, contrôle, Drive.

Le reel est produit en natif (montage ffmpeg, textes et habillages en HTML/CSS rendus en images), sans Canva. Canva n'intervient qu'à l'étape 9, et seulement si l'utilisateur le demande explicitement.

Principe : valider au plus tôt et au moindre coût. Rien de définitif (génération Muapi, téléchargement en haute définition, montage final) avant que la grille, la direction artistique et l'aperçu soient validés.

## 0. Lire le contexte du projet d'abord
- Avant toute question : lire la mémoire du projet (charte, format signature, ton, interdits, CTA en vigueur, nommage et rangement Drive, outils de programmation) et l'outil de suivi éditorial s'il existe.
- Reprendre les gabarits et scripts de montage sauvegardés pour ce projet.
- Ne poser à l'utilisateur que les questions dont la réponse n'y figure pas.

## 1. Cadrer (au plus 3 questions, seulement si l'info manque)
- Marque ou client, plateforme, objectif (notoriété, rétention, abonnés, contacts).
- Un seul message par vidéo. Deux messages = deux vidéos.
- Durée : la plus courte qui porte le message. Ordres de grandeur [Likely] : reel montage sans voix 10-20 s ; reel face caméra ou conseil 20-45 s. Vertical 1080x1920, 30 images par seconde.
- Matière disponible : rushes face caméra, images, vidéos, logo, charte, ou rien.
- Date de publication prévue (sert au nommage Drive).

## 2. Écrire la grille seconde par seconde (étape bloquante)
Lire d'abord hooks-et-formats-ads : hook vidéo et CTA (section 1), squelette « reel organique » (section 2 bis), structures de copy (section 2), formats (sections 3 et 3 bis), garde-fous (section 5).

Livrable = une grille seconde par seconde, avant tout montage ou génération. Les battements (hook, tension, valeur, résolution, CTA) et leurs durées sont propres à chaque reel : on les fixe selon le script, le texte et la cible, jamais selon un gabarit.

```
[0.0-2.0] HOOK | VISUEL : … | MOUVEMENT : … | TEXTE : « … » (position) | VOIX/SON : … | RÔLE : arrêter le scroll
[2.0-3.8] …
```

- Une grille sans minutage est un plan, pas un livrable.
- Minuter une voix ou un face caméra au débit réel : environ 230 mots par minute en reel français monté (soit ≈ 3,8 mots par seconde), plutôt 180 pour une voix posée (source : insta-kit, 618 reels français). Signaler un hook qui dépasse 3 s et un passage de plus de 4 s sans rien de concret.
- Test muet : lue sans le son (textes + visuels), la vidéo doit se comprendre. Sous-titres obligatoires.
- Marque ou personne de la marque visible tôt et rappelée.
- Ne rien inventer : pas de chiffres, témoignages ou logos sans source.
- Présenter la grille et attendre un feu vert.

## 2 bis. Reel avec une personne face caméra (fondateur, expert, client)
Quand le projet met une personne au centre, les plans 100 % banque d'images ne suffisent pas : la personne reste le sujet.

Script pour la personne filmée :
- Structure native réseaux (hook / corps / CTA, ou storytelling avec hook), écrite comme elle parle, dans son registre (tutoiement ou vouvoiement selon le projet).
- Fournir 2 ou 3 hooks, un corps plus long que nécessaire et 2 CTA, pour avoir de quoi choisir au montage.
- Simple à tourner : aucun accessoire à prévoir en déplacement (à la maison, possible). Consignes de cadrage claires (par exemple grand angle, de face, visage et torse).

Deux formats de montage, à choisir par reel :
- **Format « commentateur »** : la personne détourée (rembg, modèle u2net_human_seg) est collée au bord inférieur de la vidéo, sans bas du torse visible, devant les images du sujet.
- **Format « alternance »** : plans de la personne plein écran alternés avec des images du sujet, sa voix en continu.

Workflow de montage :
1. Transcrire les rushes avec horodatage au mot (Whisper).
2. Proposer un script coupé : accroche d'abord, sans salutation, sans blancs ni hésitations, les meilleures phrases. Le faire valider.
3. Montrer une image fixe puis un extrait d'environ 5 s avec le son.
4. Rendu complet seulement après le feu vert.
- La voix porte le rythme : les images d'illustration changent régulièrement pendant qu'elle parle, et la personne ne reste pas sur un plan fixe trop longtemps (zoom léger, recadrage serré).
- Prévoir un calendrier de secours sans la personne si ses rushes n'arrivent pas.

## 3. Valider la direction artistique
- Faire confirmer : typographies des textes et sous-titres, couleurs en hexadécimal, logo, carton final, 2 ou 3 reels de référence.
- Chercher d'abord dans la mémoire et le Drive du projet avant de demander.
- Si rien n'existe, proposer 2 directions courtes et laisser l'utilisateur choisir.

## 4. Rythme et lisibilité (règles par défaut, à ajuster au script, aux textes et à la cible)

| Plan | Repère | Règle |
|---|---|---|
| Hook avec texte | ≈ 2 s | le texte doit pouvoir se lire en entier |
| Plan avec texte | ≥ 1,6 s | selon la longueur du texte |
| Plan d'illustration sans texte | 1,2-3 s | une action complète par plan |
| Carton final (CTA) | ≈ 3,5 s | CTA lisible ≥ 2 s |

- Lisibilité avant vitesse : ne pas accélérer un plan qui porte du texte. Si le rythme paraît lent, couper un plan plutôt que raccourcir les plans avec texte. Test : lire chaque texte à voix haute pendant que le plan défile ; s'il faut se presser, le plan est trop court.
- Audience plus âgée ou contenu de conseil : se placer dans le haut des fourchettes.
- Ne jamais couper une action avant qu'elle aboutisse : couper juste après.
- Couper sur l'action, entrer dans le plan suivant déjà en mouvement. Mouvement visible dans chaque plan (sinon zoom ou travelling léger au montage).
- Varier les valeurs de plan d'une coupe à l'autre ; jamais deux plans consécutifs au même cadrage et à la même action.
- Contraste entre deux plans qui se suivent : large → serré, sombre → clair, immobile → en mouvement. Raccord de direction : un mouvement vers la gauche enchaîne sur un mouvement vers la gauche (main → voiture). Une transition à effet (balayage, flash) seulement sur un mouvement, jamais plaquée au hasard. Source : @fredvermeij.
- Habillage sonore sous la musique : whoosh sur les transitions, clic sur l'apparition d'un texte, impact sur le temps fort ou le flash. Niveau bas, jamais au-dessus de la voix.
- Texte qui continue d'un plan à l'autre : même phrase, même taille, même position, n'ajouter que la chute.
- Texte et visuel disent la même chose, jamais d'affirmation contredite par l'image.
- Un rush trop long se coupe plutôt que de s'accélérer ; accélération ×1,1-1,2 seulement sur un plan sans texte.

## 5. Repérer les visuels (sans rien générer)
1. **Médias fournis par l'utilisateur ou le client** : toujours en priorité. Respecter le rôle que le projet leur donne.
2. **Pexels** : quand un plan générique suffit ou qu'il faut une vraie prise de vue professionnelle.
3. **Muapi** : pour les plans sur mesure qu'aucune banque ne propose. À ce stade, seulement le prompt ; la production suit le skill ai-video-muapi.

Règles Pexels :
- L'API Pexels n'accepte plus de nouvelles clés et la recherche sur pexels.com renvoie souvent 403. Trouver les identifiants par recherche web (domaine pexels.com), puis télécharger depuis images.pexels.com ou videos.pexels.com.
- Si le réseau refuse même cela, proposer des liens par plan et récupérer les fichiers que l'utilisateur dépose.
- Respecter la licence Pexels et noter le lien source de chaque visuel.

Ne jamais utiliser une image ou une vidéo trouvée sur le web hors de ces trois sources.

## 6. Aperçu avant le montage définitif (coût zéro)
Au choix, selon la matière :
- **Animatique ffmpeg** (préférée quand on a déjà les images ou keyframes) : une image = un plan fixe avec léger zoom, aux durées de la grille, avec textes et sous-titres dans la charte.

```
# une image = un plan ; d = nombre d'images (durée × 30)
ffmpeg -y -i k1.jpg -i k2.jpg -filter_complex "[0:v]scale=2160:3840,zoompan=z='1+0.0015*on':d=60:s=1080x1920:fps=30[a];[1:v]scale=2160:3840,zoompan=z='1+0.0015*on':d=54:s=1080x1920:fps=30[b];[a][b]concat=n=2:v=1[v]" -map "[v]" -c:v libx264 -preset veryfast -crf 22 animatique.mp4
```

- **Aperçu HTML 9:16** qui enchaîne les plans avec leur durée réelle (lecture automatique, bouton rejouer), quand les visuels ne sont pas encore réunis ; blocs de prompt pour les plans Muapi.
- Reel face caméra : l'image fixe et l'extrait de 5 s de l'étape 2 bis tiennent lieu d'aperçu.
- L'utilisateur valide structure, hook et rythme sur l'aperçu. Les corrections se font ici, pas après le montage final.

## 7. Produire le reel définitif
- Générer les plans Muapi prévus (skill ai-video-muapi) à la durée exacte de la grille, et télécharger les visuels Pexels en haute définition.
- Textes et habillages **fixes** : PNG transparents rendus depuis le même HTML/CSS (Playwright), incrustés avec ffmpeg.
- Textes et habillages **animés** (typographie en mouvement, mots qui apparaissent au rythme de la voix, compteurs, graphiques, transitions, cartons de motion design) : HyperFrames open source, gratuit, dans l'espace de travail (`npm install hyperframes`, puis `npx hyperframes init <nom> --resolution portrait --non-interactive --skip-skills` et `npx hyperframes render`). Testé le 13/12/2026 : 10 s en 1080x1920 rendues en ≈ 20 s. Rendre le calque animé (ou le reel entier si tout est en HTML), puis assembler avec ffmpeg. Sauvegarder le projet HyperFrames dans les fichiers du projet.
- Règle de choix : ffmpeg seul suffit quand le reel n'a que des coupes, des textes posés et des zooms légers. Dès que le texte ou les éléments graphiques doivent bouger, passer par HyperFrames.
- Limites à surveiller : rendu plus lent avec beaucoup de vidéo en fond ou des effets lourds (pas de carte graphique dans l'espace de travail) ; modèles « Pro » payants, à ne pas utiliser ; transcription intégrée dépendante d'un téléchargement de modèle peut-être bloqué (utiliser --skip-transcribe).
- Le montage se fait par défaut en ffmpeg (gratuit, illimité). Le connecteur HyperFrames by HeyGen (crédits) sert seulement aux effets difficiles à faire en ffmpeg sur une vidéo tournée (titre qui passe derrière la personne, effet qui suit la main) : panneau d'effets (video_edits_open_panel), où l'utilisateur choisit l'effet, ajoute son clip et appuie sur Generate, puis video_edits_apply. Annoncer le coût en crédits avant le rendu.
- Monter avec ffmpeg : 1080x1920, 30 images par seconde, coupes franches avec micro-fondus audio de 0,05 s, son normalisé vers -14 LUFS, export MP4 H.264 (`-crf 18-20 -movflags +faststart`). Contrôler sur quelques images fixes, puis encoder une seule fois. Finir sur le carton final tenu, sans fondu au noir.
- Pas de musique intégrée au montage sauf si le projet le demande : elle est choisie dans l'outil de publication (étape 11).
- Zones de sécurité 1080x1920 (repères Meta pour les Reels sponsorisés, gardés aussi pour l'organique) : rien d'important (texte, visage, logo, produit) dans les 270 px du haut, les 670 px du bas ni les 65 px de chaque bord ; garder aussi libre la colonne des boutons à droite, dans la moitié basse. Zone utile ≈ 950 x 980 px au centre : titre et sous-titres dans son tiers haut ou au centre, regard du sujet vers le tiers haut de l'image. Avant export, vérifier sur une image avec le gabarit superposé. Source : reel @robertmckeaveney (8,5 M de vues) et repères Meta vérifiés le 16/12/2026.
- Lisibilité mobile : contraste fort, temps de lecture suffisant.
- Contrôle qualité : planche de vignettes (`ffmpeg -i in.mp4 -vf "fps=3,scale=400:-1,tile=5x3" -frames:v 1 planche.jpg`) et images extraites à plusieurs moments. Checklist : règles de hook vidéo respectées (hooks-et-formats-ads, section 1) ; marque ou personne visible tôt ; aucun plan muet trop long hors carton ; CTA lisible ≥ 2 s ; sous-titres calés sur la voix ; aucune action coupée avant son aboutissement ; texte jamais coupé ni sous l'interface ; son sans pic saturé. Annoncer chaque écart.
- Produire une couverture 1080x1920.
- Sauvegarder les gabarits HTML/CSS et scripts de montage dans les fichiers du projet : l'espace de travail est effacé entre deux sessions.

## 7 bis. Direction motion (dès qu'il y a de l'animation)
Source : iart-ai/motion-skills (licence MIT), motion-art-direction et animation-principles. À fixer avant d'animer, et à faire valider avec la direction artistique.

- **Une personnalité de mouvement par projet**, appliquée partout :

| Personnalité | Durée des mouvements | Courbe | Dépassement | Pour |
|---|---|---|---|---|
| Premium | 350-600 ms | cubic-bezier(0.4,0,0.2,1) | 0 % | luxe, voyage haut de gamme, bien-être |
| Corporate | 200-400 ms | cubic-bezier(0.2,0,0,1) | 0-3 % | services, artisans, B2B |
| Playful | 150-300 ms | cubic-bezier(0.34,1.56,0.64,1) | 10-20 % | lifestyle, compléments grand public |
| Energetic | 100-250 ms | ease-out-expo | 15-30 % | sport, promo, hype |

- **Fiche de mouvement** (un seul choix par ligne) : courbe principale, durée de base (les autres en multiples), une seule famille de transitions, décalage entre éléments groupés (ex. 60 ms), amplitude maximale, temps de pause après chaque mouvement (≥ 0,3 s). Deux courbes au maximum : ease-out pour les entrées, ease-in pour les sorties.
- **Hiérarchie** : un seul élément héros par plan (mouvement le plus marqué, sur le temps fort), le reste en soutien plus discret, le fond quasi immobile. Deux éléments qui se disputent l'œil = défaut.
- **Retenue** : ne pas tout animer en même temps ; ne jamais animer un texte pendant qu'on le lit ; pas de dépassement « rebondi » sur un sujet sérieux ou financier ; un seul effet « waouh » par vidéo.
- **Diagnostic** : raide → passer les entrées en ease-out ; mou → réduire les durées d'environ 30 % ; cheap → tout apparaît en même temps, ajouter un décalage ; mécanique → ajouter une légère anticipation et un élément qui se pose après le principal.
- Contrôle avant validation : mêmes courbes, durées en multiples de la base, une seule famille de transitions, un seul héros par plan.

## 8. Écrire la légende
- Hook, corps, appel à l'action cohérent avec le dernier plan (règles CTA : hooks-et-formats-ads, section 1).
- Ligne de mots-clés SEO séparés par des barres, puis 5 hashtags au maximum (limite Instagram depuis décembre 2025). Règles de légende : hooks-et-formats-ads, section 1.
- Texte de couverture et moment de publication à tester.
- Passer la légende et les textes à l'écran à la passe anti-IA (hooks-et-formats-ads, section 5 bis).

## 9. Canva, seulement sur demande explicite
Ne rien faire dans Canva sauf si l'utilisateur le précise.

## 10. Ranger dans le Google Drive du projet
- Trouver le dossier Drive du projet (search_files). En cas de doute, demander à l'utilisateur.
- Nommage du sous-dossier : reprendre la nomenclature déjà utilisée dans le projet. Seulement si le projet n'en a pas encore : AAAA-MM-JJ - Reel - [thème].
- Y déposer le MP4, la couverture PNG et un fichier texte « Légende » (create_file, disableConversionToGoogleType à true, base64Content sous forme de référence sha256:<hash>:<chemin absolu>).
- Vérifier les fichiers, donner le lien. Si le reel change, remplacer le fichier dans le même dossier.

## 11. Programmer et livrer
- Ne publier nulle part sans validation explicite.
- Si la programmation passe par un outil automatisé (ex. Meta Business Suite) : tout préparer, puis s'arrêter avant de programmer pour que l'utilisateur choisisse lui-même la musique dans l'outil. Reprendre l'automatisation seulement après son choix.
- Livrer : lien du dossier Drive, légende prête à copier, texte de couverture, moment de publication.

## 12. Après publication : nettoyer, suivre, mesurer
- Dans le Drive, ne garder que la version publiée. Supprimer variantes, brouillons et versions refusées que Claude a déposés. Ranger les médias réutilisables dans le dossier prévu par le projet.
- Ne jamais supprimer un fichier déposé par l'utilisateur ou le client sans lui demander.
- Mettre à jour l'outil de suivi éditorial du projet s'il existe (statut, date, liens).
- Mesurer quand les stats sont disponibles : taux de lecture à 3 s (hook), durée moyenne de visionnage et rétention (corps), enregistrements, partages, visites de profil et contacts (conversion). Hook faible → changer le hook seul ; rétention faible → revoir le corps et le rythme.

## 13. Amélioration continue
- Relever ce qui a fait perdre du temps, les corrections récurrentes, les réglages qui ont bien marché.
- Enseignement sur le fond (hook, structure, CTA, format) → proposer la mise à jour de hooks-et-formats-ads. Enseignement de production → proposer la mise à jour de ce skill (propose_skills, sous forme d'edits), et d'ai-video-muapi s'il vaut aussi pour la vidéo IA.
- Les règles propres à un client restent dans la mémoire de ce projet, pas dans ce skill.

## Journal des évolutions
- 2026-12-16 — Zones de sécurité corrigées (le bas passe de 400 à 670 px, bords et colonne de boutons ajoutés) ; contraste entre plans, raccord de direction, transitions sur mouvement et habillage sonore (veille @fredvermeij, @robertmckeaveney).
