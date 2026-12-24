# Práctica 2: Clúster con Pacemaker y Corosync

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Montar un clúster de dos nodos (Ubuntu Server y Kali Linux) con Pacemaker y Corosync, publicar una IP flotante y comprobar que pasa al otro nodo cuando uno cae.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Nodo 1 (Ubuntu) | nodo2, 10.13.67.11 |
| Nodo 2 (Kali) | kali, 10.13.67.10 |
| IP flotante | 10.13.67.161/24 |
| Clúster / recurso | mycluster / clusterIP |
| Usuario del clúster | hacluster |
| Contraseña | CONTRASEÑA_HACLUSTER |
| Puertos | 5404-5405/udp, 2224/tcp, 9929/tcp |

## Requisitos

- Dos máquinas en la misma red, con nombres de host distintos. Idealmente, la misma distribución y versiones.
- Permisos de sudo y una IP libre para el clúster.
- Una contraseña fuerte para hacluster, igual en ambos nodos. No la escribas en archivos ni la subas a un repositorio.

## Correcciones al script original

| En el script | Corrección |
|---|---|
| Usa pcs sin instalarlo | Instalar también pcs |
| Arranca Corosync y Pacemaker antes de crear el clúster | Configurar primero y arrancar después |
| Líneas como "EN AMBOS NODOS" y "Usuario:" sin comentar | No pegar el archivo completo |
| Contraseña igual al usuario | Usar una contraseña propia |
| IPs 192.168.100.x | Usar las IPs reales de tu red |
| Sin prueba de failover | Ver el paso 8 |

## Pasos

### 1. Instalar (ambos)

```bash
hostname
ip -br a
sudo apt update
sudo apt install pacemaker corosync pcs -y
pacemakerd --version
corosync -v
pcs --version
```
Resultado esperado: instalación correcta. Compara las versiones: si coinciden usa el Método 1; si no, el Método 2. Si apt está bloqueado, espera; no borres los archivos de bloqueo.

### 2. Firewall (solo si usas ufw)

```bash
sudo ufw allow 22/tcp
sudo ufw allow 5404/udp
sudo ufw allow 5405/udp
sudo ufw allow 2224/tcp
sudo ufw allow 9929/tcp
sudo ufw show added
sudo ufw status
```
Resultado esperado: reglas listadas. ufw status indica si el firewall está activo.

### 3. Usuario y pcsd (ambos)

```bash
sudo passwd hacluster
sudo chage -l hacluster
sudo systemctl enable --now pcsd
sudo systemctl is-active pcsd
```
Resultado esperado: active. Si la cuenta aparece expirada: `sudo chage -E -1 hacluster`.

## Método 1: versiones iguales (con pcs)

No se probó en esta práctica. Ejecutar en el nodo 1.

```bash
sudo pcs host auth 10.13.67.11 10.13.67.10 -u hacluster
sudo pcs cluster setup mycluster 10.13.67.11 10.13.67.10
```
Si indica que ya existe un clúster y confirmas que puedes perder su configuración:

```bash
sudo pcs cluster setup mycluster 10.13.67.11 10.13.67.10 --force
```
```bash
sudo pcs cluster start --all
sudo pcs cluster enable --all
sudo pcs status
```
Resultado esperado: ambos nodos Online. Continúa en el paso 6.

## Método 2: versiones distintas (manual, probado)

Es un montaje de laboratorio: el tráfico va sin cifrar y la mezcla de versiones es frágil.

### 4. Limpiar (ambos)

AVISO: elimina de forma permanente la configuración del clúster de la máquina.

```bash
sudo pcs cluster destroy
```
### 5. Configurar y arrancar

En ambos nodos, con el mismo contenido (name debe ser el nombre del nodo):

```bash
sudo nano /etc/corosync/corosync.conf
```
```text
totem {
    version: 2
    cluster_name: mycluster
    transport: knet
}
nodelist {
    node {
        ring0_addr: 10.13.67.11
        name: nodo2
        nodeid: 1
    }
    node {
        ring0_addr: 10.13.67.10
        name: kali
        nodeid: 2
    }
}
quorum {
    provider: corosync_votequorum
    two_node: 1
}
logging {
    to_syslog: yes
}
```
Primero en el nodo con la versión más antigua (Ubuntu) y, cuando sea DC, en el otro:

```bash
sudo systemctl restart corosync
sudo systemctl restart pacemaker
sudo pcs status
```
En Ubuntu:

```bash
sudo systemctl enable corosync pacemaker
```
En Kali, sin arranque automático de Pacemaker:

```bash
sudo systemctl enable corosync
sudo systemctl disable pacemaker
```
Resultado esperado: Online: [ kali nodo2 ] y Current DC: nodo2.

## Recurso y pruebas

### 6. Comprobar que la IP está libre

```bash
ping -c 3 10.13.67.161
```
Resultado esperado: sin respuesta.

### 7. Crear la IP flotante (nodo 1)

STONITH desactivado y quórum ignorado son solo para laboratorio.

```bash
sudo pcs property set stonith-enabled=false
sudo pcs property set no-quorum-policy=ignore
sudo pcs resource create clusterIP ocf:heartbeat:IPaddr2 ip=10.13.67.161 cidr_netmask=24 op monitor interval=30s
sudo pcs status
```
Resultado esperado: clusterIP en Started.

### 8. Probar el failover

En la PC cliente (Windows):

```bash
ping -t 10.13.67.161
```
Opción segura, sin apagar nada (no se probó en esta práctica). Cambia kali por el nodo que tenga la IP:

```bash
sudo pcs node standby kali
sudo pcs status
sudo pcs node unstandby kali
```
Opción probada: apagar la VM que tiene la IP y revisar en la otra.

```bash
sudo poweroff     # en la VM con la IP
sudo pcs status   # en la otra
ip -br a
```
Resultado esperado: la IP aparece en el otro nodo y el ping vuelve a responder. Detén el ping con Ctrl+C.

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo pcs status | Estado de nodos, DC y recursos |
| sudo systemctl is-active corosync pacemaker | Saber si los servicios corren |
| sudo corosync-quorumtool | Ver quórum y miembros |
| sudo journalctl -b -u pacemaker | Registro desde el último arranque |
| sudo tail -n 30 /var/log/pcsd/pcsd.log | Errores de autenticación |
| ip -br a | Ver dónde está la IP flotante |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| Username and/or password is incorrect | Contraseña distinta o cuenta expirada | passwd hacluster y chage -l hacluster |
| Host is not known to pcs | Falló la autenticación | Repetir pcs host auth |
| Hosts do not have the same version | Versiones distintas | Igualar versiones o Método 2 |
| Local feature set is incompatible with DC | El nodo nuevo quedó como DC | Arrancar primero el nodo antiguo |
| Un nodo sigue OFFLINE | CIB local en formato nuevo | Ver "En caso de reinicio", punto 4 |
| Pacemaker queda en deactivating | La detención se colgó | systemctl kill -s SIGKILL pacemaker |
| ufw: command not found | ufw no instalado | No hace falta si no hay firewall |

## En caso de reinicio

Antes de apagar: en Kali ejecuta `sudo systemctl stop pacemaker`, apaga Kali y luego Ubuntu. Así Kali no queda como DC.

1. Enciende primero Ubuntu, espera 1 minuto y revisa:

```bash
sudo systemctl is-active corosync pacemaker
sudo pcs status
```
Debe decir Current DC: nodo2. Si algún servicio aparece failed o inactive, ejecuta un comando a la vez:

```bash
sudo systemctl reset-failed corosync pacemaker
sudo systemctl start corosync
sudo systemctl start pacemaker
```
2. Enciende Kali y ejecuta en ella:

```bash
sudo systemctl start corosync
sudo systemctl start pacemaker
```
3. En Ubuntu, después de 30 segundos:

```bash
sudo pcs status
```
Resultado esperado: Online: [ kali nodo2 ].

4. Solo si Kali sigue OFFLINE, aparta su copia de la configuración. AVISO: ejecutar únicamente en Kali, nunca en el nodo que tiene la configuración buena. Si /root/cib-respaldo ya existe, usa otro nombre (por ejemplo /root/cib-respaldo2).

```bash
sudo systemctl stop pacemaker
sudo mv /var/lib/pacemaker/cib /root/cib-respaldo
sudo install -d -o hacluster -g haclient -m 750 /var/lib/pacemaker/cib
sudo systemctl reset-failed pacemaker
sudo systemctl restart corosync
sudo systemctl start pacemaker
```
Si el primer comando se queda colgado, abre otra terminal, ejecuta `sudo systemctl kill -s SIGKILL pacemaker` y sigue con los demás.
