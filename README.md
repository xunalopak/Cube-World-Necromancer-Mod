# Nécromancien indépendant pour Cube World Alpha

Ce mod ajoute le Nécromancien comme cinquième classe dans la création de personnage. Il possède sa propre DLL, ses sources, sa copie de jeu, ses sauvegardes et son préfixe Wine dans ce dossier.

## Jouer sous Linux

Depuis n’importe quel répertoire, lance la copie préparée.

```bash
"/mnt/data/Updated Cube World Alpha/Lancer-Necromancien.sh"
```

Depuis le menu de sélection, choisis **Créer un personnage**. Fais défiler le champ **Classe** jusqu’au cinquième choix, **Nécromancien**. Le personnage commence avec le Bâton du Crâne. Crée ensuite un monde solo. Les quatre compétences sont accessibles dès le niveau 1.

| Touche | Compétence |
| --- | --- |
| 1 | Invoquer trois petits voleurs squelettes de mêlée |
| 2 | Invoquer un squelette archer |
| 3 | Invoquer un grand squelette tank |
| 4 | Fusionner les cinq squelettes vivants en Colosse d’os pendant 30 secondes |
| F8 | Afficher ou fermer le panneau des compétences |

Ferme le panneau avec F8 pour lancer les sorts. Une nouvelle invocation complète les places vacantes. La fusion exige les cinq vivants. Le tank et le colosse attirent la cible de combat du joueur à proximité. Les invocations utilisent les comportements de combat natifs du jeu.

La classe est enregistrée avec l’identifiant 5 dans `copie-test/Save/characters.db`. Le jeu d’origine gère la sauvegarde du personnage. Les invocations sont temporaires. Le dossier Save est initialement vierge.

## Armes du Nécromancien

| Arme | Famille de combat utilisée |
| --- | --- |
| Faux du Croque-Mort | Hache à deux mains |
| Fendoir d’ossuaire | Masse à deux mains |
| Bâton du Crâne | Bâton magique |
| Lanterne funéraire | Bâton magique |
| Baguette d’épine | Baguette magique |
| Orbe du Veilleur | Bracelet magique |

Chaque arme a son propre modèle voxel. Les familles natives déterminent les attaques et le rythme de combat. Les deux bâtons ont la même famille.

En solo, les bâtons, les baguettes et les bracelets du Nécromancien utilisent une palette verte et violette pendant l’incantation et en vol. Le mod applique ces couleurs au rendu des attaques et à leur lueur.

Certaines armes et certains plans générés comme butin en solo pour le Nécromancien sont remplacés par des objets du catalogue, avec le niveau et la qualité du butin d’origine. Le mod ajoute aussi les six plans de niveau 1 aux stocks des marchands générés par le jeu. Achète et apprends le plan, puis fabrique l’arme avec le système de fabrication habituel. Le jeu gère les prix, les matériaux et la progression des objets.

## Fichiers et compilation

- `build/NecromancienAlpha.dll` est la DLL autonome Windows 32 bits.
- `copie-test/dinput8.dll` est son exemplaire installé auprès de Cube.exe.
- `copie-test/Save` contient les sauvegardes de cette copie.
- `copie-test/.wine` contient son préfixe Wine.
- `copie-test/journaux/session-*.log` contient les journaux de lancement.

Le mod cible précisément le Cube.exe Alpha portant le SHA-256 `84a7a132a84d4282338e7ea45a1940d32066d64e39cbafed8f2418d5a6dc30bf`. Le lanceur vérifie cette empreinte. La DLL contrôle également les instructions de raccordement avant de modifier le code en mémoire.

Pour compiler sous Linux, installe Python 3, Clang, lld-link, les en-têtes Wine et les bibliothèques d’importation Wine x86. Les variables `WINE_INCLUDE_DIR` et `WINE_PE32_LIB_DIR` permettent de renseigner leur emplacement. Le test simulé utilise aussi un compilateur C local.

```bash
"/mnt/data/Updated Cube World Alpha/Mod-Necromancien/build.sh"
"/mnt/data/Updated Cube World Alpha/Mod-Necromancien/verifier.sh"
"/mnt/data/Updated Cube World Alpha/Mod-Necromancien/lancer-test.sh"
```

Le build construit dans un répertoire temporaire, puis remplace la DLL après réussite. Le lancement installe cette DLL dans la copie. Pour utiliser la copie préparée sous Windows, ouvre directement `copie-test/Cube.exe`.

## Sources

`mod.c` installe les raccordements au tick solo et à Direct3D, puis transmet les appels DirectInput au système. `classe-necromancien.h` ajoute le choix de classe, ses noms et sa compatibilité avec l’équipement. `necromancien.h` contient les invocations et la fusion. `overlay.h` affiche uniquement les compétences du Nécromancien. Le code est extrait du mod existant et conservé en C pour préserver ses interfaces natives x86.

`armes.h` définit les types, les noms et les matériaux. Une valeur réservée du champ de variation distingue chaque arme dans le format d’objet natif. Le même identifiant passe du plan à la recette et à l’arme. `modeles-armes.py` dessine les six volumes et génère les données intégrées à la DLL. Le jeu utilise ses appels natifs pour créer les maillages et inscrire les plans dans le stock du marchand.

`magie.h` définit les couleurs et les applique aux effets d’arme du Nécromancien local. L’identifiant du lanceur permet de garder la couleur d’un projectile jusqu’à son impact, même si le joueur change d’arme.

## Vérifications

La DLL PE32 est compilée et installée. Les tests simulent les fonctions du moteur et couvrent les cinq invocations, l’archer, la fusion, une invocation morte, un échec d’allocation, l’expiration du colosse, la conservation de l’animal natif et la désactivation des sorts en multijoueur. En émulation x86, une compilation du mod sans SSE a exécuté le sélecteur de classe natif avec les appels graphiques simulés et vérifié le bâton de départ, la sélection des six volumes ainsi que les objets transmis au moteur pour le butin et les stocks.

La création en fenêtre, le rendu des modèles et le parcours complet d’achat et de fabrication restent à vérifier en jeu. Le lancement depuis ce terminal isolé s’arrête sur `wineserver: bind: Operation not permitted`. Le journal du lanceur conserve cette erreur.
# Cube-World-Necromancer-Mod
