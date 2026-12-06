<h1 align="center">TSUN-Gen3-Proxy</h1>
<p align="center">Un proxy pour</p>
<h3 align="center">micro-onduleurs TSUN Gen 3</h3>
<h3 align="center">et batteries</h3>
<p align="center">pour une</p>
<h3 align="center">intégration MQTT/Home Assistant</h3>
<p align="center">simple</p>
<p align="center">
    <a href="https://opensource.org/licenses/BSD-3-Clause"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/License-BSD_3--Clause-green.svg"></a>
    <a href="https://www.python.org/downloads/release/python-3144/"><img alt="Supported Python versions" src="https://img.shields.io/badge/python-3.14-blue.svg"></a>
    <a href="https://aiomqtt.bo3hm.com/introduction.html"><img alt="Supported aiomqtt versions" src="https://img.shields.io/badge/aiomqtt-2.3.1-lightblue.svg"></a>
    <a href="https://libraries.io/pypi/aiocron"><img alt="Supported aiocron versions" src="https://img.shields.io/badge/aiocron-1.8-lightblue.svg"></a>
    <a href="https://toml.io/en/v1.0.0"><img alt="Supported toml versions" src="https://img.shields.io/badge/toml-1.0.0-lightblue.svg"></a>
    <br>
    <a href="https://sonarcloud.io/component_measures?id=s-allius_tsun-gen3-proxy&metric=alert_status"><img alt="The quality gate status" src="https://sonarcloud.io/api/project_badges/measure?project=s-allius_tsun-gen3-proxy&metric=alert_status"></a>
    <a href="https://sonarcloud.io/component_measures?id=s-allius_tsun-gen3-proxy&metric=bugs"><img alt="No of bugs" src="https://sonarcloud.io/api/project_badges/measure?project=s-allius_tsun-gen3-proxy&metric=bugs"></a>
    <a href="https://sonarcloud.io/component_measures?id=s-allius_tsun-gen3-proxy&metric=code_smells"><img alt="No of code-smells" src="https://sonarcloud.io/api/project_badges/measure?project=s-allius_tsun-gen3-proxy&metric=code_smells"></a>
    <br>
    <a href="https://sonarcloud.io/component_measures?id=s-allius_tsun-gen3-proxy&metric=coverage"><img alt="Test coverage in percent" src="https://sonarcloud.io/api/project_badges/measure?project=s-allius_tsun-gen3-proxy&metric=coverage"></a>
</p>

**🌍 Langue :** [🇬🇧 English](README.md) · [🇩🇪 Deutsch](README.de.md) · **🇫🇷 Français** · [🇪🇸 Español](README.es.md)

# Présentation

Ce proxy permet une connexion fiable entre les appareils TSUN de troisième génération et un broker MQTT. Grâce au proxy, vous pouvez facilement récupérer en temps réel des valeurs telles que la puissance, le courant et l'énergie journalière des onduleurs et des systèmes de stockage, et les intégrer dans les automatisations domestiques courantes. Cela fonctionne même sans connexion Internet. La connexion optionnelle au cloud TSUN peut être désactivée !

Concrètement, l'appareil établit une connexion TCP vers le cloud TSUN afin de transmettre les mesures toutes les 300 secondes. Pour que les données de mesure puissent être transmises à un broker MQTT, le proxy doit être inséré dans cette connexion TCP.

L'appareil établit donc une connexion vers le proxy, et le proxy établit une autre connexion vers le cloud TSUN. Les données transmises sont interprétées par le proxy, puis transmises à la fois au cloud TSUN et au broker MQTT. La connexion au cloud TSUN est facultative et peut être désactivée dans la configuration (activée par défaut). Aucune donnée n'est alors envoyée sur Internet, mais les mises à jour à distance du firmware et des paramètres de fonctionnement (par ex. puissance nominale, paramètres réseau) ne sont plus possibles.

Grâce à `docker`, une installation et une exploitation simples sont possibles. En utilisant `docker-composer`, une pile complète composée du proxy, du `MQTT-brocker` et de `home-assistant` peut être lancée facilement.

Vous pouvez aussi exécuter le proxy TSUN comme application Home Assistant. L'installation de cette application est très simple et ne diffère pas de celle de n'importe quelle autre application Home Assistant personnalisée. Suivez les instructions du sous-répertoire `ha_addons`.

