# Práctica 2: Clúster con Pacemaker y Corosync

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Cl%C3%BAster%20y%20failover%20OK%20%7C%20Kali%20inicia%20manual-yellow?style=flat-square&labelColor=gray)

## Objetivo

Montar un clúster de dos nodos (Ubuntu Server y Kali Linux) con Pacemaker y Corosync, publicar una IP flotante y comprobar que pasa al otro nodo cuando uno cae.

## Topología

![Topología](topologia.png)

| Equipo | IP | Versiones (Pacemaker / Corosync / pcs) | Usuario |
|---|---|---|---|
| nodo2 (Ubuntu Server) | 10.13.67.11 | 2.1.2 / 3.1.6 / 0.10.11 | miguel |
| kali (Kali Linux) | 10.13.67.10 (además 10.13.67.13 por DHCP, sin uso) | 3.0.3 / 3.1.10 / 0.12.4 | miguel1367 |
| IP flotante | 10.13.67.161/24 | Recurso clusterIP | No aplica |
| PC Windows | No registrada | Cliente del ping | No aplica |

Puertos: Corosync 5404-5405/udp, pcsd 2224/tcp, 9929/tcp.

## Parte 1: Preparación

### 1. Instalar paquetes

```bash
sudo apt install pacemaker corosync pcs -y
```
![01_paquetes_kali](capturas/01_paquetes_kali.png)

Se pidió instalar los tres paquetes en Kali.  
La salida muestra que ya estaban instalados: Pacemaker 3.0.3, Corosync 3.1.10 y pcs 0.12.4.

![02_paquetes_ubuntu](capturas/02_paquetes_ubuntu.png)

Se repitió el comando en Ubuntu (el prompt todavía muestra el nombre miguel).  
Ya estaban instalados: Pacemaker 2.1.2, Corosync 3.1.6 y pcs 0.10.11.

### 2. Firewall en Ubuntu

```bash
sudo ufw allow 5404/udp
sudo ufw allow 5405/udp
sudo ufw allow 2224/tcp
sudo ufw allow 9929/tcp
sudo ufw show added
```
![03_reglas_ufw](capturas/03_reglas_ufw.png)

Se agregaron las reglas del clúster en Ubuntu y se listaron.  
Aparecen 5404, 5405, 2224 y 9929; arriba también se ve un cambio de contraseña de hacluster sin mostrarla.

Nota: la captura demuestra que las reglas se agregaron, no que ufw esté activo. Kali no tiene ufw instalado.

### 3. Contraseña de hacluster y servicio pcsd

```bash
ip -br a
sudo passwd hacluster
sudo systemctl enable --now pcsd
sudo systemctl status pcsd
```
![04_ip_password_ubuntu](capturas/04_ip_password_ubuntu.png)

Se consultaron las IPs de Ubuntu y se definió la contraseña de hacluster.  
Se ve 10.13.67.11 en ens33 y que la contraseña se actualizó sin mostrarse.

![05_ip_password_kali](capturas/05_ip_password_kali.png)

Lo mismo en Kali.  
Se ven 10.13.67.10 y 10.13.67.13 en eth0 y la contraseña actualizada.

![06_pcsd_kali](capturas/06_pcsd_kali.png)

Se revisó el estado de pcsd en Kali.  
El servicio está habilitado y en active (running).

![07_pcsd_ubuntu](capturas/07_pcsd_ubuntu.png)

Se revisó el estado de pcsd en Ubuntu.  
El servicio está habilitado y en active (running).

### 4. Autenticar los nodos

```bash
ping -c 3 10.13.67.10
sudo pcs host auth 10.13.67.11 10.13.67.10 -u hacluster
```
![08_ping_a_kali](capturas/08_ping_a_kali.png)

Se probó la conexión de Ubuntu hacia Kali.  
Llegaron las 3 respuestas, sin pérdida.

![09_auth_correcta](capturas/09_auth_correcta.png)

Se autenticaron ambos nodos desde Ubuntu, después de resolver el problema 1.  
Las dos IPs aparecen como Authorized.

## Parte 2: Crear el clúster

El método de pcs cluster setup no funcionó por la diferencia de versiones (problema 2), así que Corosync se configuró a mano.

### 5. Borrar la configuración anterior

Este comando elimina toda la configuración de clúster del equipo.

