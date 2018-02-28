Bienvenu sur le wiki de WasteAnnotationImage

# Introduction
WasteAnnotationImage est un site qui permet aux utilisateurs de se connecter et de parcourir des images de rue sur lesquelles il doit annoter les déchets qu'il voit. Ce travail est un "essai" en vu de la réalisation d'un travail de Bachelor visant à mesurer la propreté des villes.

# Cahier des charges
## Objectifs principaux
1. Système de login (avec utilisateur prédéfinis)
   * Créer une base de données d’utilisateurs
   * Création interface de login
2. Liste d’images disponibles
   * Créer une table(bd) pour les images
   * Création de l’interface pour visualiser les images de la base de donnée
   * Bouton "next" pour passer à l'image suivante 
3. Annotation d’image
   * Récupérer les coordonnées du clic sur l’image
   * Dessiner un rectangle ou un rond à l’emplacement du clic
   * Nommer/tagger la zone
   * Sauvegarder les coordonnées (x,y) de l'annotation dans une table de la base de donnée prévu à cette effet
## Objectifs secondaires
1. Système de création de compte
2. Intégration d’un tools pour annoter des images
3. Exporter la table d'annotation dans un JSON


