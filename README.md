# Vermifuge

Jeu d'artillerie tour par tour en 3D, jouable directement dans le navigateur, sur téléphone comme sur ordinateur. Des équipes de vers casqués s'affrontent sur une île destructible générée de façon procédurale : chaque partie a sa propre île, son thème et ses structures.

## Jouer

- **Sur itch.io** : https://nyxover.itch.io/vermifuge
- **Sur GitHub Pages** : https://nyxover.github.io/vermifuge/
- **En local** : ouvre `index.html` dans un navigateur moderne, ou sers le dossier avec n'importe quel serveur statique. Aucune installation, aucune dépendance à télécharger : tout tient dans un seul fichier.

## Modes

- **Multi-joueurs local configurable** : 1 à 4 joueurs humains et 0 à 4 joueurs artificiels (IA), jusqu'à 6 équipes au total sur la même partie, chacun son équipe de vers, tour par tour sur le même écran. Solo contre l'IA (trois difficultés), duel entre humains, mêlée humains + IA, tout est possible depuis la config de partie.
- **En ligne par code unique** : l'hôte crée la partie et obtient un seul code court de 6 caractères ; tout le monde rejoint en tapant ce même code, jusqu'à 6 équipes, IA en complément au choix de l'hôte. Salon avec présence et équipes, code valable pour les revanches, si un invité se déconnecte, le chrono de son tour gèle 15 s le temps qu'il se reconnecte avec le même code et resynchronise la partie, sinon une IA prend son relais et l'équipe reste reprenable avec le code. Connexion pair-à-pair WebRTC via PeerJS (mise en relation et relais inclus).

## Ce qu'il y a dedans

