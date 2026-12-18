---
name: "packshot-to-4k-creative"
description: "Transformer un ou plusieurs packshots produit en créa publicitaire finale 4K (9:16 par défaut) prête à poster : concepts visuels originaux, scène Muapi, test de fidélité produit, incrustation du vrai packshot seulement si nécessaire, texte au montage, contrôle et Drive."
---

# Du packshot à la créa finale 4K

Version 1 (2026-12-02), issue de la série de 9 statiques produit. À améliorer après chaque utilisation (section « Journal »).

Principe : **l'IA fait la scène et le produit ; le vrai packshot n'est incrusté que si c'est indispensable.** Si le produit généré par Muapi est fidèle (forme, couleurs, logo, textes lisibles justes), on le garde tel quel. L'incrustation (étape 5) ne sert que si le test de fidélité (étape 4 bis) échoue, en pratique surtout sur les étiquettes chargées de petits textes. Dans tous les cas, aucune créa finale ne contient de lettre inventée. Le texte publicitaire, lui, est toujours posé au montage (étape 7).

```
1 Cadrage + concept visuel → 2 Références vérifiées (+ upscale si incrustation probable) → 3 Prompt de scène (sans texte)
→ 4 Génération 4K (interface web Muapi via Chrome) → 4 bis Test de fidélité → 5 Incrustation du vrai packshot (seulement si le test échoue)
→ 6 Retouches locales → 7 Texte au montage (gabarit HTML) → 8 Contrôle → 9 Export + Drive
```

Ce skill est une base : les règles établies dans chaque projet (mémoire du projet, charte, ton, interdits, CTA, nommage et rangement Drive) priment toujours sur lui. Lire la mémoire du projet avant toute question.

Le fond de la créa (hook, ligne de preuve, structure, format, CTA, garde-fous) vient de hooks-et-formats-ads, lecture obligatoire avant l'étape 1 : squelette « statique » (section 2 bis), formats d'ads statiques (section 3), garde-fous (section 5). Ce skill-ci gère la production.

Échanges en français, prompts en anglais (un bloc de code chacun), copy dans la langue du marché. Ne jamais transférer typo, palette ou casting d'une marque à une autre.

## Règles non négociables

1. Montrer le prompt avant toute génération payante, sauf « go » explicite (un « go » global sur une série vaut pour toute la série).
2. Vérifier chaque référence avant génération, et le résultat après (`muapi_predict_result` : `images_list`, `resolution`, `aspect_ratio`, `outputs`).
3. Annoncer le coût par étape et le cumul. Repères décembre 2026 : nano-banana-2-edit 1k 0,06 $, 2k 0,09 $, 4k 0,12 $ ; `muapi_enhance_upscale` 0,02 $. Revérifier dans l'interface si le prix compte.
4. Une correction à la fois ; après 2 échecs sur le même défaut, changer de méthode.
5. Ne rien déclarer prêt avant la checklist (étape 8). Annoncer les défauts restants en première ligne.
6. Supprimer du Drive uniquement ce que l'utilisateur demande (par défaut : seulement les fichiers avec erreurs, jamais les bases de travail).

## 1. Cadrage

