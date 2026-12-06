<h1 align="center">TSUN-Gen3-Proxy</h1>
<p align="center">Ein Proxy für</p>
<h3 align="center">TSUN-Gen-3-Mikrowechselrichter</h3>
<h3 align="center">und Batterien</h3>
<p align="center">für eine einfache</p>
<h3 align="center">MQTT/Home-Assistant</h3>
<p align="center">Integration</p>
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

**🌍 Sprache:** [🇬🇧 English](README.md) · **🇩🇪 Deutsch** · [🇫🇷 Français](README.fr.md) · [🇪🇸 Español](README.es.md)

# Überblick

Dieser Proxy ermöglicht eine zuverlässige Verbindung zwischen TSUN-Geräten der dritten Generation und einem MQTT-Broker. Mit dem Proxy lassen sich Echtzeitwerte wie Leistung, Strom und Tagesenergie von Wechselrichtern und Energiespeichern einfach abrufen und in typische Hausautomationen einbinden. Das funktioniert auch ohne Internetverbindung. Die optionale Verbindung zur TSUN-Cloud kann deaktiviert werden!

Im Detail baut das Gerät eine TCP-Verbindung zur TSUN-Cloud auf, um alle 300 Sekunden aktuelle Messwerte zu übertragen. Damit die Messdaten an einen MQTT-Broker weitergeleitet werden können, muss der Proxy in diese TCP-Verbindung eingeschleift werden.

Dadurch baut das Gerät eine Verbindung zum Proxy auf, und der Proxy baut eine weitere Verbindung zur TSUN-Cloud auf. Die übertragenen Daten werden vom Proxy ausgewertet und anschließend sowohl an die TSUN-Cloud als auch an den MQTT-Broker weitergegeben. Die Verbindung zur TSUN-Cloud ist optional und kann in der Konfiguration abgeschaltet werden (Standard ist eingeschaltet). Dann werden keine Daten mehr ins Internet gesendet, aber es sind auch keine Fernupdates von Firmware und Betriebsparametern (z. B. Nennleistung, Netzparameter) mehr möglich.

Mit `docker` ist eine einfache Installation und ein einfacher Betrieb möglich. Mit `docker-composer` lässt sich ein komplettes Stack aus Proxy, `MQTT-brocker` und `home-assistant` einfach starten.

Alternativ kann der TSUN-Proxy als Home-Assistant-App betrieben werden. Die Installation dieser App ist unkompliziert und unterscheidet sich nicht von der Installation einer anderen benutzerdefinierten Home-Assistant-App. Folge den Anleitungen im App-Unterverzeichnis `ha_addons`.

<br>
ℹ️ Dieses Projekt steht in keiner Beziehung zur Firma TSUN. Es ist eine private Initiative, die TSUN-Wechselrichter und Speichersysteme mit einem MQTT-Broker verbinden soll. Es gibt weder Support noch Gewährleistung von TSUN.
<br><br>

```txt
❗Eine wesentliche Voraussetzung ist, dass der Proxy in die Verbindung zwischen dem Gerät
und der TSUN-Cloud eingeschleift werden kann.

Dafür gibt es verschiedene Möglichkeiten, zum Beispiel über einen DNS-Hosteintrag oder
über Firewall-Regeln (iptables) in deinem Router. Je nach Umständen sind jedoch nicht
alle davon möglich.

Wenn du ein Pi-hole nutzt, kannst du den Hosteintrag auch im Pi-hole hinterlegen.
```

## Funktionen

- Unterstützung der TSUN-MX-Serie:
  - Mikrowechselrichter 1-in-1: TSOL-MX500, MX450 und MX400
  - Mikrowechselrichter 2-in-1: TSOL-MX1000, MX900 und MX800
  - Mikrowechselrichter 4-in-1: TSOL-MX2250
  - Mikrowechselrichter 6-in-1: TSOL-MX3300, MX3000, MX2700, MX2500 und MX2400
- Unterstützung der TSUN-MS-Serie:
  - Mikrowechselrichter 1-in-1: TSOL-MS400, MS350 und MS300
  - Mikrowechselrichter 2-in-1: TSOL-MS800, MS700 und MS600
  - Mikrowechselrichter 4-in-1: TSOL-MS3000, MS2000, MS1800 und MS1600
