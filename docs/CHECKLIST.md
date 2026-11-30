# Checklist de complétude du projet

Légende : ✅ présent · ⚠️ présent mais non vérifié / partiel · ❌ manquant

## Firmware / code
- ❌ `main.c` du radar (mesure de période, calcul de vitesse, boucle principale) — perdu
- ❌ `lcd.h` / `lcd.c` modifiés pour le projet — perdus (le squelette référence `5.Voltmetre.X-Modifie_2/{general.h,lcd.h,lcd.c,voltmetre.c}` : le code vient du TP voltmètre, à retrouver chez un coéquipier, OneDrive ou la correction du TP)
- ❌ `.hex` compilé — perdu (aucun moyen de reflasher la carte telle quelle ; sinon relire la mémoire du PIC avec un PICkit si non protégé en lecture)
- ⚠️ Squelette MPLAB X `firmware/radar.X` : sans sources, chemins absolus vers `C:\Users\oscic\...` à corriger
- ❌ Driver LoRa SX1272 (SPI, init, envoi de paquet) — transmission non finalisée
- ❌ Format de paquet documenté (vitesse, heure, ID radar)
- ❌ Correction d'angle (25° → 1/cos 25°) : à vérifier dans le calcul
- ❌ Tests / procédure de calibration (vitesse de référence)
- ❌ Fichier de config (fréquence Doppler → km/h, constantes)

## PCB / électronique
- ✅ Schéma `radar.SchDoc` + bibliothèques `Radar.SchLib` / `Radar.PcbLib`
- ⚠️ `RadarPCB.DOC.PCBDOC` : version 66 récupérée de l'historique, **jamais rouverte dans Altium** → à ouvrir, vérifier que c'est bien la version fabriquée
- ⚠️ DRC du 17/06/2026 : 3 violations « Un-Routed Net » (cuivre mort sans net) + 1 avertissement (polygone `GND_L02_P000` à repourer) — à refaire
- ⚠️ `.PrjPcb` : chemin vers le PcbDoc cassé (`Desktop\…`), à rattacher
- ✅ Sorties de fabrication (Gerber, GTO/GTS/GBO/GBS, perçage, pick&place, DRC)
- ⚠️ Pas de fichier perçage NC Drill (.drl/.txt) clairement identifié ; fichiers GM* à vérifier
- ❌ Export PDF du schéma et vues 3D / photos du PCB assemblé
- ❌ BOM exploitable (CSV avec références fournisseurs) — seul `.BomDoc` Altium
- ❌ **Correctif amplification** : ajouter une hystérésis (trigger de Schmitt) sur le comparateur → bruit ; prévoir une v2 du PCB
- ❌ Datasheets dans le dépôt (HB100, PIC18F46K22, SX1272, ampli-op) — présentes seulement en local

## Documentation
- ✅ README, présentation PDF (18 diapos), diapos exportées en images
- ❌ Présentation source `.pptx` (seul l'export PDF est conservé)
- ❌ Captures d'écran de juin 2026 (non retrouvées)
- ❌ Photos du montage final et du boîtier
- ❌ Fichiers 3D du boîtier (STL / STEP) et du support du HB100
- ❌ Schéma de câblage global (PIC ↔ LCD ↔ LoRa ↔ HB100)
- ❌ Mesures de validation (vitesse réelle vs affichée) et rapport de test
- ⚠️ Vidéo de debug du 24/06/2026 présente mais non décrite (ajouter une légende dans le README)

## Dépôt / organisation
- ✅ Arborescence classée (`PCB/`, `firmware/`, `docs/`, `media/`, `archive/`)
- ❌ Licence (si dépôt public) et `.gitignore` (`nbproject/private`, `*.$$$`, `History/`)
- ❌ Noms des membres vs rôles / répartition des tâches (point faible cité dans le bilan)
- ⚠️ Dépôt public : vérifier qu'aucune donnée personnelle n'apparaît (chemins `C:\Users\oscic\…` dans les fichiers de projet)

## Priorités suggérées
1. Retrouver le firmware (coéquipiers, OneDrive, lecture du PIC).
2. Rouvrir le PcbDoc dans Altium, repourer les polygones, refaire le DRC.
3. Finaliser le LoRa.
4. v2 : hystérésis sur le comparateur.
5. Ajouter photos, STL du boîtier et mesures de validation.
