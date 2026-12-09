### Vies

la vie est représenter par un slider de Bière sur le coté droit avec une valeur de 100.

Perd de la bière si le joueur fait trop de mouvement a hauteur de 5. 

si le joueur se fait toucher par un objet il perd 33%.


### Vitesse de Déplacement

La vitesse de déplacement est de 5.

cette vitesse est multiplier soit 0.016, 0.0333 ou 0.0083 (en fonction du nombre de fps) * 1.

avec une limitation de vitesse a 100.


### Bière 

si le joueur fait trop de mouvement, il peut se retrouver à perdre de la bière. Le joueur peut perdre de la bière en se faisant toucher par des jets d’objets et ne peut pas récupérer de la bière sur le chemin. a la fin de la partie le score du joueur comptabilise le pourcentage de bière restante.


### Scoring 

le scoring va être basé sur le pourcentage de bière restante du joueur + un multiplicateur d'objets esquivés qui se crée à partir de 2 objets esquivés (qui peut être brisé si le joueur se prend un coup) et gardera en compte le nombre du multiplicateur existant a la fin de la partie. 

### Phases du jeu 

Phase 1: “Tutoriel” La vitesse du personnage sera modéré, les objets qui arriveront sur lui seront au ralentis et en très forte surbrillance, différentes indications seront montré au joueurs pour le guider dans ses mouvements

Phase 2 :  Le personnages augmente légèrement de vitesse, et les indications de direction disparaisse, le ralentis des objets balancé est enlevé, seul la surbrillance reste

Phase 3: Lorsque les deux premières étapes sont passées, le personnage se met à courir plus vite, il y a plus d'objets à éviter et quasi plus aucune aide du jeu. 

### Vitesse de jet D’objets : 

### Mécanique 

Le gameplay repose sur une boucle simple  course -> esquives d'objet -> fin 

### Collectibles 

### Mécanique ennemis
Lance des objets sur le joueur et la fréquence augmente de x tout les x secondes.
