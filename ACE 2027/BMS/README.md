# BMS — Battery Management System

> **Carte de gestion, de protection et de distribution de l'alimentation de l'exosquelette.**

Le BMS assure la supervision des deux batteries, les séquences de commutation, la protection contre les défauts électriques et l'alimentation des sous-systèmes critiques, notamment les rails **5 V** et **48 V** (tension batterie directe 42 V – 63 V).

---

## 1. Vue d'ensemble

Le BMS doit :
- Gérer l'arrêt d'urgence de l'exosquelette ;
- Protéger chaque batterie individuellement ;
- Sélectionner automatiquement ou manuellement la source d'alimentation active ;
- Distribuer la puissance aux sous-systèmes (**5 V** logique/capteurs et **rail puissance moteurs**) ;
- Communiquer l'état du système au module principal (**MoBo**) ;
- Sécuriser les circuits contre les courts-circuits, l'inversion de polarité et les surintensités.

---

## 2. Objectifs fonctionnels

- **Protections électriques :**
  - Intégrer des fusibles de sécurité : un par batterie, un par jambe et un pour le circuit 5 V ;
  - Inclure une protection contre la polarité inversée et les courants inverses (*back-EMF*) ;
  - Mettre en place une stratégie de *handshake* (ou diodes idéales) pour éviter tout court-circuit entre les deux batteries lors du basculement.
- **Distribution et puissance :**
  - Gérer un courant continu de **5 A** sur le rail puissance (48 V / 60 V nominal) ;
  - Fournir **2,5 A à 5 V continu** pour les sous-systèmes (`BIMU`, `MoBo` et logique du `BMS`).
- **Connectique et interfaces :**
  - Utiliser des connecteurs **XT30** pour les entrées batteries et les sorties vers chaque jambe ;
  - Prévoir une connexion **Ethernet** dédiée à la distribution 5 V et au bus **CAN** ;
  - Permettre le basculement automatique entre les deux batteries.
- **Diagnostic visuel et télémétrie :**
  - Ajouter des LED témoins après chaque fusible pour valider rapidement leur état ;
  - Fournir un indicateur du pourcentage de batterie restante (estimation par comptage de Coulombs / tension) ;
  - Intégrer des indicateurs visuels d'état autour des supports de batteries.

---

## 3. Caractéristiques de la batterie

