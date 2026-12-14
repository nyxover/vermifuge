# Vermifuge

Jeu d'artillerie tour par tour en 3D, jouable directement dans le navigateur, sur téléphone comme sur ordinateur. Deux équipes de vers casqués s'affrontent sur une île destructible générée de façon procédurale : chaque partie a sa propre île, son thème et ses structures.

## Jouer

Ouvre `index.html` dans un navigateur moderne, ou sers le dossier avec n'importe quel serveur statique. Aucune installation, aucune dépendance à télécharger : tout tient dans un seul fichier.

## Modes

- **Solo contre l'IA** : trois difficultés.
- **2 joueurs sur le même écran**.
- **En ligne expérimental** : pair-à-pair WebRTC, même Wi-Fi ou à distance, avec codes d'invitation et de réponse à copier-coller. Pas de serveur relais : certains réseaux stricts peuvent bloquer la connexion directe, le même Wi-Fi ou un partage de connexion reste le plus fiable.

## Ce qu'il y a dedans

- Îles procédurales destructibles : collines, volcan, plateau, crête, cuvette, dunes ; thèmes prairie, tropical, automne et désert ; ruines, cabane, phare, moulin animé, statue, épave…
- Collisions continues : les projectiles ne traversent plus les vers, et les vers se bloquent, glissent et se poussent entre eux.
- Vue FPS basculable à tout moment du tour, pour viser et se repérer.
- Stick analogique précis, barre verticale d'élévation au doigt, bouton jetpack sous le pouce droit, menu des armes repliable sur le bord de l'écran.
- Largages aléatoires d'armes en parachute, plus fréquents qu'avant, avec fréquence réglable dans la config de partie.
- Config de partie avant de jouer : nombre de largages, nombre de vers par équipe, et les autres réglages de la manche.
- Caméra libre : les déplacements de caméra ne contraignent plus à faire un 360° autour du ver actif.
- Mines déjà posées sur le terrain dès le début de la partie, placées aléatoirement, vraies et factices mélangées : impossible de savoir lesquelles explosent avant de marcher dessus.
- 3 secondes pour fuir après avoir posé une dynamite ou une mine, avant l'explosion.
- Mort subite : l'eau monte en fin de partie, et des événements catastrophiques aléatoires se déclenchent quand la partie devient trop longue ou qu'une équipe a perdu 85 % de ses points de vie.

## Arsenal

Bazooka sensible au vent, grenade rebondissante, fusil à mire laser, dynamite, Uzi, minigun, flash-ball (1 point de dégât, mais il rameute 10 CRS qui matraquent la cible en groupe, 3 fois, 22 points de vie par coup de matraque), bombe à grappes, mine de proximité, frappe aérienne à visée au marqueur, Grenade Sainte, Super Mouton volant, banane boomerang, rayon anti-gravité, mouton kamikaze téléguidé, pluie de godasses, solo de basse vibratoire, appel d'agents en lunettes noires, jetpack, hache qui coupe un ver en deux moitiés jouables, rouge à lèvres qui recrute un ennemi d'un bisou (largages uniquement), grappin pour tirer vers soi un ver, un objet ou un bonus, et « Appelle ta mère » : le ver sort son téléphone en pleurant, sa mère débarque, une fois et demie plus grande, carré blanc à la main, et met une claque du revers de la main au ver visé, qui décolle à vitesse ×10 hors de la carte.

## Contrôles

- Tactile : stick analogique, barre d'élévation, boutons d'action, menu des armes sur le bord gauche.
- Clavier : flèches ou ZQSD pour bouger et tourner, R/F pour la visée, V pour le zoom du fusil, C pour la vue FPS, M pour le menu des armes, Échap ou P pour la pause.
- Paramètres : volume, qualité graphique, sensibilité caméra, temps par tour, vent, aide de trajectoire, secousses d'écran.

## Sauvegarde

Ce dépôt est la sauvegarde du jeu développé avec Muse. Le fichier `index.html` est l'export complet et autonome de la version jouable.
