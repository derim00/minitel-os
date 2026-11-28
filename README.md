# MINITEL-OS : 3615 CALCUL sur ta NumWorks

**MINITEL-OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par un terminal vidéotex des années 80** connecté au service
**3615 CALCUL** : fond noir, 8 couleurs, bandeaux en mosaïque, pages qui se
dessinent ligne par ligne comme à 1200 bauds… et une facture qui grimpe à
0,98 F la minute.

![Aperçu de MINITEL-OS](docs/accueil.png)

<p align="center"><img src="docs/minitel.gif" alt="Connexion au 3615 CALCUL" width="480"></p>

> Au démarrage, le terminal compose le 3615, le modem siffle
> (« fiiiiiii krrrr kssshhh »), l'onde verte s'agite, puis : « Connecté au
> 3615 CALCUL ! ».

## Ce que fait MINITEL-OS

### Le sommaire (touche 1)

- **Chaque appli est un service** numéroté : 01 CALCULS, 02 GRAPHEUR…, puis
  **tes jeux `.nwa`** en magenta.
- À droite, le service choisi avec **son icône en mosaïque vidéotex** (12 x 12
  pavés aux 8 couleurs du terminal), sa description et son tarif.
- **OK (ENVOI)** : « 3615 PYTHON — Connexion au service... », l'écran se
  dessine du haut vers le bas, puis l'appli démarre.
- En haut, la ligne de service : **le coût de la connexion** qui augmente
  toutes les secondes et le **C** de « connecté ».

### Le guide (touche 2)

Toutes les touches, et un avertissement : « Tes parents vont adorer la
facture. »

### L'horloge parlante (touche 3)

L'heure en très grand, les secondes, « Au quatrième top, il sera... ». ENVOI
pour la régler (▲▼ les heures, ◀▶ les minutes).

### L'annuaire des maths (touche 4)

Le 3611 des mathématiciens : Archimède à Syracuse, Euler à Bâle, Pythagore
à Samos, Sophie Germain à Paris, Ada Lovelace, Emmy Noether, Évariste
Galois… et **leur numéro de téléphone est leur constante** : 31 41 59 26 53
pour Archimède, 27 18 28 18 28 pour Euler.

<p align="center"><img src="docs/pages.gif" alt="Les pages de MINITEL-OS" width="480"></p>

## Images

| | | |
| --- | --- | --- |
| ![Numérotation](docs/connexion.png) | ![Connecté](docs/connecte.png) | ![Sommaire](docs/selection.png) |
| ![Jeux](docs/jeux.png) | ![Page à 1200 bauds](docs/ouverture_1200.png) | ![3615 PYTHON](docs/ouverture.png) |
| ![Guide](docs/guide.png) | ![Horloge parlante](docs/horloge.png) | ![Annuaire](docs/annuaire.png) |
| ![Euler](docs/annuaire_euler.png) | ![La facture](docs/facture.png) | |

## Touches

| Touche | Action |
| --- | --- |
| ▲ ▼ | choisir un service (◀ ▶ : page précédente / suivante) |
| OK ou EXE | ENVOI |
| 1, 2, 3, 4 | Sommaire, Guide, Horloge parlante, Annuaire |
| Retour | RETOUR |

## Installation

### 1. Obtenir MINITEL-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. MINITEL-OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/minitel-os-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu apparaît sur
   l'accueil.
3. Dans ta copie : onglet **Actions** > **Build MINITEL-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **MINITEL-OS-Mac** ou **MINITEL-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/minitel-os.git && cd minitel-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer MINITEL-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8789).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **MINITEL-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer MINITEL-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer MINITEL-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : MINITEL-OS remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (MINITEL-OS utilise le port 8789).
- **La facture** : rassure-toi, elle est fausse. Le compteur repart de zéro quand la calculatrice redémarre.
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  textes s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | tout le terminal : numérotation et modem, ligne de service et facture, sommaire, pages dessinées à 1200 bauds, guide, horloge parlante, annuaire |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les icônes des applis et les transforme en mosaïques vidéotex dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de MINITEL-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. MINITEL-OS est un projet de fan non officiel, sans lien avec Orange ni avec NumWorks : il imite seulement le style d'un terminal vidéotex.
