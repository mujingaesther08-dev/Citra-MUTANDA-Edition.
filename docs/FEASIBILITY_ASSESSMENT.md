# Évaluation de faisabilité — tablette MUTANDA

**Mise à jour :** 17 décembre 2026  
**Statut :** évaluation préliminaire basée sur les captures AIDA64 ; aucun build ni benchmark n'a encore été effectué.

## Profil confirmé par les captures

- Android 7.0.
- CPU AArch64, type 64 bits.
- ABI affichées : `arm64-v8a`, `armeabi-v7a`, `armeabi`.
- MediaTek MT6735, quatre cœurs, jusqu'à environ 1,50 GHz.
- GPU ARM Mali-T720.
- OpenGL ES 3.1.
- Vulkan indiqué comme pris en charge en version 1.0.
- 2 874 Mo de RAM au total ; environ 1 968 Mo libres sur la capture.

La présence de `arm64-v8a` corrige l'hypothèse précédente selon laquelle le matériel serait limité au 32 bits. Il faut encore confirmer la liste d'ABI réellement utilisée par le système Android via ADB.

## Exigences actuelles d'Azahar

Le README officiel d'Azahar indique pour Android :

- Android 10.0 ou supérieur, en 64 bits ;
- Snapdragon 835 ou supérieur ;
- OpenGL ES 3.2 ou Vulkan 1.1 ;
- 2 Go de RAM minimum, 4 Go recommandés.

Source : https://github.com/azahar-emu/azahar

## Évaluation

La tablette dispose bien d'une architecture CPU 64 bits et d'une ABI `arm64-v8a`, ce qui ouvre une piste de compilation ARM64. Toutefois, Android 7.0 est inférieur au minimum Android 10 d'Azahar. Le Mali-T720 avec OpenGL ES 3.1 est également sous le niveau graphique annoncé ; le Vulkan 1.0 affiché est inférieur à Vulkan 1.1. Le MT6735 est très inférieur au Snapdragon 835 recommandé.

**Conclusion :** une version actuelle officielle d'Azahar n'est pas une cible réaliste pour cette tablette. Une ancienne révision ou un port expérimental pourrait être étudié, mais cela ne garantit ni le démarrage ni des performances jouables. Le problème n'est pas simplement le 32/64 bits : Android, le GPU, les pilotes et la puissance CPU sont aussi des obstacles.

## Étapes de validation avant tout port

1. Confirmer les ABI système avec ADB (`ro.product.cpu.abilist`).
2. Identifier la version exacte de Citra MMJ.
3. Capturer logcat au moment du crash.
4. Relever les extensions graphiques et les pilotes réellement disponibles.
5. Vérifier les exigences d'une révision historique candidate et sa licence.
6. Compiler d'abord un petit test natif ARM64, avant de tenter un moteur 3DS complet.

## Décision

Ne pas annoncer d'APK tant qu'un test de compilation et un test de démarrage n'ont pas réussi sur l'appareil. Un build qui s'installe ne signifie pas que Pokémon Y ou Monster Hunter Generations fonctionnera à une vitesse acceptable.
