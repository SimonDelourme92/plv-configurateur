# Modèles 3D libres — silhouette

Tous les fichiers de ce dossier viennent de sources **CC0 1.0** (domaine public). Le décor de librairie a ses propres sources : `assets/librairie/CREDITS.md`.

## Personnages (`clients-librairie.glb`, `silhouette-175.glb`)

- **Maya, Sam, Harper, Jordan** : bibliothèque 3D d'[Innerscene](https://www.innerscene.com/tools/library). Ce sont des personnages dérivés de MakeHuman / MPFB, sous **CC0 1.0** (licence consultée le 14 novembre 2026).
  Les fichiers d'origine portent eux-mêmes la mention : « Authored by Innerscene Corp (innerscene.com). Public domain: dedicated under CC0 1.0 Universal ».
- **Modifications pour le configurateur :**
  - Poses figées : lecture, main tendue vers un rayon, client à une table, client à la caisse, marche, debout.
  - Les poses partent des animations fournies (`Idle_Standing`, `Walk_Relaxed`), retouchées articulation par articulation, puis le maillage est figé dans la pose.
  - Maillage allégé : 114 000 triangles pour les 5 clients, 29 000 pour la silhouette.
  - Couleurs de certains vêtements changées.
  - Textures réduites : 512 px pour les clients, 1024 px pour la silhouette.
  - Supprimés : dents, cils, accessoire tenu en main.
- **Silhouette :** mise à l'échelle exacte de 175 cm au chargement.