- Placement et format final. Par défaut : 9:16, 2160 × 3840 px (4K UHD vertical). Feed 4:5 si demandé (1080 × 1350, ou 2160 × 2700 en 4K).
- Zones de sécurité 9:16 (Stories/Reels) : titre entre 11 et 30 % de la hauteur ; produit entre 32 et 78 % ; bas (20 %) calme, sans texte important.
- Pour chaque créa : produit(s), concept et format (choisis dans hooks-et-formats-ads, section 3, en variant les familles sur une série), hook (6 mots max, écrit selon sa section 1), ligne de preuve (avis, chiffre, bénéfice autorisé), éléments graphiques éventuels (carte d'avis, checklist, étiquettes). Toujours plusieurs variantes, jamais une seule créa.
- Preuves : uniquement des chiffres et avis réels relevés à la source (orthographe d'origine). Ne pas inventer de nom de client.

## 1 bis. Concepts visuels originaux et bold

Quand l'utilisateur demande des créas produit originales, bold, qui sortent de l'ordinaire, ne pas partir sur le plan frontal classique par défaut. Proposer d'abord 3 ou 4 concepts de ce catalogue adaptés au produit, avec pour chacun une ligne de pitch et le risque de fidélité, puis écrire les prompts du ou des concepts retenus. Mélanger si possible un concept compatible avec l'incrustation et un concept plus audacieux.

Risque de fidélité : **faible** = produit vu de face, incrustation possible si besoin ; **élevé** = angle ou déformation qui rend l'incrustation impossible, donc à réserver aux produits reconnaissables par leur forme, leur matière ou un gros logo, sans petits textes importants.

| Concept | Principe | Idéal pour | Risque |
|---|---|---|---|
| Objectif collé au produit (source : @ohneis652) | Objectif presque collé : une partie (arête, logo, coin) devient énorme, le reste fuit vers l'arrière-plan | Objets à forme forte : bagage, coque, porte-clés, bouchon, flacon sculpté | Élevé |
| Jeu d'échelle | Produit géant dans un paysage ou une ville, ou personnages miniatures autour du produit | Produits iconiques, lancements | Élevé si géant en perspective, faible si vu de face |
| Lévitation et ingrédients | Produit en suspension, ingrédients ou composants figés en l'air autour | Compléments, cosmétique, food | Faible si produit droit et de face |
| Splash figé | Liquide ou poudre figé à haute vitesse autour ou sur le produit | Boissons, poudres, soins | Faible à moyen (éclaboussures devant l'étiquette) |
| Monochrome total | Décor, accessoires et lumière dans la couleur du produit | Packagings colorés | Faible |
| Flash dur éditorial | Flash direct, ombres nettes, look magazine de mode | Lifestyle, mode, accessoires | Faible |
| Ombres graphiques | Lumière dure à travers un motif (feuillage, store, grille) projetée sur le produit et le décor | Produits premium, bien-être | Faible à moyen (ombres sur l'étiquette) |
| Contre-plongée héroïque | Caméra au sol, produit monumental sur fond de ciel | Produits de performance, outdoor | Élevé |
| Contexte inattendu | Produit dans un lieu surprenant mais lié au bénéfice (ex. shaker au sommet d'un col) | Ads de rupture, pattern interrupt | Faible si de face |
| Vue de dessus « knolling » | Produit et accessoires alignés au cordeau, vus du dessus | Kits, routines, packs | Faible (objet à plat, voir 5.3) |

Sauf la ligne sourcée, ces concepts sont des pistes à tester, pas des recettes validées : noter dans le Journal ceux qui ont marché, et ajouter ici les nouveaux concepts repérés en veille.

Pour décliner un concept sous un autre angle, piocher dans le vocabulaire de plans du skill ai-video-muapi (section B, point 9) : macro, worm's-eye view, foreground occlusion, prism reflection, inside-the-fridge… Chaque angle non frontal augmente le risque de fidélité : appliquer le test 4 bis.

Pour la lumière, piocher dans le vocabulaire de lumière du même skill (section B, point 10) et nommer le style dans la ligne BACKGROUND AND LIGHT : low key ou rim light pour un rendu premium, high key pour le bien-être, golden hour pour le lifestyle, neon ou teal and orange pour un rendu nocturne. Un même concept change complètement d'ambiance selon la lumière : proposer deux lumières pour un concept retenu plutôt que deux concepts tièdes. Les ombres projetées (store, feuillage) et les lumières colorées sur l'étiquette compliquent le test 4 bis.

**Détail du concept « objectif collé au produit »** : un seul prompt de base pour toute une série, en partant d'un packshot net sur fond uni. Seule la ligne qui désigne la partie au plus près de l'objectif change d'une créa à l'autre. Aller plus près que ce qui semble raisonnable : l'avant doit paraître presque trop grand. Selon l'auteur, GPT Image 2.6 donne l'effet le plus fort et Nano Banana Pro un rendu plus doux : vérifier ce que Muapi propose et le prix (search_models) avant de commencer.
```
Use the reference image only for the product: <produit>. Keep its exact shape, materials, colors and logo. Create a new photorealistic vertical 9:16 advertising image.

CAMERA: extreme close-up, the lens almost touching the product, wide-angle macro look with strong perspective. The <partie héros : edge / logo / corner> is closest to the lens and appears huge in the foreground; the rest of the product recedes quickly into the background. Get closer than feels right: the front should look almost too big.

PRODUCT FIDELITY (match the reference exactly, invent nothing): <description>.

BACKGROUND AND LIGHT: <fond simple, lumière, reflets>.

COMPOSITION: vertical 9:16, keep <zone> calm for a headline added later.

EXCLUSIONS: no text anywhere except the product's own markings, no captions, no hands, no extra logos, no second product, no watermark.
```

## 2. Références

1. Déposer les packshots dans Drive « Muapi - images de référence / <client> » (dossier à créer s'il n'existe pas). Muapi a besoin d'une image accessible par lien : demander l'accord de l'utilisateur avant de partager un fichier ou un dossier par lien public.
2. **URL publique directe** d'un fichier Drive : `https://lh3.googleusercontent.com/d/<FILE_ID>` (Muapi la lit ; les liens `drive.google.com/file/...` ne sont pas des images).
3. **Vérifier dans Chrome** (l'espace de travail n'accède pas à Drive ni aux sites de marque ; il accède à `cdn.muapi.ai`) :
```js
window.__r='pending'; fetch('https://lh3.googleusercontent.com/d/<ID>',{credentials:'omit'})
 .then(r=>r.blob().then(b=>window.__r=r.status+' '+b.type+' '+b.size));
// puis lire window.__r : attendre 200 image/...
```
4. **Upscale pour l'incrustation** : `muapi_enhance_upscale(image_url=<lh3 URL>)` → ×4 (ex. 800 px → 3200 px), télécharger depuis `cdn.muapi.ai` avec curl. Contrôler les petites mentions à 100 % : l'upscaler peut inventer des lettres. Les zones fautives sont remplacées par l'original agrandi en Lanczos (flou mais juste), avec un masque adouci.
5. Choisir pour chaque produit la vue la plus frontale et la plus lisible. Si plusieurs versions de packaging existent, faire trancher l'utilisateur une fois, puis s'y tenir.

## 3. Prompt de scène

Le modèle fait la scène et le produit. Décider dès le prompt si l'incrustation est probable (étiquette dense en petits textes) ou non : cela décide de l'angle de caméra.

- **Aucun texte** hors étiquettes produit : réserver explicitement les zones titre et bas.
- **Si l'incrustation est probable** : caméra frontale, à hauteur du produit, étiquette face caméra et non déformée, c'est ce qui rend l'incrustation possible. Éviter les plongées fortes sur un produit à étiquette (sauf objet posé à plat, voir 5.3).
- **Si le produit a peu de petits textes** : l'angle est libre, c'est ce qui permet les concepts de la section 1 bis. Le bloc PRODUCT FIDELITY devient alors décisif, puisque le produit généré sera probablement gardé tel quel.
- Taille du produit en % de la largeur de l'image (ex. « jar width about 30 percent of the frame width »).
- Bloc PRODUCT FIDELITY détaillé (forme, couleurs, couvercle, disposition des textes), même si l'étiquette sera remplacée : silhouette et proportions doivent coller au vrai produit.
- EXCLUSIONS : no text / captions, no extra logos (y compris sur les accessoires : pochette, sac, serviette, mug), no hands, no second product, no watermark.

Squelette :
```
Use the reference image only for the product: <produit et ce qu'on ignore>. Create a new photorealistic vertical 9:16 advertising image.

CAMERA: eye level with the product, straight-on front view, <focale> lens look, label perfectly frontal and undistorted, background softly out of focus.

SCENE: <décor, position du produit, taille en % de largeur, accessoires frame left / frame right>.

PRODUCT FIDELITY (match the reference exactly, invent nothing): <description>.

COMPOSITION: vertical 9:16. Keep the top 30 percent of the frame empty and calm for a headline added later. The main subjects occupy the band between 32 and 78 percent of the frame height. Keep the bottom 20 percent calm.

LIGHT: <direction, qualité, ombres de contact>.

EXCLUSIONS: no text anywhere except the product labels, no captions, no people, no hands, no extra logos, no other brand, no watermark.
```
Plusieurs produits : préfixe `REFERENCE IMAGE ROLES: IMAGE 1 = …, IMAGE 2 = …` (3 produits max par génération).

## 4. Génération 4K (interface web Muapi via Chrome)

L'outil MCP `muapi_image_edit` n'expose ni la résolution ni plusieurs références : la 4K passe par `https://muapi.ai/playground/nano-banana-2-edit` (compte de l'utilisateur connecté). Charger le skill chrome-browser avant.

1. Mode « Form ». Retirer l'image d'exemple (bouton poubelle de la ligne), cliquer le champ « Image URLs », taper l'URL lh3, Entrée. Répéter pour chaque référence (jusqu'à 14), dans l'ordre du prompt.
2. Prompt : injecter via le setter natif (la frappe est trop lente) :
```js
const t=[...document.querySelectorAll('textarea')].find(x=>x.placeholder&&x.placeholder.includes('prompt'));
Object.getOwnPropertyDescriptor(HTMLTextAreaElement.prototype,'value').set.call(t, PROMPT);
t.dispatchEvent(new Event('input',{bubbles:true}));
```
3. Aspect Ratio → 9:16 ; Resolution → 4k ; le bouton doit afficher « Generate ($0.12) ». Ces réglages restent en place d'une génération à l'autre dans la même page.
4. Vérifier avant de cliquer : vignettes chargées (`img[alt="Reference Image"]` avec `naturalWidth > 0`), longueur du prompt, ratio, résolution.
5. Générer, attendre (≈ 50-70 s), puis lire l'image de sortie : `img` dont la source contient `outputs` → nom `<request_id>_<hash>.jpg`. Contrôler avec `muapi_predict_result(<request_id>)`.
6. Une génération à la fois dans la page ; faire le test de fidélité (4 bis) de la précédente, et si besoin son incrustation, pendant l'attente. Garder les prompts de la série dans `window.__P` pour les injecter rapidement.

Sortie 9:16 4K : 3072 × 5504 px. Télécharger : `curl -sS -o <nom>_scene.jpg https://cdn.muapi.ai/outputs/generated/<fichier>`.

## 4 bis. Test de fidélité produit (décide de l'incrustation)

Après chaque génération, zoomer à 100 % sur le produit généré et le comparer au packshot :
- forme, proportions, couleurs et matières identiques ;
- logo identique ;
- chaque texte lisible juste, lettre par lettre ;
- aucune fausse lettre ou faux mot reconnaissable, même en petit.

**Test réussi** : garder le produit généré, passer directement à l'étape 6. Le dire à l'utilisateur en montrant le zoom.
**Test échoué** : selon le défaut, soit relancer une fois avec un bloc PRODUCT FIDELITY renforcé (défaut de forme, de couleur ou de logo), soit passer à l'incrustation (étape 5) si le produit est vu de face. Après 2 échecs sur le même défaut, changer de méthode (règle 4). Si l'angle rend l'incrustation impossible et que le produit reste faux, changer d'angle ou de concept plutôt que de corriger à la main.

Repère : un produit à forme forte et texte réduit (gros logo, nom de marque seul) passe souvent le test ; une étiquette dense en petites mentions (valeurs nutritionnelles, ingrédients, mentions légales) l'échoue presque toujours.

## 5. Incrustation du vrai packshot (seulement si le test 4 bis échoue)

Outils (espace de travail) : Python, Pillow, OpenCV, scipy, rembg (`pip install --break-system-packages rembg onnxruntime`, modèle `isnet-general-use`). Scripts complets en annexe.

**Mesurer avant de coller** :
- Zooms quadrillés des coins (`grid.py`) : on lit les bords au pixel près.
- Bocal / pot à étiquette : bords gauche et droit sur la bande sombre au-dessus de l'étiquette (`np.where(row<90)`), puis `measure_arc.py` pour ajuster les arcs haut et bas. Écarter les points accrochés par du texte (erreur > 10 px).

**Choisir la méthode selon le produit** :
1. **Objet plat de face** (sachet, boîte, flacon plat) : `composite_persp.py` — quadrilatère du produit sur le packshot → quadrilatère mesuré dans la scène, masque rembg ∩ polygone, ajustement de luminosité ±10 %.
2. **Étiquette sur cylindre** (pot, bouteille) : `label_arc.py` — l'étiquette plate est courbée selon les arcs mesurés (le haut et le bas descendent au centre quand la caméra est un peu au-dessus), l'ombrage de la scène est reporté sur l'étiquette.
3. **Objet posé à plat ou incliné** (stick, sachet couché) : `composite_persp.py` avec `NO_REMBG=1` et des quadrilatères rentrés de quelques % vers l'intérieur, pour ne rien emporter du fond du packshot.

**Objets devant le produit** (bonbons, gélules, fruits) :
- Nettoyer d'abord le packshot de ses propres accessoires qui chevauchent le produit (masque couleur + `cv2.inpaint`).
- Garder les objets générés devant : masque couleur avec `keep_pink=1` et `PINK_T` / `PINK_Y` / `PINK_X` / `PINK_O` (seuil, zone, ouverture), refermé et rempli pour des formes pleines, ou rectangle de conservation adouci (`keep`).
- Vérifier à 100 % : pas de doublon d'étiquette (ex. pilule de couleur générée qui dépasse sous la vraie), pas d'objet coupé net.

Rappel : cette étape ne s'applique que si le test de fidélité (4 bis) a échoué. Si le produit généré est fidèle, on le garde ; signaler tout de même à l'utilisateur tout écart d'icône ou de détail.

## 6. Retouches locales

- Logo ou monogramme parasite sur un accessoire : `cv2.inpaint` sur une petite zone (TELEA, rayon 6).
- Bord ou ligne fantôme au raccord : élargir légèrement la zone ou adoucir le masque, une correction à la fois.

## 7. Texte au montage

Gabarit HTML/CSS rendu par Chrome (Playwright, `executable_path='/usr/bin/google-chrome'`). Une seule famille typo et un seul style par campagne ; seule la copy change.

- Polices : fichiers de la marque si l'utilisateur les fournit. Sinon, relever les polices du site via Chrome (`getComputedStyle`, `document.fonts`) et prendre l'équivalent gratuit le plus proche (`npm i @fontsource/<police>`, fichiers `.woff2` dans `files/`). Le dire explicitement.
- Hook : serif ou police d'affichage de la marque, italique possible pour la chute (`<em>`), saut de ligne manuel `<br>` si la coupure est mauvaise.
- Ligne de preuve : sans-serif en capitales espacées ; préfixe `!` pour garder les minuscules quand des unités comptent (« 10g », « 5g »).
- Éléments additionnels via un fichier HTML injecté (`__EXTRA__`) : carte d'avis (`.card`), checklist (`.checks`), étiquettes sous produits (`.lab`, `white-space:nowrap`), toujours sur une zone calme et lisible.
- Couleur du texte : sombre sur fond clair ; vérifier le contraste sur la vraie zone (bokeh, textures).

Commande : `python3 render.py plate.jpg out.png 9x16_4k '<hook html>' '<preuve>' 12% '' extra.html`

## 8. Contrôle avant livraison

- [ ] Référence(s) transmise(s) (`predict_result`), résolution 4k, ratio 9:16
- [ ] Produit (généré ou incrusté selon le test 4 bis) : zoom 100 % sur tout le produit, forme et couleurs fidèles, logo identique au packshot, chaque texte lisible juste lettre par lettre, aucune lettre inventée visible
- [ ] Raccords : aucun bord, aucune double étiquette, objets de premier plan entiers
- [ ] Accessoires sans logo ni marque
- [ ] Texte : orthographe, chiffres identiques à la source, coupures de ligne, zone de sécurité respectée (en 9:16 : rien d'important dans les 14 % du haut, les 35 % du bas ni les 6 % de chaque bord, repères Meta pour les Reels et Stories), lisible sur mobile (aperçu 540 px de large)
- [ ] Cohérence de série : même kit typo, même position de titre, univers lumineux cohérent (planche contact de toute la série)
- [ ] Promesses conformes au projet (pas de perte de poids, pas d'avant/après corporel, preuves réelles)

## 9. Export et rangement

- Finale : JPEG qualité 93, 2160 × 3840 (≈ 1 Mo). Scène brute : JPEG qualité 88 (< 3 Mo, limite du connecteur Drive).
- Nommage : `<client>_<code>_9x16_4k.jpg` et `<client>_<code>_9x16_4k_scene.jpg`.
- Dépôt dans le sous-dossier Drive du client (`create_file` avec référence de fichier). Quand le test 4 bis a échoué, la scène brute contient des mentions fausses : c'est une base de travail, à ne jamais présenter comme visuel produit.
- Envoyer à l'utilisateur une planche contact de la série ; mettre à jour la fiche projet (tableau des finales avec liens).

## Annexe : scripts

`grid.py` — zooms quadrillés :
```python
import sys
from PIL import Image, ImageDraw
im=Image.open(sys.argv[1]).convert('RGB'); out=sys.argv[2]
pts=[tuple(int(v) for v in p.split(',')) for p in sys.argv[3:]]; tiles=[]
for cx,cy in pts:
    r=60;z=3;box=(cx-r,cy-r,cx+r,cy+r); c=im.crop(box).resize((2*r*z,2*r*z),Image.NEAREST); d=ImageDraw.Draw(c)
    for v in range(box[0]-box[0]%10,box[2],10): X=(v-box[0])*z; d.line([(X,0),(X,c.height)],fill=(255,0,0) if v%50==0 else (0,160,255))
    for v in range(box[1]-box[1]%10,box[3],10): Y=(v-box[1])*z; d.line([(0,Y),(c.width,Y)],fill=(255,0,0) if v%50==0 else (0,160,255))
    d.text((4,4),f'{cx},{cy}',fill=(0,0,0)); tiles.append(c)
s=Image.new('RGB',(len(tiles)*370,360),'white')
for i,t in enumerate(tiles): s.paste(t,(i*370,0))
s.save(out)
```

`measure_arc.py` — arcs d'étiquette sur un pot (`img x0 x1 y_haut y_bas [fenêtre]` → `x0,x1 t0,st b0,sb`) :
```python
import sys, numpy as np
from PIL import Image
from scipy.ndimage import uniform_filter1d
f=sys.argv[1]; x0,x1,yt,yb=[int(v) for v in sys.argv[2:6]]; win=int(sys.argv[6]) if len(sys.argv)>6 else 120
a=uniform_filter1d(np.array(Image.open(f).convert('L')).astype(float),9,axis=1)
xs=np.linspace(x0+0.06*(x1-x0),x1-0.06*(x1-x0),15).astype(int); T=[];B=[]
for x in xs:
    c=a[:,x]; g=np.diff(c[yt-win:yt+win]); i=np.argmax(g); T.append((x,yt-win+i,g[i]))
    g=np.diff(c[yb-win:yb+win]); i=np.argmin(g); B.append((x,yb-win+i,g[i]))
cx=(x0+x1)/2; hw=(x1-x0)/2
def fit(P):
    P=np.array([(x,y) for x,y,gr in P if abs(gr)>8]); F=1-((P[:,0]-cx)/hw)**2
    A=np.vstack([np.ones_like(F),F]).T; c=np.linalg.lstsq(A,P[:,1],rcond=None)[0]; return c,np.abs(A@c-P[:,1]).max()
(t0,st),et=fit(T); (b0,sb),eb=fit(B)
print(f'{x0},{x1} {t0:.0f},{st:.0f} {b0:.0f},{sb:.0f}   maxerr top {et:.0f} bot {eb:.0f}')
print('T',[(int(x),int(y)) for x,y,_ in T]); print('B',[(int(x),int(y)) for x,y,_ in B])
```

`label_arc.py` — étiquette courbée sur cylindre (`scene ref ref_box x0,x1 t0,st b0,sb out [lissage]`) :
```python
import sys, numpy as np
from PIL import Image
from scipy.ndimage import gaussian_filter, median_filter, map_coordinates
scene,ref,rb,xs,ts,bs,out=sys.argv[1:8]; sm=int(sys.argv[8]) if len(sys.argv)>8 else 80
rb=[int(v) for v in rb.split(',')]; x0,x1=[int(v) for v in xs.split(',')]
t0,st=[float(v) for v in ts.split(',')]; b0,sb=[float(v) for v in bs.split(',')]
S=np.array(Image.open(scene).convert('RGB')).astype(float); R=np.array(Image.open(ref).convert('RGB').crop(rb)).astype(float)
W=x1-x0; cx=(x0+x1)/2; hw=W/2; ytop=int(t0); ybot=int(b0+sb)+2
f=1-((np.arange(x0,x1)-cx)/hw)**2; top=t0+st*f; bot=b0+sb*f
gy,gx=np.mgrid[ytop:ybot,x0:x1].astype(float); v=(gy-top[None,:])/(bot-top)[None,:]
rx=(gx-x0)/W*(R.shape[1]-1); ry=v*(R.shape[0]-1)
lab=np.stack([map_coordinates(R[...,c],[ry,rx],order=1,mode='nearest') for c in range(3)],-1)
inside=(v>=0)&(v<=1); gen=S[ytop:ybot,x0:x1]
def field(a,m):
    a=median_filter(a,size=(15,15,1)); w=gaussian_filter(m.astype(float),sm)+1e-6
    return np.stack([gaussian_filter(a[...,c]*m,sm)/w for c in range(3)],-1)
res=np.clip(lab*field(gen,inside)/np.maximum(field(lab,inside),1),0,255)
d=np.minimum.reduce([v*(bot-top)[None,:],(1-v)*(bot-top)[None,:],gx-x0,x1-1-gx])
al=np.clip(d/2.0,0,1)[...,None]*inside[...,None]
S[ytop:ybot,x0:x1]=res*al+gen*(1-al); Image.fromarray(S.astype('uint8')).save(out,quality=95)
```

`composite_persp.py` — produit plat en perspective (`scene ref quad_ref quad_scene out [keep_color 0/1] [keep_rect]`, quads = 8 entiers dans l'ordre haut-gauche, haut-droit, bas-droit, bas-gauche ; env : `NO_REMBG`, `REF_EX`, `PINK_T`, `PINK_Y`, `PINK_X`, `PINK_O`) :
```python
import sys, os, numpy as np, cv2
from scipy.ndimage import binary_fill_holes
from PIL import Image
from rembg import remove, new_session
scene,ref,rq,gq,out=sys.argv[1:6]; keep_col=len(sys.argv)>6 and sys.argv[6]=='1'; keep=sys.argv[7] if len(sys.argv)>7 else ''
rq=np.array([int(v) for v in rq.split(',')],np.float32).reshape(4,2); gq=np.array([int(v) for v in gq.split(',')],np.float32).reshape(4,2)
S=cv2.imread(scene); R=cv2.imread(ref)
small=Image.open(ref).convert('RGB'); sc=1000/max(small.size); sm=small.resize((int(small.size[0]*sc),int(small.size[1]*sc)))
a=np.ones(sm.size[::-1],bool) if os.environ.get('NO_REMBG') else np.array(remove(sm,session=new_session('isnet-general-use')).split()[3])>30
a=cv2.resize(a.astype(np.uint8),(R.shape[1],R.shape[0]),interpolation=cv2.INTER_NEAREST)>0
poly=np.zeros(R.shape[:2],np.uint8); cv2.fillPoly(poly,[rq.astype(np.int32)],1); m=binary_fill_holes(a)&(poly>0)
if os.environ.get('REF_EX'):
    e=[int(v) for v in os.environ['REF_EX'].split(',')]; m[e[1]:e[3],e[0]:e[2]]=False
H=cv2.getPerspectiveTransform(rq,gq)
warped=cv2.warpPerspective(R,H,(S.shape[1],S.shape[0]),flags=cv2.INTER_LANCZOS4)
wm=cv2.warpPerspective((m*255).astype(np.uint8),H,(S.shape[1],S.shape[0]))
wm=cv2.GaussianBlur(cv2.erode(wm,np.ones((5,5),np.uint8)),(0,0),2.0).astype(float)/255
if keep:
    k=np.zeros(S.shape[:2],np.float32); x0,y0,x1,y1=[int(v) for v in keep.split(',')]; k[y0:y1,x0:x1]=1; wm*=1-cv2.GaussianBlur(k,(0,0),12)
if keep_col:  # garder les objets roses générés devant le produit (adapter le test couleur)
    b,g,r=[S[...,i].astype(int) for i in range(3)]; p=((r-g)>int(os.environ.get('PINK_T','45')))&(r>150)
    p[:int(os.environ.get('PINK_Y','0')),:]=False; p[:,:int(os.environ.get('PINK_X','0'))]=False
    p=cv2.morphologyEx(p.astype(np.uint8),cv2.MORPH_OPEN,np.ones((int(os.environ.get('PINK_O','1')),)*2,np.uint8))
    p=binary_fill_holes(cv2.morphologyEx(p,cv2.MORPH_CLOSE,np.ones((41,41),np.uint8))).astype(np.uint8)
    wm*=1-cv2.GaussianBlur(cv2.dilate(p,np.ones((15,15),np.uint8)).astype(float),(0,0),3)
ins=wm>0.9
if ins.sum()>1000:
    gain=np.clip((S[ins].astype(float).mean(0)+1)/(warped[ins].astype(float).mean(0)+1),0.9,1.1); warped=np.clip(warped*gain,0,255)
cv2.imwrite(out,(S*(1-wm[...,None])+warped*wm[...,None]).astype(np.uint8),[cv2.IMWRITE_JPEG_QUALITY,95])
```

`template.html` — gabarit (remplacer polices et couleurs par celles du projet) :
```html
<!DOCTYPE html><html><head><meta charset="utf-8"><style>
@font-face{font-family:"Display";src:url(DISPLAY-regular.woff2);font-style:normal}
@font-face{font-family:"Display";src:url(DISPLAY-italic.woff2);font-style:italic}
@font-face{font-family:"Sans";src:url(SANS-500.woff2);font-weight:500}
html,body{margin:0;padding:0}
#c{position:relative;width:var(--w);height:var(--h);overflow:hidden;--ink:#3a2a1f;--accent:#b8893a}
#bg{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;object-position:var(--pos,50% 50%)}
#copy{position:absolute;left:0;right:0;top:var(--top,12%);text-align:center;color:var(--ink)}
h1{font-family:"Display";font-weight:400;font-size:var(--hs);line-height:1.0;letter-spacing:-0.01em;margin:0 auto;max-width:84%}
h1 em{font-style:italic}
p{font-family:"Sans";font-weight:500;font-size:var(--ps);letter-spacing:0.18em;text-transform:uppercase;margin:calc(var(--h)*0.018) 0 0}
.card{position:absolute;background:rgba(255,252,246,.94);border-radius:calc(var(--w)*0.022);padding:calc(var(--w)*0.038);box-shadow:0 8px 30px rgba(0,0,0,.10);color:var(--ink);text-align:left}
.stars{font-family:"Sans";font-size:calc(var(--w)*0.03);letter-spacing:.12em;color:var(--accent)}
.quote{font-family:"Display";font-size:calc(var(--w)*0.046);line-height:1.12;margin:.35em 0 .5em}
.who{font-family:"Sans";font-weight:500;font-size:calc(var(--w)*0.021);letter-spacing:.16em;text-transform:uppercase;opacity:.75}
.checks{position:absolute;left:0;right:0;font-family:"Sans";font-weight:500;color:var(--ink);font-size:calc(var(--w)*0.03);text-align:center;line-height:1.75}
.checks i{font-style:normal;color:var(--accent);margin-right:.35em}
</style></head><body><div id="c"><img id="bg" src="__BG__"><div id="copy"><h1>__HOOK__</h1><p>__PROOF__</p></div>__EXTRA__</div></body></html>
```

`render.py` — rendu (`plate out ratio hook preuve [top%] [bg-position] [extra.html]`, ratio : `4x5`, `9x16`, `9x16_4k`) :
```python
import sys, pathlib, html
from playwright.sync_api import sync_playwright
plate,out,ratio,hook,proof=sys.argv[1:6]
top=sys.argv[6] if len(sys.argv)>6 and sys.argv[6] else None; pos=sys.argv[7] if len(sys.argv)>7 and sys.argv[7] else None
extra=pathlib.Path(sys.argv[8]).read_text() if len(sys.argv)>8 else ''
W,H={'4x5':(1080,1350),'9x16':(1080,1920),'9x16_4k':(2160,3840)}[ratio]
kit=pathlib.Path(__file__).parent.resolve(); t=(kit/'template.html').read_text()
p_html='<p style="text-transform:none;letter-spacing:.06em">'+html.escape(proof[1:]) if proof.startswith('!') else '<p>'+html.escape(proof)
t=t.replace('__BG__',pathlib.Path(plate).resolve().as_uri()).replace('__HOOK__',hook).replace('<p>__PROOF__',p_html).replace('__EXTRA__',extra)
style=f"--w:{W}px;--h:{H}px;--hs:{round(H*0.068) if ratio=='4x5' else round(W*0.082)}px;--ps:{round(W*0.024)}px;"
if top: style+=f'--top:{top};'
if pos: style+=f'--pos:{pos};'
t=t.replace('<div id="c">',f'<div id="c" style="{style}">'); tmp=kit/'_page.html'; tmp.write_text(t)
with sync_playwright() as p:
    b=p.chromium.launch(executable_path='/usr/bin/google-chrome',args=['--allow-file-access-from-files'])
    pg=b.new_page(viewport={'width':W,'height':H}); pg.goto(tmp.as_uri()); pg.wait_for_timeout(400)
    pg.evaluate('document.fonts.ready'); pg.locator('#c').screenshot(path=out); b.close()
```

## Journal des évolutions

- v1 — 2026-12-02 — Série de 9 statiques 9:16 4K : pot à étiquette, sachet, stick. Acquis : scène 4K via interface web (MCP limité à 1k et 1 référence), URL `lh3.googleusercontent.com/d/<ID>` vérifiée dans Chrome, upscale Muapi des packshots avant incrustation, étiquettes courbées sur cylindre, objets de premier plan conservés par masque couleur, texte au gabarit HTML. Petites mentions générées fausses dans presque toutes les scènes brutes, d'où l'incrustation systématique.
- v1.1 — 2026-12-12 — Articulation avec hooks-et-formats-ads (source unique du fond) et priorité des règles du projet.
- v1.2 — 2026-12-12 — Incrustation conditionnée au test de fidélité (4 bis) : le produit généré est gardé s'il est fidèle. Catalogue de concepts visuels originaux et bold (1 bis), dont « objectif collé au produit » (veille @ohneis652).
- v1.3 — 2026-12-15 — Renvoi au vocabulaire de 34 styles de lumière (ai-video-muapi B.10, veille @rourke) pour décliner les concepts.
- (À compléter après chaque projet : nouveaux types de produits, pièges, réglages.)

## Amélioration continue

Ce skill évolue à chaque utilisation.
- En fin de projet, relever ce qui a fait perdre du temps, de l'argent ou des générations, les corrections demandées par l'utilisateur qui reviennent, les réglages qui ont bien marché (scènes, incrustation, texte), et les nouveaux enseignements de la veille.
- S'il y en a un qui vaut pour les prochains projets (pas un détail propre à un seul client), proposer la mise à jour de ce skill : lire son texte actuel, puis proposer les modifications précises (outil propose_skills, sous forme d'edits), en ajoutant une entrée datée au Journal des évolutions. Ne rien proposer s'il n'y a rien de nouveau.
- Les règles propres à un client (charte, ton, interdits) vont dans le contexte de ce client, pas dans ce skill.
