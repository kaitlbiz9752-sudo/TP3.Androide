# TP3.Androide

## Voilà le lien du dossier qui comporte l'application

https://drive.google.com/drive/u/2/folders/1_m5cpqYq8CdxMISS3sqM7ATay8QaWMp7


## 📱 Application Android – Formulaire & Récapitulatif
**🎯 Objectif du TP**

Créer une application Android composée de deux écrans :

Un formulaire permettant de saisir les informations d’un utilisateur (nom, e-mail, téléphone, adresse et ville).

Un écran récapitulatif affichant les données saisies après validation du formulaire.

Ce projet permet de comprendre :

La création d’interfaces XML (layouts).

L’utilisation de champs de saisie (EditText) et de boutons (Button).

La navigation entre deux activités avec Intent explicite.

Le passage de données entre écrans grâce à putExtra() et getStringExtra().

La méthode finish() pour revenir à l’écran précédent.


## 🧱 Structure du projet Android Studio


<img width="280" height="297" alt="image" src="https://github.com/user-attachments/assets/caa411db-6191-4739-90f2-511b6d3ad2db" />



## 🪜 Étape 1 – Création du projet

Ouvrir Android Studio et créer un nouveau projet avec le modèle Empty Activity.

Donner un nom au projet : FormNav.

Choisir le langage Java et un Minimum SDK de 24 ou supérieur.

Android Studio crée automatiquement la structure du projet et la classe MainActivity.

## 🧩 Étape 2 – Interface du Formulaire (activity_main.xml)

Créer la première interface avec plusieurs champs de saisie (EditText) pour :

**Nom et prénom**

**E-mail**

**Téléphone**

**Adresse**

**Ville**

Ajouter un bouton “Envoyer” qui permettra de lancer la seconde activité.

Organiser les éléments dans un LinearLayout à l’intérieur d’un ScrollView pour permettre le défilement.

Définir des hints et des types de saisie adaptés (texte, e-mail, numéro, etc.).

Cet écran correspond à la saisie des informations utilisateur.

## 📄 Étape 3 – Interface du Récapitulatif (activity_screen2.xml)

Créer une nouvelle interface pour afficher les informations saisies.

Utiliser un TextView principal pour afficher le texte formaté (nom, email, etc.).

Ajouter un bouton “Retour” qui fermera cet écran et ramènera l’utilisateur au formulaire.

L’ensemble est organisé verticalement avec un LinearLayout et une marge interne (padding).

## ⚙️ Étape 4 – Logique du Formulaire (MainActivity.java)

Récupérer toutes les vues (EditText et Button) à l’aide de findViewById.

Lire les valeurs saisies par l’utilisateur lorsque le bouton “Envoyer” est cliqué.

Vérifier que les champs obligatoires (nom et e-mail) ne sont pas vides.

Si tout est valide, créer un Intent explicite pour ouvrir la seconde activité.

Envoyer les données via des extras (putExtra), en associant chaque donnée à une clé (ex. “nom”, “email”, etc.).

Démarrer la nouvelle activité avec startActivity().

## 🧠 Étape 5 – Logique du Récapitulatif (Screen2Activity.java)

Récupérer l’Intent reçu depuis la première activité.

Extraire les données envoyées à l’aide de getStringExtra().

Construire une chaîne de texte contenant toutes les informations (nom, e-mail, téléphone, adresse, ville).

Afficher le résultat dans le TextView prévu à cet effet.

Gérer le clic du bouton Retour pour fermer l’activité et revenir au formulaire à l’aide de finish().

## 🧾 Étape 6 – Déclaration dans AndroidManifest.xml

Déclarer la seconde activité (Screen2Activity) dans le fichier AndroidManifest.xml pour que le système Android la reconnaisse.

L’activité principale (MainActivity) reste marquée comme LAUNCHER, c’est-à-dire celle qui s’ouvre en premier.

La seconde activité n’a pas besoin de filtre particulier, elle est simplement appelée depuis la première via un Intent.

## ▶️ Étape 7 – Test de l’application

Lancer le projet sur un émulateur Android ou un téléphone réel.

Saisir les champs du formulaire et cliquer sur Envoyer.

Vérifier que la seconde activité affiche correctement toutes les informations saisies.

Cliquer sur Retour pour revenir à la première activité.




https://github.com/user-attachments/assets/9253c1be-2948-4d37-a002-29dd859d7954




## 🔍 Étape 8 – Points de vérification

Les IDs dans le XML correspondent bien à ceux utilisés dans le code Java.

Screen2Activity est bien déclarée dans le Manifest.

setContentView() charge bien le bon layout dans chaque activité.

Les clés passées à putExtra() sont identiques à celles utilisées dans getStringExtra().

L’application ne plante pas lors d’un clic sur Envoyer (champs vides gérés correctement).

