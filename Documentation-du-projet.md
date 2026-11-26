<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mini-projet Systèmes Embarqués Biomédicaux 2025</h1>
<p>Système de monitoring biomédical basé sur trois cartes <strong>ESP32</strong> et un <strong>Raspberry Pi 4</strong>. Les ESP32 mesurent le pouls, la SpO2 et le mouvement d'une personne, puis publient les données sur un broker <strong>MQTT</strong>. <strong>Node-RED</strong> les traite et les affiche en temps réel sur un dashboard.</p>
<h2>Sommaire</h2>
<ol>
<li><a href="https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#1-composants-utilis%C3%A9s">Composants utilisés</a></li>
<li><a href="https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#2-architecture-du-syst%C3%A8me">Architecture du système</a></li>
<li><a href="https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#3-sch%C3%A9mas-de-branchement">Schémas de branchement</a></li>
<li><a href="https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#4-photos-r%C3%A9elles-du-montage">Photos réelles du montage</a></li>
<li><a href="https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#5-raspberry-pi--mqtt-et-node-red">Raspberry Pi : MQTT et Node-RED</a></li>
<li><a href="https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#6-r%C3%A9sultats--captures-du-dashboard">Résultats : captures du dashboard</a></li>
<li><a href="https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#7-installation-et-d%C3%A9pannage">Installation et dépannage</a></li>
</ol>
<hr>
<h2>1. Composants utilisés</h2>
<h3>1.1 Cartes</h3>

Composant | Rôle | Adresse MAC
-- | -- | --
Raspberry Pi 4 | Broker MQTT, Node-RED, dashboard | 88:a2:9e:3d:8f:27
ESP32 autonome (FireBeetle) | Bouton poussoir et LED | 24:DC:C3:14:33:6C
ESP32 capteurs (FireBeetle) | Mesure du pouls, de la SpO2 et du mouvement | ec:62:60:5a:86:40
ESP32 maître (FireBeetle) | Interroge l'ESP32 capteurs par le bus filaire et publie l'état du branchement | 24:DC:C3:14:38:24


<hr>
<p><em>Documentation rédigée par @Flo0zy, novembre 2026.</em></p></body></html><!--EndFragment-->
</body>
</html># Mini-projet Systèmes Embarqués Biomédicaux 2025

Système de monitoring biomédical basé sur trois cartes **ESP32** et un **Raspberry Pi 4**. Les ESP32 mesurent le pouls, la SpO2 et le mouvement d'une personne, puis publient les données sur un broker **MQTT**. **Node-RED** les traite et les affiche en temps réel sur un dashboard.

## Sommaire

