# MAC-OS : ta NumWorks devient un ordinateur

**MAC-OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par un bureau d'ordinateur** : barre de menus, collines au
coucher du soleil en fond d'écran, et surtout **un Dock qui grossit les
icônes sous ta sélection et les fait rebondir quand une appli s'ouvre**.

![Aperçu de MAC-OS](docs/accueil.png)

<p align="center"><img src="docs/bureau.gif" alt="Le Dock de MAC-OS" width="480"></p>

> Au démarrage, la pomme-calculatrice apparaît sur fond noir et la barre de
> chargement se remplit, comme un vrai ordinateur.

## Ce que fait MAC-OS

### Le bureau et le Dock (touche 1)

- **Le Dock** : Fichiers, toutes les applis, **tes jeux `.nwa`** et la
  corbeille. Les icônes autour de la sélection grossissent en vague, une
  bulle affiche le nom de l'appli.
- **OK** : l'icône rebondit deux fois, puis la fenêtre de l'appli s'ouvre en
  zoom depuis le Dock (avec ses trois boutons rouge, jaune, vert).
- Un **petit point** sous les applis déjà ouvertes.
- **La barre de menus** : le nom de l'appli choisie en gras, Fichier,
  Édition, Fenêtre, le Wi-Fi, la batterie et l'heure.
- Sur le bureau : le disque et le dossier **Devoirs**.
- **La corbeille** : OK pour la vider… elle contient 3 contrôles de maths
  ratés. « Bravo, plus de preuves ! »

### Launchpad (touche 2 ou ▲)

Toutes les applis et les jeux en grand sur un fond assombri, 15 par page.

### Le centre de contrôle (touche 3)

Wi-Fi, Bluetooth, mode avion, mode calme (une lune dans la barre de menus),
**luminosité** (◀ ▶ assombrit l'accueil) et **Night Shift** qui réchauffe
les couleurs de l'écran.

### À propos de cette NumWorks (touche 4)

La fiche de ta calculatrice : MAC-OS Calcoma, puce Cortex-M7 à 216 MHz,
256 Ko de mémoire (« largement »), écran 320 x 240 Retina-ish et une
journée de cours d'autonomie.

## Images

| | | |
| --- | --- | --- |
| ![Démarrage](docs/demarrage.png) | ![Dock](docs/dock.png) | ![Rebond](docs/rebond.png) |
| ![Ouverture](docs/ouverture.png) | ![Jeux](docs/jeux.png) | ![Launchpad](docs/launchpad.png) |
| ![Centre de contrôle](docs/controle.png) | ![Night Shift](docs/night_shift.png) | ![À propos](docs/a_propos.png) |
| ![Corbeille](docs/corbeille.png) | ![Corbeille vide](docs/corbeille_vide.png) | |

## Touches

| Touche | Action |
| --- | --- |
| ◀ ▶ | parcourir le Dock |
| ▲ | Launchpad |
| OK ou EXE | ouvrir l'appli, le jeu, Fichiers (Launchpad) ou la corbeille |
| 1, 2, 3, 4 | Bureau, Launchpad, Centre de contrôle, À propos |
| Retour | fermer (sur le bureau : première appli) |

## Installation

### 1. Obtenir MAC-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. MAC-OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/mac-os-epsilon.patch`) et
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
3. Dans ta copie : onglet **Actions** > **Build MAC-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **MAC-OS-Mac** ou **MAC-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/mac-os.git && cd mac-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer MAC-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8786).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **MAC-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer MAC-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer MAC-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : MAC-OS remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (MAC-OS utilise le port 8786).
- **Heure** : la NumWorks n'a pas d'horloge interne ; règle l'heure dans « À propos » (touche 4 : ▲▼ les heures, ◀▶ les minutes). Elle tourne, comme la luminosité et Night Shift, tant que la calculatrice ne redémarre pas.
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
| `apps/home/ds/shell.cpp` | tout le bureau : démarrage, fond d'écran, barre de menus, Dock (loupe, rebond, fenêtres), Launchpad, centre de contrôle, À propos, corbeille |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les icônes des applis, le logo, le dossier, la corbeille et les symboles du centre de contrôle dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de MAC-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. MAC-OS est un projet de fan non officiel, sans lien avec Apple ni avec NumWorks : il imite seulement le style d'un ordinateur de bureau, sans aucun logo ni image officiels.
