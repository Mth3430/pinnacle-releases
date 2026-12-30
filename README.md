# Momentum

*(anciennement Project Pinnacle)*

FPS / RTS multijoueur en équipes : construisez votre base avec des points de construction, achetez des armes à l'armurerie et détruisez le réacteur ennemi. Le tout avec un mouvement rapide à la Source : bunny hop, air-strafe, crouch-jump.

**Version actuelle : 0.0.9 pre-alpha** (version de test, graphismes provisoires, bugs probables).

**Discord : https://discord.gg/yudrRU8RS** (annonces, parties, retours et bugs)

## Modes de jeu
- **Bases** : chaque équipe construit sa base et attaque celle d'en face.
- **Match à mort** : chacun pour soi pendant 10 minutes, sans construction.
- **Chainsawman** : un joueur a la tronçonneuse, les autres doivent survivre 5 minutes à mains nues.

Des **bots** peuvent compléter les équipes (3 niveaux de difficulté), et un **tutoriel** d'environ 3 minutes est au menu principal.

## Cartes
- **Jupiter** : station minière creusée dans un astéroïde, symétrique.
- **Labo Wawel** : labo scientifique blanc aux salles rondes sur une lune de sable blanc. La carte est asymétrique et 3 fois plus grande, avec des conduits à passer accroupi, des salles détruites et un passage extérieur sous une bataille spatiale.
- **MTP 2132** : mégapole de jour sous un plafond de smog, symétrique. Les bases sont des dépôts de tram, reliés par une avenue, des rues et des ruelles ; on se bat aussi dans les immeubles et sur les passerelles.
- **Ares Farm** : ferme hydroponique sur Mars, avec des dômes de culture, des couloirs de verre, des étages et des sous-sols.

La carte se choisit à l'hébergement, puis les joueurs votent pour la suivante en fin de manche.

## Télécharger
Allez dans [Releases](../../releases/latest), téléchargez `ProjectPinnacle_windows.zip`, décompressez-le et lancez `ProjectPinnacle.exe` (Windows 64 bits). Les fichiers gardent l'ancien nom pour que la mise à jour automatique continue de fonctionner.
Windows peut afficher « Windows a protégé votre ordinateur », car le jeu n'est pas signé : cliquez sur *Informations complémentaires* > *Exécuter quand même*.
Steam doit être lancé : les parties passent par Steam. Le fichier `LISEZMOI.txt` inclus explique comment héberger ou rejoindre une partie.

Tous les joueurs d'une même partie doivent avoir la même version.

## Historique des versions
Cliquez sur une version pour voir ses changements.

<details open>
<summary><b>0.0.9</b> (30 décembre 2026)</summary>

**Pas compatible en multijoueur avec la 0.0.83** : tout le monde doit mettre à jour. La mise à jour automatique du menu principal fonctionne comme d'habitude.

#### Nouveau
- **Nouvelle carte Ares Farm** : une ferme hydroponique sur Mars, avec des dômes de culture, des couloirs de verre, des étages et des sous-sols. Jouable dans tous les modes.
- **Tutoriel** : 7 étapes avec des bots, environ 3 minutes, depuis le menu principal.
- **Réparation** : outil en main, clic gauche maintenu sur une construction alliée abîmée.
- **Grenades fumigènes et IEM** : la fumée bloque la vue des joueurs, des bots et des tourelles ; l'IEM coupe 5 s les constructions ennemies.
- **Rachat rapide** : la touche B rachète le dernier équipement. Trois équipements favoris à l'armurerie.
- **Résumé de mort** (tueur, arme, PV restants) et **meilleur joueur** en fin de manche.

#### Changements
- **Points de construction** : les gains s'arrêtent après 10 minutes de manche. Durée réglable à l'hébergement.
- **Caisse mystère** : une fois l'objet présenté, n'importe quel joueur peut le prendre, même un ennemi.
- **Démolition** : une construction abîmée est remboursée selon ses PV restants.
- **Bots** : ils se répartissent sur plusieurs itinéraires, vont davantage vers la base ennemie, réparent, et certains économisent pour un meilleur équipement.

#### Problème connu
- Labo Wawel : on peut rester coincé à de rares endroits. Si ça arrive : Échap > Réapparaître.

[Télécharger cette version](../../releases/tag/v0.0.9-prealpha)

</details>

<details>
<summary><b>0.0.83</b> (26 décembre 2026)</summary>

**Pas compatible en multijoueur avec la 0.0.82** : les cartes ont changé, tout le monde doit mettre à jour. La mise à jour automatique du menu principal fonctionne comme d'habitude.

#### Nouveau
- **Personnages humains** : huit apparences tirées au sort à chaque apparition, avec masque transparent, gilet tactique, et jean, treillis ou short. Seul le haut est à la couleur de l'équipe (blanc en match à mort).
- **Armes redessinées** : formes moins carrées et plus de détails. Les mains à la première personne sont refaites et tiennent vraiment les poignées.
- **Cartes plus vivantes** : des objets propres à chaque carte.
  - Jupiter : vestiaires, ateliers, wagonnets de minerai, coin pause.
  - Labo Wawel : paillasses, infirmerie, bureaux, salles d'attente.
  - MTP 2132 : stands de nouilles, terrasses, scooters, appartements meublés.
  - Affiches et graffitis sur les trois cartes.
- **Ambiance** : poussière sous certaines lampes, vapeur, étincelles. Réglable dans Paramètres > Graphismes.

#### Corrections
- Le jeu ne plante plus quand on le ferme.
- L'animation de course ne se fige plus au-delà de 200 IPS environ.
- La lampe torche ne projette plus l'ombre de l'arme, et éblouit moins de près.

#### Problème connu
- Labo Wawel : on peut rester coincé à de rares endroits. Si ça arrive : Échap > Réapparaître.

[Télécharger cette version](../../releases/tag/v0.0.83-prealpha)

</details>

<details>
<summary><b>0.0.82</b> (26 décembre 2026)</summary>

