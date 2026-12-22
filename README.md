# STREAM-OS : les séries en streaming

**STREAM-OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110, n0115
ou n0120)** : ta calculatrice devient un service de streaming : « Qui regarde ? » au démarrage, affiches verticales numérotées façon Top 10, grande bannière avec bouton Lecture, et la touche 1 lance un épisode avec générique et bouton « Passer l'intro ».

![Aperçu de STREAM-OS](docs/accueil.png)

<p align="center"><img src="docs/demo.gif" alt="STREAM-OS démarre" width="480"></p>

## Touches

| Touche | Action |
| --- | --- |
| ◀ ▶ ▲ ▼ | choisir une appli ou un jeu |
| OK ou EXE | ouvrir |
| 1 | regarder un épisode |
| 2 | changer de style (Rouge, Bleu, Vert, Or) |
| 3 | régler l'heure |
| Retour | revenir à l'accueil |

<p align="center"><img src="docs/menu.gif" alt="Le menu de STREAM-OS" width="480"></p>

## Images

| | | |
| --- | --- | --- |
| ![Démarrage](docs/demarrage.png) | ![Sélection](docs/selection.png) | ![Jeux](docs/jeux.png) |
| ![regarder un épisode](docs/special.png) | ![regarder un épisode](docs/special2.png) | ![Style](docs/style.png) |
| ![Ouverture](docs/ouverture.png) | ![Heure](docs/heure.png) | |

## Installation

### 1. Obtenir STREAM-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. STREAM-OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/stream-os-epsilon.patch`) et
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
3. Dans ta copie : onglet **Actions** > **Build STREAM-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **STREAM-OS-Mac** ou **STREAM-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/stream-os.git && cd stream-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer STREAM-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8824).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **STREAM-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer STREAM-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer STREAM-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.


## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : STREAM-OS remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (STREAM-OS utilise le port 8824).
- **L'heure** : la NumWorks n'a pas d'horloge qui tourne éteinte ; règle-la avec la touche 3.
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
| `apps/home/ds/theme.inc` | l'apparence de STREAM-OS |
| `apps/home/ds/shell.cpp` | le moteur commun (navigation, pages, heure, lancement) |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les icônes des applis dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de STREAM-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. STREAM-OS est un projet de fan non officiel, sans lien avec NumWorks ni avec aucune marque.
