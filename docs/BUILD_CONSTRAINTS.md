# Contraintes de compilation et de plateforme

## Plateforme cible rapportée

- Android 7.0 (API 24)
- CPU AArch64 / 64 bits selon AIDA64
- ABI affichées par AIDA64 : `arm64-v8a`, `armeabi-v7a`, `armeabi`
- ABI réellement exposées par Android : à confirmer par ADB
- MediaTek MT6735, quatre cœurs jusqu'à environ 1,50 GHz
- GPU ARM Mali-T720
- OpenGL ES 3.1
- Vulkan 1.0 indiqué par AIDA64
- Environ 2,8 Go de RAM

## Points à vérifier avant compilation

1. Confirmer les ABI système avec `getprop ro.product.cpu.abilist`.
2. Vérifier si le système expose un runtime 64 bits, et pas seulement un CPU 64 bits.
3. Vérifier la prise en charge d'Android 7.0 par la révision source choisie.
4. Vérifier que le NDK et toutes les dépendances produisent des bibliothèques pour `arm64-v8a`.
5. Vérifier les extensions OpenGL ES/Vulkan réellement exposées par le pilote Mali-T720.
6. Mesurer la mémoire disponible pendant le lancement du moteur.
7. Confirmer les exigences de licence et de redistribution.

## Limites et risques

- La liste AIDA64 des ABI prises en charge ne prouve pas à elle seule que le système Android installé peut exécuter une application 64 bits.
- OpenGL ES 3.1 et Vulkan 1.0 rapporté sont inférieurs aux exigences graphiques annoncées par Azahar aujourd'hui.
- Le MT6735 est très inférieur à la classe de processeur recommandée par Azahar.
- Une interface qui démarre ne prouve pas que le moteur 3DS peut initialiser le rendu.
- Une compilation réussie ne garantit ni le démarrage des jeux ni une vitesse jouable.
- Android 7.0 et les pilotes anciens peuvent limiter fortement les bases de code récentes.

## Politique de dépendances et de licences

Avant d'intégrer un émulateur existant, identifier précisément le dépôt source, sa version, ses dépendances et sa licence. Conserver les avis de droit d'auteur et respecter les obligations applicables. Ne pas ajouter de ROM commerciale, firmware, clé système ou fichier protégé au dépôt.

## Résultat attendu de cette phase

Un rapport de faisabilité documenté, avec les options de compilation réellement supportées et les obstacles identifiés. Ne pas promettre une compatibilité universelle.
