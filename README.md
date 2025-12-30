# Classification automatique de tickets support

Ce projet vise à automatiser la classification de tickets de support client
à partir du texte des messages envoyés par les utilisateurs.
L’objectif est de router automatiquement chaque ticket vers le service métier approprié.


## Données (1)

Le premier dataset utilisé contient 8 469 tickets support.
Une analyse exploratoire a été menée afin d’évaluer la qualité des données
et la cohérence entre le contenu textuel et les labels associés.

### Mapping des classes
Les catégories originales du dataset ont été mappées vers des classes métier
afin de correspondre à un cas d’usage réel de classification de tickets support.

### Pourquoi il n’y a pas de validation croisée
Une validation croisée aurait pu être utilisée pour affiner l’évaluation,
mais un découpage train/test stratifié a été privilégié pour la simplicité
et la lisibilité du pipeline expérimental.

### Résultats
Plusieurs approches ont été testées sur ce premier dataset :
- TF-IDF avec mapping des classes
- TF-IDF sans mapping
- SVM linéaire

Aucune de ces méthodes n’a donné de résultats satisfaisants.
Une analyse qualitative des données a montré une incohérence importante
entre le contenu des textes et les labels associés.
De nombreux tickets ne contiennent aucun indicateur clair permettant
d’identifier leur catégorie, rendant la prédiction fiable impossible.

Ce problème est attribué à un fort bruit dans les labels.
En conséquence, ce dataset n’a pas été retenu pour la suite du projet.

## Données (2)

Un second dataset plus structuré a été utilisé.
Il contient 28687 tickets support et 16 variables descriptives.

Pour l’apprentissage seules les colonnes suivantes ont été conservées :
- subject
- body

Ces deux champs correspondent au texte rédigé par le client.
La colonne 'queue' a été utilisée comme label, car elle représente
les catégories métier à prédire.

Le dataset étant multilingue, seuls les tickets en anglais ont été conservés,
ce qui représente 16338 tickets, afin d’éviter le bruit linguistique.

## Classes à prédire (configuration 1)

Les catégories initiales sont les suivantes :

- Technical Support
- Product Support
- Customer Service
- IT Support
- Billing and Payments
- Returns and Exchanges
- Service Outages and Maintenance
- Sales and Pre-Sales
- Human Resources
- General Inquiry

### Résultats
Le modèle atteint une accuracy globale de 53 % sur 10 catégories métier.
Les meilleures performances sont observées pour les classes
Billing and Payments, Technical Support et Service Outages,
dont le vocabulaire est plus spécifique.
Les erreurs de classification concernent principalement
des catégories sémantiquement proches, ce qui reflète la complexité réelle
des tickets de support client.

## Classes à prédire (configuration 2)

Afin de réduire l’ambiguïté sémantique et de se rapprocher
d’un cas d’usage métier réaliste, les catégories suivantes ont été regroupées
en une seule classe appelée **Support** :
- Technical Support
- Product Support
- IT Support

Les classes très minoritaires (General Inquiry, Human Resources,
Sales and Pre-Sales) ont été exclues de l’analyse.

Les classes finales sont donc :
- Support
- Customer Service
- Billing and Payments
- Returns and Exchanges
- Service Outages and Maintenance

### Résultats
Après regroupement des classes et suppression des catégories minoritaires,
le modèle atteint une accuracy globale de 75 %.
La classe **Support** est identifiée avec un rappel très élevé (98 %),
ce qui correspond à un objectif de routage prioritaire des tickets.
Les confusions observées concernent principalement
des catégories sémantiquement proches, notamment lorsque
des tickets sont prédits comme **Support** au détriment d’autres classes.
Ces erreurs reflètent la complexité réelle des demandes clients
et sont cohérentes d’un point de vue métier.

## Conclusion

Ce projet met en évidence l’importance de la qualité des données
dans les tâches de classification supervisée.
Un dataset mal annoté limite fortement les performances des modèles,
indépendamment de l’algorithme utilisé.
À l’inverse, un dataset bien structuré permet d’obtenir
des résultats robustes et exploitables dans un contexte réel.