```bash
sudo pcs cluster destroy
```
![10_destroy_kali](capturas/10_destroy_kali.png)

Se borró la configuración previa de Kali tras confirmar con yes.  
La salida muestra que se detuvieron los servicios y se eliminaron los archivos.

![11_destroy_ubuntu](capturas/11_destroy_ubuntu.png)

Se hizo lo mismo en Ubuntu.  
La salida muestra la eliminación de la configuración.

### 6. Crear corosync.conf idéntico en ambos nodos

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
![12_corosync_conf_ubuntu](capturas/12_corosync_conf_ubuntu.png)

Se mostró el archivo creado en Ubuntu.  
Define los dos nodos, transporte knet y two_node: 1.

![13_corosync_conf_kali](capturas/13_corosync_conf_kali.png)

Se mostró el archivo creado en Kali.  
Su contenido visible coincide con el de Ubuntu.

### 7. Reiniciar servicios, Ubuntu primero

```bash
sudo systemctl restart corosync
sudo systemctl restart pacemaker
```
![14_reinicio_ubuntu](capturas/14_reinicio_ubuntu.png)

Se reiniciaron Corosync y Pacemaker en Ubuntu.  
Los comandos terminaron sin mostrar errores.

![15_reinicio_kali](capturas/15_reinicio_kali.png)

Después se reiniciaron en Kali.  
Los comandos terminaron sin mostrar errores.

```bash
sudo pcs status
```
![16_cluster_online](capturas/16_cluster_online.png)

Se consultó el estado desde Ubuntu.  
kali y nodo2 están Online, hay quórum y nodo2 es el DC.

### 8. Habilitar al arranque

```bash
sudo systemctl enable corosync pacemaker
```
![17_enable_kali](capturas/17_enable_kali.png)

Se habilitaron los servicios en Kali (luego se deshabilitó Pacemaker, ver problema 3).  
Se crearon los enlaces de corosync y pacemaker.

![18_enable_ubuntu](capturas/18_enable_ubuntu.png)

Se habilitaron los servicios en Ubuntu.  
Se crearon los enlaces de corosync y pacemaker.

## Parte 3: IP flotante

### 9. Comprobar que la IP está libre

```bash
ping -c 3 10.13.67.161
```
![19_ip_libre](capturas/19_ip_libre.png)

Se hizo ping a la IP antes de crear el recurso.  
Destination Host Unreachable indica que nadie respondía en esa dirección.

### 10. Propiedades y recurso

Desactivar STONITH e ignorar el quórum solo es aceptable en laboratorio.

```bash
sudo pcs property set stonith-enabled=false
sudo pcs property set no-quorum-policy=ignore
sudo pcs resource create clusterIP ocf:heartbeat:IPaddr2 ip=10.13.67.161 cidr_netmask=24 op monitor interval=30s
sudo pcs status
```
![20_crear_recurso](capturas/20_crear_recurso.png)

Se definieron las dos propiedades y se creó clusterIP.  
Los tres comandos terminaron sin errores.

![21_recurso_en_kali](capturas/21_recurso_en_kali.png)

Se revisó el estado del clúster.  
clusterIP está Started en kali y los daemons de Ubuntu figuran active/enabled.

```bash
ip -br a
```
![22_vip_en_kali](capturas/22_vip_en_kali.png)

Se revisaron las IPs de Kali.  
eth0 tiene la IP flotante 10.13.67.161.

![23_ubuntu_sin_vip](capturas/23_ubuntu_sin_vip.png)

Se revisaron las IPs de Ubuntu.  
ens33 no tiene la IP flotante en este momento.

## Parte 4: Failover

### 11. Apagar Kali con un ping continuo desde Windows

```bash
ping -t 10.13.67.161
```
```bash
sudo poweroff     # solo en la VM de Kali
sudo pcs status   # en Ubuntu
ip -br a
```
![24_ping_failover](capturas/24_ping_failover.png)

Se dejó un ping continuo a la IP flotante durante la caída.  
Se ven 2 solicitudes con tiempo de espera agotado y luego vuelven las respuestas.

![25_failover_a_ubuntu](capturas/25_failover_a_ubuntu.png)

Se consultó el clúster con Kali fuera de servicio.  
kali está OFFLINE, clusterIP está en nodo2 y ens33 tiene la 10.13.67.161.

