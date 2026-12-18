# Javascript - Authentification

## Informations générales

- Plateforme : Root Me
- Catégorie : Web - Client
- Difficulté : Verte
- Points : 5
- Date de résolution : 
- Outils utilisés : Navigateur web, outils de développement (F12), fichiers source

## 1. Objectif

Cracker me mot de passe.

## 2. Notions techniques

- Inspection du code source de la page (Ctrl + Shift + I)
- Attribut HTML "disabled"

## 3. Démarche

- Observations initiales : En arrivant sur la page, on trouve deux champs à remplir "Username" et "Password".
- Hypothèses formulées : Il doit être possible de trouver des informations dans le code source de la page web.
- Tests effectués : Chercher des informations de connexion dans le fichier "login.js".
- Analyse des résultats : Réussite du challenge en rentrant les valeurs indiquées dans le fichier "login.js".

## 4. Difficultés rencontrées

Pas de difficultés.

## 5. Vulnérabilité et risques

Un site mal configuré peut afficher librement les informations de connexion nécessaires dans son code source et permettre à n'importe qui de les récupérer.

## 6. Mesures correctives

- Chiffrer le script qui vérifie la validité des informations de connexion.
- Donner l'accès seulement à certaines adresses IP connues.

## 7. Compétences acquises

- Exploitation des failles HTML d'une page web.
- Utilisation des outils de développement du navigateur.
