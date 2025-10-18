# Profil App React

Cette application React affiche le profil d'une personne avec ses informations principales (nom, bio, profession et photo). Elle inclut également un **timer** qui compte le temps écoulé depuis le montage du composant.

## Fonctionnalités

- Affichage dynamique du profil au clic sur un bouton (`Afficher le profil` / `Cacher le profil`)
- Photo de profil affichée
- Nom complet, bio et profession de la personne
- Timer qui compte les secondes écoulées depuis le montage du composant

## Screenshot

![Profil App Screenshot](image.png)

## Installation

1. Clonez le projet :

```bash
git clone <URL_DU_PROJET>

## STRUCTURE DE PROJET

mon-projet-react/
├─ public/
│  ├─ index.html
│  └─ fatma.jpeg       # Image de profil
├─ src/
│  ├─ App.js           # Composant principal
│  ├─ App.css          # Styles
├─ package.json

## TECHNOLOGIES UTILISEES

React (class component)
JavaScript
CSS

 *** REMARQUE: 
 L'image de profil doit être placée dans le dossier public pour être correctement affichée.

Le chemin de l'image dans le code est :imgSrc: process.env.PUBLIC_URL + "/fatma.jpeg"


Auteur : Chenkaoui Fatma
Profession : Développeuse Software