## Problemas encontrados

### Problema encontrado 1: contraseña rechazada en Kali

![26_error_auth](capturas/26_error_auth.png)

Se intentó autenticar los nodos desde Ubuntu.  
Kali rechaza el usuario o la contraseña y Ubuntu sí autoriza.

![27_cuenta_expirada](capturas/27_cuenta_expirada.png)

Se revisó la cuenta hacluster en Kali.  
La cuenta figura expirada desde el 2 de enero de 1970.

Causa: la cuenta hacluster de Kali estaba expirada. Solución:

```bash
sudo chage -E -1 hacluster
```
![28_cuenta_corregida](capturas/28_cuenta_corregida.png)

Se quitó la expiración y se repitió la autenticación local.  
La cuenta queda en never y Kali responde Authorized; los errores sobre node1 venían de la configuración de ejemplo.

### Problema encontrado 2: versiones distintas

![29_error_versiones](capturas/29_error_versiones.png)

Se ejecutó pcs cluster setup con --force.  
pcs se niega porque Pacemaker, Corosync y pcsd difieren entre los nodos.

Solución: configurar corosync.conf a mano (pasos 5 a 7). La alternativa recomendable es usar dos nodos con las mismas versiones.

### Problema encontrado 3: Ubuntu no arranca el clúster tras apagar las dos máquinas

![30_pacemaker_caido](capturas/30_pacemaker_caido.png)

Se consultó el estado en Ubuntu después de encender.  
pcs indica que Pacemaker no está disponible en este nodo.

El registro (pegado como texto, sin captura) mostró la causa:

```text
pacemaker-controld[1375]:  error: Local feature set (3.11.0) is incompatible with DC's (3.20.5)
pacemaker-controld[1375]:  notice: Forcing immediate exit with status 100 (Fatal error occurred, will not respawn)
```

Causa: Kali (versión nueva) quedó como DC y Ubuntu no pudo unirse. Solución: detener y deshabilitar Pacemaker en Kali, arrancar primero Ubuntu y después Kali.

```bash
sudo systemctl disable pacemaker                    # en Kali
sudo systemctl reset-failed corosync pacemaker      # en Ubuntu
sudo systemctl start corosync
sudo systemctl start pacemaker
```
![31_ubuntu_dc](capturas/31_ubuntu_dc.png)

Se arrancó primero Ubuntu y se consultó el estado.  
nodo2 es el DC, sin quórum todavía, y ya tiene clusterIP.

### Problema encontrado 4: Kali seguía OFFLINE

Kali tenía Pacemaker activo pero no se unía. El registro mostraba un CIB propio con feature set 3.20.5, escrito cuando fue DC. Además, la detención de Pacemaker se quedó colgada en deactivating y hubo que forzarla.

```bash
sudo systemctl kill -s SIGKILL pacemaker
sudo mv /var/lib/pacemaker/cib /root/cib-respaldo
sudo install -d -o hacluster -g haclient -m 750 /var/lib/pacemaker/cib
sudo systemctl reset-failed pacemaker
sudo systemctl restart corosync
sudo systemctl start pacemaker
```
![32_respaldo_cib](capturas/32_respaldo_cib.png)

Se forzó el cierre, se apartó el CIB de Kali y se arrancó de nuevo.  
La carpeta se movió a un respaldo y se recreó con su dueño y permisos.

![33_cluster_recuperado](capturas/33_cluster_recuperado.png)

Se consultó el estado desde Kali.  
Los dos nodos están Online con quórum, DC nodo2 y clusterIP en nodo2.

Nota: la unión se recuperó tras apartar el CIB y reiniciar los servicios; no se aisló cuál de los dos cambios bastaba. Los avisos de tráfico sin cifrar, MIXED-VERSION y stonith-enabled obsoleto son esperados en este montaje.

## Conclusión

El clúster de dos nodos funcionó y la IP flotante pasó de Kali a Ubuntu al caer Kali, con 2 pings perdidos visibles. Mezclar versiones obligó a configurar Corosync a mano y a arrancar siempre Ubuntu primero. Pacemaker en Kali se inicia manualmente, y no se probó un reinicio completo después de la última corrección. Para un entorno estable conviene usar nodos con versiones iguales.

## Estructura de la entrega

```text
practica2/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
