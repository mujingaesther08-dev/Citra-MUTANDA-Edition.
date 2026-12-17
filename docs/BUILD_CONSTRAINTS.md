# Contraintes de compilation et de plateforme

## Plateforme cible rapportée

- Android 7.0 (API 24)
- ABI rapportée : 32 bits, à confirmer précisément
- MediaTek MT6735
- GPU ARM Mali-T720
- OpenGL ES 3.1
- Environ 2,8 Go de RAM détectés

## Points à vérifier avant compilation

1. La base de code choisie prend-elle encore en charge Android 7.0 ?
2. Le NDK et la chaîne de compilation peuvent-ils produire les bibliothèques pour l'ABI exacte de l'appareil ?
3. Les bibliothèques natives requises sont-elles disponibles pour cette ABI ?
4. Les extensions OpenGL ES requises existent-elles dans le pilote Mali-T720 ?
5. La mémoire disponible permet-elle l'initialisation du moteur et le chargement des jeux ?
6. Les exigences de licence et de redistribution sont-elles respectées ?

## Limites et risques

- Un processeur 64 bits ne signifie pas que le système Android installé accepte les applications 64 bits.
- OpenGL ES 3.1 ne garantit pas la présence de toutes les extensions requises.
- Une interface qui démarre ne prouve pas que le moteur 3DS peut initialiser le rendu.
- Une compilation réussie ne garantit ni le démarrage des jeux ni une vitesse jouable.
- Android 7.0 et les pilotes anciens peuvent limiter fortement les bases de code récentes.

## Politique de dépendances et de licences

Avant d'intégrer un émulateur existant, identifier précisément le dépôt source, sa version, ses dépendances et sa licence. Conserver les avis de droit d'auteur et respecter les obligations applicables. Ne pas ajouter de ROM commerciale, firmware, clé système ou fichier protégé au dépôt.

## Résultat attendu de cette phase

Un rapport de faisabilité documenté, avec les options de compilation réellement supportées et les obstacles identifiés. Ne pas promettre une compatibilité universelle.