<br>
ℹ️ Ce projet n'a aucun lien avec la société TSUN. Il s'agit d'une initiative privée visant à connecter les onduleurs et systèmes de stockage TSUN à un broker MQTT. Il n'y a ni support ni garantie de la part de TSUN.
<br><br>

```txt
❗Une condition essentielle est que le proxy puisse être inséré dans la connexion
entre l'appareil et le cloud TSUN.

Il existe plusieurs façons de procéder, par exemple via une entrée d'hôte DNS ou via des
règles de pare-feu (iptables) dans votre routeur. Selon les circonstances, toutes ne sont
toutefois pas possibles.

Si vous utilisez un Pi-hole, vous pouvez aussi enregistrer l'entrée d'hôte dans le Pi-hole.
```

## Fonctionnalités

- Prise en charge de la série TSUN MX :
  - Micro-onduleur 1-en-1 : TSOL-MX500, MX450 et MX400
  - Micro-onduleur 2-en-1 : TSOL-MX1000, MX900 et MX800
  - Micro-onduleur 4-en-1 : TSOL-MX2250
  - Micro-onduleur 6-en-1 : TSOL-MX3300, MX3000, MX2700, MX2500 et MX2400
- Prise en charge de la série TSUN MS :
  - Micro-onduleur 1-en-1 : TSOL-MS400, MS350 et MS300
  - Micro-onduleur 2-en-1 : TSOL-MS800, MS700 et MS600
  - Micro-onduleur 4-en-1 : TSOL-MS3000, MS2000, MS1800 et MS1600
- Prise en charge de la série TSUN MP :
  - Micro-onduleur 4-en-1 : TSOL-MP2250
  - Micro-onduleur 6-en-1 : TSOL-MP3000 (à partir de la version 0.17)
- Prise en charge des batteries TSUN :
  - DCU : TSOL-DC1000
- Prise en charge de `MQTT`
- Prise en charge de la découverte automatique `Home-Assistant`
- Prise en charge de `MODBUS` via des topics MQTT
- Prise en charge des commandes `AT` via des topics MQTT (GEN3PLUS uniquement)
- Intervalle Data-Up plus rapide : les données de mesure sont envoyées au broker MQTT chaque minute
- Fonctionnement en îlot autonome sans Internet
- Fonctions de sécurité :
  - contrôle des accès via les commandes `AT`
  - fonctionne dans un conteneur Docker sans root

## Captures d'écran de Home Assistant

Voici quelques captures d'écran de l'affichage de l'onduleur dans Home Assistant :

<https://github.com/s-allius/tsun-gen3-proxy/wiki/home-assistant#home-assistant-screenshots>

## Prérequis

### Prérequis pour l'installation Docker

- Un moteur Docker en fonctionnement pour héberger le conteneur
- La possibilité d'insérer le proxy dans la connexion entre l'appareil et le cloud TSUN

### Prérequis pour l'installation de l'application Home Assistant

- Home Assistant en fonctionnement sur Home Assistant OS ou Supervised. Les installations Container et Core ne prennent pas en charge les applications.
- La possibilité d'insérer le proxy dans la connexion entre l'appareil et le cloud TSUN

# Mise en route

## Pour l'installation Docker

Pour lancer le proxy, vous devez d'abord créer l'image. Procédez simplement ainsi :

```sh
docker build https://github.com/s-allius/tsun-gen3-proxy.git#main:app -t tsun-proxy
```

Vous pouvez ensuite lancer l'image :

```sh
docker run  --dns '8.8.8.8' --env 'UID=1000' -p '5005:5005' -p '10000:10000' -v ./config:/home/tsun-proxy/config -v ./log:/home/tsun-proxy/log tsun-proxy
```

Vous verrez sûrement un message indiquant que le fichier de configuration est introuvable. Pour pouvoir le créer sans droits administrateur, il faut encore adapter le `uid`. Pour cela, arrêtez le proxy avec Ctrl-C et utilisez la commande `id` pour déterminer votre propre ID utilisateur :

```sh
% id 
uid=1050(sallius) gid=20(staff) ...
```

Avec ces informations, nous pouvons adapter la commande `docker run` :

```sh
docker run  --dns '8.8.8.8' --env 'UID=1050' -p '5005:5005' -p '10000:10000' -v ./config:/home/tsun-proxy/config -v ./log:/home/tsun-proxy/log tsun-proxy
```

