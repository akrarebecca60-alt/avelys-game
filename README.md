# Avélys 3D - Jeu de Simulation de Vie

Une application web cozy de simulation de vie en 3D avec une esthétique pastel.

## Technologies
- HTML5
- JavaScript
- Three.js (WebGL)
- Tailwind CSS (via CDN)

## Structure du Projet

```
src/
├── index.html      # Interface 3D principale
├── css/
│   └── style.css   # Styles avec thème pastel
└── js/
    └── app.js      # Logique du jeu 3D avec Three.js
```

## Fonctionnalités 3D Implémentées

### Monde 3D
- 4 biomes visuels (Forêt, Montagnes, Prairie, Plage)
- Sol étendu avec fog
- Éclairage dynamique

### Personnage Animé
- Mesh capsule avec tête et cheveux
- Animation idle (légère pulsation de taille)
- Animation de marche (oscillation de rotation)
- Bob vertical quand immobile

### Contrôles
- Pointer Lock pour la vue FPS
- Déplacement WASD
- Saut avec Espace
- Collecte de ressources avec clic gauche
- Inventaire avec touche E

## Contrôles
- **E** : Ouvrir/fermer l'inventaire
- **WASD** : Se déplacer
- **Espace** : Sauter
- **Clic gauche** : Collecter des ressources

## Lancement

Ouvrez `src/index.html` dans un navigateur web moderne.