# Diagnostic Android — informations à collecter

Les captures AIDA64 indiquent un CPU AArch64 et les ABI `arm64-v8a`, `armeabi-v7a`, `armeabi`. Il faut maintenant distinguer les capacités du processeur de celles du système Android installé.

## Méthode ADB (si un ordinateur est disponible)

Activer les options développeur et le débogage USB, connecter la tablette, puis exécuter :

```sh
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.cpu.abi
adb shell getprop ro.product.cpu.abilist
adb shell getprop ro.zygote
adb shell getprop ro.product.cpu.abilist64
```

Les valeurs permettront de confirmer la version Android et les ABI exposées par le système. Ne publier aucun numéro de série, IMEI, adresse MAC ou identifiant personnel.

## Diagnostic du crash Citra MMJ

Après avoir identifié le paquet exact de Citra MMJ, reproduire le crash puis collecter un journal :

```sh
adb logcat -c
# Lancer Citra MMJ et reproduire le crash
adb logcat -d -v time > citra-crash.txt
```

Avant de partager le journal, masquer les chemins personnels, identifiants et données privées. Le fichier peut contenir des informations sensibles.

## Si aucun ordinateur n'est disponible

Envoyer des captures AIDA64 de :
- onglet Système (version Android et niveau API) ;
- onglet CPU (architecture et ABI) ;
- onglet GPU (OpenGL ES, Vulkan et extensions).

Indiquer également la version exacte affichée dans « À propos » de Citra MMJ.

## Résultat attendu

Confirmer si une application ARM64 peut être installée sur le système, puis identifier la cause du crash avant de sélectionner une base de code et de préparer une compilation.
