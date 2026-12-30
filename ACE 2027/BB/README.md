# Big Brain

Petit module qui gère tout l'exo squelette conçu autour d'un `ESP32`. Il gère entre autre la communication entre les différents modules comme les les BIMU, le BMS et les moteurs

## Objectif
* Basé sur un esp-32-S3(numéro digikey: 1965-ESP32-S3-WROOM-1U-N16R8CT-ND)
* Communication CAN avec le reste de l'exosquelette
* Consommation minimale
* Taille minimale  minimale(5 cm par 5 cm)
* Programmation par USB
* 3 Port Ethernet(1 spécial pour le BMS et 1 pour chaque jambe)
* 3 DEL pour diagnostic( une pour alimentation de la carte, une pour les erreurs, une communication(genre le heartbeat))
* Possibilité d'avoir une carte SD
* Protection contre les ground loop si alimenté par l'ordinateur et le BMS
* protection retour tension des jambes

## Conception
Deux diodes schotty ont été rajouté pour que le USB n'alimente pas accidentellement tout l'exo et pour évité que la batterie envoie de la puissance dans le port usb accidentellement. Il n'est pas possible d'alimenté les lumières(bande lumineuse) par le port usb par sécurité, car ça peut demandé trop de courant pour le port usb et trop de perte dans la diode.

## Affectation matérielle (Pinout) — ESP32-S3-WROOM-1U-N16R8

| Périphérique | Signal / Net | GPIO ESP32-S3 | Pad Module | Notes matérielles & Configuration |
| :--- | :--- | :--- | :--- | :--- |
| **USB Natif** | `USB_D-` | **GPIO19** | Pad 13 | Piste différentielle vers connecteur USB |
| | `USB_D+` | **GPIO20** | Pad 14 | Piste différentielle vers connecteur USB |
| **UART0 (Debug)** | `U0TX` | **GPIO43** | Pad 37 | Port série par défaut (logs boot / debug) |
| | `U0RX` | **GPIO44** | Pad 36 | Port série par défaut |
| **Bus CAN (TWAI)** | `TWAI_CAN_TX` | **GPIO4** | Pad 4 | Vers pin `D` (1) du transceiver `SN65HVD232DR` |
| | `TWAI_CAN_RX` | **GPIO5** | Pad 5 | Vers pin `R` (4) du transceiver `SN65HVD232DR` |
| **Bus I2C** | `I2C_SDA` | **GPIO8** | Pad 12 | Pull-up externe 4.7 kΩ vers +3.3 V |
| | `I2C_SCL` | **GPIO9** | Pad 17 | Pull-up externe 4.7 kΩ vers +3.3 V |
| **Carte microSD** | `CARD_DETECT` | **GPIO10** | Pad 18 | Interrupteur de détection d'insertion (`CD` sur connecteur GCT) |
| | `SD_CMD` (`MOSI`) | **GPIO11** | Pad 19 | Ligne commande / MOSI (pull-up 10 kΩ vers +3.3 V) |
| | `SD_CLK` (`CLK`) | **GPIO12** | Pad 20 | Horloge bus SD / SPI |
| | `SD_DAT0` (`MISO`) | **GPIO13** | Pad 21 | Ligne donnée 0 / MISO (pull-up 10 kΩ vers +3.3 V) |
| | `SD_DAT1` | **GPIO14** | Pad 22 | Ligne donnée 1 (mode SDMMC 4-bit uniquement, pull-up 10 kΩ) |
| | `SD_DAT2` | **GPIO15** | Pad 8 | Ligne donnée 2 (mode SDMMC 4-bit uniquement, pull-up 10 kΩ) |
| | `SD_DAT3` (`CS`) | **GPIO16** | Pad 9 | Ligne donnée 3 ou Chip Select en mode SPI (pull-up 10 kΩ) |
| **LEDs d'état** | `ERROR_LED` | **GPIO6** | Pad 6 | LED d'erreur embarquée |
| | `CONNECTED_LED` | **GPIO7** | Pad 7 | LED de statut connexion embarquée |
| **Bande LED (RGB)** | `LED_DATA` | **GPIO47** | Pad 24 | Via level shifter `SN74AHCT1G125DBVR` (3.3 V → 5 V) + résistance 330 Ω |
| **Contrôle Boot** | `EN` | — | Pad 3 | Reset matériel|
| | `BOOT` | **GPIO0** | Pad 27 ||

> **Broches réservées / interdites :** Ne pas utiliser **GPIO35, GPIO36, GPIO37** (occupées par la PSRAM Octal interne de 8 Mo) ni les *strapping pins* **GPIO3, GPIO45, GPIO46**.

---

### Notes d'implémentation — Carte microSD

* **Modes de communication supportés :** Le routage matériel permet à l'équipe logicielle d'utiliser indifféremment le protocole **SPI (SDSPI)**, le **SDMMC 1-bit** ou le **SDMMC 4-bit** sans modification matérielle (l'ESP32-S3 route le périphérique SDMMC via sa matrice GPIO) :
  * **Mode SPI :** Utiliser `SD_CLK` (GPIO12), `SD_CMD` comme `MOSI` (GPIO11), `SD_DAT0` comme `MISO` (GPIO13) et `SD_DAT3` comme `CS` (GPIO16). C'est l'option la plus simple à initialiser avec les librairies standard (`SD.h` / `SdFat` / `sdspi_host`).
  * **Mode SDMMC 1-bit (recommandé pour le débit/simplicité) :** Utiliser uniquement `SD_CLK` (GPIO12), `SD_CMD` (GPIO11) et `SD_DAT0` (GPIO13). Ce mode offre environ le double du débit du SPI tout en libérant les autres broches de données (`SD_DAT1` à `SD_DAT3` restent maintenues à l'état haut par leurs pull-ups).
  * **Mode SDMMC 4-bit :** Utilise l'ensemble des 6 lignes (`CLK`, `CMD`, `DAT0`–`DAT3`) pour le débit maximal si nécessaire.
* **Capacités de cartes microSD compatibles :**
  * **Cartes supportées :** **SDSC** (jusqu'à **2 Go**) et **SDHC** (de **4 Go à 32 Go**), formatées en **FAT16** ou **FAT32**. **32 Go (SDHC, Classe 10 / U1)** est la capacité maximale officiellement recommandée et supportée nativement sans configuration particulière sous ESP-IDF et Arduino.
  * **Cartes SDXC (64 Go et plus) :** Généralement formatées d'usine en **exFAT** (non activé par défaut dans FatFs pour des raisons de licence/mémoire). Elles fonctionnent uniquement si elles sont reformatées en **FAT32** ou si le support exFAT est explicitement activé dans la configuration du firmware.

