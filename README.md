# Citra MUTANDA Edition

**Statut : préparation expérimentale. Aucun APK fonctionnel n'est encore disponible.**

Projet de recherche visant à évaluer la faisabilité d'un émulateur Nintendo 3DS sur la tablette renforcée MUTANDA.

## Appareil cible rapporté

- Android 7.0
- MediaTek MT6735, quatre cœurs à environ 1,50 GHz
- Environ 2,8 Go de RAM détectés
- GPU ARM Mali-T720
- OpenGL ES 3.1
- ABI Android rapportée : 32 bits
- Écran 1280 × 720

Ces caractéristiques sont rapportées par les informations et captures communiquées pendant le diagnostic. Elles devront être confirmées sur l'appareil avant de fixer les options de compilation.

## Problème à diagnostiquer

Citra MMJ affiche la liste des jeux, mais se ferme au lancement de Pokémon Y et de Monster Hunter Generations, avant le logo Nintendo 3DS. La version exacte de Citra MMJ et les journaux de plantage restent à collecter.

## Objectif technique

Étudier les causes du crash et déterminer si une base d'émulation 3DS peut être compilée et exécutée sur cette configuration. Les performances et la compatibilité dépendront notamment du processeur, des pilotes graphiques, de la mémoire, de l'ABI et de chaque jeu. Aucun fonctionnement universel n'est promis.

## Feuille de route

1. Confirmer le modèle exact, la version Android et les ABI disponibles.
2. Identifier la version de l'émulateur et collecter les journaux de plantage.
3. Reproduire les crashs avec des tests légaux et reproductibles.
4. Évaluer la compatibilité de la base de code, du GPU Mali-T720 et des pilotes.
5. Définir une chaîne de compilation compatible avec le matériel.
6. Mesurer les résultats jeu par jeu avant toute publication.

## Respect des droits

Aucun jeu commercial, firmware, clé système ou contenu protégé n'est distribué dans ce dépôt. Toute base de code réutilisée devra conserver ses mentions et respecter sa licence, notamment les obligations applicables aux logiciels libres.

## Avertissement

Ce dépôt est un espace de préparation et de recherche. Il ne contient pas encore de moteur d'émulation complet ni d'APK installable.
