# Tactile Jeedom

Écran tactile mural pour piloter une pièce : lumières, volets, chauffage, clim, portail…
Conçu pour les petits écrans ESP32 « Cheap Yellow Display », à placer par exemple au-dessus des interrupteurs.

- **Avec domotique** : Jeedom (plugin MQTT Manager), ou tout broker MQTT.
- **Sans domotique** : l'écran fonctionne seul, avec sa sonde, la météo, les têtes Shelly BLU, et les Shelly en MQTT direct.
- **Un seul firmware** pour tous les écrans : tout se règle depuis la page web de l'écran, sans recompiler.

## Installation

**➜ [Installer depuis le navigateur](https://loustic03.github.io/Tactile-Jeedom/)**

1. Branchez l'écran en USB à l'ordinateur, puis ouvrez la page d'installation avec **Chrome** ou **Edge** (Firefox et Safari ne savent pas accéder au port USB).
2. **Première installation** pour un écran neuf (efface tout), ou **Mise à jour** pour un écran déjà en v3 (garde les réglages).
3. Choisissez le port de l'écran. Si l'installation ne démarre pas, maintenez le bouton **BOOT** de la carte au début.

Autre outil (esptool, ESP Flash Download Tool, ESP Web Flasher) : écrire `docs/firmware/Tactile_Jeedom_vX_installation.bin` à l'adresse **0x0**.

### Premier démarrage

1. Écran à tactile résistif : touchez les 4 flèches (calibration). Le JC2432W328 n'en a pas besoin.
2. L'écran crée le Wi-Fi **Tactile-Config** (mot de passe `tactile123`) : connectez-vous, ou scannez le QR code affiché.
3. Ouvrez `http://192.168.4.1`. La page s'ouvre sur **Système** : choisissez le **mode de fonctionnement** (avec ou sans domotique), le Wi-Fi de la maison, puis **Enregistrer**.
4. L'écran redémarre sur votre réseau. Son adresse s'affiche sur l'écran (page **Info**), avec un QR code.
5. Onglet **Écran** : choisissez le **modèle d'écran** si ce n'est pas un ESP32-2432S028R (réglage par défaut).

### Mises à jour

Sans câble : téléchargez le fichier **`…_OTA.bin`** (dossier [`docs/firmware`](docs/firmware)), puis sur la page web de l'écran : **Système → Mettre à jour…**.
La page revient seule sur l'accueil une fois l'écran redémarré.

## Écrans compatibles

Les mêmes cartes que l'afficheur du routeur F1ATB. Choix dans **Écran → Modèle**.

| Carte | Taille | Afficheur | Tactile |
|---|---|---|---|
| **JC2432W328** (conseillé au mur) | 2,8" IPS | ST7789 | capacitif, sans calibration |
| ESP32-2432S028R | 2,8" | ILI9341 | résistif |
| ESP32-2432S028 | 2,8" | ST7789 | résistif |
| ESP32-2432S024R | 2,4" | ILI9341 | résistif |
| ESP32-2432S024 | 2,4" | ST7789 | résistif |
| ESP32-2432S024C | 2,4" | ILI9341 | capacitif |
| ESP32-2432S032C | 3,2" | ST7789 | capacitif (GT911) |

Les modèles 2,4" et 3,2" n'ont pas encore été essayés sur une vraie carte : vos retours sont les bienvenus.
Si l'image est à l'envers : **Retourner l'affichage**, puis recalibrer.

### Sonde de température (facultative)

DHT11, DHT22, SHT31, SHT40 / SHT41 / SHT45. Le bouton **ⓘ** de la section *Capteur d'ambiance* indique les broches à utiliser pour le modèle choisi, et une alerte prévient si une broche est déjà prise par l'écran.

| Carte | SHT (SDA / SCL) | DHT |
|---|---|---|
| 2,8" 2432S028R / 2432S028 | 27 / 22 | 22 ou 27 |
| 2,4" 2432S024R / 2432S024 | 21 / 22 | 22 ou 21 |
| 2,8" JC2432W328 | 21 / 22 (si IO21 est sorti) | 22 |
| 2,4" 2432S024C, 3,2" 2432S032C | non (I2C pris par le tactile) | 22 |

Éloignez la sonde de la carte (l'ESP32 chauffe) ; sinon réglez la **correction de température** (une valeur pour le chauffage, une pour la clim en froid).

## Ce que fait l'écran

### Trois écrans principaux, au choix

- **Accueil classique** : ambiance (température, humidité, courbe 24 h), 2 équipements favoris ★, un onglet par sorte d'équipement.
- **Thermostat** : grande température, consigne **− / +**, météo du jour, heure et date.
- **Météo & favoris** : météo, heure, et les 2 favoris ★ en grand.

Toucher l'icône météo ouvre l'accueil classique ; l'écran revient à son écran principal après 30 s sans toucher.

### Équipements (jusqu'à 12 tuiles)

Lumières (les lumières ★ se partagent l'accueil, côte à côte), volets (▲ ■ ▼ et position), portails (Voiture / Piéton), prises (avec puissance),
chauffage (consigne, modes, têtes **Shelly BLU TRV**), clim infrarouge (froid / chaud, vitesses, alimentation du groupe),
bandeau LED (8 couleurs), valeurs (production solaire, cuve…), scènes.

### Et aussi

- **Météo** [Open-Meteo](https://open-meteo.com), gratuite, sans compte : tapez la ville puis **Chercher**.
- **Programmateur** à 6 plages : écran éteint la nuit, toujours allumé, thermostat le matin, accueil le soir…
- **Mode de la pièce** (ex. invités) : toucher l'ambiance → Activer / Désactiver. Synchronisé avec Jeedom si besoin.
- **Annuaire des écrans** : chaque écran voit les autres de la maison (Info → Écrans), même sans broker.
- **QR codes** : rejoindre le Wi-Fi de configuration, ouvrir la page web de l'écran.
- **Réglages sur l'écran** : luminosité, mise en veille.
- **Sauvegarde / restauration** de la configuration (les mots de passe ne sont jamais exportés).

## Avec Jeedom

1. Un **broker MQTT** (Mosquitto de MQTT Manager, ou externe) et le plugin **MQTT Manager** (topic racine `jeedom`).
2. Sur chaque équipement utilisé par l'écran : *Configuration avancée → Informations complémentaires →* **Transmettre l'équipement en MQTT** (états en temps réel).
3. Facultatif : l'adresse de Jeedom et la **clé API** dans l'écran (Système → Connexions) pour choisir les commandes dans des listes et utiliser **Pré-remplir**.
4. Onglet **Équipements** : indiquez combien d'équipements de chaque sorte, puis l'**ID Jeedom** de chaque commande (🔍 pour chercher, **Pré-remplir** pour proposer les ID d'un équipement).

| Saisie | Effet |
|---|---|
| `16913` | commande Jeedom n° 16913 |
| `1234\|{"slider":19.5}` | commande Jeedom avec un message choisi |
| `mqtt:atelier/ventilo/set\|ON` | publie `ON` sur un topic |
| `mqtt:atelier/ventilo/etat` ou `…#champ` | lit un topic (ou un champ d'un message JSON) |

## Sans domotique

**Système → Mode de fonctionnement → Sans domotique**. Les réglages MQTT et Jeedom sont masqués (pas effacés).
Fonctionnent alors : la sonde de l'écran, la météo, le programmateur, le mode de la pièce, les têtes **Shelly BLU TRV** (par la passerelle BLU, en HTTP) et l'annuaire des écrans.

**Shelly Gen2 / Gen3** : bouton **Shelly MQTT** dans la fiche d'une lumière ou d'une prise (il faut un broker MQTT).
Dans le Shelly, *Settings → MQTT* : cochez **Enable MQTT Control**, **RPC status notifications** et **Generic status update over MQTT**
(sans cette dernière case, l'interrupteur mural ne met pas l'écran à jour).

## Topics MQTT publiés par l'écran

Préfixe par défaut `tactile/<nom réseau>` :

| Topic | Contenu |
|---|---|
| `…/etat` | `online` / `offline` |
| `…/ip` | adresse IP |
| `…/temperature`, `…/humidite` | mesures de la sonde |
| `…/mode` | mode de la pièce : `on` / `off` |
| `…/cmd` ← | envoyer `reveil` pour rallumer l'écran (détecteur de présence…) |
| `tactile/annuaire/<nom réseau>` | annonce de l'écran (pièce, IP, version, température) |

## Remerciements

Pilotes multi-écrans adaptés de l'[afficheur du routeur F1ATB](https://github.com/loustic03/Afficheur-routeur). Météo : [Open-Meteo](https://open-meteo.com).

## Licence

Firmware distribué gratuitement, sous forme de fichiers `.bin` uniquement (le code source n'est pas publié).