- Unterstützung der TSUN-MP-Serie:
  - Mikrowechselrichter 4-in-1: TSOL-MP2250
  - Mikrowechselrichter 6-in-1: TSOL-MP3000 (ab Version 0.17)
- Unterstützung für TSUN-Batterien:
  - DCU: TSOL-DC1000
- Unterstützung für `MQTT`
- Unterstützung für die Auto-Discovery in `Home-Assistant`
- Unterstützung für `MODBUS` über MQTT-Topics
- Unterstützung für `AT-Befehle` über MQTT-Topics (nur GEN3PLUS)
- Schnelleres Data-Up-Intervall: Messdaten werden jede Minute an den MQTT-Broker gesendet
- Autarker Inselbetrieb ohne Internet
- Sicherheitsfunktionen:
  - Zugriffskontrolle über `AT-Befehle`
  - Läuft in einem Docker-Container ohne Root-Rechte

## Home-Assistant-Screenshots

Hier sind einige Screenshots, wie der Wechselrichter in Home Assistant angezeigt wird:

<https://github.com/s-allius/tsun-gen3-proxy/wiki/home-assistant#home-assistant-screenshots>

## Voraussetzungen

### Voraussetzungen für die Docker-Installation

- Eine laufende Docker-Engine, auf der der Container betrieben wird
- Die Möglichkeit, den Proxy in die Verbindung zwischen Gerät und TSUN-Cloud einzuschleifen

### Voraussetzungen für die Installation der Home-Assistant-App

- Laufendes Home Assistant auf Home Assistant OS oder Supervised. Container- und Core-Installationen unterstützen keine Apps.
- Die Möglichkeit, den Proxy in die Verbindung zwischen Gerät und TSUN-Cloud einzuschleifen

# Erste Schritte

## Für die Docker-Installation

Um den Proxy zu starten, musst du zuerst das Image erstellen. Das geht ganz einfach so:

```sh
docker build https://github.com/s-allius/tsun-gen3-proxy.git#main:app -t tsun-proxy
```

Danach kannst du das Image starten:

```sh
docker run  --dns '8.8.8.8' --env 'UID=1000' -p '5005:5005' -p '10000:10000' -v ./config:/home/tsun-proxy/config -v ./log:/home/tsun-proxy/log tsun-proxy
```

Du wirst sicher eine Meldung sehen, dass die Konfigurationsdatei nicht gefunden wurde. Damit wir sie ohne Administratorrechte anlegen können, muss noch die `uid` angepasst werden. Beende dazu den Proxy mit Strg-C und ermittle mit dem Befehl `id` deine eigene User-ID:

```sh
% id 
uid=1050(sallius) gid=20(staff) ...
```

Mit diesen Informationen passen wir das `docker run`-Statement an:

```sh
docker run  --dns '8.8.8.8' --env 'UID=1050' -p '5005:5005' -p '10000:10000' -v ./config:/home/tsun-proxy/config -v ./log:/home/tsun-proxy/log tsun-proxy
```

## Für die Installation der Home-Assistant-App

1. Füge die Repository-URL zum App-Store von Home Assistant hinzu
[![Repository zu meinem Home Assistant hinzufügen][repository-badge]][repository_url]
2. Lade die Seite des App-Stores neu
3. Klicke auf „Installieren“, um die App zu installieren.

# Konfiguration

```txt
❗Die folgende Beschreibung gilt für die Docker-Installation. Bei der Installation der
Home-Assistant-App erfolgt die Konfiguration über die Oberfläche von Home Assistant.
Einige der unten beschriebenen Optionen sind dafür nicht nötig. Außerdem ist keine
config.toml-Datei anzulegen. Um die Konfiguration und Funktionsweise im Allgemeinen zu
verstehen, ist die folgende Beschreibung trotzdem hilfreich.
```

Die Konfiguration besteht aus mehreren Teilen. Zuerst müssen der Container und der Proxy selbst konfiguriert werden, danach wird die Verbindung des Geräts zum Proxy eingerichtet, was je nach Gerätegeneration unterschiedlich erfolgt.

