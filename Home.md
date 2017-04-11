Bienvenue sur le site Wiki pour le projet de Systèmes d'Exploitation!

# Introduction
Le but de cet projet est la creation d'une simulation d'un carrefour urbain - voitures et feux, avec fils d'éxecution.

Pour la réalisation de ce projet on utilise [pygame](https://www.pygame.org/news), parce qu'il est plus facile de mettre en œuvre l'aspect graphique.

[Presentation](https://www.dropbox.com/s/xx1uoxjtqwug16g/Simulation-dun-Carrefour-urbain.ppsx?dl=0)

# Ce que nous voulons atteindre
* une application interactible qui permet de changer la couleur des feux de signalisation en temps réel

# Comment nous allons l'implémenter
* chaque voiture représente une thread
* quand une voiture sort de l'intersection le thread est utilise pour une autre voiture (object pooling)
* les voitures se déplacent "framerate" indépendants
* quand une voiture atteint le feu elle va attendra la couleur verte

