# so_long — Jeu 2D en C (MiniLibX)

Jeu d'exploration 2D en vue de dessus développé en **C** avec la bibliothèque **MiniLibX**.

### Fonctionnalités
- **Validation de carte (`.ber`) :** vérification de la forme rectangulaire, de l'encadrement par des murs et de l'accessibilité de tous les objets et de la sortie via un algorithme de parcours (*Flood Fill*).
- **Boucle graphique :** affichage de sprites XPM, compteur de mouvements en temps réel et gestion propre des événements clavier et de la fermeture de fenêtre.

### Compilation & Lancement

```bash
make
./so_long maps/level1.ber
```

### Stack
<kbd>C</kbd> <kbd>MiniLibX</kbd> <kbd>Flood Fill</kbd> <kbd>Makefile</kbd>
