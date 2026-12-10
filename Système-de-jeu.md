### Vitesse de Déplacement

La vitesse de déplacement est de **5 unité/secondes**.

cette vitesse est multiplier soit **0.016, 0.0333 ou 0.0083** (en fonction du nombre de fps) * **1**.

avec une **limitation de vitesse a 100**.

### Bière 

Le joueur **possède un plateau remplis de choppe de bière** qui devra **servir a des clients** tout en **esquivant les clients agités** sur la route. Le joueur peut **perdre de la bière** en se faisant **toucher par des jets d’objets** et **ne peut pas récupérer de la bière sur le chemin**.

Si le joueur fait **trop de mouvement**, il peut se retrouver à **perdre de la bière**. 

A la fin de la partie le score du joueur **comptabilise le pourcentage de bière restante**.

### Vies

la vie est représenter par un **slider de Bière** sur le coté droit avec **une valeur de 100**.

Perds de la bière si le joueur fait trop de mouvement a **hauteur de 5 unités**. 

si le joueur se fait toucher par un objet il perd 33%.

### Scoring 

le scoring va être **basé sur le pourcentage de bière restante** du joueur + **un multiplicateur d'objets esquivés** qui se crée à partir de 2 objets esquivés (qui peut être brisé si le joueur se prend un coup) et **gardera en compte le nombre du multiplicateur existant** a la fin de la partie. 

### Vitesse de jet D’objets : A venir

### Boucle de Gameplay

**Boucle Principale** : Avancer -> esquiver les objets -> Fin

**Boucle de progression** : Terminer le niveau -> Obtenir son score final -> Recommencer le niveau

**Boucle Macro** : Découvrir la taverne -> Livrer les différentes commandes -> Progresser à travers les niveaux -> Terminer son service


### Collectibles : A venir

### Mécanique ennemis

Lance des objets sur le joueur et la fréquence augmente de x tout les x secondes.
