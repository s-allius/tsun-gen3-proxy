<h1 align="center">TSUN-Gen3-Proxy</h1>
<p align="center">Un proxy para</p>
<h3 align="center">microinversores TSUN Gen 3</h3>
<h3 align="center">y baterías</h3>
<p align="center">para una</p>
<h3 align="center">integración con MQTT/Home-Assistant</h3>
<p align="center">sencilla</p>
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

**🌍 Idioma:** [🇬🇧 English](README.md) · [🇩🇪 Deutsch](README.de.md) · [🇫🇷 Français](README.fr.md) · **🇪🇸 Español**

# Descripción general

Este proxy permite una conexión fiable entre los dispositivos TSUN de tercera generación y un broker MQTT. Con el proxy, puede obtener fácilmente valores en tiempo real como potencia, corriente y energía diaria de inversores y sistemas de almacenamiento de energía, e integrarlos en las automatizaciones domésticas habituales. Esto funciona incluso sin conexión a Internet. ¡La conexión opcional con la nube de TSUN puede desactivarse!

En detalle, el dispositivo establece una conexión TCP con la nube de TSUN para transmitir los valores medidos cada 300 segundos. Para poder reenviar los datos de medición a un broker MQTT, el proxy debe insertarse en esta conexión TCP.

De este modo, el dispositivo establece una conexión con el proxy y el proxy establece otra conexión con la nube de TSUN. Los datos transmitidos son interpretados por el proxy y después se reenvían tanto a la nube de TSUN como al broker MQTT. La conexión con la nube de TSUN es opcional y puede desactivarse en la configuración (por defecto está activada). Entonces no se envían más datos a Internet, pero tampoco son posibles las actualizaciones remotas de firmware y de parámetros de funcionamiento (p. ej., potencia nominal, parámetros de red).

Con `docker` es posible una instalación y un funcionamiento sencillos. Usando `docker-composer`, se puede iniciar fácilmente un stack completo formado por el proxy, el `MQTT-brocker` y `home-assistant`.

Alternativamente, puede ejecutar el proxy de TSUN como app de Home Assistant. La instalación de esta app es muy sencilla y no se diferencia de la instalación de cualquier otra app personalizada de Home Assistant. Siga las instrucciones del subdirectorio `ha_addons`.

<br>
ℹ️ Este proyecto no está relacionado con la empresa TSUN. Es una iniciativa privada que pretende conectar inversores y sistemas de almacenamiento TSUN con un broker MQTT. No hay soporte ni garantía por parte de TSUN.
<br><br>

```txt
❗Un requisito esencial es que el proxy pueda insertarse en la conexión
entre el dispositivo y la nube de TSUN.

Hay varias formas de hacerlo, por ejemplo mediante una entrada de host DNS o mediante
reglas de cortafuegos (iptables) en su router. Sin embargo, según las circunstancias,
no todas son posibles.

Si usa un Pi-hole, también puede guardar la entrada de host en el Pi-hole.
```

## Funciones

- Compatibilidad con la serie TSUN MX:
  - Microinversor 1-en-1: TSOL-MX500, MX450 y MX400
  - Microinversor 2-en-1: TSOL-MX1000, MX900 y MX800
  - Microinversor 4-en-1: TSOL-MX2250
  - Microinversor 6-en-1: TSOL-MX3300, MX3000, MX2700, MX2500 y MX2400
- Compatibilidad con la serie TSUN MS:
  - Microinversor 1-en-1: TSOL-MS400, MS350 y MS300
  - Microinversor 2-en-1: TSOL-MS800, MS700 y MS600
  - Microinversor 4-en-1: TSOL-MS3000, MS2000, MS1800 y MS1600
- Compatibilidad con la serie TSUN MP:
  - Microinversor 4-en-1: TSOL-MP2250
  - Microinversor 6-en-1: TSOL-MP3000 (desde la versión 0.17)
- Compatibilidad con baterías TSUN:
  - DCU: TSOL-DC1000
- Compatibilidad con `MQTT`
- Compatibilidad con el autodescubrimiento de `Home-Assistant`
- Compatibilidad con `MODBUS` mediante topics MQTT
- Compatibilidad con comandos `AT` mediante topics MQTT (solo GEN3PLUS)
- Intervalo Data-Up más rápido: envía los datos de medición al broker MQTT cada minuto
- Funcionamiento autónomo en isla sin Internet
- Funciones de seguridad:
  - control de acceso mediante comandos `AT`
  - se ejecuta en un contenedor Docker sin root

## Capturas de pantalla de Home Assistant

Estas son algunas capturas de pantalla de cómo se muestra el inversor en Home Assistant:

<https://github.com/s-allius/tsun-gen3-proxy/wiki/home-assistant#home-assistant-screenshots>

