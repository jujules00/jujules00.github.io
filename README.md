# Portfolio de Jules Minghi : une galaxie en 3D

**Le site : [jujules00.github.io](https://jujules00.github.io)**

[![Le portfolio : le nom Jules Minghi devant une galaxie spirale dont les étoiles sont les étapes du parcours](og.png)](https://jujules00.github.io)

Mon portfolio d'étudiant en BUT Réseaux & Télécommunications, parcours Cybersécurité, présenté comme un voyage : chaque étoile de la galaxie est une étape (profil, parcours, stage, compétences, projets, contact). On avance à la molette, au clavier ou en glissant sur l'écran, et on clique sur une étoile pour y aller. Le bouton « Mode lecture » affiche tout le contenu comme une page classique.

## Les huit stations

| # | Station | Ce qu'on voit en 3D |
|---|---|---|
| 1 | Accueil | la galaxie entière, avec une balise par station |
| 2 | Profil | une étoile et trois lunes pour mes centres d'intérêt |
| 3 | Parcours | une trajectoire avec un jalon par étape, parcourue par une comète |
| 4 | Stage | l'enregistreur embarqué, le tunnel chiffré et le serveur du client |
| 5 | Compétences | les cinq compétences du BUT en constellation, les outils en satellites |
| 6 | Projets d'école | un système planétaire, une planète par projet |
| 7 | Projets perso | un second système, avec mes anciennes boutiques en astéroïdes |
| 8 | Contact | un pulsar qui envoie un signal |

Chaque station a sa propre adresse (`#profil`, `#stage`, `#contact`…), qu'on peut partager directement.

## Comment c'est fait

- **Une seule page** : `index.html` contient le HTML, le CSS et le JavaScript. Pas d'étape de build, rien à installer.
- **Three.js r128**, chargé depuis cdnjs, et des shaders GLSL écrits à la main (surface des étoiles, atmosphère des planètes, tunnel chiffré).
- **Tout est généré au chargement** : jusqu'à 78 000 étoiles placées sur des bras spiraux, textures des planètes dessinées dans un canvas. Le site ne télécharge aucune image.
- **Le texte reste du vrai HTML** : les moteurs de recherche, les lecteurs d'écran et le mode lecture lisent le même contenu que la vue 3D.

## Accessibilité et performances

- Navigation complète au clavier : flèches, Début, Fin. Après chaque trajet, le focus passe au titre de la nouvelle station.
- Le réglage système « réduire les animations » est respecté : un fondu remplace le vol, et plus rien ne tourne.
- Qualité adaptative : sous 40 images par seconde, la résolution baisse, puis le nombre d'étoiles.
- Sans WebGL, ou si Three.js ne se charge pas, le site s'ouvre directement en mode lecture.
- L'adresse e-mail est assemblée par le script, pour que les robots qui parcourent le code ne la trouvent pas.

## Lancer le site sur son ordinateur

Ouvrir `index.html` dans un navigateur suffit. Pour le servir comme en ligne :

```bash
git clone https://github.com/jujules00/jujules00.github.io.git
cd jujules00.github.io
python -m http.server 8000
```

Puis ouvrir <http://localhost:8000>.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | tout le site |
| `og.png` | l'aperçu affiché quand le lien est partagé (LinkedIn, Discord…) |
| `404.html` | la page « signal perdu » pour les adresses qui n'existent pas |
| `.nojekyll` | demande à GitHub Pages de publier les fichiers tels quels |

## Crédits

[Three.js](https://threejs.org) (licence MIT) · polices Unbounded, Hanken Grotesk et JetBrains Mono ([Google Fonts](https://fonts.google.com), licence OFL) · logo GitHub issu des [Octicons](https://github.com/primer/octicons) (licence MIT).

Mes projets sont présentés plus en détail sur [mon profil GitHub](https://github.com/jujules00).
