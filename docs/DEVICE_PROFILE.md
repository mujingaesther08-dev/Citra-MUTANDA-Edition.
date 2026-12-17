# Profil de l'appareil cible

## Informations visibles dans les captures AIDA64

| Élément | Valeur rapportée |
|---|---|
| Appareil | MUTANDA rugged tablet |
| Android | 7.0 |
| SoC | MediaTek MT6735 |
| CPU | ARM Cortex-A? / AArch64, 4 cœurs, 1,50 GHz max |
| Type du processeur | 64 bits |
| ABI prises en charge affichées | arm64-v8a, armeabi-v7a, armeabi |
| RAM totale | 2 874 Mo |
| RAM libre sur la capture | environ 1 968 Mo |
| GPU | ARM Mali-T720 |
| API graphique | OpenGL ES 3.1 |
| Vulkan | indiqué comme pris en charge, version 1.0 dans la capture |
| Écran | 1280 × 720 |
| Stockage libre | environ 11,1 Go |

**Correction importante :** les nouvelles captures montrent que le processeur est AArch64 et que la liste des ABI inclut `arm64-v8a`. L'ancienne hypothèse « appareil limité à Android 32 bits » était donc trop restrictive. La disponibilité de l'ABI 64 bits est affichée par AIDA64 ; il reste utile de confirmer les propriétés système Android par un diagnostic ADB avant de fixer la cible de compilation.

## Symptômes rapportés

Citra MMJ s'ouvre et affiche la liste des jeux, mais se ferme au lancement de Pokémon Y et de Monster Hunter Generations, avant le logo Nintendo 3DS. La version exacte de Citra MMJ et les journaux de plantage restent à collecter.

Format de jeu rapporté : `.3DS`.

## Conséquences pour le développement

- Étudier en priorité une cible native `arm64-v8a`.
- Garder `armeabi-v7a` comme cible secondaire seulement si la base de code et les dépendances le permettent.
- Ne pas confondre CPU 64 bits, ABI disponibles et version Android : Android 7.0 reste un facteur de compatibilité majeur.
- OpenGL ES 3.1 et Vulkan 1.0 rapporté ne satisfont pas les exigences graphiques actuelles d'Azahar (ES 3.2 ou Vulkan 1.1).

## Informations encore nécessaires

- ABI réellement exposées par le système Android (`ro.product.cpu.abilist`).
- Version et identifiant exacts de Citra MMJ.
- Journal logcat pendant la fermeture au lancement d'un jeu.
- Liste complète des extensions OpenGL/Vulkan et version exacte du pilote.
- Vérification de l'intégrité des dumps de jeux détenus légalement.

Ne pas téléverser de jeux commerciaux, clés système ou firmware protégé dans ce dépôt.
