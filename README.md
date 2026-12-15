

# Projet Frontend Angular

Ce projet est un projet frontend développé avec **Angular**, incluant l'intégration de **Bootstrap** et des icônes pour améliorer le design et l'expérience utilisateur.

---

## Installation des dépendances

Pour commencer, nous devons installer Bootstrap et les icônes nécessaires :


npm install bootstrap
npm install bootstrap-icons


---

## Création du projet

Pour créer le projet Angular, utilisez la commande suivante :

```bash
ng new nom-du-projet
```

Ensuite, ouvrez le projet dans votre éditeur préféré et structurez-le selon vos besoins.

### Aperçu de la création du projet

<img src="images/img.png">

<img src="images/img_1.png">

---

## Tester l’application

Une fois le projet créé, vous pouvez lancer l’application pour vérifier qu’Angular fonctionne correctement :

```bash
ng serve
```

Puis ouvrez votre navigateur à l’adresse : `http://localhost:4200/`

### Aperçu du test de l’application

<img src="images/img_2.png">

---


## Utilisation de Bootstrap dans Angular

Pour intégrer Bootstrap correctement, il faut modifier le fichier `angular.json`.

### Étape 1 : Localiser les fichiers CSS et scripts par défaut

Par défaut, vous trouverez déjà une configuration CSS dans `angular.json` :

<img src="images/img_3.png">

### Étape 2 : Ajouter Bootstrap

Ajoutez les lignes suivantes pour inclure Bootstrap :

```json
"styles": [
    "node_modules/bootstrap/dist/css/bootstrap.min.css",
    "src/styles.css"
],
"scripts": [
    "node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"
]
```

---

## Premier test avec Bootstrap

Après avoir configuré Bootstrap, vous pouvez effectuer un premier test pour vérifier que le style et les composants fonctionnent correctement.



### Aperçu du premier test

<img src="images/img_4.png">

---

## Test avec le backend (Customers)

Maintenant, nous allons tester l’intégration avec le backend pour gérer les customers.

<img width="1632" height="964" alt="Interface d’administration des clients" src="https://github.com/user-attachments/assets/3abe75cc-3cc9-4f90-9ca5-1abfb70d83bb" />


### Ajouter un customer

Vous pouvez ajouter un nouveau customer via l’interface :

<img src="images/img_6.png">

### Vérifier l’ajout

Après ajout, vous pouvez voir que le customer est bien enregistré :

<img width="1632" height="964" alt="Tableau de clients avec ligne mise en évidence" src="https://github.com/user-attachments/assets/1a7265a7-a52f-446e-8309-392fc16d8972" />


---

## Aperçu final

Voici quelques captures d’écran supplémentaires pour illustrer le fonctionnement de l’application :

<img src="images/img_6.png">

<img width="1632" height="964" alt="Tableau de clients avec ligne mise en évidence" src="https://github.com/user-attachments/assets/d946efa6-18c7-4812-b9f6-d2682f7ed06b" />


<img width="2170" height="725" alt="Visionneuse JSON minimaliste" src="https://github.com/user-attachments/assets/79ce5214-a603-4773-9e8f-20daf61f7b3a" />


---

## Conclusion

Cette application Angular permet de :

* Créer un projet frontend structuré.
* Intégrer Bootstrap et les icônes pour un design réactif.
* Tester l’application localement.
* Interagir avec un backend pour gérer des données (exemple : Customers).


## Rédigé par : Mina ELBILALY

