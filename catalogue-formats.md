# Catalogue des formats de vidéos IA virales

Référence utilisée par le **Prompt 1** (champ « Format / famille ») et le **Prompt 2** (mélange de formats).
Pour chaque format : ce que c'est, comment le reconnaître en 2 secondes, ce qui le fait marcher, sa structure type et le style à mettre dans les prompts de génération.

Une vidéo peut cumuler deux formats (ex. *bodycam + soap animal*). On note alors le format **principal**, puis le format **secondaire**.

---

## Vue d'ensemble

| Format | Reconnaissable à… | Mécanique principale | Durée typique | Difficulté (1-5) |
|---|---|---|---|---|
| Brainrot | Créature hybride absurde + nom chanté/répété | Incongruité + catchphrase | 10–30 s | 2 |
| Faux vlog | Personnage qui parle face caméra, tenue à bout de bras | Proximité + décalage | 15–45 s | 3 |
| Bodycam | Grand angle, tremblements, horodatage, radio | Faux réalisme + tension | 15–40 s | 2 |
| Soap animal | Animaux dans un drame de feuilleton | Drame exagéré + attachement | 30–75 s | 4 |
| Caméra de surveillance | Plan fixe en plongée, noir et blanc/grain, timestamp | « Est-ce réel ? » + attente | 10–30 s | 1 |
| Objet qui parle | Objet du quotidien avec visage/voix | Personnification + point de vue inattendu | 15–40 s | 2 |
| « What if » | Texte « Et si… » + monde alternatif | Curiosité + escalade visuelle | 20–60 s | 3 |
| ASMR impossible | Gros plan, découpe/écrasement d'une matière impossible | Satisfaction sensorielle | 10–30 s | 2 |
| Interview | Micro-trottoir ou plateau, interviewé improbable | Réponses décalées + catchphrase | 15–45 s | 3 |
| Conte de ville en voix off | « Dans cette ville… », narrateur unique à la 1re personne | Arc complet (échec → triomphe) + gags réguliers | 90–145 s | 3 |
| Récit POV à suspense en épisodes | « Partie 1 », caméra subjective ou « tu », fin sur un cliffhanger | Tension croissante + cliffhanger → abonnement | 60–105 s | 2–4 |
| Autre | Ne rentre dans aucune case | À décrire | — | — |

---

## 1. Brainrot

**Ce que c'est :** des créatures hybrides absurdes (animal + objet, aliment + véhicule…) présentées avec un nom inventé, souvent chanté ou scandé par une voix TTS, sur un rythme répétitif. Le sens compte peu, le son et l'image doivent être mémorables.

**Signes de reconnaissance**
- Personnage impossible au centre de l'image dès la 1re image
- Nom pseudo-étranger répété (rimes, syllabes doublées)
- Voix TTS emphatique, musique ou beat qui boucle
- Univers de personnages qui se répondent (« lore » construit par les commentaires)

**Ce qui le fait marcher :** incongruité immédiate, son reprenable, univers collectionnable (les gens veulent « tous » les personnages), commentaires qui inventent le lore.

**Structure type :** présentation du personnage (nom) → action absurde → 2e personnage ou rival → boucle sur le nom.

**Style de prompt :** `hyper-detailed 3D render, surreal hybrid creature, centered, bright saturated colors, clean background, 9:16 vertical`

**Variables à changer :** les deux éléments fusionnés, la sonorité du nom, le pouvoir du personnage, le rival.

**Pièges :** ne pas reprendre les noms ou designs de personnages brainrot existants. Inventer ses propres créatures et son propre univers.

---

## 2. Faux vlog

**Ce que c'est :** un personnage impossible (animal, créature, personnage historique fictif, objet) filme son quotidien comme un influenceur : « Salut tout le monde, aujourd'hui je vous montre… ».

**Signes de reconnaissance**
- Plan selfie, bras tendu, léger fisheye, caméra qui bouge
- Personnage qui regarde l'objectif et parle
- Codes d'influenceur : « abonnez-vous », « routine », « une journée avec moi »

**Ce qui le fait marcher :** les codes familiers d'internet appliqués à une vie impossible. On reconnaît le format, donc l'absurde passe tout de suite. Fort potentiel de série.

**Structure type :** intro vlog → routine normale → détail absurde lié à sa nature → galère/escalade → conclusion d'influenceur décalée.

**Style de prompt :** `selfie-style smartphone footage, handheld, slight fisheye, character talking to camera, natural daylight, vlog aesthetic, 9:16 vertical`

