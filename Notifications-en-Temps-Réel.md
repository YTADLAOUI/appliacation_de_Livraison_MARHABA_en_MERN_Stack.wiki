Notifications en Temps Réel
## Introduction
Les notifications en temps réel sont un élément crucial pour offrir une expérience utilisateur dynamique et réactive. Dans le cadre du projet AlloMedia, nous avons implémenté un système de notifications en temps réel pour informer les utilisateurs des mises à jour importantes de l'application.

## Technologies Utilisées
Pour la mise en œuvre des notifications en temps réel, nous avons choisi d'utiliser la bibliothèque socket.io. Cette bibliothèque permet une communication bidirectionnelle en temps réel entre le serveur et le client.

## Architecture
Notre système de notifications repose sur le modèle pub/sub (publish/subscribe) fourni par socket.io. Lorsqu'un événement important se produit dans l'application (par exemple, la réception d'un nouveau message), le serveur émet une notification aux clients connectés.