**Pas compatible en multijoueur avec la 0.0.8** : les cartes ont changé, tout le monde doit mettre à jour. La mise à jour automatique du menu principal fonctionne comme d'habitude.

#### Nouveau
- **Graphismes** : matières plus réalistes (métal, peinture, tissu, cuir, roche), reflets sur les sols, faisceaux des lampes, couleurs propres à chaque carte, petits décors, arbres, buissons et fougères. Nouveaux réglages dans Paramètres > Graphismes.
- **Soldats, armes et armures** beaucoup plus détaillés.
- **Jupiter** : un couloir souterrain relie les deux routes latérales en passant sous l'atrium.
- **Labo Wawel** : couloirs vraiment arrondis, sorties de couloirs et escaliers lissés.

#### Corrections
- Textures qui clignotaient.
- Labo Wawel : les jambes ne s'affolent plus quand on marche sur le tube de la salle détruite.
- L'arme tenue en main n'est plus surexposée par la lampe torche.
- Soldats et armes préparés pendant le chargement, pour éviter les à-coups en changeant d'arme.
- La mise à jour automatique ne propose plus que des versions plus récentes.

#### Problème connu
- Le jeu peut planter au moment où on le ferme. Cela n'affecte pas la partie.

[Télécharger cette version](../../releases/tag/v0.0.82-prealpha)

</details>

<details>
<summary><b>0.0.8</b> (19 décembre 2026)</summary>

**Pas compatible en multijoueur avec la 0.0.75** : tout le monde doit mettre à jour. La mise à jour automatique du menu principal fonctionne comme d'habitude.

#### Nouveau
- **Modes de jeu** : en hébergeant, choisissez le « Mode de jeu ».
  - **Bases** : le mode habituel (réacteur, constructions, armurerie).
  - **Match à mort** : chacun pour soi pendant 10 minutes, le joueur avec le plus d'éliminations gagne. Pas de constructions : on apparaît avec un SMG, un fusil à pompe et une grenade, et on réapparaît automatiquement au bout de 3 secondes. La caisse mystère est toujours là.
  - **Chainsawman** : un joueur tiré au sort a la tronçonneuse (et court un peu plus vite), tous les autres sont à mains nues et doivent tenir 5 minutes. Un survivant attrapé regarde la tronçonneuse jusqu'à la fin de la manche. Plus aucun survivant : la tronçonneuse gagne.
  - Chrono et objectif en haut de l'écran, tableau des scores et écran de fin adaptés à chaque mode.
- **Bots** :
  - Visée plus humaine : la mire flotte et doit se recaler, surtout en facile (réflexes plus lents, rafales courtes). Les bots faciles sont maintenant vraiment faciles.
  - Ils contournent les constructions (sacs de sable, tourelles…) au lieu de pousser dedans : leur navigation est recalculée quand on construit ou détruit.
  - Ils savent jouer aux nouveaux modes : chasse en match à mort, poursuite ou fuite en Chainsawman.

#### Corrections
- Moins d'à-coups : moins d'allocations mémoire à chaque image (tourelles, balles, roquettes, grenades, outil de construction, caméra de mort, bots).
- Le chat ne provoque plus d'avertissement au lancement.

[Télécharger cette version](../../releases/tag/v0.0.8-prealpha)

</details>

<details>
<summary><b>0.0.75</b> (14 décembre 2026)</summary>

**Pas compatible en multijoueur avec la 0.0.7** : tout le monde doit mettre à jour. La mise à jour automatique du menu principal fonctionne comme d'habitude.

#### Nouveau
- **Bots** : en hébergeant, cochez « Compléter avec des bots » et choisissez leur difficulté (facile, moyen, difficile). Ils prennent les places libres jusqu'au nombre de joueurs max et laissent leur place quand un joueur arrive ; les équipes restent équilibrées.
  - La difficulté joue sur la visée et les mouvements : précision, réflexes, champ de vision, tirs à la tête, esquives, bunny hop avec air-strafe en difficile.
  - Ils construisent leur base et l'adaptent à la partie : ils fortifient quand ils perdent ou quand le réacteur est attaqué, ils avancent avec des répéteurs, des spawns et des tourelles quand ils gagnent, et ils renforcent les entrées de la base les moins défendues. Ils tiennent compte de ce que leurs coéquipiers (humains compris) ont déjà construit.
  - Quand le combat reste bloqué au même endroit, une partie des attaquants contourne par le chemin le moins gardé, et les défenseurs couvrent les entrées délaissées.
  - Ils achètent leurs armes et leur armure à l'armurerie et reconstruisent le réacteur s'il est détruit.
  - Hôte : Échap > Administration > nombre de bots max, difficulté, expulser un bot, donner ou retirer des crédits.
- **Assistances** : avoir infligé au moins 20 PV à un ennemi dans les 10 secondes avant qu'un coéquipier l'achève rapporte **100 crédits**. Nouvelle colonne ASSIST. au tableau des scores (1 point par assistance, 2 par élimination).
- **Pseudo sous le viseur** : le nom du joueur que vous visez s'affiche sous le viseur, dans la couleur de son équipe.
- **Escaliers** : sur Jupiter et le Labo Wawel, on monte maintenant les escaliers sans à-coups, comme sur MTP 2132. Mains courantes sur les escaliers du Labo Wawel.

#### Corrections
- Le message « Le réacteur est attaqué ! » ne s'affiche plus que pour l'équipe dont le réacteur est touché, et plus à chaque balle.

[Télécharger cette version](../../releases/tag/v0.0.75-prealpha)

</details>

<details>
<summary><b>0.0.7 « Gambler Update »</b> (11 décembre 2026)</summary>

**Pas compatible en multijoueur avec la 0.0.6** : tout le monde doit mettre à jour. La mise à jour automatique du menu principal fonctionne comme d'habitude.