Bei GEN3PLUS-Geräten kann dies bequem über die Weboberfläche der Geräte geschehen. Die GEN3-Wechselrichter haben keine Weboberfläche, daher wird der Proxy bei ihnen über eine angepasste DNS-Auflösung eingebunden.

  1. [Container-Einrichtung](#container-einrichtung)
  2. [Proxy-Konfiguration](#proxy-konfiguration)
  3. [Wechselrichter- und Batterie-Konfiguration](#wechselrichter--und-batterie-konfiguration) (nur GEN3PLUS)
  4. [DNS-Einstellungen](#dns-einstellungen) (Pflicht für GEN3)

## Container-Einrichtung

Für den Docker-Container ist keine besondere Konfiguration nötig, wenn er wie oben beschrieben erstellt und gestartet wird. Empfohlen wird der Start mit docker-compose. Die Konfiguration wird dann in einer Datei docker-compose.yaml angegeben. Ein Beispiel für einen Stack aus Proxy, MQTT-Broker und Home Assistant findest du hier: [Docker-Compose-Beispiel](https://github.com/s-allius/tsun-gen3-proxy/blob/main/docker-compose.yaml).

Auf dem Host müssen zwei Verzeichnisse (für Log-Dateien und für Konfigurationsdateien) eingebunden werden. Bei Bedarf kann die UID des Proxy-Prozesses angepasst werden; sie ist zugleich Eigentümer der Log- und Konfigurationsdateien.

Eine Beschreibung der Konfigurationsparameter findest du hier: [Umgebungsvariablen](https://github.com/s-allius/tsun-gen3-proxy/wiki/configuration-env#docker-compose-environment-variables)

## Proxy-Konfiguration

Der Proxy wird über die Datei `config.toml` konfiguriert. Beim Start des Proxys wird eine Datei `config.example.toml` in das Konfigurationsverzeichnis kopiert. Diese Datei zeigt alle möglichen Parameter und ihre Standardwerte. Änderungen an der Beispieldatei selbst werden nicht ausgewertet. Zum Konfigurieren des Proxys sollte die Datei config.example.toml in config.toml umbenannt werden. Danach können die entsprechenden Werte angepasst werden. Damit die neue Konfiguration geladen wird, muss der Proxy neu gestartet werden.

Die Konfiguration verwendet das TOML-Format, das durch eindeutige Semantik leicht lesbar sein soll.
Weitere Details findest du hier: <https://toml.io/en/v1.0.0>

<details>
<summary>Hier ist ein Beispiel für eine <b>config.toml</b>-Datei</summary>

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

## Wechselrichter- und Batterie-Konfiguration

GEN3PLUS-Geräte (Wechselrichter, Batterien, ...) bieten eine Weboberfläche, über die sie konfiguriert werden können. Das ist sehr praktisch, um die Daten direkt an den Proxy zu senden. Zum einen sendet das Gerät eine eigene SSID auf 2,4 GHz aus. Diese erkennt man daran, dass sie als `AP_<Monitoring SN>` gesendet wird. Die `Monitor SN` und das Passwort für die WLAN-Verbindung findest du auf einem kleinen Aufkleber, der dem Gerät beiliegt.

Wenn du das Gerät bereits über die TSUN-App mit der Cloud verbunden hast, kannst du es auch direkt über WLAN ansprechen. Im ersten Fall verwendet das Gerät die feste IP-Adresse `10.10.100.254`, im zweiten Fall musst du die IP-Adresse in deinem Router nachschlagen.

Die Standard-Weboberfläche des Geräts ist unter `http://<ip-adress>/index_cn.html` erreichbar. Dort kannst du die WLAN-Verbindung einrichten oder das Passwort ändern. Der Standardbenutzer und das Standardpasswort sind `admin`/`admin`.

Für unseren Zweck sollte die versteckte URL `http://<ip-adress>/config_hide.html` aufgerufen werden. Dort siehst du die Parameter für den Zugriff auf die Cloud und kannst sie ändern. Hier tragen wir die IP-Adresse unseres Proxys und den IP-Port `10000` für `Server A Setting` und für `Optional Server Setting` ein. Der zweite Eintrag dient bei Verbindungsproblemen als Reserve.

```txt
❗Ist der IP-Port in der Gerätekonfiguration auf 10443 eingestellt, hast du wahrscheinlich
eine Firmware mit SSL-Unterstützung. In diesem Fall DARFST du Port und Host-Adresse NICHT
ändern, da das Gerät sonst hängen bleiben und vollständig zurückgesetzt werden muss.
Verwende stattdessen die Konfiguration im Client-Modus.
```

Wenn der Zugriff auf die Weboberfläche nicht funktioniert, kann er auch über eine DNS-Umleitung erfolgen, wie sie für die GEN3-Wechselrichter nötig ist.

## Client-Modus (nur GEN3PLUS)

Neuere GEN3PLUS-Wechselrichter, Batterien und Smart Meter unterstützen SSL-verschlüsselte Verbindungen über Port 10443 zur TSUN-Cloud. In diesem Fall kann der Proxy nicht in diese Verbindung eingeschleift werden, da die Zertifikatsprüfung des Geräts dies nicht zulässt. Du kannst den Proxy im Client-Modus konfigurieren, um eine unverschlüsselte Verbindung zum Gerät aufzubauen. Dafür lauscht das Gerät auf Port `8899`.

Dafür müssen einige Voraussetzungen erfüllt sein:

- Das Gerät sollte eine feste IP-Adresse haben
- Der Proxy muss das Gerät erreichen können. Wenn Gerät und Proxy in verschiedenen IP-Netzen liegen, musst du in deinem Router eine entsprechende Route einrichten
- Füge eine Zeile `client_mode` in deine config.toml ein, um die IP-Adresse des Geräts anzugeben

## DNS-Einstellungen

### Proxy in die Verbindung einschleifen

Um den Proxy in die Verbindung zwischen Gerät und TSUN-Cloud einzubinden, musst du den DNS-Eintrag von *logger.talent-monitoring.com* in dem Netzwerk anpassen, das dein Gerät verwendet. Du brauchst eine Zuordnung von logger.talent-monitoring.com zur IP-Adresse des Hosts, auf dem die Docker-Engine läuft.

Die neuen GEN3-PLUS-Geräte verwenden eine andere URL. Hier muss *iot.talent-monitoring.com* umgeleitet werden.

Das lässt sich zum Beispiel durch einen lokalen DNS-Eintrag im Pi-hole erreichen, falls du es nutzt. Nutzer der Home-Assistant-App sollten dafür die AdGuard-App verwenden.

### DNS-Rebind-Schutz

Wenn du einen Router als lokalen DNS-Server verwendest, hat dieser unter Umständen einen DNS-Rebind-Schutz, der angepasst werden muss. Aus Sicherheitsgründen blockiert der DNS-Rebind-Schutz DNS-Anfragen, die auf eine IP-Adresse im lokalen Netz verweisen.

Bei einer FRITZ!Box kannst du dies im Reiter Heimnetz / Netzwerk unter den Netzwerkeinstellungen tun. Füge logger.talent-monitoring.com als Hostnamen-Ausnahme beim DNS-Rebind-Schutz hinzu.

### DNS-Server des Proxys

Der Proxy selbst muss einen anderen DNS-Server verwenden, um sich mit der TSUN-Cloud zu verbinden. Wenn du den DNS-Server mit dem angepassten Eintrag verwendest, gerätst du in eine Endlosschleife, sobald der Proxy Daten an die TSUN-Cloud senden will.

Lege, wie oben beschrieben, im Docker-Befehl oder in der Docker-Compose-Datei einen DNS-Server fest.

### Over The Air (OTA) Firmware-Update

Auch wenn der Proxy zwischen Gerät und TSUN-Cloud geschaltet ist, wird ein OTA-Update unterstützt. Dafür muss das Gerät die Website <http://www.talent-monitoring.com:9002/> erreichen können, um von dort Images herunterzuladen.

Es muss sichergestellt sein, dass diese Adresse nicht auf den Proxy umgeleitet wird!

# Allgemeine Informationen

## Kompatibilität

In der folgenden Tabelle findest du, welches Wechselrichtermodell mit welcher Firmware-Version auf Kompatibilität getestet wurde.
Eine Kombination mit einem roten Fragezeichen sollte funktionieren, wurde von mir aber nicht im Detail geprüft.

<table align="center">
  <tr><th align="center">Mikrowechselrichter-Modell</th><th align="center">SNR-Präfix</th><th align="center">Fw. 1.00.17</th><th align="center">Fw. 1.00.20</th><th align="center">Fw. 4.0.10</th><th align="center">Fw. 4.0.20</th></tr>
  <tr><td>GEN3-PLUS-Mikrowechselrichter:<br>MX3000, MX1000, MX450</td><td align="center">Y00</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>GEN3-PLUS-Mikrowechselrichter:<br>MS1600, MS1800, MS2000<br>MS2000-D, MS800</td><td align="center">Y17, Y47</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>GEN3-PLUS-Speichersysteme:<br>DC1000</td><td align="center">410, Y00</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>GEN3-PLUS-Smart-Meter:<br>TSOL-MG3-MS, DDZY422-D2</td><td align="center">➖</td><td align="center">➖</td><td align="center">➖</td><td align="center">❓</td><td align="center">❓</td></tr>
</<tr><td>TITAN-Mikrowechselrichter:<br>TSOL-MP3000, MP2250</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td></tr>
</table>

<table align="center">
  <tr><th align="center">Mikrowechselrichter-Modell</th><th align="center">SNR-Präfix</th><th align="center">Fw. 1.00.06</th><th align="center">Fw. 1.00.17</th><th align="center">Fw. 1.00.20</th></tr>
  <tr><td>GEN3-Mikrowechselrichter (ein MPPT):<br>MS300, MS350, MS400<br>MS400-D</td><td align="center">R17</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>GEN3-Mikrowechselrichter (zwei MPPT):<br>MS600, MS700, MS800<br>MS600-D, MS800-D</td><td align="center">R17, R47</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>GEN3-Mikrowechselrichter (vier MPPT):<br>MS3000</td><td align="center">R17</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
</table>

```txt
Legende
➖: Firmware für dieses Gerät nicht verfügbar
✔️: Proxy-Unterstützung getestet
❓: Proxy-Unterstützung unbekannt. Es gibt einen offenen Port, aber alle bekannten Protokolle funktionieren nicht.
🚧: Proxy-Unterstützung in Vorbereitung
```

❗GEN3-PLUS-Geräte (z. B. MS-2000, DC-1000) erkennt man an ihrer Seriennummer. Sie beginnt bei Wechselrichtern mit „Y17“ oder „Y47“ und bei dem Batteriespeicher DC-1000 mit „410“. Die Seriennummer von GEN3-Wechselrichtern beginnt dagegen mit „R17“ oder „R47“.

Wenn du eine dieser Kombinationen mit rotem Fragezeichen hast, wäre es sehr hilfreich, wenn du mir einen Proxy-Trace schicken könntest, damit ich die detaillierten Prüfungen durchführen und die Tests für Geräte und Systeme anpassen kann. [Hier erfährst du, wie du einen Trace schickst](https://github.com/s-allius/tsun-gen3-proxy/discussions/categories/traces-for-compatibility-check)

## Lizenz

Dieses Projekt steht unter der [BSD-3-Clause-Lizenz](https://opensource.org/licenses/BSD-3-Clause).

Beachte, dass die verwendete Bibliothek aiomqtt auf der Bibliothek paho-mqtt basiert, die eine duale Lizenz besitzt. Eine der Lizenzen ist die sogenannte [Eclipse Distribution License v1.0](https://www.eclipse.org/org/documents/edl-v10.php). Sie ist nahezu wortgleich mit der BSD-3-Clause-Lizenz. Die einzigen Unterschiede sind:

- Eine Verwendung von „COPYRIGHT OWNER“ (EDL) statt „COPYRIGHT HOLDER“ (BSD)
- Eine Verwendung von „Eclipse Foundation, Inc.“ (EDL) statt „copyright holder“ (BSD)

## Versionierung

Dieses Projekt folgt dem [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Inkompatible Änderungen erfolgen nur in Hauptversionen `X.0.0`.

## Mitwirken

Wir freuen uns sehr über Beiträge zu diesem Projekt! Du kannst mit dem Lesen von [CONTRIBUTING.md](https://github.com/s-allius/tsun-gen3-proxy/blob/main/CONTRIBUTING.md) starten.

## Changelog

Das Changelog befindet sich in [CHANGELOG.md](https://github.com/s-allius/tsun-gen3-proxy/blob/main/CHANGELOG.md). Es folgt den Prinzipien von [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

[repository-badge]: https://img.shields.io/badge/Add%20repository%20to%20my-Home%20Assistant-41BDF5?logo=home-assistant&style=for-the-badge
[repository_url]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fs-allius%2Fha-addons