## Requisitos

### Requisitos para la instalación con Docker

- Un motor Docker en funcionamiento que aloje el contenedor
- Posibilidad de insertar el proxy en la conexión entre el dispositivo y la nube de TSUN

### Requisitos para la instalación de la app de Home Assistant

- Home Assistant en funcionamiento sobre Home Assistant OS o Supervised. Las instalaciones Container y Core no admiten apps.
- Posibilidad de insertar el proxy en la conexión entre el dispositivo y la nube de TSUN

# Primeros pasos

## Para la instalación con Docker

Para ejecutar el proxy, primero debe crear la imagen. Puede hacerlo de forma sencilla así:

```sh
docker build https://github.com/s-allius/tsun-gen3-proxy.git#main:app -t tsun-proxy
```

Después puede ejecutar la imagen:

```sh
docker run  --dns '8.8.8.8' --env 'UID=1000' -p '5005:5005' -p '10000:10000' -v ./config:/home/tsun-proxy/config -v ./log:/home/tsun-proxy/log tsun-proxy
```

Seguramente verá un mensaje indicando que no se encontró el archivo de configuración. Para poder crearlo sin derechos de administrador, todavía hay que adaptar el `uid`. Para ello, detenga el proxy con Ctrl-C y use el comando `id` para averiguar su propio ID de usuario:

```sh
% id 
uid=1050(sallius) gid=20(staff) ...
```

Con esta información podemos adaptar la instrucción `docker run`:

```sh
docker run  --dns '8.8.8.8' --env 'UID=1050' -p '5005:5005' -p '10000:10000' -v ./config:/home/tsun-proxy/config -v ./log:/home/tsun-proxy/log tsun-proxy
```

## Para la instalación de la app de Home Assistant

1. Añada la URL del repositorio a la tienda de apps de Home Assistant
[![Añadir repositorio a mi Home Assistant][repository-badge]][repository_url]
2. Recargue la página de la tienda de apps
3. Haga clic en el botón «Instalar» para instalar la app.

# Configuración

```txt
❗La siguiente descripción se aplica a la instalación con Docker. Al instalar la app de
Home Assistant, la configuración se realiza a través de la interfaz de Home Assistant.
Algunas de las opciones descritas a continuación no son necesarias para ello. Además, no
es necesario crear un archivo config.toml. Aun así, para comprender en general la
configuración y el funcionamiento, resulta útil leer la siguiente descripción.
```

La configuración consta de varias partes. Primero hay que configurar el contenedor y el propio proxy, y después configurar la conexión del dispositivo con el proxy, lo que se hace de forma distinta según la generación del dispositivo.