1. [[Composants utilisés](https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#1-composants-utilis%C3%A9s)](#1-composants-utilisés)
2. [[Architecture du système](https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#2-architecture-du-syst%C3%A8me)](#2-architecture-du-système)
3. [[Schémas de branchement](https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#3-sch%C3%A9mas-de-branchement)](#3-schémas-de-branchement)
4. [[Photos réelles du montage](https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#4-photos-r%C3%A9elles-du-montage)](#4-photos-réelles-du-montage)
5. [[Raspberry Pi : MQTT et Node-RED](https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#5-raspberry-pi--mqtt-et-node-red)](#5-raspberry-pi--mqtt-et-node-red)
6. [[Résultats : captures du dashboard](https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#6-r%C3%A9sultats--captures-du-dashboard)](#6-résultats--captures-du-dashboard)
7. [[Installation et dépannage](https://claude.ai/chat/c61160ed-c626-47dd-800c-ff5e23be98e8#7-installation-et-d%C3%A9pannage)](#7-installation-et-dépannage)

---

## 1. Composants utilisés

### 1.1 Cartes

| Composant | Rôle | Adresse MAC |
|---|---|---|
| Raspberry Pi 4 | Broker MQTT, Node-RED, dashboard | `88:a2:9e:3d:8f:27` |
| ESP32 autonome (FireBeetle) | Bouton poussoir et LED | `24:DC:C3:14:33:6C` |
| ESP32 capteurs (FireBeetle) | Mesure du pouls, de la SpO2 et du mouvement | `ec:62:60:5a:86:40` |
| ESP32 maître (FireBeetle) | Interroge l'ESP32 capteurs par le bus filaire et publie l'état du branchement | `24:DC:C3:14:38:24` |

**Accès au Raspberry Pi**

| Élément | Valeur |
|---|---|
| SSH | `iot@172.18.32.40` |
| Broker MQTT | `172.18.32.40:1883` |
| Node-RED | `http://172.18.32.40:1880` |
| Dashboard | `http://172.18.32.40:1880/dashboard/esp32` |

### 1.2 Capteurs et périphériques

| Composant | Mesure | Interface | Adresse I2C |
|---|---|---|---|
| MAX30102 (DFRobot) | Pouls (bpm), SpO2 (%), température de la carte | I2C (bus 2) | `0x57` |
| MPU6050 | Accélération (m/s²) et vitesse angulaire (rad/s) | I2C (bus 0) | `0x68` |
| Bouton poussoir | Appui, utilisé pour l'historique des mesures | GPIO | - |
| LED de la carte | Commandée depuis le dashboard (switch) | GPIO 4 | - |

> **Note :** le capteur DHT11 (température et humidité) a été retiré du projet. Sa broche (25) sert maintenant de SDA au MAX30102.

### 1.3 Logiciels

| Logiciel | Usage |
|---|---|
| Arduino IDE / bibliothèques ESP32 | Programmation des trois cartes |
| Mosquitto (broker MQTT) | Échange des messages sur le Raspberry Pi |
| Node-RED | Traitement des données |
| Dashboard 2.0 (`@flowfuse/node-red-dashboard` 1.36.1) | Interface de visualisation |
| Cirkit Designer | Schémas de branchement |

---

## 2. [Architecture du système](https://claude.ai/chat/images/schema_mini_projet.png)

![Architecture du système](images/schema_mini_projet.png)

Le Raspberry Pi 4 héberge le broker MQTT et Node-RED. Le PC 1 l'administre en SSH/HTTP. Deux ESP32 communiquent en Wi-Fi avec le broker : l'ESP32 maître et l'ESP32 autonome (bouton et LED). L'ESP32 capteurs est relié au maître par un bus filaire (I2C, esclave à l'adresse `0x55`) : le maître lit un code d'état sur ce bus et le publie. Le PC 2 contrôle l'ESP32 maître (USB/série). Toutes les données transitent par le broker. Seul le switch LED du dashboard renvoie un message vers un ESP32 (topic `esp32/output`).

![[Flux de données](https://claude.ai/chat/images/architecture_flux.png)](images/architecture_flux.png)

---

## 3. Schémas de branchement

Schémas réalisés avec Cirkit Designer.

### 3.1 ESP32 capteurs (MAX30102 + MPU6050)

![[Branchement ESP32 capteurs](https://claude.ai/chat/images/cablage_esp32_capteurs.png)](images/cablage_esp32_capteurs.png)

| Composant | Bus | Pins ESP32 | Adresse I2C |
|---|---|---|---|
| MPU6050 | `Wire` (bus 0) | SDA 21, SCL 22 | `0x68` |
| MAX30102 (DFRobot) | `I2C_2 = TwoWire(1)` | SDA 25, SCL 26, 100 kHz | `0x57` |
| LED de la carte | GPIO | 4 | - |
| Alimentation capteurs | - | 3.3 V et GND | - |

Les deux capteurs I2C sont sur deux bus séparés, car l'ESP32 n'a que deux contrôleurs I2C.

### 3.2 ESP32 maître

![[Branchement ESP32 maître](https://claude.ai/chat/images/cablage_esp32_master.png)](images/cablage_esp32_master.png)

Le maître lit 1 octet toutes les 2 s sur l'esclave I2C `0x55` (l'ESP32 capteurs), puis publie le code et sa description.

### 3.3 ESP32 autonome (bouton et LED)

![[Branchement ESP32 autonome](https://claude.ai/chat/images/cablage_esp32_bouton.png)](images/cablage_esp32_bouton.png)

---

## 4. Photos réelles du montage

![[Montage réel : ESP32 capteurs](https://claude.ai/chat/images/photo_esp32_capteurs.jpg)](images/photo_esp32_capteurs.jpg)
*ESP32 capteurs avec MAX30102 et MPU6050.*

![[Montage réel : ESP32 maître](https://claude.ai/chat/images/photo_esp32_master.jpg)](images/photo_esp32_master.jpg)
*ESP32 maître et liaison filaire avec l'ESP32 capteurs.*

![[Montage réel : ESP32 autonome](https://claude.ai/chat/images/photo_esp32_bouton.jpg)](images/photo_esp32_bouton.jpg)
*ESP32 autonome avec bouton et LED.*

---

## 5. Raspberry Pi : MQTT et Node-RED

### 5.1 Schéma des flux Node-RED

![[Flux Node-RED](https://claude.ai/chat/images/flux_nodered.png)](images/flux_nodered.png)

Le flux tient dans un seul onglet. Tous les nœuds MQTT utilisent le même broker `172.18.32.40:1883` (pas `localhost`).

### 5.2 Topics MQTT

Tous les topics commencent par `esp32/`, donc `esp32/#` permet de tout voir sur le broker. **Les majuscules comptent** : `heartRate` et `DFRobot` s'écrivent exactement ainsi.

| Topic | Émetteur | Contenu | Fréquence |
|---|---|---|---|
| `esp32/DFRobot/heartRate` | ESP32 capteurs | Pouls en bpm (entier) | 4 s, si > 0 |
| `esp32/DFRobot/spo2` | ESP32 capteurs | SpO2 en % (entier) | 4 s, si > 0 |
| `esp32/DFRobot/boardTemp` | ESP32 capteurs | Température de la carte en °C | 4 s |
| `esp32/MPU6050/accelX`, `accelY`, `accelZ` | ESP32 capteurs | Accélération en m/s² | 4 s |
| `esp32/MPU6050/gyroX`, `gyroY`, `gyroZ` | ESP32 capteurs | Vitesse angulaire en rad/s | 4 s |
| `esp32/master/errorCode` | ESP32 maître | Code erreur 0 à 10 | 2 s |
| `esp32/master/errorMessage` | ESP32 maître | Description du code (texte) | 2 s |
| `esp32/button1` | Bouton physique | `down` à l'appui (répété tant qu'il est tenu), `up` au relâchement (2 à 4 s de retard) | à chaque appui |
| `esp32/output` | Node-RED (switch LED) | `on` / `off` | à chaque clic |

### 5.3 Codes d'erreur de l'ESP32 maître

| Code | Constante | Description publiée |
|---|---|---|
| 0 | `ERR_NONE` | Aucune erreur |
| 1 | `ERR_WIFI_LOST` | Perte du Wifi |
| 2 | `ERR_SENSOR_DISCONNECT` | Capteur non connecte |
| 3 | `ERR_SENSOR_READ` | Erreur de lecture du capteur |
| 4 | `ERR_TEMP_LIMIT` | Temperature hors limites |
| 5 | `ERR_LOW_VOLTAGE` | Tension alimentation insuffisante |
| 6 | `ERR_SERIAL_LOST` | Perte communication serie |
| 7 | `ERR_LOW_MEMORY` | Memoire insuffisante |
| 8 | `ERR_I2C` | Erreur communication I2C |
| 9 | `ERR_WATCHDOG` | Watchdog declenche |
| 10 | `ERR_UNKNOWN` | Erreur systeme inconnue |

Sans réponse de l'esclave, le maître publie le code 8 : « Erreur : aucune reponse du Slave ».

### 5.4 Traitements dans Node-RED

| Traitement | Règle |
|---|---|
| Zones cardiaques | bas (< 60), normal (60 à 100), élevé (100 à 140), intense (> 140) |
| Qualité SpO2 | normale (≥ 95), à surveiller (90 à 94), basse (< 90) |
| Activité | norme de l'accélération : chute si < 3 m/s², sinon repos, mouvement ou agitation selon l'écart à 9,81 |
| Alerte pouls | vert de 60 à 90 bpm, rouge au-dessus de 90 |
| Historique | un appui = une ligne avec les dernières valeurs ; `down` répétés pendant 3 s = remise à zéro (`HOLD_MS`) |

L'historique et les compteurs des camemberts sont gardés en mémoire : ils sont effacés si Node-RED redémarre.

---

## 6. Résultats : captures du dashboard

Dashboard : `http://172.18.32.40:1880/dashboard/esp32` (page unique « ESP32 Monitoring », thème clair).

| Groupe | Contenu |
|---|---|
| Cardio : MAX30102 | Alerte pouls (vert / rouge), jauge fréquence cardiaque (0 à 200 bpm), jauge SpO2 (80 à 100 %), courbe pouls, SpO2 et température |
| Mouvement : MPU6050 | Courbe accélération X, Y, Z (-20 à 20 m/s²) |
| Répartition | Camembert zones cardiaques, anneau qualité SpO2, camembert activité |
| Commandes et état | Switch LED de la carte, température de la carte, état du branchement |
| Historique des mesures | Compteur d'enregistrements et tableau des snapshots |

![[Vue d'ensemble du dashboard](https://claude.ai/chat/images/dashboard_vue_generale.png)](images/dashboard_vue_generale.png)
*Vue d'ensemble.*

![[Cardio](https://claude.ai/chat/images/dashboard_cardio.png)](images/dashboard_cardio.png)
*Groupe Cardio : alerte, jauges et courbes.*

![[Mouvement](https://claude.ai/chat/images/dashboard_mouvement.png)](images/dashboard_mouvement.png)
*Groupe Mouvement : accélération X, Y, Z.*

![[Répartition](https://claude.ai/chat/images/dashboard_repartition.png)](images/dashboard_repartition.png)
*Camemberts : zones cardiaques, qualité SpO2, activité.*

![[Historique](https://claude.ai/chat/images/dashboard_historique.png)](images/dashboard_historique.png)
*Historique des mesures : un clic ajoute une ligne, un maintien de 3 s vide le tableau.*

Le tableau d'historique contient l'heure, le pouls, la SpO2, la température de la carte, l'accélération X, Y, Z et l'état du branchement. `--` dans une case signifie qu'aucune valeur n'a été reçue pour ce capteur depuis le démarrage de Node-RED.

> Le pouls et la SpO2 n'arrivent qu'avec le doigt posé à plat sur le capteur, sans bouger, pendant 15 à 20 s.

---

## 7. Installation et dépannage

### Importer le flux Node-RED

Le flux de référence est `flow-complet.json`. Il s'importe **toujours par fichier**, jamais par copier-coller du texte.

1. Supprimer l'onglet du flux existant, puis **Déployer**.
2. ☰ → **Importer** → sélectionner un fichier à importer → `flow-complet.json`.
3. Choisir **Remplacer** si Node-RED le demande, puis **Déployer**.
4. Ouvrir `/dashboard/esp32` et recharger avec Ctrl + F5.

Pour sauvegarder la version qui marche : ☰ → **Exporter** → **Tous les flux**.

### Dépannage

| Symptôme | Solution |
|---|---|
| « MAX init fail! » en boucle | MAX30102 sur 25/26, DHT11 retiré de la pin 25 |
| Pouls ou SpO2 absents | Doigt à plat 15 à 20 s : à 0, rien n'est publié |
| `mqtt in` « déconnecté » | Broker `172.18.32.40`, pas `localhost` |
| Nœuds invalides ou manquants après import | Supprimer les anciens `ui-page` et `ui-group`, importer avec Remplacer |
| `SyntaxError` dans une function | Importer le fichier, pas son texte copié (`l.hr` devient un lien) |
| Historique vide ou qui ne se vide pas | Le `up` arrive en retard et `down` se répète : régler `HOLD_MS` |
| Code Master cassé | `Wire.read` suivi d'un lien doit s'écrire `Wire.read()` |

---

*Documentation rédigée par @Flo0zy, novembre 2026.*