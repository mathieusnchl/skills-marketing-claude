---
name: "ai-video-muapi"
description: "Produire une vidéo IA avec Muapi (pub Meta Ads/Reels, spot scénarisé, proof shot client) : structure et hook d'abord, rythme, keyframes, vidéo, QC, montage, Drive."
---

# Production vidéo IA avec Muapi — mode opératoire

Version 2 (2026-12-11) : la structure, le hook et le rythme deviennent une étape bloquante avant toute génération (sections A2 à A5), d'après un benchmark Meta / TikTok / skills publiés et un bilan de Reels produits. Version 1 (2026-12-02), issue d'un échantillon client (3 plans, Nano Banana 2 Edit + Wan 3.0). Ce skill évolue : à la fin de chaque projet, proposer à l'utilisateur d'ajouter les nouveaux pièges et ce qui a marché (section « Journal des évolutions »).

Ce skill est une base : les règles établies dans chaque projet (mémoire du projet, charte, ton, interdits, CTA, nommage et rangement Drive) priment toujours sur lui. Lire la mémoire du projet et son outil de suivi éditorial avant toute question.

Le fond (hooks, squelettes narratifs, CTA, formats, garde-fous) vient de hooks-et-formats-ads, lecture obligatoire. Pour un reel organique (rétention, enregistrements, abonnés plutôt que conversion immédiate), le skill social-reel-video pilote le reel et délègue ici seulement la production des plans IA.

Couvre tout type de vidéo : éditorial/scénarisé (personnage, émotion, histoire) comme commercial (Meta Ads, produit, UGC-like). La DA passe d'abord, l'IA est un outil. Échanges en français, prompts en anglais, chaque prompt dans son propre bloc de code.

## Règles non négociables

1. **Montrer le prompt avant de lancer** toute génération payante, sauf si l'utilisateur a dit « go » sur ce prompt précis.
2. **Ne jamais générer sans avoir vérifié les références** (voir « Vérification des références »). Vérifier aussi après génération.
3. **Annoncer le coût** de chaque génération et le cumul du projet.
4. **Une correction à la fois.** Après 2 échecs sur le même défaut : changer de méthode (retirer plutôt que redessiner, nettoyer la keyframe, couper au montage, autre modèle).
5. **Ne rien déclarer validé** tant que la checklist QC n'est pas passée critère par critère. Annoncer les défauts restants en première ligne.
6. Niveaux de confiance [Certain] / [Likely] / [Guessing] sur les affirmations clés (capacités des modèles, causes probables).
7. **Structure validée avant tout prompt vidéo** : pas de prompt tant que la grille seconde par seconde (A2) et l'animatique (A5) ne sont pas validées par l'utilisateur. Des plans superbes ne rattrapent ni un hook faible ni un rythme lent.

## A. Cadrage