#### Nouveau
- **Caisse mystère** : une caisse indestructible apparaît à chaque manche, sur un emplacement tiré au sort (1 sur Jupiter, 5 sur MTP 2132, 4 sur le Labo Wawel). E pour l'ouvrir : **650 crédits**, tirage animé, puis 8 secondes pour prendre l'objet (seul celui qui a payé peut le prendre).
  - Fusil de précision (5 %) : tue d'un tir au torse ou à la tête, même avec une armure normale, lunette au clic droit.
  - Grenades à fragmentation (10 %) : 3 grenades qui éclatent en fragments explosifs.
  - Fusil à pompe laser (10 %) : automatique, 8 rayons par tir.
  - Tronçonneuse laser (10 %) : corps à corps, dégâts doublés sur les constructions.
  - Méga-armure (6 %) : 150 points qui absorbent tous les dégâts.
  - Radar (10 %) : écran qui montre tous les joueurs à moins de 45 m.
  - Minigun (9 %) : énorme cadence après un temps de lancement, mais on se déplace lentement.
  - Railgun ou lance-incendiaire (10 % chacun) : gratuits si on tombe dessus.
  - Rien du tout (20 %). Bonne chance.
- **Nouvelle carte : MTP 2132**, une mégapole de jour sous un plafond de smog.
  - Symétrique : chaque base est un dépôt du tram T3, avec le réacteur enfermé dans sa sous-station.
  - Une avenue, deux rues et des ruelles, des immeubles à visiter sur deux étages, reliés par des passerelles.
  - Des fenêtres d'étage cassées pour tirer sur la rue, et la station « Place de la Comédie » au centre.
- **Choix du point de spawn** : en choisissant son équipe pendant une manche, on choisit maintenant où apparaître, sans attente.
- Néons du Labo Wawel en polonais.

#### Corrections
- On monte maintenant les trottoirs et les marches en marchant en biais, et on ne reste plus bloqué au seuil d'une porte devant un trottoir.

[Télécharger cette version](../../releases/tag/v0.0.7-prealpha)

</details>

<details>
<summary><b>0.0.6</b> (11 décembre 2026)</summary>

Project Pinnacle devient **Momentum**. **Pas compatible en multijoueur avec la 0.0.56** : tout le monde doit mettre à jour. La mise à jour automatique du menu principal fonctionne comme d'habitude, et vos réglages sont repris.

#### Nouveau
- **Nouveau nom : Momentum** (titre, menus, écran de chargement). Les fichiers gardent l'ancien nom (`ProjectPinnacle.exe`) pour la mise à jour automatique.
- **Outils d'administration pour l'hôte** : Échap > Administration.
  - Rendre muet un joueur : ses messages de chat ne sont plus envoyés.
  - Expulser, ou bannir : le joueur banni ne peut plus revenir (compte Steam, ou adresse IP). On peut lever un bannissement depuis le même écran.
  - Changer de carte tout de suite.
  - Lancer un vote d'expulsion ou de carte : 30 secondes, F1 oui / F2 non (touches réglables), il faut la majorité des joueurs connectés.
- **Bouton « Rejoindre le Discord »** au menu principal.

#### Corrections
- **Changement de langue** : en français, les menus restaient en anglais pendant que les écrans de chargement suivaient le choix. Les deux suivent maintenant la langue choisie.
- Au premier changement de langue, les touches de déplacement passent en ZQSD (français) ou WASD (anglais).

[Télécharger cette version](../../releases/tag/v0.0.6-prealpha)

</details>

<details>
<summary><b>0.0.56</b> (10 décembre 2026)</summary>

Petite mise à jour. Compatible en multijoueur avec la 0.0.55.

#### Nouveau
- **Version anglaise** : Paramètres > Jeu > Langue / Language. Le changement est immédiat. Par défaut, le jeu prend la langue de Windows.
- **Écran de chargement « Menu principal »** quand on revient au menu, au lieu du nom de la carte.

[Télécharger cette version](../../releases/tag/v0.0.56-prealpha)

</details>

<details>
<summary><b>0.0.55</b> (10 décembre 2026)</summary>

Steam doit être lancé, et tous les joueurs doivent avoir la version 0.0.55.

**Depuis cette version, le jeu se met à jour tout seul** : au menu principal, un bouton « Mettre à jour » apparaît quand une nouvelle version est publiée. (La 0.0.5 n'avait pas encore ce système : installez la 0.0.55 à la main une dernière fois.)

#### Nouveau
- **Mise à jour automatique** depuis le menu principal.
- **Écran de chargement** : nom de la carte, progression, astuces.
- **Bloom réglable** : aucun, faible, moyen, élevé (moyen par défaut).

#### Performances
- Beaucoup moins de saccades : gestion de la mémoire revue, décoinçage du joueur étalé dans le temps, bataille spatiale du ciel allégée.
- Ultra bien plus fluide. Les lampes cachées derrière un mur sont éteintes, et les ombres sont calculées sur une version simplifiée du décor.

#### Graphismes
- Ombres des lampes, pour les joueurs et les constructions aussi.
- Plus de coins de pièce noircis sans raison.
- Matières réalistes : dalles de sol, murs peints, plafond acoustique, acier usé, peinture écaillée, rouille.
- Traces d'impacts, de brûlures laser et d'explosions.

#### Labo Wawel
- Plafonds à hauteur humaine, faux plafond à dalles et néons suspendus.
- Portes coulissantes entre les couloirs et les salles. Dans les salles détruites, certaines sont bloquées entrouvertes (on peut passer).
- Sas avec porte aux sorties vers les dunes.
- Trou près de l'Atrium bouché.

#### Corrections
- Le chat s'affiche de nouveau (T pour tous, Y pour l'équipe).

[Télécharger cette version](../../releases/tag/v0.0.55-prealpha)

</details>

<details>
<summary><b>0.0.5</b> (10 décembre 2026)</summary>

Steam doit être lancé, et tous les joueurs doivent avoir la version 0.0.5.