**Variables :** qui vlogue (espèce, métier, époque), quel type de vlog (routine, haul, mukbang, tour de maison, GRWM).

**Pièges :** la cohérence du personnage entre les plans (utiliser une image de référence). Le lip-sync, s'il est raté, casse l'effet.

---

## 3. Bodycam

**Ce que c'est :** des images façon caméra-piéton (policier, pompier, agent de sécurité, ranger) montrant une intervention qui tourne à l'absurde.

**Signes de reconnaissance**
- Grand angle, image qui tressaute au rythme de la marche
- Bande d'infos en surimpression (horodatage, identifiant de l'appareil)
- Radio, souffle, voix hors champ de l'agent

**Ce qui le fait marcher :** le faux réalisme. Le cerveau traite d'abord l'image comme un document réel, puis découvre l'élément absurde. Tension (que va-t-on trouver ?) → récompense (révélation ridicule).

**Structure type :** arrivée sur les lieux → approche tendue → révélation absurde → réaction de l'agent → chute (escalade ou fuite).

**Style de prompt :** `police bodycam footage, wide-angle lens, chest-mounted camera, shaky handheld, timestamp overlay top right, harsh flashlight at night, 9:16 vertical`

**Variables :** le type d'agent, le lieu, ce qu'on découvre (animal qui fait une activité humaine, objet vivant…).

**Pièges :** ne jamais imiter une vraie agence avec logo, ni reproduire un vrai fait divers. L'absurde doit être évident à la fin pour ne pas tromper. Toujours activer l'étiquette « contenu généré par IA ».

---

## 4. Soap animal

**Ce que c'est :** un feuilleton dramatique (trahison, jalousie, secret de famille, rupture) joué par des animaux, souvent mignons, sur un enjeu ridicule.

**Signes de reconnaissance**
- Animaux expressifs et anthropomorphes, parfois habillés
- Dialogues dramatiques en voix doublée, musique de tension
- Zooms dramatiques sur les visages, cliffhanger « partie 2 »

**Ce qui le fait marcher :** l'écart entre le drame et l'enjeu (on se trahit pour une carotte), l'attachement aux personnages, les cliffhangers qui créent des séries en épisodes.