- Îles procédurales destructibles : collines, volcan, plateau, crête, cuvette, dunes ; thèmes prairie, tropical, automne et désert ; ruines, cabane, phare, moulin animé, statue, épave…
- Collisions continues : les projectiles ne traversent plus les vers, et les vers se bloquent, glissent et se poussent entre eux.
- Vue FPS basculable à tout moment du tour, pour viser et se repérer.
- Stick analogique précis, barre verticale d'élévation au doigt, bouton jetpack sous le pouce droit, menu des armes repliable sur le bord de l'écran.
- Largages aléatoires d'armes en parachute, plus fréquents qu'avant, avec fréquence réglable dans la config de partie.
- Config de partie avant de jouer : nombre de largages, nombre de vers par équipe, et les autres réglages de la manche.
- Caméra libre : les déplacements de caméra ne contraignent plus à faire un 360° autour du ver actif. À chaque début de tour, la caméra revient à sa configuration par défaut, en troisième personne derrière le ver actif (angle, hauteur et zoom d'origine).
- Mines déjà posées sur le terrain dès le début de la partie, placées aléatoirement, vraies et factices mélangées : impossible de savoir lesquelles explosent avant de marcher dessus.
- 3 secondes pour fuir après avoir posé une dynamite ou une mine, avant l'explosion.
- Mort subite : l'eau monte en fin de partie, et des événements catastrophiques aléatoires se déclenchent quand la partie devient trop longue ou qu'une équipe a perdu 85 % de ses points de vie.
- Palmarès de fin de partie : tableau des meilleurs joueurs, chaque ligne aux couleurs du joueur concerné, avec des titres tirés au hasard selon le déroulement de la partie (joueur le plus con, le plus d'extrême droite, le plus précis, le plus bourré, et d'autres récompenses du même tonneau).
- Répliques aléatoires des vers en début et fin de tour, avec des voix pitchées à +3, et bruitages plus drôles et de meilleure qualité.
- Animations des armes pendant les déplacements : le mouton gigote quand on marche avec, et pour « Appelle ta mère », le ver pleure à grosses larmes en se frottant les yeux pendant qu'il avance.
- Deux options de rendu indépendantes, cachées dans les options, activables l'une sans l'autre, les deux ensemble, ou aucune : le fake DLSS 5 (basse résolution interne, lissage et netteté caricaturaux, badge à l'écran) et le mode cinématique procédural inspiré de l'image de référence de Pierre (rendu entre Pixar et Unreal Engine 5 en pleine résolution : vers lisses et brillants, herbe dense et lumineuse, eau turquoise, lumière dorée, ombres douces), entièrement généré par code, sans pack de textures. Quand les deux sont éteints, les graphismes originaux sont préservés tels quels : c'est le mode performance, toujours jouable.
- Interface responsive : menu et config de partie adaptatifs, du grand écran au téléphone, sans boutons coupés ; le titre « Vermifuge » est affiché partout.
- Caméra souris sur PC : double-clic pour passer en caméra automatique façon jeu 3D (pointer lock, la souris fait tourner la caméra autour du ver actif), re-double-clic ou Échap pour retrouver le curseur et les boutons d'interface.
- Voix des vers moins robotiques : répliques plus naturelles, pitch et débit variés par ver.
- Vers polymorphes : à chaque partie, les vers d'une équipe sont visiblement différents (taille, corpulence, accessoires, expressions, teinte à peine touchée), dont un « ahuri » aux grands yeux écarquillés et au gros museau.

## Arsenal

Bazooka sensible au vent, grenade rebondissante, fusil à mire laser, dynamite, Uzi, minigun, flash-ball (1 point de dégât, mais il rameute 10 CRS qui matraquent la cible en groupe, 3 fois, 22 points de vie par coup de matraque), bombe à grappes, mine de proximité, frappe aérienne à visée au marqueur, Grenade Sainte, Super Mouton volant, banane boomerang, rayon anti-gravité, mouton kamikaze téléguidé, pluie de godasses, solo de basse vibratoire, appel d'agents en lunettes noires, jetpack, hache qui coupe un ver, ennemi ou de sa propre équipe, en deux moitiés jouables, rouge à lèvres qui recrute un ennemi d'un bisou (largages uniquement), grappin pour tirer vers soi un ver, un objet ou un bonus, PowerMecha (largage uniquement : le ver lève le poing, un mécha aléatoire — Gundam, Evangelion, Megazord ou armure D.Va — tombe en parachute à côté de lui et il le pilote 10 secondes, marche qui écrase le terrain, arme propre à chaque mécha, jet limité, éjection en confettis), et « Appelle ta mère » : le ver sort son téléphone en pleurant, sa mère débarque, une fois et demie plus grande, carré blanc à la main, et met une claque du revers de la main au ver visé, qui décolle à vitesse ×10 hors de la carte.

## Contrôles

- Tactile : stick analogique, barre d'élévation, boutons d'action, menu des armes sur le bord gauche.
- Clavier : flèches ou ZQSD pour bouger et tourner, R/F pour la visée, V pour le zoom du fusil, C pour la vue FPS, M pour le menu des armes, Échap ou P pour la pause.
- Manette Xbox, PlayStation (DualShock/DualSense) et Switch (Pro Controller, Joy-Con) : stick gauche pour bouger et piloter le PowerMecha, stick droit pour la caméra, bouton du bas (A / ✕ / B) tirer et valider, bouton de droite (B / ○ / A) sauter et annuler, bouton de gauche (X / □ / Y) jetpack, bouton du haut (Y / △ / X) vue FPS, épaules (LB/RB, L1/R1, L/R) changer d'arme, gâchettes (LT/RT, L2/R2, ZL/ZR) zoom de mire et tir, Start/Options/+ pause, Select/Share/− recentrer la caméra, croix pour naviguer dans les menus et viser fin. Les boutons affichés dans l'aide et à l'écran suivent la manette détectée dès la première action (Xbox par défaut).
- Paramètres : volume, qualité graphique, sensibilité caméra, temps par tour, vent, aide de trajectoire, secousses d'écran.

## Sauvegarde

Ce dépôt est la sauvegarde du jeu développé avec Muse. Le fichier `index.html` est l'export complet et autonome de la version jouable.

## Soutien

Vermifuge est gratuit, paye ce que tu veux sur itch.io : https://nyxover.itch.io/vermifuge

Si le jeu te fait marrer, tu peux aussi soutenir son développement avec un don sur Ko-fi : https://ko-fi.com/nyxover

Rewards itch.io : ton nom dans les crédits du jeu dès 5 €, propose une arme délirante dès 10 €, intégrée dans une prochaine vague si elle colle au jeu, avec ton nom à côté dans les crédits.