## Pour l'installation de l'application Home Assistant

1. Ajoutez l'URL du dépôt au magasin d'applications de Home Assistant
[![Ajouter le dépôt à mon Home Assistant][repository-badge]][repository_url]
2. Rechargez la page du magasin d'applications
3. Cliquez sur le bouton « Installer » pour installer l'application.

# Configuration

```txt
❗La description suivante s'applique à l'installation Docker. Lors de l'installation de
l'application Home Assistant, la configuration s'effectue via l'interface de Home Assistant.
Certaines des options décrites ci-dessous ne sont alors pas nécessaires. De plus, la création
d'un fichier config.toml n'est pas nécessaire. Pour comprendre globalement la configuration
et le fonctionnement, la description suivante reste toutefois utile.
```

La configuration comprend plusieurs parties. Il faut d'abord configurer le conteneur et le proxy lui-même, puis établir la connexion de l'appareil au proxy, ce qui se fait différemment selon la génération de l'appareil.

Pour les appareils GEN3PLUS, cela peut se faire facilement via l'interface web des appareils. Les onduleurs GEN3 n'ont pas d'interface web ; le proxy y est donc intégré par une résolution DNS modifiée.

  1. [Configuration du conteneur](#configuration-du-conteneur)
  2. [Configuration du proxy](#configuration-du-proxy)
  3. [Configuration de l'onduleur et de la batterie](#configuration-de-londuleur-et-de-la-batterie) (uniquement GEN3PLUS)
  4. [Paramètres DNS](#paramètres-dns) (obligatoire pour GEN3)

## Configuration du conteneur

Aucune configuration particulière n'est nécessaire pour le conteneur Docker s'il est créé et lancé comme décrit ci-dessus. Il est recommandé de le démarrer avec docker-compose. La configuration est alors indiquée dans un fichier docker-compose.yaml. Un exemple de pile composée du proxy, d'un broker MQTT et de Home Assistant se trouve ici : [Exemple Docker Compose](https://github.com/s-allius/tsun-gen3-proxy/blob/main/docker-compose.yaml).

Sur l'hôte, deux répertoires (pour les fichiers de log et les fichiers de configuration) doivent être montés. Si nécessaire, l'UID du processus du proxy peut être adapté ; c'est aussi le propriétaire des fichiers de log et de configuration.

Une description des paramètres de configuration se trouve ici : [Variables d'environnement](https://github.com/s-allius/tsun-gen3-proxy/wiki/configuration-env#docker-compose-environment-variables)

## Configuration du proxy

Le proxy se configure via le fichier `config.toml`. Au démarrage du proxy, un fichier `config.example.toml` est copié dans le répertoire de configuration. Ce fichier présente tous les paramètres possibles et leurs valeurs par défaut. Les modifications apportées au fichier d'exemple lui-même ne sont pas prises en compte. Pour configurer le proxy, renommez le fichier config.example.toml en config.toml, puis adaptez les valeurs correspondantes. Pour charger la nouvelle configuration, le proxy doit être redémarré.

La configuration utilise le format TOML, qui se veut facile à lire grâce à une sémantique évidente.
Vous trouverez plus de détails ici : <https://toml.io/en/v1.0.0>

<details>
<summary>Voici un exemple de fichier <b>config.toml</b></summary>

```toml
##########################################################################################
###
###          T S U N  -  G E N 3  -   P R O X Y
### 
###                from   Stefan Allius
###
##########################################################################################
###
###   The readme will give you an overview of the project:
###   https://s-allius.github.io/tsun-gen3-proxy/
###
###   The proxy supports different operation modes. Select the proper mode 
###   which depends on your inverter type and you inverter firmware. 
###   Please read: 
###   https://github.com/s-allius/tsun-gen3-proxy/wiki/Operation-Modes-Overview
###
###   Here you will find a description of all configuration options:
###   https://github.com/s-allius/tsun-gen3-proxy/wiki/Configuration-toml
###
###   The configration uses the TOML format, which aims to be easy to read due to 
###   obvious semantics. You find more details here: https://toml.io/en/v1.0.0
###
##########################################################################################


##########################################################################################
##
## MQTT broker configuration
##
## In this block, you must configure the connection to your MQTT broker and specify the
## required credentials. As the proxy does not currently support an encrypted connection
## to the MQTT broker, it is strongly recommended that you do not use a public broker.
##
## https://github.com/s-allius/tsun-gen3-proxy/wiki/Configuration-toml#mqtt-broker-account
##

mqtt.host    = 'mqtt'   # URL or IP address of the mqtt broker
mqtt.port    = 1883
mqtt.user    = ''
mqtt.passwd  = ''


##########################################################################################
##
## HOME ASSISTANT
##
## The proxy supports the MQTT autoconfiguration of Home Assistant (HA). The default 
## values match the HA default configuration. If you need to change these or want to use
## a different MQTT client, you can adjust the prefixes of the MQTT topics below.
##
## https://github.com/s-allius/tsun-gen3-proxy/wiki/Configuration-toml#home-assistant
##

ha.auto_conf_prefix = 'homeassistant'       # MQTT prefix for subscribing for homeassistant status updates
ha.discovery_prefix = 'homeassistant'       # MQTT prefix for discovery topic 
ha.entity_prefix    = 'tsun'                # MQTT topic prefix for publishing inverter values
ha.proxy_node_id    = 'proxy'               # MQTT node id, for the proxy_node_id
ha.proxy_unique_id  = 'P170000000000001'    # MQTT unique id, to identify a proxy instance


##########################################################################################
##
## GEN3 Proxy Mode Configuration
##
## In this block, you can configure an optional connection to the TSUN cloud for GEN3
## inverters. This connection is only required if you want send data to the TSUN cloud
## to use the TSUN APPs or receive firmware updates.  
##
## https://github.com/s-allius/tsun-gen3-proxy/wiki/Configuration-toml#tsun-cloud-for-gen3-inverter-only
##

tsun.enabled = true   # false: disables connecting to the tsun cloud, and avoids updates
tsun.host    = 'logger.talent-monitoring.com'
tsun.port    = 5005


##########################################################################################
##
## GEN3PLUS Proxy Mode Configuration
##
## In this block, you can configure an optional connection to the TSUN cloud for GEN3PLUS
## inverters. This connection is only required if you want send data to the TSUN cloud
## to use the TSUN APPs or receive firmware updates.  
##
## https://github.com/s-allius/tsun-gen3-proxy/wiki/Configuration-toml#solarman-cloud-for-gen3plus-inverter-only
##
solarman.enabled = true   # false: disables connecting to the tsun cloud, and avoids updates
solarman.host    = 'iot.talent-monitoring.com'
solarman.port    = 10000


##########################################################################################
###
### Inverter Definitions
###
### The proxy supports the simultaneous operation of several inverters, even of different
### types. A configuration block must be defined for each inverter, in which all necessary
### parameters must be specified. These depend on the operation mode used and also differ
### slightly depending on the inverter type.
###
### In addition, the PV modules can be defined at the individual inputs for documentation
### purposes, whereby these are displayed in Home Assistant.
###
### The proxy only accepts connections from known inverters. This can be switched off for
### test purposes and unknown serial numbers are also accepted. 
###

inverters.allow_all = false   # only allow known inverters


##########################################################################################
##
## For each GEN3 inverter, the serial number of the inverter must be mapped to an MQTT
## definition. To do this, the corresponding configuration block is started with
## `[Inverter.“<16-digit serial number>”]` so that all subsequent parameters are assigned
## to this inverter. Further inverter-specific parameters (e.g. polling mode) can be set
## in the configuration block
##
## The serial numbers of all GEN3 inverters start with `R17`!
##

[inverters."R17xxxxxxxxxxxx1"]
node_id = 'inv_1'            # MQTT replacement for inverters serial number  
suggested_area = 'roof'      # suggested installation place for home-assistant
modbus_polling = false       # Disable optional MODBUS polling for GEN3 inverter
pv1 = {type = 'RSM40-8-395M', manufacturer = 'Risen'}   # Optional, PV module descr
pv2 = {type = 'RSM40-8-395M', manufacturer = 'Risen'}   # Optional, PV module descr


##########################################################################################
##
## For each GEN3PLUS inverter, the serial number of the inverter must be mapped to an MQTT
## definition. To do this, the corresponding configuration block is started with
## `[Inverter.“<16-digit serial number>”]` so that all subsequent parameters are assigned
## to this inverter. Further inverter-specific parameters (e.g. polling mode, client mode)
## can be set in the configuration block
## 
## The serial numbers of all GEN3PLUS inverters start with `Y17` or Y47! Each GEN3PLUS
## inverter is supplied with a “Monitoring SN:”. This can be found on a sticker enclosed
## with the inverter.
##

[inverters."Y17xxxxxxxxxxxx1"]  # This block is also for inverters with a Y47 serial no
monitor_sn = 2000000000      # The GEN3PLUS "Monitoring SN:"
node_id = 'inv_2'            # MQTT replacement for inverters serial number  
suggested_area = 'garage'    # suggested installation place for home-assistant
modbus_polling = true        # Enable optional MODBUS polling

# if your inverter supports SSL connections you must use the client_mode. Pls, uncomment
# the next line and configure the fixed IP of your inverter
#client_mode = {host = '192.168.0.1', port = 8899, forward = true}  

pv1 = {type = 'RSM40-8-410M', manufacturer = 'Risen'}   # Optional, PV module descr
pv2 = {type = 'RSM40-8-410M', manufacturer = 'Risen'}   # Optional, PV module descr
pv3 = {type = 'RSM40-8-410M', manufacturer = 'Risen'}   # Optional, PV module descr
pv4 = {type = 'RSM40-8-410M', manufacturer = 'Risen'}   # Optional, PV module descr


##########################################################################################
##
## For each GEN3PLUS energy storage system, the serial number  must be mapped to an MQTT
## definition. To do this, the corresponding configuration block is started with
## `[batteries.“<16-digit serial number>”]` so that all subsequent parameters are assigned
## to this energy storage system. Further device-specific parameters (e.g. polling mode,
## client mode) can be set in the configuration block
## 
## The serial numbers of all GEN3PLUS energy storage systems/batteries start with `410`!
## Each GEN3PLUS device is supplied with a “Monitoring SN:”. This can be found on a 
## sticker enclosed with the inverter.
##

[batteries."4100000000000001"]
monitor_sn = 3000000000      # The GEN3PLUS "Monitoring SN:"
node_id = 'bat_1'            # MQTT replacement for devices serial number  
suggested_area = ''garage'   # suggested installation place for home-assistant
modbus_polling = true        # Enable optional MODBUS polling

# if your inverter supports SSL connections you must use the client_mode. Pls, uncomment
# the next line and configure the fixed IP of your inverter
#client_mode = {host = '192.168.0.1', port = 8899, forward = true}  

pv1 = {type = 'RSM40-8-410M', manufacturer = 'Risen'}   # Optional, PV module descr
pv2 = {type = 'RSM40-8-410M', manufacturer = 'Risen'}   # Optional, PV module descr


##########################################################################################
###
### If the proxy mode is configured, commands from TSUN can be sent to the inverter via
### this connection or parameters (e.g. network credentials) can be queried. Filters can
### then be configured for the AT+ commands from the TSUN Cloud so that only certain
### accesses are permitted.
###
### An overview of all known AT+ commands can be found here:
### https://github.com/s-allius/tsun-gen3-proxy/wiki/AT--commands
###

[gen3plus.at_acl]
tsun.allow = ['AT+Z', 'AT+UPURL', 'AT+SUPDATE']   # allow this for TSUN access
tsun.block = []                                   
mqtt.allow = ['AT+']                              # allow all via mqtt
mqtt.block = []

```

</details>

## Configuration de l'onduleur et de la batterie

Les appareils GEN3PLUS (onduleur, batteries, ...) proposent une interface web permettant de les configurer. C'est très pratique pour envoyer directement les données au proxy. D'une part, l'appareil diffuse sur 2,4 GHz son propre SSID. On le reconnaît au fait qu'il est diffusé sous la forme `AP_<Monitoring SN>`. Vous trouverez le `Monitor SN` et le mot de passe du réseau WLAN sur une petite étiquette jointe à l'appareil.

Si vous avez déjà connecté l'appareil au cloud via l'application TSUN, vous pouvez aussi accéder directement à l'appareil via le Wi-Fi. Dans le premier cas, l'appareil utilise l'adresse IP fixe `10.10.100.254` ; dans le second cas, vous devez rechercher l'adresse IP dans votre routeur.

L'interface web standard de l'appareil est accessible à l'adresse `http://<ip-adress>/index_cn.html`. Vous pouvez y configurer la connexion WLAN ou modifier le mot de passe. L'utilisateur et le mot de passe par défaut sont `admin`/`admin`.

Pour notre objectif, il faut appeler l'URL cachée `http://<ip-adress>/config_hide.html`. Vous y voyez et modifiez les paramètres d'accès au cloud. Nous y saisissons l'adresse IP de notre proxy et le port IP `10000` pour `Server A Setting` et pour `Optional Server Setting`. La seconde entrée sert de sauvegarde en cas de problèmes de connexion.

```txt
❗Si le port IP est réglé sur 10443 dans la configuration de l'appareil, vous disposez
probablement d'un firmware avec prise en charge SSL. Dans ce cas, vous NE DEVEZ PAS modifier
le port ni l'adresse de l'hôte, car l'appareil risque de se bloquer et de nécessiter une
réinitialisation complète. Utilisez plutôt la configuration en mode client.
```

Si l'accès à l'interface web ne fonctionne pas, il est aussi possible de passer par une redirection DNS, comme c'est nécessaire pour les onduleurs GEN3.

## Mode client (uniquement GEN3PLUS)

Les onduleurs, batteries et compteurs intelligents GEN3PLUS plus récents prennent en charge les connexions chiffrées SSL vers le cloud TSUN via le port 10443. Dans ce cas, il est impossible d'insérer le proxy dans cette connexion, car la vérification du certificat de l'appareil ne le permet pas. Vous pouvez configurer le proxy en mode client pour établir une connexion non chiffrée vers l'appareil. Pour cela, l'appareil écoute sur le port `8899`.

Certaines conditions doivent être remplies :

- L'appareil doit disposer d'une adresse IP fixe
- Le proxy doit pouvoir atteindre l'appareil. Si l'appareil et le proxy se trouvent dans des réseaux IP différents, vous devez configurer une route correspondante dans votre routeur
- Ajoutez une ligne `client_mode` dans votre fichier config.toml pour indiquer l'adresse IP de l'appareil

## Paramètres DNS

### Intégrer le proxy dans la connexion

Pour inclure le proxy dans la connexion entre l'appareil et le cloud TSUN, vous devez adapter l'enregistrement DNS de *logger.talent-monitoring.com* dans le réseau utilisé par votre appareil. Il vous faut une correspondance entre logger.talent-monitoring.com et l'adresse IP de l'hôte qui exécute le moteur Docker.

Les nouveaux appareils GEN3 PLUS utilisent une autre URL. Ici, *iot.talent-monitoring.com* doit être redirigé.

Cela peut se faire par exemple en ajoutant un enregistrement DNS local dans le Pi-hole, si vous l'utilisez. Les utilisateurs de l'application Home Assistant doivent utiliser pour cela l'application AdGuard.

### Protection contre le DNS rebinding

Si vous utilisez un routeur comme serveur DNS local, celui-ci peut disposer d'une protection contre le DNS rebinding qu'il faut ajuster. Pour des raisons de sécurité, la protection contre le DNS rebinding bloque les requêtes DNS qui renvoient vers une adresse IP du réseau local.

Si vous utilisez une FRITZ!Box, vous pouvez le faire dans l'onglet Paramètres réseau, sous Réseau domestique / Réseau. Ajoutez logger.talent-monitoring.com comme exception de nom d'hôte dans la protection contre le DNS rebinding.

### Serveur DNS du proxy

Le proxy lui-même doit utiliser un autre serveur DNS pour se connecter au cloud TSUN. Si vous utilisez le serveur DNS avec l'enregistrement modifié, vous tomberez dans une boucle sans fin dès que le proxy tentera d'envoyer des données au cloud TSUN.

Comme décrit plus haut, définissez un serveur DNS dans la commande Docker ou dans le fichier Docker Compose.

### Mise à jour du firmware OTA (Over The Air)

Même lorsque le proxy est inséré entre l'appareil et le cloud TSUN, une mise à jour OTA reste prise en charge. Pour cela, l'appareil doit pouvoir atteindre le site <http://www.talent-monitoring.com:9002/> afin d'y télécharger des images.

Il faut s'assurer que cette adresse n'est pas redirigée vers le proxy !

# Informations générales

## Compatibilité

Le tableau suivant indique quel modèle d'onduleur a été testé avec quelle version de firmware.
Une combinaison marquée d'un point d'interrogation rouge devrait fonctionner, mais n'a pas été vérifiée en détail.

<table align="center">
  <tr><th align="center">Modèle de micro-onduleur</th><th align="center">Préfixe SNR</th><th align="center">Fw. 1.00.17</th><th align="center">Fw. 1.00.20</th><th align="center">Fw. 4.0.10</th><th align="center">Fw. 4.0.20</th></tr>
  <tr><td>Micro-onduleurs GEN3 PLUS :<br>MX3000, MX1000, MX450</td><td align="center">Y00</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Micro-onduleurs GEN3 PLUS :<br>MS1600, MS1800, MS2000<br>MS2000-D, MS800</td><td align="center">Y17, Y47</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Systèmes de stockage GEN3 PLUS :<br>DC1000</td><td align="center">410, Y00</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Compteur intelligent GEN3 PLUS :<br>TSOL-MG3-MS, DDZY422-D2</td><td align="center">➖</td><td align="center">➖</td><td align="center">➖</td><td align="center">❓</td><td align="center">❓</td></tr>
</<tr><td>Micro-onduleurs TITAN :<br>TSOL-MP3000, MP2250</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td></tr>
</table>

<table align="center">
  <tr><th align="center">Modèle de micro-onduleur</th><th align="center">Préfixe SNR</th><th align="center">Fw. 1.00.06</th><th align="center">Fw. 1.00.17</th><th align="center">Fw. 1.00.20</th></tr>
  <tr><td>Micro-onduleurs GEN3 (MPPT simple) :<br>MS300, MS350, MS400<br>MS400-D</td><td align="center">R17</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Micro-onduleurs GEN3 (MPPT double) :<br>MS600, MS700, MS800<br>MS600-D, MS800-D</td><td align="center">R17, R47</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Micro-onduleurs GEN3 (MPPT quadruple) :<br>MS3000</td><td align="center">R17</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
</table>

```txt
Légende
➖ : firmware non disponible pour cet appareil
✔️ : prise en charge par le proxy testée
❓ : prise en charge par le proxy inconnue. Un port est ouvert, mais aucun des protocoles connus ne fonctionne.
🚧 : prise en charge par le proxy en préparation
```

❗Les appareils de la génération GEN3 PLUS (par ex. MS-2000, DC-1000) se reconnaissent à leur numéro de série. Il commence par « Y17 » ou « Y47 » pour les onduleurs et par « 410 » pour le système de stockage DC-1000. En revanche, le numéro de série des onduleurs GEN3 commence par « R17 » ou « R47 ».

Si vous disposez d'une de ces combinaisons avec un point d'interrogation rouge, il serait très utile de m'envoyer une trace du proxy afin que je puisse effectuer les vérifications détaillées et adapter les tests des appareils et du système. [Voir ici comment envoyer une trace](https://github.com/s-allius/tsun-gen3-proxy/discussions/categories/traces-for-compatibility-check)

## Licence

Ce projet est sous licence [BSD 3-clause](https://opensource.org/licenses/BSD-3-Clause).

Notez que la bibliothèque aiomqtt utilisée est basée sur la bibliothèque paho-mqtt, qui est sous double licence. L'une de ces licences est la [Eclipse Distribution License v1.0](https://www.eclipse.org/org/documents/edl-v10.php). Elle est presque mot pour mot identique à la licence BSD 3-clause. Les seules différences sont :

- Une utilisation de « COPYRIGHT OWNER » (EDL) au lieu de « COPYRIGHT HOLDER » (BSD)
- Une utilisation de « Eclipse Foundation, Inc. » (EDL) au lieu de « copyright holder » (BSD)

## Versionnement

Ce projet suit le [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Les changements incompatibles n'interviennent que dans les versions majeures `X.0.0`.

## Contribuer

Nous sommes très heureux de recevoir des contributions à ce projet ! Vous pouvez commencer par lire [CONTRIBUTING.md](https://github.com/s-allius/tsun-gen3-proxy/blob/main/CONTRIBUTING.md).

## Changelog

Le changelog se trouve dans [CHANGELOG.md](https://github.com/s-allius/tsun-gen3-proxy/blob/main/CHANGELOG.md). Il suit les principes de [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

[repository-badge]: https://img.shields.io/badge/Add%20repository%20to%20my-Home%20Assistant-41BDF5?logo=home-assistant&style=for-the-badge
[repository_url]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fs-allius%2Fha-addons
