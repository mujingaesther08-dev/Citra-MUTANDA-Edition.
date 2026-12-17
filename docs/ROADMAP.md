# Feuille de route

Le projet avance par étapes vérifiables. Une étape n'est considérée terminée que lorsque ses résultats et ses preuves sont documentés.

## Phase 1 — Audit de l'appareil

- Confirmer Android, modèle de SoC et mémoire disponible.
- Confirmer les ABI prises en charge par le système.
- Identifier le pilote graphique et les extensions disponibles.
- Archiver les versions exactes des applications utilisées.

## Phase 2 — Diagnostic des crashs

- Obtenir un journal système pendant le lancement d'un jeu.
- Distinguer un crash natif, une erreur graphique, un manque de mémoire ou une incompatibilité ABI.
- Reproduire les essais avec les mêmes paramètres.
- Documenter chaque essai sans supposer la cause.

## Phase 3 — Étude de la base de code

- Choisir une base de code légalement réutilisable.
- Étudier ses exigences Android, NDK, compilateur et bibliothèques.
- Vérifier les licences et obligations de publication.
- Établir une configuration de compilation minimale.

## Phase 4 — Compilation expérimentale

- Produire une compilation de développement compatible avec l'ABI confirmée.
- Vérifier le démarrage de l'interface.
- Vérifier l'initialisation du moteur graphique.
- Mesurer mémoire, stabilité et performances.

## Phase 5 — Tests de compatibilité

- Utiliser uniquement des jeux et données système obtenus légalement par l'utilisateur.
- Tester séparément chaque titre.
- Consigner démarrage, stabilité, rendu, vitesse et consommation mémoire.
- Publier les limites connues.

## Critères de publication

Aucun APK ne sera annoncé comme prêt tant qu'il n'aura pas été compilé, installé et testé sur l'appareil cible. La compatibilité avec tous les jeux 3DS n'est pas garantie.
