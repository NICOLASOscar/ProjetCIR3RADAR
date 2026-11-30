# Radar Doppler portatif - Projet CIR3 (Groupe 4)

Radar de vitesse portatif : un capteur **HB100** (effet Doppler 10,525 GHz) est conditionné par une chaîne d'amplification, mesuré par un **PIC18F46K22**, affiché sur un **LCD**, puis la vitesse est destinée à être transmise en **LoRa** (SX1272). Le tout est alimenté par une pile 9 V et logé dans un boîtier imprimé en 3D.

![Radar](docs/img/slide_01.jpg)

> Présentation complète : [`docs/presentation_radar_doppler.pdf`](docs/presentation_radar_doppler.pdf) (18 diapos).

## État du projet

| Partie | État |
|---|---|
| Capteur HB100 + amplification | Fonctionnel, mais **bruité** (hystérésis manquante sur le comparateur) |
| Mesure de fréquence / vitesse (PIC18) | Fonctionnel (testé à l'oscilloscope) : **code source perdu** |
| Affichage LCD | Fonctionnel |
| Alimentation 9 V → 5 V → 3,3 V | Fonctionnelle |
| PCB (Altium) | Conçu et fabriqué ; fichier PcbDoc récupéré (v66), non revérifié |
| Transmission LoRa (SX1272, SPI) | **À finaliser** |
| Boîtier | Imprimé en 3D, compact et transportable |

> ⚠️ **Le firmware (`main.c`, `lcd.h`, `.hex`) est perdu** : introuvable sur le PC, la corbeille, les shadow copies et le vault. Il ne reste que le squelette MPLAB X. Voir [`docs/CHECKLIST.md`](docs/CHECKLIST.md).

## Principe

Une cible en mouvement décale la fréquence de l'onde réfléchie : `fd = 2·v·f0·cos(θ)/c`. Le HB100 fournit ce signal Doppler (quelques centaines de Hz à kHz), qui est amplifié, mis en forme en signal carré puis la période est mesurée par le PIC. Avec `f0 = 10,525 GHz`, **1 km/h ≈ 19,5 Hz** (à θ = 0°). L'angle de 25° du montage est à corriger par `1/cos(25°)`.

![Effet Doppler](docs/img/slide_03.jpg)

## Architecture

`HB100 → amplification → comparateur → PIC18F46K22 → LCD` puis `PIC18 → (SPI) → LoRa SX1272` avec adaptation de niveaux 5 V ↔ 3,3 V. Les paquets LoRa portent : vitesse, heure de capture, identifiant du radar.

![Schéma bloc](docs/img/slide_04.jpg)

### 1. Chaîne de traitement du signal

Amplification multi-étages (amplis-op), puis mise en forme. Captures oscilloscope aux trois points de mesure :

| Après amplification | Signal bruité | Signal carré |
|---|---|---|
| ![1](docs/img/slide_06.jpg) | ![2](docs/img/slide_07.jpg) | ![3](docs/img/slide_08.jpg) |

Schéma : ![Amplification](docs/img/slide_05.jpg)

### 2. Microcontrôleur & firmware

Mesure de la période du signal carré, conversion en vitesse, affichage. Tests logiciels à l'oscilloscope :

![Période](docs/img/slide_10.jpg) ![Tests](docs/img/slide_11.jpg)

### 3. Communication LoRa

Optimisation du paquet, transmission asynchrone, arbitrage matériel et routage PCB (SX1272, SPI, 3,3 V).

![LoRa](docs/img/slide_12.jpg)

### 4. PCB & alimentation

![Alimentation](docs/img/slide_13.jpg)

Support du HB100 : ![Support](docs/img/slide_16.jpg)

| Dessus | Dessous |
|---|---|
| ![Dessus](docs/img/slide_14.jpg) | ![Dessous](docs/img/slide_15.jpg) |

### 5. Bilan

Points forts : boîtier 3D, alimentation maîtrisée, affichage lisible, mesure Doppler cohérente, code centralisé. Points faibles : LoRa à finaliser, répartition des tâches, amplification bruyante (hystérésis manquante).

![Bilan](docs/img/slide_17.jpg)

## Arborescence

```
.
├── README.md
├── docs/
│   ├── presentation_radar_doppler.pdf   Présentation (18 diapos)
│   ├── CHECKLIST.md                     Ce qui manque / à faire
│   └── img/                             Diapos exportées (illustrations)
├── PCB/
│   ├── altium_projet/                   Projet Altium : schéma, PcbDoc, bibliothèques, BOM
│   └── fabrication/                     Gerber, perçage, pick&place, DRC, rapports
├── firmware/
│   └── radar.X/                         Squelette MPLAB X (sans sources)
├── media/                               Vidéo de debug (24/06/2026)
└── archive/
    └── Altium_ProjetFinAnnee_mai2026/   1er projet Altium (schéma seul, mai 2026)
```

## Ouvrir le PCB

`PCB_Project.PrjPcb` référence le PcbDoc sous `Desktop\RadarPCB.DOC.PCBDOC` (chemin d'origine). Dans Altium : *Project → Add Existing to Project* → `PCB/altium_projet/RadarPCB.DOC.PCBDOC`. Ce PcbDoc est la **version 66 de l'historique Altium (24/06/2026)**.

## Équipe

Groupe 4 : T. Romain, T. Raffael, N. Oscar, G. Titouan, K. Inès, R. Léopold.