En los dispositivos GEN3PLUS, esto puede hacerse fácilmente a través de la interfaz web de los dispositivos. Los inversores GEN3 no tienen interfaz web, por lo que el proxy se integra mediante una resolución DNS modificada.

  1. [Configuración del contenedor](#configuración-del-contenedor)
  2. [Configuración del proxy](#configuración-del-proxy)
  3. [Configuración de inversores y baterías](#configuración-de-inversores-y-baterías) (solo GEN3PLUS)
  4. [Configuración de DNS](#configuración-de-dns) (obligatoria para GEN3)

## Configuración del contenedor

No se necesita ninguna configuración especial para el contenedor Docker si se crea e inicia como se describe arriba. Se recomienda iniciarlo con docker-compose. La configuración se indica entonces en un archivo docker-compose.yaml. Puede encontrar un ejemplo de stack formado por el proxy, un broker MQTT y Home Assistant aquí: [Ejemplo de Docker Compose](https://github.com/s-allius/tsun-gen3-proxy/blob/main/docker-compose.yaml).

En el host hay que asignar dos directorios (para los archivos de log y para los de configuración). Si es necesario, puede ajustarse el UID del proceso del proxy, que también es el propietario de los archivos de log y de configuración.

Puede encontrar una descripción de los parámetros de configuración aquí: [Variables de entorno](https://github.com/s-allius/tsun-gen3-proxy/wiki/configuration-env#docker-compose-environment-variables)

## Configuración del proxy

El proxy se configura mediante el archivo `config.toml`. Al iniciar el proxy se copia un archivo `config.example.toml` en el directorio de configuración. Este archivo muestra todos los parámetros posibles y sus valores por defecto. Los cambios en el propio archivo de ejemplo no se tienen en cuenta. Para configurar el proxy, renombre el archivo config.example.toml a config.toml. Después puede ajustar los valores correspondientes. Para cargar la nueva configuración, hay que reiniciar el proxy.

La configuración usa el formato TOML, que pretende ser fácil de leer gracias a una semántica evidente.
Encontrará más detalles aquí: <https://toml.io/en/v1.0.0>

<details>
<summary>Este es un ejemplo de archivo <b>config.toml</b></summary>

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

## Configuración de inversores y baterías

Los dispositivos GEN3PLUS (inversor, baterías, ...) ofrecen una interfaz web con la que se pueden configurar. Esto resulta muy práctico para enviar los datos directamente al proxy. Por un lado, el dispositivo emite su propio SSID en 2,4 GHz. Se reconoce porque se emite como `AP_<Monitoring SN>`. Encontrará el `Monitor SN` y la contraseña de la conexión WLAN en una pequeña etiqueta que acompaña al dispositivo.

Si ya ha conectado el dispositivo a la nube mediante la app de TSUN, también puede acceder directamente al dispositivo por Wi-Fi. En el primer caso, el dispositivo usa la dirección IP fija `10.10.100.254`; en el segundo, tendrá que buscar la dirección IP en su router.

La interfaz web estándar del dispositivo es accesible en `http://<ip-adress>/index_cn.html`. Ahí puede configurar la conexión WLAN o cambiar la contraseña. El usuario y la contraseña por defecto son `admin`/`admin`.

Para nuestro propósito hay que abrir la URL oculta `http://<ip-adress>/config_hide.html`. Ahí puede ver y modificar los parámetros de acceso a la nube. Aquí introducimos la dirección IP de nuestro proxy y el puerto IP `10000` para `Server A Setting` y para `Optional Server Setting`. La segunda entrada sirve como copia de seguridad en caso de problemas de conexión.

```txt
❗Si el puerto IP está configurado en 10443 en el dispositivo, probablemente tenga un firmware
con soporte SSL. En ese caso NO DEBE cambiar el puerto ni la dirección del host, ya que
el dispositivo podría quedarse bloqueado y requerir un reinicio completo. Use en su lugar
la configuración en modo cliente.
```

Si el acceso a la interfaz web no funciona, también puede redirigirse mediante una redirección DNS, como es necesario para los inversores GEN3.

## Modo cliente (solo GEN3PLUS)

Los inversores, baterías y contadores inteligentes GEN3PLUS más recientes admiten conexiones cifradas por SSL a través del puerto 10443 hacia la nube de TSUN. En este caso no se puede insertar el proxy en esta conexión, porque la verificación del certificado del dispositivo no lo permite. Puede configurar el proxy en modo cliente para establecer una conexión sin cifrar con el dispositivo. Para ello, el dispositivo escucha en el puerto `8899`.

Deben cumplirse algunos requisitos:

- El dispositivo debería tener una dirección IP fija
- El proxy debe poder alcanzar el dispositivo. Si el dispositivo y el proxy están en redes IP distintas, debe configurar una ruta correspondiente en su router
- Añada una línea `client_mode` en su archivo config.toml para indicar la dirección IP del dispositivo

## Configuración de DNS

### Integrar el proxy en la conexión

Para incluir el proxy en la conexión entre el dispositivo y la nube de TSUN, debe adaptar el registro DNS de *logger.talent-monitoring.com* en la red que utiliza su dispositivo. Necesita una asignación de logger.talent-monitoring.com a la dirección IP del host que ejecuta el motor de Docker.

Los nuevos dispositivos GEN3 PLUS usan otra URL. Aquí hay que redirigir *iot.talent-monitoring.com*.

Esto puede hacerse, por ejemplo, añadiendo un registro DNS local en Pi-hole si lo utiliza. Los usuarios de la app de Home Assistant deberían usar para ello la app AdGuard.

### Protección frente a DNS rebinding

Si utiliza un router como servidor DNS local, es posible que el router tenga una protección frente a DNS rebinding que haya que ajustar. Por motivos de seguridad, esta protección bloquea las consultas DNS que apunten a una dirección IP de la red local.

Si utiliza una FRITZ!Box, puede hacerlo en la pestaña Ajustes de red, en Red doméstica / Red. Añada logger.talent-monitoring.com como excepción de nombre de host en la protección frente a DNS rebinding.

### Servidor DNS del proxy

El propio proxy debe usar otro servidor DNS para conectarse a la nube de TSUN. Si usa el servidor DNS con el registro modificado, acabará en un bucle sin fin en cuanto el proxy intente enviar datos a la nube de TSUN.

Como se ha descrito arriba, defina un servidor DNS en el comando Docker o en el archivo Docker Compose.

### Actualización de firmware OTA (Over The Air)

Aunque el proxy esté conectado entre el dispositivo y la nube de TSUN, se admite una actualización OTA. Para ello, el dispositivo debe poder acceder al sitio web <http://www.talent-monitoring.com:9002/> para descargar imágenes desde allí.

¡Debe asegurarse de que esta dirección no se redirija al proxy!

# Información general

## Compatibilidad

En la siguiente tabla encontrará qué modelo de inversor se ha probado con qué versión de firmware para comprobar su compatibilidad.
Una combinación marcada con un signo de interrogación rojo debería funcionar, pero no la he comprobado en detalle.

<table align="center">
  <tr><th align="center">Modelo de microinversor</th><th align="center">Prefijo SNR</th><th align="center">Fw. 1.00.17</th><th align="center">Fw. 1.00.20</th><th align="center">Fw. 4.0.10</th><th align="center">Fw. 4.0.20</th></tr>
  <tr><td>Microinversores GEN3 PLUS:<br>MX3000, MX1000, MX450</td><td align="center">Y00</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Microinversores GEN3 PLUS:<br>MS1600, MS1800, MS2000<br>MS2000-D, MS800</td><td align="center">Y17, Y47</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Sistemas de almacenamiento GEN3 PLUS:<br>DC1000</td><td align="center">410, Y00</td><td align="center">➖</td><td align="center">➖</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Contador inteligente GEN3 PLUS:<br>TSOL-MG3-MS, DDZY422-D2</td><td align="center">➖</td><td align="center">➖</td><td align="center">➖</td><td align="center">❓</td><td align="center">❓</td></tr>
</<tr><td>Microinversores TITAN:<br>TSOL-MP3000, MP2250</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td><td align="center">❓</td></tr>
</table>

<table align="center">
  <tr><th align="center">Modelo de microinversor</th><th align="center">Prefijo SNR</th><th align="center">Fw. 1.00.06</th><th align="center">Fw. 1.00.17</th><th align="center">Fw. 1.00.20</th></tr>
  <tr><td>Microinversores GEN3 (un MPPT):<br>MS300, MS350, MS400<br>MS400-D</td><td align="center">R17</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Microinversores GEN3 (dos MPPT):<br>MS600, MS700, MS800<br>MS600-D, MS800-D</td><td align="center">R17, R47</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
  <tr><td>Microinversores GEN3 (cuatro MPPT):<br>MS3000</td><td align="center">R17</td><td align="center">✔️</td><td align="center">✔️</td><td align="center">✔️</td></tr>
</table>

```txt
Leyenda
➖: firmware no disponible para este dispositivo
✔️: compatibilidad del proxy comprobada
❓: compatibilidad del proxy desconocida. Hay un puerto abierto, pero ninguno de los protocolos conocidos funciona.
🚧: compatibilidad del proxy en preparación
```

❗Los dispositivos de la generación GEN3 PLUS (p. ej. MS-2000, DC-1000) se reconocen por su número de serie. En los inversores empieza por «Y17» o «Y47», y en el sistema de almacenamiento DC-1000 por «410». El número de serie de los inversores GEN3, en cambio, empieza por «R17» o «R47».

Si tiene alguna de estas combinaciones con un signo de interrogación rojo, sería muy útil que me enviara una traza del proxy para poder realizar las comprobaciones detalladas y ajustar las pruebas de dispositivos y sistema. [Aquí puede ver cómo enviar una traza](https://github.com/s-allius/tsun-gen3-proxy/discussions/categories/traces-for-compatibility-check)

## Licencia

Este proyecto está bajo la [licencia BSD de 3 cláusulas](https://opensource.org/licenses/BSD-3-Clause).

Tenga en cuenta que la biblioteca aiomqtt utilizada se basa en la biblioteca paho-mqtt, que tiene una doble licencia. Una de las licencias es la [Eclipse Distribution License v1.0](https://www.eclipse.org/org/documents/edl-v10.php). Es casi idéntica palabra por palabra a la licencia BSD de 3 cláusulas. Las únicas diferencias son:

- Un uso de «COPYRIGHT OWNER» (EDL) en lugar de «COPYRIGHT HOLDER» (BSD)
- Un uso de «Eclipse Foundation, Inc.» (EDL) en lugar de «copyright holder» (BSD)

## Versionado

Este proyecto sigue el [Versionado Semántico](https://semver.org/spec/v2.0.0.html). Los cambios incompatibles solo se producirán en las versiones principales `X.0.0`.

## Contribuir

¡Nos alegra mucho recibir contribuciones a este proyecto! Puede empezar leyendo [CONTRIBUTING.md](https://github.com/s-allius/tsun-gen3-proxy/blob/main/CONTRIBUTING.md).

## Changelog

El changelog se encuentra en [CHANGELOG.md](https://github.com/s-allius/tsun-gen3-proxy/blob/main/CHANGELOG.md). Sigue los principios de [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

[repository-badge]: https://img.shields.io/badge/Add%20repository%20to%20my-Home%20Assistant-41BDF5?logo=home-assistant&style=for-the-badge
[repository_url]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fs-allius%2Fha-addons
