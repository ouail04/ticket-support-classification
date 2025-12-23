# Classification automatique de tickets support

Ce projet vise à automatiser la classification de tickets support
à partir du texte des messages clients.

## Données
Le dataset contient 8469 tickets support réels.

## Mapping des classes
Les catégories originales du dataset ont été mappées vers des classes métier
afin de correspondre à un cas d’usage réel de classification de tickets support.

# Pourquoi il n'y a pas de cross-validation 
Une validation croisée pourrait être utilisée pour affiner l’évaluation,
mais un split train/test stratifié a été privilégié pour la simplicité
et la lisibilité du pipeline.