**Structure type :** situation de couple ou de famille → révélation (« tu m'as menti… ») → confrontation → retournement → cliffhanger.

**Style de prompt :** `cinematic soap opera style, dramatic close-ups, anthropomorphic [animal] with expressive face, warm interior lighting, shallow depth of field, 9:16 vertical`

**Variables :** l'espèce, l'objet du drame, le genre parodié (télénovela, téléréalité, film de procès).

**Pièges :** format le plus exigeant en cohérence (plusieurs personnages sur plusieurs plans). Prévoir une bible pour chaque personnage. C'est un format long, donc la rétention est plus dure à tenir.

---

## 5. Caméra de surveillance

**Ce que c'est :** un plan fixe façon vidéosurveillance (magasin, jardin, couloir, parking) où un événement impossible se produit.

**Signes de reconnaissance**
- Caméra fixe en plongée, image granuleuse ou noir et blanc, parfois infrarouge
- Horodatage et numéro de caméra en surimpression
- Pas de musique, son ambiant faible ou absent

**Ce qui le fait marcher :** le « est-ce réel ? ». Le plan fixe force à scruter l'image, ce qui allonge le visionnage, et les gens revoient la vidéo pour vérifier (bon pour la boucle).

**Structure type :** scène calme → entrée de l'élément → action impossible → sortie ou figement → boucle.

**Style de prompt :** `security camera footage, fixed high-angle CCTV shot, grainy low-resolution, night vision infrared, timestamp overlay "CAM 03", no camera movement, 9:16 vertical`

**Variables :** le lieu, l'heure, ce qui se passe (animal qui fait les courses, objet qui se déplace seul…).

**Pièges :** comme la bodycam, éviter tout ce qui ressemblerait à une preuve d'un vrai événement (paranormal « réel », faux cambriolage localisé). L'humour doit rester visible.

---

## 6. Objet qui parle

**Ce que c'est :** un objet du quotidien (frigo, chaussette, tasse, feu rouge) prend vie, avec des yeux, une bouche et une voix, et donne son point de vue sur sa vie.

**Signes de reconnaissance**
- Objet avec visage (style animation 3D ou réaliste avec bouche incrustée)
- Monologue ou dialogue avec l'humain ou d'autres objets
- Humour d'observation (« personne ne pense à moi quand… »)

**Ce qui le fait marcher :** point de vue inattendu sur une situation que tout le monde connaît, d'où l'identification et le partage (« c'est trop vrai »). Variations infinies.

**Structure type :** présentation de l'objet → plainte ou situation → moment où l'humain arrive → chute (vengeance, résignation, révélation).

**Style de prompt :** `Pixar-like 3D animation style (original design), everyday [object] with cartoon eyes and mouth, cozy kitchen, soft lighting, 9:16 vertical` (ou version réaliste : `realistic footage, [object] with subtle animated face`)

**Variables :** l'objet, son caractère (aigri, naïf, dramatique), le lieu.

**Pièges :** le style « façon Pixar » doit rester une inspiration de rendu. Ne jamais reprendre de personnages existants.

---

## 7. « What if » / Et si…

**Ce que c'est :** une hypothèse visuelle (« Et si les chats étaient géants ? », « Et si on vivait sous l'eau ? ») déroulée en plans de plus en plus spectaculaires.

**Signes de reconnaissance**
- Texte « Et si… » / « What if… » dès la 1re seconde
- Enchaînement rapide de plans « carte postale » d'un monde alternatif
- Voix off explicative ou simple musique épique

**Ce qui le fait marcher :** la curiosité (on veut voir la suite), l'escalade visuelle, le débat en commentaires (« moi je ferais… »).

**Structure type :** question → conséquence 1 (banale) → conséquence 2, 3 (de plus en plus folles) → image finale spectaculaire ou retournement.

**Style de prompt :** `cinematic wide shot, epic scale, photorealistic, golden hour, [alternate world scenario], 9:16 vertical`

**Variables :** l'hypothèse (échelle, époque, loi physique, espèce dominante).

**Pièges :** ne pas présenter comme vraies des affirmations scientifiques ou historiques fausses. Rester dans la fiction explicite.

---

## 8. ASMR impossible

**Ce que c'est :** des gros plans très satisfaisants (couper, écraser, verser, croquer) appliqués à une matière impossible : un fruit en verre, une pierre en gelée, une planète découpée au couteau.

**Signes de reconnaissance**
- Macro, éclairage studio, fond neutre
- Geste lent et précis (couteau, presse, main)
- Son ASMR mis en avant (croquant, crissement), pas de voix

**Ce qui le fait marcher :** la satisfaction sensorielle combinée à l'incongruité. Très « rewatchable », donc idéal pour la boucle.

**Structure type :** présentation de l'objet → 1re découpe (révélation de l'intérieur) → découpes de plus en plus satisfaisantes → dernière découpe qui reboucle.

**Style de prompt :** `macro close-up, ASMR, knife slicing through [impossible material], ultra-detailed texture, studio lighting, dark background, slow motion, 9:16 vertical`

**Variables :** la matière, l'outil, l'intérieur révélé.

**Pièges :** le son fait 50 % de l'effet. Prévoir des SFX de qualité si le modèle ne génère pas l'audio.

---

## 9. Interview