- Objectif, cible, canal et **placement** (Feed 4:5 / Story-Reel 9:16 / YouTube-site 16:9), durée, message, ton, CTA, contraintes, statut (client payé, test, proof shot, portfolio).
- **Meta Ads** : lisible sans le son, compréhensible dès les 2-3 premières secondes, accroche visuelle immédiate, texte hors zones d'interface.
- Plans **courts** : 1 à 3 s en pub sociale (3 s, c'est déjà long), 5 s maximum en éditorial. **Une seule action principale, distincte, par plan.** Générer la durée strictement nécessaire (+0,5 s de marge de coupe), jamais 5 s par défaut.
- Vérifier dès l'écriture : cohérence narrative entre plans (rien ne doit trahir la suite), pas de répétition d'émotion, de geste ou d'action d'un plan à l'autre (ex. deux soupirs, deux chutes de gummies).
- Proof shot / échantillon : 2-3 plans, sans voix off ni logo, présenté comme brut.

## A2. Structure d'abord (étape bloquante)

Priorité de ce skill : **structure > hook > rythme > beauté des plans**. Un plan sublime dans une structure molle donne une pub plate.

1. **Un seul message par vidéo.** Deux messages = deux vidéos.
2. **Durée cible** [Likely, benchmarks d'outils tiers] : Reels / Stories 9-15 s, TikTok 15-21 s, Feed 15-30 s. Partir de la durée la plus courte qui porte le message.
3. **Squelette hook → corps → clôture**, en battements chronométrés. Gabarit Reels 12-15 s :

| Battement | Temps | Rôle | Contenu type |
|---|---|---|---|
| Hook | 0-2 s | arrêter le scroll | rupture visuelle + texte dès la frame 0 |
| Tension / contexte | 2-4 s | « c'est pour moi » | le problème ou le désir, montré |
| Mécanisme / démo | 4-9 s | y croire | le produit en action, 2-3 plans |
| Preuve | 9-11 s | lever le doute | note, avis, composition, résultat montré |
| Clôture | 11-14 s | cliquer | packshot + CTA lisible ≥ 2 s |

   Version 8-10 s : fusionner hook + contexte et démo + preuve.
4. **Produit / marque visibles avant 5 s**, puis rappelés dans plusieurs plans. Selon Meta, marque + message dans les 5 premières secondes → 1,7× plus de chances d'être dans le top 20 % en intention d'achat ; marque présente sur plusieurs scènes → 1,8× [Certain, chiffres publiés par Meta].
5. **Livrable de structure = grille seconde par seconde**, avant tout prompt :

```
[0.0-1.2] HOOK | VISUEL : … | MOUVEMENT : … | TEXTE : « … » (position) | SON : … | RÔLE : arrêter le scroll
[1.2-2.4] …
```

   Une grille sans minutage est un plan, pas un livrable. Test muet : lue sans le son (textes + visuels décrits), la vidéo doit se comprendre.
6. Chaque battement répond à une question : pourquoi s'arrêter, s'y intéresser, y croire, en avoir envie, cliquer. Un plan qui ne répond à aucune est coupé.
7. Plans de contexte sans produit (lifestyle, dîner, sport) : stock Pexels/Pixabay plutôt que génération IA, selon les règles de sourcing de l'utilisateur.

## A3. Hook (0-3 s) : irrésistible ou rien

Les règles générales du hook (frame 0, mouvement avant 0,5 s, texte dès 0 s, coupe avant 3 s, 3 hooks par corps, test de la frame figée, à éviter) et du CTA sont dans hooks-et-formats-ads, section 1 : ne pas les recopier ici. Les squelettes par objectif sont dans sa section 2 bis ; les durées du gabarit A2 restent indicatives et propres à chaque script.

Ce qui est propre à la vidéo IA :
- Types adaptés à la vidéo IA sans acteur qui parle (choisir selon objectif et cible) :
  - **Rupture / objet inattendu** : une image qui ne devrait pas exister (gummies qui tombent comme de la grêle sur un plan de travail). Fort en audience froide.
  - **Problème montré** : la gêne en image + un texte qui la nomme (« Bloated after every dinner? »).
  - **Curiosity gap** : la conséquence avant la cause (« Why is she smiling at her jeans? »).
  - **Contraste de situation** : avant / après d'une situation, pas d'un corps (règles Meta santé).
  - **Chiffre ou affirmation forte** : seulement avec une preuve réelle (note, avis, composition).
  - **Nouveauté / offre** : « New », prix barré, urgence. Très performants en période promo [Likely, données Motion sept. 2025-janv. 2026, biaisées par le BFCM].
- Générer les 3 hooks comme des plans courts autonomes : corps et clôture réutilisés, donc coût de génération limité et test A/B direct (méthode modulaire : hooks-et-formats-ads, section 3 bis).

## A4. Rythme

- **Durées validées en production, à appliquer par défaut :**

| Plan | Durée | Règle |
|---|---|---|
| Hook avec texte | ≈ 2,0 s | vitesse réelle, le texte doit pouvoir se lire en entier |
| Plan suivant avec texte | ≈ 1,6 s minimum | 1,6-2,2 s selon la longueur du texte |
| Plans du corps | 1,6-2,2 s | une action complète par plan |
| Carte de fin (preuve + CTA) | ≈ 3,5 s | vitesse réelle, laisser lire note / avis / CTA |
| Reel complet | ≈ 10-11 s | 4-5 plans |

- **Lisibilité avant vitesse** : ne pas accélérer un plan qui porte du texte. Si le rythme paraît lent, couper un plan plutôt que raccourcir les plans avec texte. Test : lire chaque texte à voix haute pendant que le plan défile ; s'il faut se presser, le plan est trop court.
- **Ne jamais couper une action avant qu'elle aboutisse** (objet qui atterrit, framboise qui remonte à la surface, couvercle ouvert) : couper juste après l'aboutissement.
- **Coupe raccord** (même cadrage, matière qui change) : si le plan stock doit durer plus longtemps sans dériver de cadrage, ralentir son début (×0,5) avec interpolation `minterpolate=fps=25:mi_mode=mci` plutôt que prendre plus de rush.
- **Texte qui continue d'un plan à l'autre** : garder exactement la même phrase, même taille, même position, et n'ajouter que la chute (ex. « Your after-dinner ritual… » puis « …sorted. » dessous) ; seule la couleur peut changer selon le fond.
- Texte et visuel doivent dire la même chose : jamais d'affirmation contredite par l'image (ex. « No shaker » sur un plan où l'on verse depuis un blender).
- Un rush de 4 s utiles se coupe plutôt que de s'accélérer ; accélération ×1,1-1,2 uniquement sur un plan sans texte.
- **Mouvement visible dans chaque plan** (action du produit, travelling, push-in). Rush trop statique → zoom ou travelling ajouté au montage.
- Couper **sur l'action** (pendant le geste), entrer dans le plan suivant déjà en mouvement. Rampe de vitesse (ralenti → normal) pour souligner un moment clé.
- Varier les valeurs de plan d'une coupe à l'autre (large → macro → moyen) ; jamais deux plans consécutifs au même cadrage et à la même action.
- Effet validé : objets qui tombent et passent derrière le texte d'overlay du haut.
- Son prévu dès la grille : musique ou design sonore calé sur les coupes, impact sur la coupe du hook. Jamais de montage final muet ou au son inégal. Pub payante : musique libre de droits uniquement. Contenu organique programmé dans un outil (ex. Meta Business Suite) : laisser l'utilisateur choisir la musique dans l'outil, l'automatisation s'arrête avant la programmation.
- Sous-titres obligatoires dès qu'il y a une voix : beaucoup de lectures se font sans le son.

## A5. Animatique avant génération (coût zéro)

1. Réunir keyframes et rushes stock.
2. Monter une animatique : une keyframe = un plan fixe avec léger zoom, aux durées de la grille, avec textes et musique.
3. L'utilisateur valide structure, hook et rythme sur l'animatique. Ensuite seulement : prompts vidéo, à la durée exacte de chaque plan.

```
# une image = un plan ; d = nombre d'images (durée × 25)
ffmpeg -y -i k1.jpg -i k2.jpg -filter_complex "[0:v]scale=2160:3840,zoompan=z='1+0.0015*on':d=38:s=1080x1920:fps=25[a];[1:v]scale=2160:3840,zoompan=z='1+0.0015*on':d=50:s=1080x1920:fps=25[b];[a][b]concat=n=2:v=1[v]" -map "[v]" -c:v libx264 -preset veryfast -crf 22 animatique.mp4
```

## B. Références et keyframes (image)

Outil par défaut : `nano-banana-2-edit` (Muapi), 1k, ratio du placement.

1. **Portrait d'identité** d'abord (plan serré, visage ≈ 1/3 de la hauteur, expression neutre). C'est la référence maîtresse du personnage.
2. **Produit** (pub) : bloc PRODUCT FIDELITY détaillé, aucun détail inventé, jamais de promesse de fidélité parfaite ; texte jamais sur le produit héros.
3. **Une keyframe par plan** = première image de la vidéo. Tout ce qui est faux sur la keyframe se retrouve dans la vidéo (taches, yeux fermés, gouttelettes) : corriger la keyframe, pas la vidéo.
4. Prompt de keyframe : décrire **chaque élément** (CAMERA, personnage, accessoires avec position, décor côté gauche / côté droit, fenêtres, lumière, EXCLUSIONS). Ce qui n'est pas décrit est inventé ou déplacé.
5. **Gauche/droite toujours doublé** : côté du personnage ET côté de l'image, ex. « his left hand (frame right) ». Tout s'inverse entre un plan de dos et un plan de face.
6. **État de départ** du personnage réglé sur la keyframe (yeux ouverts/fermés, expression, posture).
7. **Raccords** entre plans : lumière (heure du jour), météo, tenue, accessoires, éléments du décor.
8. Retouche : base = image à corriger, « keep everything exactly the same… Change only … ». Pour enlever un défaut, demander de **retirer** plutôt que de redessiner.
9. **Vocabulaire de plans** (source : @rourke, « 34 shot types every AI filmmaker should know »). Nommer le plan dans la ligne CAMERA du prompt, en anglais, et varier les plans d'une coupe à l'autre. Les plans insolites font de bons hooks visuels.
   - Valeur de plan : wide, medium, close-up, macro, wide-angle close-up.
   - Angle : eye-level, low-angle, high-angle, Dutch angle, overhead, aerial, ground-level, worm's-eye view, low-angle close-up, high-angle close-up.
   - Point de vue : POV, over-the-shoulder, selfie, profile, three-quarter, rear.
   - Optique et effets : fisheye, overhead fisheye, fisheye close-up, lens flare, prism reflection, magnifying glass.
   - Profondeur : foreground occlusion, foreground focus, background focus, silhouette.
   - Insolites : inside a hole, hoop-level, inside-the-fridge (caméra placée dans l'objet ou le lieu, le sujet regarde dedans).
10. **Vocabulaire de lumière** (source : @rourke, 34 styles d'éclairage, reel à 500 000 vues). Nommer le style dans la ligne lumière du prompt, en anglais, en plus de l'heure et de la direction. Garder le même style d'un plan à l'autre d'une même scène (raccord), en changer pour marquer une rupture (hook, révélation, avant/après).
   - Ambiance générale : high key (clair, peu d'ombres : bien-être, santé), low key (sombre, contrasté : premium, mystère), flat light, chiaroscuro, theatrical light.
   - Portrait : Rembrandt, butterfly, split light, loop light, broad light, short light.
   - Direction et qualité : hard light, soft light, bounce light, top light, under light, rim light, silhouette.
   - Naturelle et moment : golden hour, blue hour, day for night, moonlight, window light, dappled light (à travers le feuillage).
   - Sources dans le décor : practical light (lampe visible), fire light, screen glow, neon light, passing light (phares, train qui passe).
   - Effets et étalonnage : Venetian blinds (ombres de store), volumetric light (rayons dans la brume), strobe light, teal and orange, monochrome red.
   Les styles qui projettent des ombres (Venetian blinds, dappled light, split light) ou une couleur forte (neon, monochrome red) sur le produit héros dégradent la lecture de l'étiquette : les réserver au décor ou au personnage, ou vérifier la fidélité produit.

## C. Vérification des références (obligatoire)

- **Hébergement** : préférer le CDN Muapi (URL `cdn.muapi.ai/outputs/generated/...` des images générées, ou upload direct dans l'interface web). Liens Google Drive = fragiles (vignettes cassées, partage public parfois absent ou refusé).
- **Avant** : `curl -sS -o /tmp/chk -w "%{http_code} %{content_type}"` sur l'URL → 200 + image/jpeg, et `sha256sum` identique à l'image validée. En interface web : vignettes affichées (naturalWidth > 0), dans le bon ordre.
- **Après** : `muapi_predict_result` → vérifier `images_list` / `image_url` / `videos_list`. Si vide : la génération ne vaut rien, le signaler.
- **Limites de l'outil MCP Muapi** [Certain, à revérifier si l'outil évolue] : `muapi_image_edit` et `muapi_video_from_image` n'acceptent qu'**une** image ; pour `magi-2-reference-to-video` l'image n'a pas été transmise (images_list null). Plusieurs références (images et/ou vidéo) → interface web Muapi, soit l'utilisateur copie-colle, soit Claude via Chrome (coller les URL dans le champ, ou `file_upload` sur l'input fichier, injecter le prompt dans le textarea via setter natif + événement input si la frappe sature).
- En interface web : donner la liste ordonnée (numéro, fichier, rôle, ce qu'on prend / ce qu'on ne prend pas) et les URL CDN prêtes à coller.

## D. Vidéo

Outil par défaut : `wan3.0-image-to-video` via MCP, 5 s, 16:9 (ou ratio du placement), 720p, son activé (non désactivable via MCP). La keyframe est la première image exacte. `wan3.0-reference-to-video` (web) accepte vidéos en référence mais n'a pas de champ « first frame » : le cadrage peut différer. Magi 2 : décevant sur un acteur photoréaliste à partir de références [Likely] ; semble meilleur pour habiller une base 3D [Guessing].

Demander à l'utilisateur s'il préfère lancer lui-même les générations et choisir le modèle. Dans ce cas, Claude fournit le prompt, les références, la **durée exacte** du plan (issue de la grille) et son coût (Magi 2 : 0,10 $/s ; Seedance 2.5 ≈ 1,70 $ la vidéo). Si l'utilisateur demande à Claude de générer :
- **Magi 2 via l'API MCP ignore le 9:16** (sortie 1920×1080) et impose **4 s minimum** [Certain]. Préférer du vertical généré par Muapi à du 16:9 recadré.
- Donc passer par **Chrome sur l'interface web** `muapi.ai/playground/magi-2-reference-to-video` : prompt injecté dans le textarea (setter natif + événement input), URL de l'image tapée dans « Reference Images » puis Entrée (vignette visible), **Aspect Ratio = 9:16 dans le menu**, Duration value = 4, vérifier « Generate ($0.4) » avant de cliquer. Le ratio du menu web est respecté [Certain].
- Reference-to-video n'impose pas la première image : le cadrage colle à l'image de référence au début puis peut dériver ; ne garder que les premières secondes si une coupe raccord en dépend.
- Liens Drive vidéo refusés en référence (erreur de lecture) ; une vidéo en référence doit être sur le CDN Muapi ou dans sa bibliothèque.
- Si l'onglet se ferme pendant la génération, récupérer le request ID dans `muapi.ai/dashboard` puis `muapi_predict_result`.

Pub sociale : remplacer la ligne « Static camera » par un mouvement de caméra explicite (push-in, travelling latéral, orbite lente) sauf si l'action d'un objet porte le plan, et écrire « the action starts on the very first frame ». Vitesses formulées en temps réel.

Structure de prompt :

```
Static camera, locked-off, no camera movement, no zoom, no reframing. Same framing as the image for the whole shot: <shot size>, <angle>, <ratio>.

SETTING, unchanged for the whole shot: <every element, frame left / frame right, props and where they stay>. Nothing moves except <subject> and <allowed elements>.

TEMPERATURE / WEATHER: <constant conditions; indoors warm → breath never visible; outdoors weather density constant>.

THE CHARACTER: same face, hair, outfit as in the image. Starting state: <eyes, gaze, expression, mouth>.

ACTION, in this exact order:
0-Xs: <one gesture, with DIRECTION and END STATE>
X-Ys: <...>
Y-5s: <final hold / expression>

PERFORMANCE: restrained, natural, realistic weight; <eyes/mouth timeline>.

AUDIO: only <wanted sounds>. No music, no score, no voice, no sound effects beyond these.

STYLE: photorealistic, natural skin texture, realistic fabric, cinematic muted color grade, consistent identity throughout.

EXCLUSIONS: <every known trap for this shot>; no eye contact with the camera; no camera movement; no extra people; no text, no logos.
```

**Pièges connus et parades**
- Buée en intérieur chaud : ne pas écrire « exhale », « sigh », « breath out » ; ajouter TEMPERATURE warm + exclure vapor, mist, fog, steam, haze.
- Geste ambigu (« loosen the tie ») : décrire la direction (DOWNWARD) et l'état final (« the knot ends lower ») ; exclure le sens inverse (« never pull upward »).
- Yeux : l'état sur la keyframe impose le départ ; décrire quand ils se ferment et « no reopening ».
- Sourire trop large : « slight, closed-mouth, only at the corners of the lips » + exclure teeth, wide smile, grin, cheeks pushed up.
- Bouche qui s'ouvre / « parle » : « mouth closed for the entire shot », « no parted lips, no talking ».
- Taches blanches, gouttelettes, neige façon peinture sur les vêtements : viennent de la keyframe → la nettoyer (retirer complètement plutôt que « quelques flocons »).
- Musique ajoutée : bloc AUDIO explicite ; sinon muter ou remplacer au montage.
- Glissement du personnage en fin de plan : couper au montage.
- Météo qui dérive : bloc WEATHER constant décrit en densité, direction, lumière.
- Regard caméra non voulu : l'exclure explicitement.

## E. Contrôle qualité (après chaque génération)

Outils (dans le dossier de travail) :

```
# planche de vignettes
ffmpeg -v error -y -i in.mp4 -vf "fps=3,scale=400:-1,tile=5x3" -frames:v 1 contact.jpg
# zoom sur une zone à un instant
ffmpeg -v error -y -ss 3.2 -i in.mp4 -frames:v 1 -vf "crop=W:H:X:Y" zoom.jpg
# contraste poussé pour repérer buée / halos
ffmpeg -v error -y -ss 3.8 -i in.mp4 -frames:v 1 -vf "crop=W:H:X:Y,eq=contrast=1.8" haze.jpg
# niveaux audio
ffmpeg -i in.mp4 -af volumedetect -f null - 2>&1 | grep volume
# spectrogramme : bandes horizontales régulières = musique
ffmpeg -v error -y -i in.mp4 -lavfi "showspectrumpic=s=1000x400:legend=1:fscale=log" spec.png
```

Checklist (cocher chaque point, annoncer chaque écart) :
- [ ] Référence(s) bien transmise(s) (predict_result)
- [ ] Identité stable du début à la fin (pas de rajeunissement, pas de changement de visage)
- [ ] Chaque geste dans l'ordre, dans le bon sens, avec le bon état final
- [ ] Yeux / bouche / sourire conformes à la timeline
- [ ] Aucune buée, aucun halo (contraste poussé sur les zones autour du visage)
- [ ] Peau propre (pas de taches), vêtements propres
- [ ] Caméra fixe si demandée, décor et accessoires stables
- [ ] Météo / lumière constantes et raccord avec les autres plans
- [ ] Son : pas de musique non voulue (spectrogramme), pas de pic saturé ; demander à l'utilisateur d'écouter
- [ ] Pas de répétition d'émotion ou d'action avec le plan précédent
- [ ] Mouvement visible dès la première image utile du rush (sinon couper le début)
- [ ] Partie utile ≤ durée prévue dans la grille
- [ ] Aucun artefact (ligne verticale, objet qui disparaît, étiquette qui glisse)
- Produit (pub) : zoom 100 % produit, logo vs original, orthographe lettre par lettre, prix/dates.

## F. Montage (ffmpeg)

- Coupes franches, micro-fondus audio 0,05 s à chaque coupe, fondu au noir final (0,4 s image, 0,6 s son).
- Couper les dérives de fin de plan.
- Même définition pour tous les plans ; upscale éventuel (AI Video Upscaler Pro sur Muapi, interface web) sur le montage final, en une passe.
- Encodage : `-c:v libx264 -preset veryfast -crf 18-20 -c:a aac -movflags +faststart`.
- Vérifier le montage sur une planche de vignettes (ordre, coupes, fondu).
- Pub sociale : pas de fondu au noir final, finir sur la clôture tenue (le fondu au noir reste pour l'éditorial).
- Habillage (textes, CTA, sous-titres) : rendre en PNG transparents depuis un gabarit HTML/CSS (Playwright) aux couleurs et polices de la charte, puis incruster avec ffmpeg. Sauvegarder gabarits et scripts dans les fichiers du projet : l'espace de travail est effacé entre deux sessions.
- **Alternative HyperFrames open source** (gratuit, dans l'espace de travail ; méthode et commandes dans le skill social-reel-video, étape 7). HyperFrames compose des pages HTML avec les plans vidéo et sort un MP4 : il pose aussi bien des textes fixes que des textes animés. Choisir selon ce qu'on veut :
  - textes fixes et CTA posés : PNG + ffmpeg (le plus simple) ou HyperFrames, au choix ;
  - copy animée (mots qui apparaissent au rythme du plan, texte qui glisse ou se révèle, compteur, prix barré qui s'anime, carton final animé) : HyperFrames ;
  - effet qui suit une personne filmée (titre derrière elle, effet qui suit la main) : connecteur HyperFrames by HeyGen, payant en crédits, seulement si l'effet le justifie.
  Les règles de lisibilité et de rythme (A4) s'appliquent de la même façon : une animation ne doit jamais raccourcir le temps de lecture d'un texte.
- Contrôle de structure du montage final : texte visible dès 0,0 s ; ≥ 1 coupe avant 3 s ; produit / marque avant 5 s ; aucun plan > 3 s hors clôture ; CTA lisible ≥ 2 s ; textes hors des zones d'interface 9:16 (≈ 15 % en haut, 25-35 % en bas) [Likely] ; son présent et calé sur les coupes.
- Mesure après diffusion : hook rate (lectures 3 s ÷ impressions ; Meta ≈ 25-30 % correct, 40 %+ excellent) et hold rate (ThruPlays ÷ lectures 3 s ; ≈ 40-50 % correct) [Likely, benchmarks tiers]. Hook rate faible → changer le hook seul ; hold rate faible → revoir le corps.

Exemple 3 plans :

```
ffmpeg -y -i p1.mp4 -i p2.mp4 -i p3.mp4 -filter_complex "[0:v]trim=0:5,setpts=PTS-STARTPTS,format=yuv420p[v0];[0:a]atrim=0:5,asetpts=PTS-STARTPTS,afade=t=out:st=4.95:d=0.05[a0];[1:v]trim=0:4.6,setpts=PTS-STARTPTS,format=yuv420p[v1];[1:a]atrim=0:4.6,asetpts=PTS-STARTPTS,afade=t=in:d=0.05,afade=t=out:st=4.55:d=0.05[a1];[2:v]trim=0:5,setpts=PTS-STARTPTS,fade=t=out:st=4.6:d=0.4,format=yuv420p[v2];[2:a]atrim=0:5,asetpts=PTS-STARTPTS,afade=t=in:d=0.05,afade=t=out:st=4.4:d=0.6[a2];[v0][a0][v1][a1][v2][a2]concat=n=3:v=1:a=1[v][a]" -map "[v]" -map "[a]" -c:v libx264 -preset veryfast -crf 20 -c:a aac -b:a 160k -movflags +faststart out.mp4
```

## G. Rangement Drive et suivi

- Dossier « Muapi - images de référence » / un sous-dossier par client. Demander l'accord de l'utilisateur avant de partager une référence par lien public.
- Nommage en minuscules, sans abréviations : `client_reference_portrait-personnage.jpg`, `client_plan1_image-depart_description.jpg`, `client_plan2_video_description.mp4`, `client_extrait-demo_3-plans_v4.mp4`.
- Ratés → corbeille (récupérable 30 jours) quand l'utilisateur demande le tri ; versions remplacées → corbeille au moment du remplacement.
- Limites du connecteur Drive : envoi ≤ ~4 Mo par fichier en pratique (au-delà, l'utilisateur dépose lui-même, donner le nom exact) ; ne peut ni renommer ni supprimer les fichiers uploadés par l'utilisateur (donner les noms à appliquer).
- Livrables client (montages) : sur Drive mais **non partagés** ; l'utilisateur décide de l'envoi.
- Si le projet a déjà une nomenclature ou une structure Drive, la suivre plutôt que celle-ci.
- Après livraison ou publication : ne garder que les versions finales ; supprimer brouillons et variantes déposés par Claude ; ne jamais supprimer un fichier de l'utilisateur ou du client sans demander. Mettre à jour l'outil de suivi éditorial du projet s'il existe.

## H. Livraison

- Échantillon / proof shot : message dans la langue du client présentant l'extrait comme exemple brut (son, étalonnage, définition non finalisés), pas forcément le rendu du test payé ; proposer le test payé et demander format + durée avant d'envoyer périmètre et prix.
- Joindre le MP4 directement dans la messagerie du client plutôt qu'un lien.
- Donner le coût de production réel comme base de chiffrage.

## Journal des évolutions

- v1 — 2026-12-02 — Acquis : vérification des références avant/après, CDN Muapi plutôt que Drive, limites MCP (1 image, Magi sans image), structure de prompt vidéo avec TEMPERATURE et AUDIO, parades buée / cravate / yeux / sourire / musique / taches, QC par planche + contraste + spectrogramme.
- v2 — 2026-12-11 — Structure, hook et rythme passent avant la qualité des plans (A2-A5) ; plans ≤ 3 s et durée générée au plus juste ; Magi 2 sort souvent en 16:9 ; contrôler les artefacts de chaque rush (ligne noire verticale) ; remplacement d'étiquette par homographie fragile dès qu'un objet passe devant → préférer un rush propre.
- v3 — 2026-12-12 — Timings de lecture (hook ≈ 2 s, plans texte ≥ 1,6 s, fin ≈ 3,5 s, Reel ≈ 10-11 s), texte prolongé d'un plan à l'autre avec seule la chute ajoutée, ne pas couper avant l'aboutissement d'une action. Magi 2 en 9:16 via l'interface web uniquement.
- v4 — 2026-12-12 — Articulation avec hooks-et-formats-ads (source unique du fond, A3 réduit aux renvois) et social-reel-video ; règles du projet prioritaires ; sous-titres obligatoires ; habillage HTML/CSS ; musique choisie dans l'outil pour l'organique ; nettoyage Drive et suivi éditorial.
- v5 — 2026-12-13 — Vocabulaire de 34 plans caméra (B.9), issu de la veille.
- v6 — 2026-12-15 — Vocabulaire de 34 styles de lumière (B.10), issu de la veille (@rourke). Styles non encore testés sur Muapi : noter ceux qui rendent bien.
- (À compléter après chaque projet : nouveaux pièges, modèles testés, ce qui a marché.)

## Amélioration continue

Ce skill évolue à chaque utilisation.
- En fin de projet, relever ce qui a fait perdre du temps, de l'argent ou des générations, les corrections demandées par l'utilisateur qui reviennent, les réglages et modèles qui ont bien marché, et les nouveaux enseignements de la veille.
- S'il y en a un qui vaut pour les prochains projets (pas un détail propre à un seul client), proposer la mise à jour de ce skill : lire son texte actuel, puis proposer les modifications précises (outil propose_skills, sous forme d'edits), en ajoutant une entrée datée au Journal des évolutions. Ne rien proposer s'il n'y a rien de nouveau.
- Les règles propres à un client (charte, ton, interdits) vont dans le contexte de ce client, pas dans ce skill.