- **Modèle de batterie :** [DeWalt FLEXVOLT 20V/60V MAX 9,0 Ah (DCB609)](https://www.homedepot.ca/produit/dewalt-batterie-flexvolt-20v-60v-max-9-0-ah-lot-de-2/1001032332?rrec=true)
- **Chargeur officiel utilisé :** [DeWalt Chargeur rapide 12 A (DCB1112)](https://www.homedepot.ca/produit/dewalt-chargeur-rapide-au-lithium-ion-12-a-compatible-avec-les-batteries-20-v-60-v/1001560873)

> **Note :** Les spécifications internes ci-dessous proviennent d'analyses techniques communautaires et de démontages, DeWalt ne publiant pas de fiche technique interne détaillée.

- **Architecture interne :** 15 cellules Li-ion configurées en **5S3P** (20 V / 9 Ah) ou **15S1P** (60 V / 3 Ah) selon l'outil connecté.
- **Cellules identifiées :** [Samsung INR21700-30T](https://www.shoptronica.com/ficheros/samsung-INR21700-30t-datasheet.pdf) (format 21700, 3 000 mAh, résistance interne ~10–12 mΩ).

| Paramètre | Par cellule | Pack complet (15S1P) | Notes de conception |
| :--- | :---: | :---: | :--- |
| **Tension maximale** | 4,20 V | **63,0 V** | Composants dimensionnés pour 80 V – 100 V min. |
| **Tension nominale** | 3,60 V | **54,0 V** | Appellation commerciale « 60V MAX ». |
| **Tension minimale visée** | 2,80 V – 3,00 V | **42,0 V – 45,0 V** | Seuil de coupure à **45 V** validé (retour d'expérience *Barpexpert*, sans vieillissement prématuré). |
| **Tension minimale absolue** | 2,50 V | **37,5 V** | Seuil critique destructif. |
| **Courant continu maximal** | 35 A | **17,5 A** | Déclassé de 50 % par sécurité thermique (boîtier fermé non ventilé). |

- **Capteur thermique (`TH`) :** Thermistance **NTC 10 kΩ à 25 °C** ($\beta \approx 3435\text{ K à }3950\text{ K}$). **Attention :** la thermistance est référencée au rail positif **`B+` (~60 V)** et non à la masse.

![Connexions du port batterie](image.png)

**Références techniques :**
- [Démontage complet de la batterie DCB609 (YouTube)](https://www.youtube.com/watch?v=VAmghq7XadQ)
- [Schéma interne, seuils de température et basse tension (Reddit)](https://www.reddit.com/r/Dewalt/comments/1ershh9/dewalt_battery_schematic_temp_and_low_voltage/)
- [Fonctionnement de la broche ID DeWalt (All About Circuits)](https://forum.allaboutcircuits.com/threads/does-anybody-with-any-info-re-id-pin-on-dewalt-18-20v-power-tool-batteries.145321/)

---

## 4. Conception et bilans de puissance

### Hypothèses générales
- Seuls les **ESP32 du MoBo** utilisent la connectivité sans fil (incluse dans le budget).
- La marge **MISC** couvre les pertes du PCB, les pertes de conversion, les composants annexes et les témoins d'état.
- **`LED_BMS`** désigne l'enveloppe réservée aux rubans LED de signalisation non critiques (calculée séparément).

### Budget de puissance du rail 5 V

Les estimations ci-dessous supposent une régulation locale à **3,3 V** avec une marge de conversion de **20 %** :

| Charge | Hypothèse de calcul | Puissance estimée |
| :--- | :--- | ---: |
| **MoBo** | `(300 mA + 100 mA MISC) × 3,3 V` | **1,32 W** |
| **BIMU** | `5 × (35 mA + 100 mA MISC) × 3,3 V` | **2,23 W** |
| **BMS** | `(100 mA + 100 mA MISC) × 3,3 V` | **0,66 W** (+ `LED_BMS`) |
| **Total secondaire** | — | **4,21 W** |

En retenant un rendement prudent de **80 %** pour le convertisseur principal (large plage d'entrée 42 V – 63 V vers 5 V) :

```text
P_nécessaire = 4,21 W / 0,80 = 5,26 W
I_5V         = 5,26 W / 5 V  = 1,05 A
```

**Dimensionnement du convertisseur et du câble Ethernet :**
- Le câble Ethernet envisagé (conducteurs **23 AWG**) supporte environ **0,7 A par conducteur**. Avec 3 conducteurs pour le `5 V` et 3 pour le `GND`, la capacité de transport atteint **2,1 A** (uniquement pour le `MoBo` et les `BIMU`, la consommation du `BMS` restant locale).
- Le convertisseur cible sera sélectionné entre **2 A et 4 A** pour conserver une marge d'évolution, protégé par un fusible de **2 A** en amont du câble Ethernet.

### Pertes dans la diode de protection (voie contrôle)

Pour un pire cas de **4 A sous 5 V** en sortie de convertisseur (rendement 80 %) sous une tension batterie de 60 V :

```text
I_diode = (4 A × 5 V) / (0,80 × 60 V) = 0,42 A
```

D'après la courbe de dissipation de la diode retenue :

```text
P_diode = 0,54 × I_F + 0,08 × I_F²
P_diode = (0,54 × 0,42) + (0,08 × 0,42²) = 0,24 W
```

Cette dissipation est faible, mais l'échauffement devra être validé dans le boîtier fermé final.

### Calcul des rubans LED (`LED_BMS`)

- **Base constructeur :** [Ruban LED adressable 5 V](https://www.amazon.ca/BTF-LIGHTING-Similar-Individually-Addressable-Lighting/dp/B0F62XVXNS/ref=ast_sto_dp_puis?th=1) donné à **11 W/m** max (soit **1,1 W** / **0,22 A** pour une section de 10 cm).
- **Consommation réelle visée (luminosité bridée à 30–40 %) :** environ **0,44 W** (**0,088 A** sous 5 V) pour 10 cm.

---

## 5. Sécurité et protection des fusibles

### Dimensionnement du fusible principal (rail puissance)

Le système alimente :
- **4 moteurs** consommant jusqu'à **0,8 A** chacun sous 48 V (`I_moteurs = 4 × 0,8 A = 3,20 A`) ;
- **Le convertisseur 5 V** (rendement 80 %) :
  - *Cas nominal (1 A sous 5 V) :* `I_5V = (5 V × 1 A) / (48 V × 0,80) = 0,13 A` $\rightarrow$ `I_total = 3,33 A`
  - *Cas pire pic (4 A sous 5 V) :* `I_5V = (5 V × 4 A) / (48 V × 0,80) = 0,52 A` $\rightarrow$ `I_total = 3,72 A`

Avec une marge de sécurité de **25 %** :

```text
I_fusible (nominal)  = 3,33 A × 1,25 = 4,17 A
I_fusible (pire cas) = 3,72 A × 1,25 = 4,65 A
```

Un fusible de **4 A** risquerait de fondre en pleine charge ; un calibre de **5 A (temporisé / *Slow-Blow*)** est retenu.

### Courant de démarrage ($I^2t$)

Le fusible *Slow-Blow* doit encaisser l'appel de courant au démarrage des moteurs ($I_{\text{start}} = I_{\text{normal}} + I_{\text{spike}}$) sans déclencher :

```text
I²t_impulsion = I_peak² × t_pulse
I²t_requis    = I²t_impulsion × M   (avec M = facteur de marge thermique/vieillissement)
```

**Références de fusibles à l'étude :**
- [Littelfuse — Série 372 (Axial/Radial Slow-Blow)](https://www.littelfuse.com/products/fuses-overcurrent-protection/fuses/axial-radial-thru-hole-fuses#Zi1zZXJpZXM9MzcyJm5mLW1heGltdW1fYWNfdm9sdGFnZV92X2RlY2ltYWw9NzAuLi4xMDAwJm5mLW5vbWluYWxfbWVsdGluZ19pX3NxdWFyZWRfdF9hX3NxdWFyZWRfcGVyX3NlY29uZF9kZWNpbWFsPTE2Li4uMzImY3E9KCU0MGxldmVsdGhyZWVjYXRlZ29yeSUzRCUzRCUyMkF4aWFsJTIwUmFkaWFsJTIwVGhydSUyMEhvbGUlMjBGdXNlcyUyMiklMjAoJTQwbGV2ZWxudW1iZXIlM0QlM0Q3KSUyMCglNDBsZXZlbHR3b2NhdGVnb3J5JTNEJTNEJTIyRnVzZXMlMjIpJTIwKCU0MGxldmVsb25lY2F0ZWdvcnklM0QlM0QlMjJGdXNlcyUyMCUyNiUyME92ZXJjdXJyZW50JTIwUHJvdGVjdGlvbiUyMik=)
- [Littelfuse 0225002.MXP — Mini fusible verre 2 A (DigiKey)](https://www.digikey.ca/en/products/detail/littelfuse-inc/0225002-MXP/777781)
- [Sélection comparative de fusibles (DigiKey)](https://www.digikey.ca/en/products/filter/fuses/139?s=N4IgjCBcoGwJxVAYygMwIYBsDOBTANCAPZQDaIAzHAKw0UgC6hADgC5QgDKrATgJYA7AOYgAvoTBwAHAmggUkDDgLEyIAAyNxIAExgALPsQg2HAKoC%2BrAPKoAsrnTYArj1whCzjgDUPIALaCHPpSfv7oAB4cBpraALQ6xgq8ziokkOTUWtqJGSCoznhaQA)

---

## 6. Sélection des MOSFETs

Critères de sélection : minimiser le $R_{\text{DS(on)}}$ pour limiter les pertes par conduction, conserver au moins **20 V de marge** au-dessus des 63 V max (soit $\ge 80\text{ V}$), et maintenir une charge de grille ($Q_g$) modérée pour une commutation rapide.

| Option | Référence (Canal P) | $V_{\text{DS}}$ max | $R_{\text{DS(on)}}$ | $Q_g$ | Lien |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **80 V — Choix 1** | `SQS181ELNW-T1-GE3` (Vishay) | 80 V | 31 mΩ | 45 nC | [DigiKey](https://www.digikey.ca/en/products/detail/vishay-siliconix/SQS181ELNW-T1-GE3/20512189) |
| **80 V — Choix 2** | `MCAC017P08Y-TP` (MCC) | 80 V | **17 mΩ** | 93 nC | [DigiKey](https://www.digikey.ca/en/products/detail/mcc-micro-commercial-components/MCAC017P08Y-TP/25965041) |
| **100 V — Choix 1** | `SQJ211ELP-T1-GE3` (Vishay) | 100 V | 30 mΩ | 68 nC | [DigiKey](https://www.digikey.ca/en/products/detail/vishay-siliconix/SQJ211ELP-T1-GE3/13540573) |
| **100 V — Choix 2** | `GT250P10T` (Goford) | 100 V | 31 mΩ | 73 nC | [DigiKey](https://www.digikey.ca/en/products/detail/goford-semiconductor/GT250P10T/19524544) |

---

## 7. Points à confirmer avant validation finale

- **Batteries et connectique :**
  - Validation finale du connecteur **XT30** vs **XT60** selon les pointes de courant mesurées sur les jambes ;
  - Conception du circuit LED dédié aux supports de batteries.
- **Profil de charge des moteurs :**
  - Mesure expérimentale du courant de démarrage ($I_{\text{peak}}$ et durée $t_{\text{pulse}}$) et du courant continu réel par jambe.
- **Logique et contrôle :**
  - Implémentation de la méthode de mesure de l'état de charge (SoC) par **comptage de Coulombs** ;
  - Validation du protocole de sélection et basculement de batterie basé sur les **3 lectures de tension**.
- **Thermique :**
  - Validation thermique en boîtier fermé du convertisseur 5 V, des MOSFETs et des fusibles *(risque thermique estimé faible à ce stade)*.

---

Le BMS constitue le cœur de la distribution d'énergie de l'exosquelette. Son dimensionnement actuel s'oriente vers un **convertisseur 5 V de 2 à 4 A** (protégé à 2 A vers le réseau Ethernet) et une **protection principale de 5 A *Slow-Blow*** sur le rail de puissance, offrant une marge robuste face aux appels de courant des moteurs tout en garantissant un basculement sécurisé entre les deux batteries DeWalt.