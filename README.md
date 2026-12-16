# Application de commande de repas sur le campus

## Description
Application qui permet aux étudiants du campus de commander leurs repas
en ligne auprès des différents restaurants du campus : authentification,
composition du panier, paiement virtuel, suivi de la préparation et
retrait au comptoir. Le projet suit la conception UML de l'équipe
(diagramme de cas d'utilisation, diagramme de classes et cinq
diagrammes de séquence).

## Fonctionnalités
1. **Authentification et sélection du restaurant** : connexion de
   l'étudiant, liste des restaurants du campus, choix d'un restaurant.
2. **Composition du panier et personnalisation** : consultation du
   menu, ajout de repas avec vérification de la disponibilité,
   personnalisation facultative, calcul des sous-totaux et du total,
   confirmation de la commande.
3. **Paiement virtuel et validation** : code promo optionnel, paiement
   par carte ou par portefeuille mobile.
4. **Préparation en cuisine et notification push** : évolution du
   statut de la commande et notification à l'étudiant.
5. **Suivi du temps d'attente et retrait au comptoir** : suivi du
   temps d'attente et validation du retrait.

## Technologies utilisées
- HTML, CSS et JavaScript (aucune installation requise)
- Git et GitHub pour la gestion de version et la collaboration

## Structure du projet
- `index.html` : page du scénario 2 (menu, panier, personnalisation,
  total et confirmation), avec les classes Repas, Menu, Restaurant,
  LigneCommande et Commande, cohérentes avec le diagramme de classes.
- `Travail.html` : maquette de l'interface globale « SauveTemps — Repas
  sur le campus » (accueil, panier, suivi de commande, navigation).

## Installation et exécution
Aucune dépendance externe. Un navigateur suffit.

```bash
git clone <url-du-depot>
cd <nom-du-depot>
```
Puis ouvrir `index.html` (scénario 2) ou `Travail.html` (maquette de
l'interface globale) dans un navigateur.

## Interface (maquette HTML)

### Ce que contient la maquette
- Une vue d'accueil avec les restaurants du campus et un menu d'exemple.
- Un panier interactif : les boutons « + » ajoutent un repas et mettent
  à jour le nombre d'articles et le total.
- Un aperçu du suivi d'une commande, de sa préparation à son retrait.
- Une mise en page adaptée aux écrans mobiles.

### Limites actuelles
Les données sont fictives et conservées uniquement dans la page ouverte.
L'authentification, les codes promotionnels, le paiement, les
notifications et le traitement réel des commandes ne sont pas branchés :
ces scénarios restent à intégrer avec les pages des autres membres de
l'équipe.

## Membres de l'équipe et contributions
- Leslie Nzobho : scénario 1 — authentification et sélection du restaurant.
- Evy : scénario 2 — composition du panier et personnalisation
  (`index.html`).
- Sebastien Guerrier : scénario 3 — paiement virtuel et validation.
- Jeanne Nzau : scénario 4 — préparation en cuisine et notification push.
- Pierre Djossou : scénario 5 — suivi du temps d'attente et retrait
  au comptoir.
- Darnel Kalonji : maquette de l'interface globale (`Travail.html`) et
  documentation de l'interface.