**Ce que c'est :** un micro-trottoir, un plateau TV ou un podcast où l'interviewé est improbable (animal, objet, créature, personnage d'une autre époque) et répond très sérieusement à des questions absurdes, ou l'inverse.

**Signes de reconnaissance**
- Micro tendu dans le champ, cadrage interview, parfois bandeau texte
- Échange question/réponse rapide
- Une réplique-chute reprenable

**Ce qui le fait marcher :** le comique de répliques, la catchphrase, le format très lisible. Facile à décliner en série (« on a interviewé… »).

**Structure type :** question → réponse normale → question plus précise → réponse absurde → chute ou réplique culte.

**Style de prompt :** `street interview footage, handheld microphone in frame, shallow depth of field, city street background, natural daylight, 9:16 vertical`

**Variables :** l'interviewé, le sujet, le cadre (rue, plateau, podcast, conférence de presse).

**Pièges :** ne pas imiter un vrai média (logo, présentateur reconnaissable). Le lip-sync doit être propre.

---

## 10. Conte de ville en voix off

**Ce que c'est :** une histoire complète racontée par un narrateur unique, à la 1re personne, qui commence par une phrase-moule du type « Dans cette ville, tout le monde [fait X] sauf moi » ou « Cette ville : une fois par an, [rituel] ». Adaptation française de la tendance anglophone *In This Town…*. Deux variantes : **comique** (le héros à contre-courant qui triomphe) et **conte cruel / énigme** (un rituel mortel déjoué par la ruse).

**Signes de reconnaissance**
- Phrase d'ouverture « Dans cette ville… » / « Cette ville… »
- Une seule voix off, souvent de synthèse, débit régulier
- Ville ou village stylisé récurrent, foule de personnages
- Sous-titres incrustés, souvent mot par mot

**Ce qui le fait marcher :** un vrai arc narratif en 1 min 30–2 min 30 (héros faible → échec → rebond → triomphe), un gag ou une révélation toutes les 5–8 s, une chute qui retourne la phrase d'ouverture. Variante énigme : le spectateur cherche la solution jusqu'au bout.

**Structure type :** phrase-moule → règles ou contexte de la ville → héros à contre-courant → entraînement ou préparation (escalade) → échec ou épreuve → solution ou triomphe → réplique finale qui retourne l'ouverture.

**Style de prompt :** `stylized 3D diorama town at night, cute original toy-like characters (felt / clay / wooden), warm festive lights, shallow depth of field, consistent character design, 9:16 vertical`

**Variables à changer :** ce que fait toute la ville, l'objectif minuscule ou le rituel, la compétence du héros, la faille logique, l'épilogue.

**Pièges :** les vidéos de référence utilisent le style d'avatar Roblox (marque protégée). Prendre un style original (feutrine, pâte à modeler, bois, livre de contes 2D). Durée longue : nombreux plans à générer en IA, viser 60–90 s.

**Analyses :** [`2026-12-02_dans-cette-ville-emballeur-burger.md`](analyses/2026-12-02_dans-cette-ville-emballeur-burger.md), [`2026-12-02_monstre-jeu-miroir.md`](analyses/2026-12-02_monstre-jeu-miroir.md)

---

## 11. Récit POV à suspense en épisodes

**Ce que c'est :** une histoire à suspense vécue de l'intérieur, soit en caméra subjective (on est un personnage), soit racontée à la 2e personne (« tu »), découpée en **« Partie 1, 2, 3… »** et coupée à chaque fois au pic de tension. Souvent combiné avec le « what if » (« Et si tu voyais… »).

**Signes de reconnaissance**
- Étiquette « PARTIE 1 » à l'écran et dans la légende
- Grand titre en haut de l'écran (lettres épaisses, mots-clés en rouge)
- Caméra subjective ou narration « tu… »
- Animation simple : 3D cartoon à contours noirs ou 2D vectorielle plate
- Fin : « la suite dans la partie 2, abonne-toi »

**Ce qui le fait marcher :** immersion (le spectateur est le héros), tension qui monte par paliers, révélations de règles ou twist (imposteur, coût caché), et un cliffhanger qui envoie vers le profil. Très bon convertisseur de vues en abonnés.

**Structure type :** prémisse ou alerte → découverte des règles → 1re action → twist (coût caché, imposteur) → coup émotionnel sur un proche → menace qui grandit → cliffhanger « partie 2 ».

**Style de prompt :** `flat 2D vector animation, simple original characters with round heads and big white eyes, bold outlines, limited color palette, glowing red UI counters, 9:16 vertical` ou `toon-shaded 3D, thick black outlines, first-person POV camera, 9:16 vertical`

**Variables à changer :** le pouvoir ou la menace, le lieu clos, le proche en danger, la preuve de l'imposture, le coût caché.

**Pièges :** ne pas mettre en scène d'attaques dans des écoles ni de violences rappelant des faits réels (sanctions des plateformes, public mineur). Préférer des lieux fictifs et des menaces fantastiques. Poser la question aux commentaires **dans** la vidéo, pas seulement dans la légende. Épingler le lien vers la partie suivante.

**Analyses :** [`2026-12-02_confinement-partie-1.md`](analyses/2026-12-02_confinement-partie-1.md), [`2026-12-02_le-chiffre-partie-1.md`](analyses/2026-12-02_le-chiffre-partie-1.md)

---

## 12. Autre

Si la vidéo ne rentre dans aucune case, la décrire en une ligne selon le même schéma : **reconnaissable à… / mécanique principale / structure type**. Si ce nouveau format revient dans plusieurs analyses, l'ajouter à ce catalogue.

---

## Mélanges qui marchent bien

| Combinaison | Exemple de pitch (original) |
|---|---|
| Bodycam × soap animal | Un agent intervient pour une dispute conjugale… entre deux pigeons |
| Caméra de surveillance × objet qui parle | La nuit, les appareils d'une cuisine tiennent une réunion syndicale |
| Faux vlog × what if | « Une journée dans ma vie si les humains faisaient 10 cm » |
| Interview × brainrot | Micro-trottoir dans un univers de créatures hybrides |
| ASMR impossible × faux vlog | Un chef-créature présente sa « recette » de légumes en cristal |