#### Armures
- **Classique** (400) : 50 points, absorbe 50 % de tous les dégâts.
- **Laser** (350) : 100 points, absorbe 80 % des dégâts laser (blaster, fusil d'assaut laser, railgun, tourelle laser, mine laser).
- **Balistique** (350) : 100 points, absorbe 80 % des balles, explosions et du feu.
- Une seule à la fois, avec un gilet visible sur le soldat.

#### Nouvelles armes
- **Mitrailleuse légère** (900) : chargeur de 75, puissante mais imprécise en mouvement.
- **Fusil d'assaut laser** (750) : précis, dégâts laser.
- **Lance-incendiaire** (900) : la grenade rebondit une fois puis laisse 6 s de feu, très efficace contre les constructions.
- **Claymore** (250) : se pose au sol et se déclenche quand un ennemi passe devant.

#### Nouvelles constructions
- **Mine laser** : besoin d'électricité, explose au passage d'un ennemi.
- **Amplificateur de tourelle** : les tourelles proches tirent plus vite.
- **Convertisseur balistique** : les tourelles proches tirent des balles au lieu du laser.
- Une tourelle n'utilise que le module le plus proche.
- **Échelle**, dans les fortifications.
- Une bulle transparente montre la portée pendant la pose.

#### Équilibrage
- Toutes les armes, les tourelles et l'économie ont été revues.
- 400 crédits au départ.

#### Multijoueur et règles
- Hébergement par Steam uniquement (relais, aucun port à ouvrir).
- Parties publiques et parties d'amis de nouveau visibles. Une partie d'une autre version est signalée.
- Une équipe perd quand tous ses joueurs sont morts et qu'aucun point de spawn n'est encore alimenté. L'équipe est prévenue avant.

#### Corrections
- Échap fonctionne en étant mort, et on peut voter en étant mort.
- Tab est désactivé dans les menus, et le texte du menu Rejoindre ne s'affiche plus à la verticale.
- Escaliers du Labo Wawel (plus besoin de sauter au milieu).
- Salles détruites plus sombres, moins de lampes au plafond.
- Le healing pad ne soigne plus à pleine vie, et redonne un medikit si on n'en a plus.

[Télécharger cette version](../../releases/tag/v0.0.5-prealpha)

</details>

<details>
<summary><b>0.0.45</b> (10 décembre 2026)</summary>

Incompatible en réseau avec la 0.0.42 : tout le monde doit passer à la 0.0.45.

#### Rééquilibrage
- **Tourelles** : 375 PV (-25 %).
- **Mort** : on récupère 25 % de la valeur de l'équipement porté (armes, grenades, lance-roquettes, armure restante).

#### Armurerie
- **Clic gauche** = acheter, **clic droit** = revendre à **100 % du prix** (l'armure au prorata de ce qu'il en reste).
- Menu rangé par catégories : Armes, Explosifs, Protection, Support.

#### Construction
- Menu rangé par catégories : Énergie, Défense, Fortifications, Support.
- **Impossible de construire dans un mur, sur un toit ou dans un endroit trop petit** : le fantôme devient rouge et la raison s'affiche sous le viseur. Les sacs de sable et la barrière laser peuvent toucher les murs par les côtés (pour fermer un couloir) et un plafond bas par le dessus.
- Une pose refusée ne déclenche plus le temps de recharge.
- **Sacs de sable constructibles partout** : ils n'ont pas besoin d'énergie.
- **La molette fait toujours tourner la construction**, même si elle est associée au saut pour le bunny hop.

#### Corrections et interface
- Correction du petit gel au premier tir de blaster.
- Écran de fin centré, avec un **tirage au sort animé** quand le vote de carte est à égalité.

[Télécharger cette version](../../releases/tag/v0.0.45-prealpha)

</details>

<details>
<summary><b>0.0.42</b> (10 décembre 2026)</summary>

Incompatible en réseau avec la 0.0.2 : tout le monde doit passer à la 0.0.42.

#### Nouveautés
- **Nouvelle carte : Labo Wawel**. Un labo scientifique blanc aux formes arrondies, sur une lune de dunes de sable blanc. La carte est asymétrique et 3 fois plus grande que Jupiter : base bleue à l'ouest, base rouge à l'est.
  - **Salles rondes à coupole** : atrium avec balcon et escalier tournant, observatoire, cryogénie.
  - **Couloirs** arrondis et coudés, portes arrondies, conduits à passer accroupi.
  - **Salles détruites** en flammes, avec brèches au plafond.
  - **Passage extérieur** sous une bataille spatiale, avec vue sur la planète et paraboles sur les toits.
- **L'ancienne carte « Station » s'appelle maintenant Jupiter.**
- **Choix de la carte** dans *Héberger une partie*.
- **Vote de la carte suivante** en fin de manche (15 s).
- **Chat** : T = tout le monde, Y = équipe.
- **Lance-roquettes** et **dégâts par zone** (tête ×2, jambes ×0,75).
- **Cadavres** : ils tombent à l'opposé du tir, restent un moment puis s'enfoncent dans le sol.
- **Mitrailleuse lourde** : fente de visée à hauteur des yeux.
- **Fusil à pompe** : la pompe se voit bouger, à un rythme plus lent.
- **Blaster** : chargeur de 10.
- **Caméra fixe** sur l'extérieur pendant le choix d'équipe (Labo Wawel).

[Télécharger cette version](../../releases/tag/v0.0.42-prealpha)

</details>

<details>
<summary><b>0.0.2</b> (9 décembre 2026)</summary>

Incompatible en réseau avec la 0.0.1 : tout le monde doit passer à la 0.0.2.

#### Nouveautés
- **Graphismes ×5** : environ 5 fois plus de polygones sur la carte et les modèles. Arêtes arrondies, formes lisses, roche plus fine, câbles, tuyauteries et boulonnerie dans la station. Soldats, armes et bâtiments plus détaillés.
- **Nouveau réglage** Paramètres > Graphismes > *Détail géométrique* (Bas / Moyen / Élevé, au prochain lancement) : à baisser sur les PC modestes.
- **Salle centrale refaite** : voûte rocheuse basse, comme creusée dans l'astéroïde, avec des affleurements de roche dans les coins et sur les murs.
- **Tableau des scores** (maintenir Tab) : état du réacteur et joueurs en vie par équipe ; pour chaque joueur : points, éliminations, morts, constructions détruites, ping.
- **Pseudo** : Paramètres > Jeu > Pseudo (vide = pseudo Steam). Les messages d'élimination affichent les pseudos.

#### Rappels de la 0.0.1
Mitrailleuse lourde pilotable (E), fusil à pompe, 300 crédits au départ (+200 par élimination, +100 par construction détruite), réapparition après 5 s, 2 touches par action (molette comprise).

#### Mise à jour du 9 décembre (même version)
- **Musiques de jeu plus entraînantes** : 3 nouveaux morceaux électro (128 à 144 BPM).
- **Bhop plus ressenti** : coup de FOV et éclair à chaque saut réussi, caméra qui s'incline en air-strafe, vent qui siffle plus aigu, son de saut qui monte avec la vitesse, compteur « +N » et série « BHOP xN », musique qui accélère jusqu'à +25 %.
- **Quitter la partie** ramène correctement au menu principal.
- **Carte** : tout ce qui est visible a maintenant une collision, on ne se coince plus dans les murs ni sous les tuyaux à grande vitesse ; enseigne flottante remplacée par des panneaux publicitaires.

Compatible en réseau avec la 0.0.2 d'origine, mais mieux vaut que tout le monde prenne cette mise à jour.

[Télécharger cette version](../../releases/tag/v0.0.2-prealpha)

</details>

<details>
<summary><b>0.0.1</b> (9 décembre 2026)</summary>

Première version de test publique.

Version très précoce : graphismes provisoires (graybox), équilibrage et bugs à prévoir.

#### Contenu
- 2 équipes, construction de base (réacteur, spawns, tourelles, armurerie, healing pad, répéteur, sacs de sable, champs laser, mitrailleuse lourde pilotable)
- Armes : blaster, SMG, fusil à pompe, railgun, grenades, medikit
- Déplacements façon Source (bunny hop, air-strafe, crouch-jump)
- Victoire : l'équipe adverse n'a plus de réacteur, plus de joueur vivant ni de point de spawn

[Télécharger cette version](../../releases/tag/v0.0.1-prealpha)

</details>

## À propos de l'IA
Pour l'instant, je développe Momentum seul avec l'aide de Claude, une IA, surtout pour écrire le code. Les graphismes actuels sont provisoires : des formes simples générées par le code, en attendant les vrais modèles.

À terme, il n'y aura plus rien de visible dans le jeu qui soit fait par IA : seul le code restera assisté. Je suis contre le fait de prendre le travail des artistes, donc les modèles, les textures et l'identité visuelle finale seront faits par des humains.

Textures : [ambientCG](https://ambientcg.com) (CC0).

Ce dépôt ne contient que les versions téléchargeables, pas le code source.

---

# Momentum (English)

*(formerly Project Pinnacle)*

Team-based multiplayer FPS / RTS: build your base with build points, buy weapons at the armory and destroy the enemy reactor. All with fast Source-style movement: bunny hopping, air-strafing, crouch-jumping.

**Current version: 0.0.9 pre-alpha** (test build, placeholder graphics, expect bugs).

**Discord: https://discord.gg/yudrRU8RS** (news, games, feedback and bug reports)

## Game modes
- **Bases**: each team builds its base and attacks the other one.
- **Deathmatch**: free-for-all for 10 minutes, no building.
- **Chainsawman**: one player has the chainsaw, everyone else has to survive 5 minutes unarmed.

**Bots** can fill the teams (3 difficulty levels), and a **tutorial** of about 3 minutes is in the main menu.

## Maps
- **Jupiter**: a mining station dug into an asteroid, symmetrical.
- **Wawel Lab**: a white science lab with round rooms on a white-sand moon. Asymmetrical and three times bigger, with crawl ducts, destroyed rooms and an outdoor path under a space battle.
- **MTP 2132**: a megacity in daylight under a ceiling of smog, symmetrical. The bases are tram depots linked by an avenue, streets and alleys; fights also happen inside buildings and on skybridges.
- **Ares Farm**: a hydroponic farm on Mars, with crop domes, glass corridors, upper floors and basements.

The host picks the map, then players vote for the next one at the end of each round.

## Download
Go to [Releases](../../releases/latest), download `ProjectPinnacle_windows.zip`, unzip it and run `ProjectPinnacle.exe` (64-bit Windows). The files keep the old name so that auto-update keeps working.
Windows may show "Windows protected your PC" because the game is not signed: click *More info* > *Run anyway*.
Steam must be running: games go through Steam. The included `LISEZMOI.txt` explains how to host or join a game.

Everyone in a game must have the same version.

## Changelog
Click a version to see what changed.

<details open>
<summary><b>0.0.9</b> (December 30, 2026)</summary>

**Not multiplayer-compatible with 0.0.83**: everyone needs to update. Auto-update from the main menu works as usual.

#### New
- **New map, Ares Farm**: a hydroponic farm on Mars, with crop domes, glass corridors, upper floors and basements. Playable in every mode.
- **Tutorial**: 7 steps with bots, about 3 minutes, from the main menu.
- **Repair**: with the build tool in hand, hold left click on a damaged friendly building.
- **Smoke and EMP grenades**: smoke blocks the view of players, bots and turrets; the EMP shuts down enemy buildings for 5 s.
- **Quick rebuy**: the B key buys your last loadout again. Three favorite loadouts at the armory.
- **Death summary** (killer, weapon, remaining HP) and **best player** at the end of the round.

#### Changes
- **Build points**: income stops after 10 minutes of a round. The duration can be set when hosting.
- **Mystery box**: once the item is presented, any player can take it, even an enemy.
- **Demolition**: a damaged building is refunded according to its remaining HP.
- **Bots**: they spread over several routes, push further toward the enemy base, repair, and some save up for better gear.

#### Known issue
- Wawel Lab: you can get stuck in a few rare spots. If it happens: Esc > Respawn.

[Download this version](../../releases/tag/v0.0.9-prealpha)

</details>

<details>
<summary><b>0.0.83</b> (December 26, 2026)</summary>

**Not multiplayer-compatible with 0.0.82**: the maps have changed, everyone needs to update. Auto-update from the main menu works as usual.

#### New
- **Human characters**: eight looks picked at random on each spawn, with a clear mask, a tactical vest, and jeans, cargo pants or shorts. Only the top is in the team color (white in deathmatch).
- **Redesigned weapons**: less boxy shapes and more detail. First-person hands have been redone and actually hold the grips.
- **Livelier maps**: objects that belong to each map.
  - Jupiter: changing rooms, workshops, ore carts, a break corner.
  - Wawel Lab: lab benches, an infirmary, desks, waiting areas.
  - MTP 2132: noodle stands, café terraces, scooters, furnished apartments.
  - Posters and graffiti on all three maps.
- **Atmosphere**: dust under some lamps, steam, sparks. Adjustable in Settings > Graphics.

#### Fixes
- The game no longer crashes when you close it.
- The running animation no longer freezes above roughly 200 FPS.
- The flashlight no longer casts the weapon's shadow, and is less blinding up close.

#### Known issue
- Wawel Lab: you can get stuck in a few rare spots. If it happens: Esc > Respawn.

[Download this version](../../releases/tag/v0.0.83-prealpha)

</details>

<details>
<summary><b>0.0.82</b> (December 26, 2026)</summary>

**Not multiplayer-compatible with 0.0.8**: the maps have changed, everyone needs to update. Auto-update from the main menu works as usual.

#### New
- **Graphics**: more realistic materials (metal, paint, fabric, leather, rock), floor reflections, lamp light shafts, a color grade for each map, small props, trees, bushes and ferns. New options in Settings > Graphics.
- **Soldiers, weapons and armor** are much more detailed.
- **Jupiter**: an underground corridor links the two side routes, passing under the atrium.
- **Wawel Lab**: properly rounded corridors, smoother corridor exits and stairs.

#### Fixes
- Flickering textures.
- Wawel Lab: legs no longer go crazy when walking on the pipe in the destroyed room.
- The held weapon is no longer overexposed by the flashlight.
- Soldiers and weapons are prepared during loading, to avoid stutters when switching weapons.
- Auto-update now only offers newer versions.

#### Known issue
- The game may crash while closing. This does not affect your match.

[Download this version](../../releases/tag/v0.0.82-prealpha)

</details>

<details>
<summary><b>0.0.8</b> (December 19, 2026)</summary>

**Not multiplayer-compatible with 0.0.75**: everyone needs to update. Auto-update from the main menu works as usual.

#### New
- **Game modes**: when hosting, pick a "Game mode".
  - **Bases**: the usual mode (reactor, buildings, armory).
  - **Deathmatch**: free-for-all for 10 minutes, the player with the most kills wins. No buildings: you spawn with an SMG, a shotgun and a grenade, and respawn automatically after 3 seconds. The mystery box is still there.
  - **Chainsawman**: one random player gets the chainsaw (and runs a bit faster), everyone else is unarmed and has to survive 5 minutes. A caught survivor watches the chainsaw until the end of the round. No survivors left: the chainsaw wins.
  - Timer and objective at the top of the screen, scoreboard and end screen adapted to each mode.
- **Bots**:
  - More human aim: the crosshair drifts and has to settle back, especially on easy (slower reflexes, short bursts). Easy bots are now actually easy.
  - They walk around buildings (sandbags, turrets…) instead of pushing into them: their navigation is updated when something is built or destroyed.
  - They play the new modes: hunting in deathmatch, chasing or fleeing in Chainsawman.

#### Fixes
- Fewer stutters: fewer memory allocations every frame (turrets, bullets, rockets, grenades, build tool, death camera, bots).
- The chat no longer triggers a warning at startup.

[Download this version](../../releases/tag/v0.0.8-prealpha)

</details>

<details>
<summary><b>0.0.75</b> (December 14, 2026)</summary>

**Not multiplayer-compatible with 0.0.7**: everyone needs to update. Auto-update from the main menu works as usual.

#### New
- **Bots**: when hosting, tick "Fill with bots" and pick their difficulty (easy, medium, hard). They fill the free slots up to the max player count and leave when a player joins; teams stay balanced.
  - Difficulty affects aim and movement: accuracy, reflexes, field of view, headshots, dodging, and bunny hopping with air-strafing on hard.
  - They build their base and adapt it to the match: they fortify when they're losing or when their reactor is under attack, push forward with repeaters, spawns and turrets when they're winning, and reinforce the least defended entrances of their base. They take into account what their teammates (humans included) have already built.
  - When the fight stays stuck in one spot, some attackers flank through the least guarded route, and defenders cover the neglected entrances.
  - They buy weapons and armor at the armory and rebuild the reactor if it's destroyed.
  - Host: Esc > Administration > max bots, difficulty, kick a bot, give or remove credits.
- **Assists**: dealing at least 20 damage to an enemy in the 10 seconds before a teammate finishes them off earns **100 credits**. New ASSISTS column on the scoreboard (1 point per assist, 2 per kill).
- **Name under the crosshair**: the name of the player you're aiming at shows under your crosshair, in their team color.
- **Stairs**: on Jupiter and Wawel Lab, stairs are now smooth to climb, like on MTP 2132. Handrails on Wawel Lab stairs.

#### Fixes
- The "The reactor is under attack!" message now only shows for the team whose reactor is being hit, and no longer on every bullet.

[Download this version](../../releases/tag/v0.0.75-prealpha)

</details>

<details>
<summary><b>0.0.7 "Gambler Update"</b> (December 11, 2026)</summary>

**Not multiplayer-compatible with 0.0.6**: everyone needs to update. Auto-update from the main menu works as usual.

#### New
- **Mystery box**: an indestructible box appears every round on a randomly picked spot (1 on Jupiter, 5 on MTP 2132, 4 on Wawel Lab). Press E to open it: **650 credits**, an animated roll, then 8 seconds to take the item (only the player who paid can take it).
  - Sniper rifle (5%): one shot to the chest or head kills, even through normal armor, scope on right click.
  - Frag grenades (10%): 3 grenades that burst into explosive fragments.
  - Laser shotgun (10%): automatic, 8 beams per shot.
  - Laser chainsaw (10%): melee, double damage to buildings.
  - Mega armor (6%): 150 points that absorb all damage.
  - Radar (10%): a screen showing every player within 45 m.
  - Minigun (9%): huge fire rate after a spin-up, but you move slowly.
  - Railgun or incendiary launcher (10% each): free if you land on them.
  - Nothing at all (20%). Good luck.
- **New map: MTP 2132**, a megacity in daylight under a ceiling of smog.
  - Symmetrical: each base is a T3 tram depot, with the reactor locked inside its substation.
  - One avenue, two streets and alleys, buildings you can enter on two floors, linked by skybridges.
  - Broken upper-floor windows to shoot down into the street, and the "Place de la Comédie" station in the middle.
- **Spawn point choice**: when you pick a team during a round, you now choose where to spawn, with no wait.
- Wawel Lab neon signs are now in Polish.

#### Fixes
- You now climb curbs and steps when walking at an angle, and no longer get stuck in a doorway in front of a curb.

[Download this version](../../releases/tag/v0.0.7-prealpha)

</details>

<details>
<summary><b>0.0.6</b> (December 11, 2026)</summary>

Project Pinnacle is now **Momentum**. **Not multiplayer-compatible with 0.0.56**: everyone needs to update. Auto-update from the main menu works as usual, and your settings carry over.

#### New
- **New name: Momentum** (title, menus, loading screen). The files keep the old name (`ProjectPinnacle.exe`) so auto-update keeps working.
- **Admin tools for the host**: Esc > Administration.
  - Mute a player: their chat messages are no longer sent.
  - Kick, or ban: a banned player can't come back (Steam account, or IP address). Bans can be lifted from the same screen.
  - Change the map right away.
  - Start a kick or map vote: 30 seconds, F1 yes / F2 no (rebindable), a majority of connected players is needed.
- **"Join the Discord" button** in the main menu.

#### Fixes
- **Language switching**: in French, menus stayed in English while loading screens followed your choice. Both now follow the chosen language.
- The first time you change the language, movement keys switch to ZQSD (French) or WASD (English).

[Download this version](../../releases/tag/v0.0.6-prealpha)

</details>

<details>
<summary><b>0.0.56</b> (December 10, 2026)</summary>

Small update. Multiplayer-compatible with 0.0.55.

- **English version**: Settings > Game > Language / Langue. The change applies instantly. By default the game uses your Windows language.
- **"Main menu" loading screen** when returning to the menu, instead of the map name.

[Download this version](../../releases/tag/v0.0.56-prealpha)

</details>

<details>
<summary><b>0.0.55</b> (December 10, 2026)</summary>

Steam must be running, and everyone must have version 0.0.55.

**From this version on, the game updates itself**: an "Update" button appears in the main menu when a new version is published. (0.0.5 did not have this system yet: install 0.0.55 by hand one last time.)

#### New
- **Auto-update** from the main menu.
- **Loading screen**: map name, progress, tips.
- **Adjustable bloom**: none, low, medium, high (medium by default).

#### Performance
- Far fewer stutters: reworked memory management, player unsticking spread over time, lighter space battle in the sky.
- Ultra runs much more smoothly. Lamps hidden behind a wall are turned off, and shadows are computed on a simplified version of the scenery.

#### Graphics
- Lamp shadows, for players and buildings too.
- No more room corners darkened for no reason.
- Realistic materials: floor tiles, painted walls, acoustic ceiling, worn steel, chipped paint, rust.
- Marks from bullet impacts, laser burns and explosions.

#### Wawel Lab
- Human-height ceilings, tiled drop ceilings and hanging neon lights.
- Sliding doors between corridors and rooms. In the destroyed rooms, some are jammed half open (you can get through).
- Airlocks with a door at the exits to the dunes.
- Hole near the Atrium closed.

#### Fixes
- The chat shows up again (T for everyone, Y for the team).

[Download this version](../../releases/tag/v0.0.55-prealpha)

</details>

<details>
<summary><b>0.0.5</b> (December 10, 2026)</summary>

Steam must be running, and everyone must have version 0.0.5.

#### Armor
- **Classic** (400): 50 points, absorbs 50% of all damage.
- **Laser** (350): 100 points, absorbs 80% of laser damage (blaster, laser assault rifle, railgun, laser turret, laser mine).
- **Ballistic** (350): 100 points, absorbs 80% of bullet, explosion and fire damage.
- Only one at a time, with a vest visible on the soldier.

#### New weapons
- **Light machine gun** (900): 75-round magazine, powerful but inaccurate while moving.
- **Laser assault rifle** (750): accurate, laser damage.
- **Incendiary launcher** (900): the grenade bounces once, then leaves 6 s of fire, very effective against buildings.
- **Claymore** (250): placed on the ground, goes off when an enemy walks in front of it.

#### New buildings
- **Laser mine**: needs power, explodes when an enemy crosses it.
- **Turret amplifier**: nearby turrets fire faster.
- **Ballistic converter**: nearby turrets fire bullets instead of lasers.
- A turret only uses the closest module.
- **Ladder**, in the fortifications.
- A transparent bubble shows the range while placing.

#### Balance
- All weapons, turrets and the economy have been reworked.
- 400 starting credits.

#### Multiplayer and rules
- Hosting through Steam only (relay, no port to open).
- Public games and friends' games are visible again. A game running another version is flagged.
- A team loses when all its players are dead and no spawn point is still powered. The team is warned beforehand.

#### Fixes
- Esc works while dead, and you can vote while dead.
- Tab is disabled in menus, and the text of the Join menu no longer shows vertically.
- Wawel Lab stairs (no need to jump halfway up anymore).
- Darker destroyed rooms, fewer ceiling lamps.
- The healing pad no longer heals at full health, and gives a medikit back if you have none left.

[Download this version](../../releases/tag/v0.0.5-prealpha)

</details>

<details>
<summary><b>0.0.45</b> (December 10, 2026)</summary>

**Not multiplayer-compatible with 0.0.42**: everyone needs to move to 0.0.45.

#### Rebalancing
- **Turrets**: 375 HP (-25%).
- **Death**: you get back 25% of the value of the gear you carried (weapons, grenades, rocket launcher, remaining armor).

#### Armory
- **Left click** = buy, **right click** = sell back at **100% of the price** (armor in proportion to what is left).
- Menu sorted by category: Weapons, Explosives, Protection, Support.

#### Building
- Menu sorted by category: Power, Defense, Fortifications, Support.
- **You can't build inside a wall, on a roof or in a space that is too small**: the ghost turns red and the reason shows under the crosshair. Sandbags and the laser barrier can touch walls on their sides (to close off a corridor) and a low ceiling on top.
- A refused placement no longer triggers the cooldown.
- **Sandbags can be built anywhere**: they need no power.
- **The mouse wheel always rotates the building**, even if it is bound to jump for bunny hopping.

#### Fixes and interface
- Fixed the small freeze on the first blaster shot.
- Centered end screen, with an **animated random draw** when the map vote is tied.

[Download this version](../../releases/tag/v0.0.45-prealpha)

</details>

<details>
<summary><b>0.0.42</b> (December 10, 2026)</summary>

**Not multiplayer-compatible with 0.0.2**: everyone needs to move to 0.0.42.

#### New
- **New map: Wawel Lab**. A white science lab with rounded shapes, on a moon of white sand dunes. The map is asymmetrical and 3 times bigger than Jupiter: blue base in the west, red base in the east.
  - **Round domed rooms**: atrium with a balcony and a spiral staircase, observatory, cryogenics.
  - Rounded, bent **corridors**, rounded doors, crawl ducts.
  - **Destroyed rooms** on fire, with breaches in the ceiling.
  - **Outdoor path** under a space battle, with a view of the planet and satellite dishes on the roofs.
- **The former "Station" map is now called Jupiter.**
- **Map choice** in *Host a game*.
- **Vote for the next map** at the end of the round (15 s).
- **Chat**: T = everyone, Y = team.
- **Rocket launcher** and **damage by body zone** (head ×2, legs ×0.75).
- **Corpses**: they fall away from the shot, stay for a while, then sink into the ground.
- **Heavy machine gun**: sight slot at eye level.
- **Shotgun**: you can see the pump move, at a slower pace.
- **Blaster**: 10-round magazine.
- **Fixed camera** on the outdoors during team selection (Wawel Lab).

[Download this version](../../releases/tag/v0.0.42-prealpha)

</details>

<details>
<summary><b>0.0.2</b> (December 9, 2026)</summary>

**Not multiplayer-compatible with 0.0.1**: everyone needs to move to 0.0.2.

#### New
- **Graphics ×5**: about 5 times more polygons on the map and models. Rounded edges, smooth shapes, finer rock, cables, pipes and bolts in the station. More detailed soldiers, weapons and buildings.
- **New setting** Settings > Graphics > *Geometric detail* (Low / Medium / High, applied at the next launch): lower it on modest PCs.
- **Central room redone**: a low rock vault, as if dug into the asteroid, with rock outcrops in the corners and on the walls.
- **Scoreboard** (hold Tab): reactor state and players alive for each team; for each player: points, kills, deaths, buildings destroyed, ping.
- **Player name**: Settings > Game > Name (empty = Steam name). Kill messages show player names.

#### Reminders from 0.0.1
Mannable heavy machine gun (E), shotgun, 300 starting credits (+200 per kill, +100 per building destroyed), respawn after 5 s, 2 keys per action (mouse wheel included).

#### December 9 update (same version)
- **More energetic in-game music**: 3 new electro tracks (128 to 144 BPM).
- **Bhop you can feel**: FOV kick and flash on every successful hop, camera tilt while air-strafing, higher-pitched wind, jump sound that rises with speed, "+N" counter and "BHOP xN" streak, music that speeds up by up to 25%.
- **Leaving a game** correctly returns to the main menu.
- **Map**: everything visible now has collision, you no longer get stuck in walls or under pipes at high speed; floating sign replaced with billboards.

Multiplayer-compatible with the original 0.0.2, but everyone should take this update.

[Download this version](../../releases/tag/v0.0.2-prealpha)

</details>

<details>
<summary><b>0.0.1</b> (December 9, 2026)</summary>

First public test version. Very early: placeholder graphics (graybox), expect balance issues and bugs.

#### Content
- 2 teams, base building (reactor, spawns, turrets, armory, healing pad, repeater, sandbags, laser fields, mannable heavy machine gun)
- Weapons: blaster, SMG, shotgun, railgun, grenades, medikit
- Source-style movement (bunny hop, air-strafe, crouch-jump)
- Victory: the enemy team has no reactor, no living player and no spawn point left

[Download this version](../../releases/tag/v0.0.1-prealpha)

</details>

## About AI
For now, I'm developing Momentum on my own with help from Claude, an AI, mostly for writing code. The current graphics are placeholders: simple shapes generated by code, until real models are made.

In the long run, nothing you see in the game will be made by AI: only the code will stay AI-assisted. I'm against taking work away from artists, so the final models, textures and visual identity will be made by people.

Textures: [ambientCG](https://ambientcg.com) (CC0).

This repository only contains downloadable builds, not the source code.
