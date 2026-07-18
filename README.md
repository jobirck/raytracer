# Raytracer

Ce projet est un moteur de rendu 3D basé sur la technique du lancer de rayons (Raytracing). Il a été réalisé par notre groupe dans le cadre du projet Epitech **Raytracer**. L'objectif principal était de concevoir un programme capable de générer des images de synthèse à partir de descriptions mathématiques de scènes, en simulant le parcours de la lumière.

## Ce que nous avons accompli

Pour ce projet, notre équipe a choisi de concevoir une architecture hautement modulaire en **C++20**. Nous avons construit le moteur autour d'un système de plugins (bibliothèques dynamiques `.so`), ce qui permet d'isoler chaque fonctionnalité et d'ajouter de nouveaux éléments mathématiques ou optiques sans jamais toucher au cœur du raytracer.

### 1. Architecture et Parsing
- **Chargement dynamique (DLLoader)** : Nous avons développé un chargeur de bibliothèques partagées pour instancier dynamiquement nos Primitives, Matériaux et Lumières à l'exécution.
- **Parsing JSON** : La lecture et la configuration des scènes (caméra, objets, paramètres de rendu) s'effectuent intégralement depuis des fichiers `.json`.

### 2. Primitives Géométriques Implémentées
Notre moteur résout les équations d'intersection (Hit Records) et calcule les normales pour une variété de formes mathématiques. Les primitives que nous avons gérées sont :
- **Sphère** (`SpherePrimitive`)
- **Plan** (`PlanePrimitive`)
- **Cylindre** (`CylinderPrimitive`)
- **Cône** (`ConePrimitive`)
- **Rectangle / Quadrilatère** (`RectPrimitive`)

### 3. Lumières
Nous avons intégré différents modèles d'éclairage pour illuminer nos scènes :
- **Lumière Ambiante** (`AmbientLight`) : Une intensité lumineuse de base appliquée à toute la scène.
- **Lumière Ponctuelle** (`PointLight`) : Émission de lumière dans toutes les directions depuis un point précis de l'espace.
- **Lumière Directionnelle** (`DirectionalLight`) : Simulation de sources lumineuses infiniment éloignées (comme le soleil) émettant des rayons parallèles.
- **Lumière Colorée** (`ColoredLight`) : Permet de teinter l'éclairage pour créer des ambiances.

### 4. Matériaux et Optique
Le groupe a implémenté les comportements physiques suivants lors de la rencontre entre un rayon et une primitive :
- **Flat** (`FlatMaterial`) : Couleur unie simple sans calculs d'ombrage.
- **Phong** (`PhongMaterial`) : Implémentation du modèle d'illumination de Phong (incluant l'ambiante, la diffusion et les reflets spéculaires brillants).
- **Métal / Réflexion** (`MetalMaterial`, `ReflectionMaterial`) : Calcul des vecteurs de réflexion pour créer des surfaces réfléchissantes et des miroirs.
- **Transparence** (`TransparentMaterial`) : Gestion de la réfraction pour les matériaux comme le verre ou l'eau.

### 5. Optimisations et Qualité de Rendu
- **BVH (Bounding Volume Hierarchy)** : Pour rendre le moteur performant sur des scènes complexes, nous avons mis en place un arbre de partitionnement spatial. Cela nous évite de tester naïvement l'intersection d'un rayon avec chaque objet de la scène.
- **Anti-Aliasing** (`Antialazing`) : Nous avons développé un système de multi-échantillonnage (MSAA configurable de 2x à 16x) pour lisser les bords de nos objets.
- **Affichage en Direct (SFML)** : En plus de la génération classique de fichiers images au format `.ppm`, nous avons intégré la SFML pour afficher le rendu de la scène pixel par pixel en temps réel dans une fenêtre.

## Compilation et Utilisation

```bash
# Compilation complète (binaire principal + création des plugins .so)
make

# Lancer un rendu simple et exporter le résultat en image (.ppm)
./raytracer test_files/test_file.json

# Lancer le rendu avec l'affichage graphique en direct (SFML) et de l'anti-aliasing 4x
./raytracer test_files/test_file.json --display --aa 4
```

## Aperçu du rendu

*(Note : Les images générées par le programme sont au format `.ppm` et se trouvent dans le dossier `screenshots/`. Voici un exemple de rendu une fois converti au format PNG/JPG)*.

![Aperçu d'un rendu](screenshots/render_example.png)

## Membres de l'équipe
- Jawed Lahrouri
- Lucas Lhomme
- Gregoire Fageot
- Joseph Birck
