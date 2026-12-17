# Citra MUTANDA Edition

**Statut : préparation expérimentale. Aucun APK fonctionnel n'est encore disponible.**

Projet de recherche visant à évaluer la faisabilité d'un émulateur Nintendo 3DS sur la tablette renforcée MUTANDA.

## Appareil cible rapporté

- Android 7.0
- MediaTek MT6735, quatre cœurs jusqu'à environ 1,50 GHz
- CPU AArch64 / 64 bits
- ABI affichées par AIDA64 : `arm64-v8a`, `armeabi-v7a`, `armeabi`
- Environ 2 874 Mo de RAM
- GPU ARM Mali-T720
- OpenGL ES 3.1 ; Vulkan 1.0 indiqué
- Écran 1280 × 720

Les ABI affichées doivent encore être confirmées au niveau du système Android. Voir [le profil détaillé](docs/DEVICE_PROFILE.md).

## Problème à diagnostiquer

Citra MMJ affiche la liste des jeux, mais se ferme au lancement de Pokémon Y et de Monster Hunter Generations, avant le logo Nintendo 3DS. La version exacte de Citra MMJ et les journaux de plantage restent à collecter.

## État technique

L'architecture ARM64 est disponible selon AIDA64, mais Android 7.0, le Mali-T720 et les API graphiques rapportées sont en dessous des exigences actuelles d'Azahar. Une ancienne base de code ou un port expérimental devra être évalué avec prudence.

## Documentation

- [Profil de l'appareil](docs/DEVICE_PROFILE.md)
- [Feuille de route](docs/ROADMAP.md)
- [Contraintes de compilation](docs/BUILD_CONSTRAINTS.md)
- [Évaluation de faisabilité](docs/FEASIBILITY_ASSESSMENT.md)

## Respect des droits

Aucun jeu commercial, firmware, clé système ou contenu protégé n'est distribué dans ce dépôt. Toute base de code réutilisée devra conserver ses mentions et respecter sa licence.

## Avertissement

Ce dépôt est un espace de préparation et de recherche. Il ne contient pas encore de moteur d'émulation complet ni d'APK installable.
