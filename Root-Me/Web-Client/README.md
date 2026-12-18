# HTML - boutons désactivés

## Informations générales

- Plateforme : Root Me
- Catégorie : Web - Client
- Difficulté : Verte
- Points : 5
- Date de résolution : 
- Outils utilisés : Navigateur web, outils de développement (F12)

## 1. Objectif

Ce formulaire est désactivé et ne peut pas être utilisé. À vous de trouver le moyen de l’utiliser tout de même.

## 2. Notions techniques

- Inspection du code source de la page (Ctrl + Shift + I)
- Attribut HTML "disabled"

## 3. Démarche

- Observations initiales : En arrivant sur la page, on s'apperçoit que le champ à remplir et le bouton "Member access" sont grisés.
- Hypothèses formulées : On doit pouvoir réactiver le bouton grisé dans le code source de la page.
- Tests effectués : On efface les valeurs "disabled" au niveau des boutons pour pouvoir entrer un nom d'utilisateur quelconque et cliquer sur le bouton.
- Analyse des résultats : Réussite du challenge.

## 4. Difficultés rencontrées

Pas de difficultés.

## 5. Vulnérabilité et risques

Comme il est possible de modifier le code source depuis une page web, le simple fait de désactiver le bouton ne suffit pas à bloquer l'accès. Dans un environnement réel, un utilisateur malveillant pourraît obtenir un accès à des informations réservés aux membres uniquement et donc confidentielles.

## 6. Mesures correctives

- Vérifier les droits d'accès de l'utilisateur côté serveur.
- Refuser toute requête non autorisée, indépendamment de l'état
  du formulaire côté client.

## 7. Compétences acquises

- Exploitation des failles HTML d'une page web.
- Utilisation des outils de développement du navigateur.

