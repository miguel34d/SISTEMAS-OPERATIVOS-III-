# Práctica 3: Snort como IDS e IPS

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completada-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Detectar con Snort (IDS) el ping y las conexiones a los puertos 21, 22 y 80, y después bloquear ese mismo tráfico con Snort en línea (IPS).

## Topología

![Topología](topologia.png)

| Equipo | IP | Función |
|---|---|---|
| nodo2 (Ubuntu 22.04) | 10.13.67.11 (ens33) | Snort 2.9.15.1; FTP 21, SSH 22, HTTP 80 |
| Kali | 10.13.67.10 | Cliente de pruebas: ping y nmap |

Red protegida (HOME_NET): 10.13.67.0/24.

## Parte 1: Instalación y configuración

### 1. Instalar Snort

```bash
sudo apt install snort -y
```
Sin captura: la primera instalación falló y su salida se guardó como texto (ver Problemas encontrados).

```bash
sudo dpkg --configure -a
sudo dpkg-reconfigure snort
sudo systemctl stop snort
sudo systemctl start apache2 vsftpd ssh
ip -br a
```
![01_reconfiguracion](capturas/01_reconfiguracion.png)

Se terminó la configuración de Snort en ens33 y se arrancaron los servicios.  
ens33 está activa con la IP 10.13.67.11.

```bash
snort -V
```
![02_version](capturas/02_version.png)

Se comprobó la instalación.  
Responde Snort 2.9.15.1 con libpcap 1.10.1.

### 2. Definir la red protegida

```bash
sudo nano /etc/snort/snort.conf
```
```text
ipvar HOME_NET 10.13.67.0/24
```
![03_home_net](capturas/03_home_net.png)

Se cambió HOME_NET a la red del laboratorio.  
La captura se tomó antes de guardar (asterisco en el título de nano).

### 3. Reglas de detección

```bash
sudo nano /etc/snort/rules/local.rules
```
```text
alert tcp any any -> $HOME_NET 21 (msg:"TRAFICO hacia FTP puerto 21"; flags:S; sid:1000002; rev:1;)
alert tcp any any -> $HOME_NET 22 (msg:"TRAFICO hacia SSH puerto 22"; flags:S; sid:1000003; rev:1;)
alert tcp any any -> $HOME_NET 80 (msg:"TRAFICO hacia HTTP puerto 80"; flags:S; sid:1000004; rev:1;)
alert icmp any any -> $HOME_NET any (msg:"ALERTA: Trafico ICMP detectado hacia el host"; itype:8; sid:1000001; rev:2;)
```
![04_reglas_ids](capturas/04_reglas_ids.png)

Se escribieron las cuatro reglas alert.  
Cubren FTP, SSH, HTTP e ICMP hacia HOME_NET.

### 4. Validar la configuración

```bash
sudo snort -T -c /etc/snort/snort.conf -i ens33
```
![05_validacion](capturas/05_validacion.png)

Se probó la configuración sin capturar tráfico.  
Snort informa que la configuración se validó correctamente.

## Parte 2: IDS

### 5. Arrancar en modo detección (Ubuntu)

```bash
sudo snort -A console -q -k none -c /etc/snort/snort.conf -i ens33
```
### 6. Generar tráfico (Kali)

```bash
ping -c 3 10.13.67.11
nmap -Pn -p 21,22,80 10.13.67.11
```
![06_ids_ping](capturas/06_ids_ping.png)

Se hizo ping con Snort en modo IDS.  
Respondieron los 3 paquetes: el IDS no bloquea.

![07_ids_nmap](capturas/07_ids_nmap.png)

Se escanearon los tres puertos.  
Los tres aparecen open.

![08_ids_alertas](capturas/08_ids_alertas.png)

Se revisó la consola de Snort.  
Registró alertas de ICMP, HTTP, SSH y FTP desde 10.13.67.10.

## Parte 3: IPS

### 7. Comprobar el modo en línea

Detén el IDS con Ctrl+C.

```bash
snort --daq-list
```
![09_daq_nfq](capturas/09_daq_nfq.png)

Se listaron los módulos de captura.  
nfq está disponible con soporte inline.

### 8. Cambiar las reglas a drop

```bash
sudo cp /etc/snort/rules/local.rules /etc/snort/rules/local.rules.ids
sudo nano /etc/snort/rules/local.rules
grep drop /etc/snort/rules/local.rules
```
![10_reglas_drop](capturas/10_reglas_drop.png)

Se cambió alert por drop.  
Las cuatro reglas quedaron en drop.

### 9. Enviar el tráfico a Snort y arrancar el IPS

```bash
sudo iptables -I INPUT -p tcp -m multiport --dports 21,22,80 -j NFQUEUE --queue-num 0 --queue-bypass
sudo iptables -I INPUT -p icmp --icmp-type echo-request -j NFQUEUE --queue-num 0 --queue-bypass
sudo snort -A console -q -k none -c /etc/snort/snort.conf -Q --daq nfq --daq-var queue=0
```
![11_nfqueue_ips](capturas/11_nfqueue_ips.png)

Se crearon las reglas NFQUEUE y se inició Snort en línea.  
Los comandos se ejecutaron sin errores.

### 10. Probar el bloqueo (Kali)

```bash
ping -c 3 10.13.67.11
nmap -Pn -p 21,22,80 10.13.67.11
```
![12_ips_bloqueo](capturas/12_ips_bloqueo.png)

Se repitieron el ping y el escaneo.  
El ping perdió el 100% y los puertos pasaron a closed.

![13_ips_alertas](capturas/13_ips_alertas.png)

Se revisó la consola de Snort.  
Cada intento aparece marcado como [Drop].

| Prueba desde Kali | Modo IDS | Modo IPS |
|---|---|---|
| Ping | 3 de 3 respondidos | 100% de pérdida |
| Puertos 21, 22 y 80 | open | closed |
| Alertas | Solo aviso | Marcadas como [Drop] |

Nota: los puertos salieron closed y no filtered, y el ping recibió Port Unreachable. Se atribuye a la respuesta activa de Snort, que rechaza además de descartar. No se probó desactivarla.

```bash
grep -n max_active_responses /etc/snort/snort.conf
```
![14_respuesta_activa](capturas/14_respuesta_activa.png)

Se consultó la configuración.  
La respuesta activa está habilitada con valor 2.

## Parte 4: Restauración

### 11. Quitar el bloqueo (Ubuntu)

Cerrar Snort con Ctrl+C y ejecutar:

```bash
sudo iptables -D INPUT -p tcp -m multiport --dports 21,22,80 -j NFQUEUE --queue-num 0 --queue-bypass
sudo iptables -D INPUT -p icmp --icmp-type echo-request -j NFQUEUE --queue-num 0 --queue-bypass
sudo cp /etc/snort/rules/local.rules.ids /etc/snort/rules/local.rules
sudo iptables -L INPUT -n
grep alert /etc/snort/rules/local.rules
```
![15_restauracion](capturas/15_restauracion.png)

Se retiraron las reglas y se recuperaron las de alerta.  
INPUT quedó sin reglas; el aviso del primer comando indica que esa regla ya no existía.

### 12. Prueba final (Kali)

```bash
ping -c 3 10.13.67.11
nmap -Pn -p 21,22,80 10.13.67.11
```
![16_prueba_final](capturas/16_prueba_final.png)

Se repitieron las pruebas.  
Ping 3 de 3 y los tres puertos open.

### 13. Dejar el servidor limpio

```bash
sudo systemctl disable --now vsftpd
sudo update-alternatives --auto iptables
sudo apt purge snort snort-common snort-common-libraries snort-rules-default
```
![17_limpieza](capturas/17_limpieza.png)

Se desactivó FTP, se volvió a iptables-nft y se desinstaló Snort.  
La lista a eliminar contiene solo los cuatro paquetes de Snort.

```bash
sudo systemctl disable --now snort
```
![18_snort_eliminado](capturas/18_snort_eliminado.png)

Se comprobó el servicio tras la desinstalación.  
snort.service ya no existe.

## Problemas encontrados

### Problema encontrado: la instalación falló

Salida original (pegada como texto, sin captura):

```text
/lib/x86_64-linux-gnu/libpcap.so.0.8: invalid ELF header
```

Causa: el sistema no podía cargar la biblioteca libpcap, lo que apunta a un archivo dañado. No se guardó la salida que lo confirme.

Solución propuesta: reinstalar libpcap0.8, actualizar la caché con ldconfig y terminar la configuración. Después, snort -V funcionó (paso 1).

```bash
sudo apt install --reinstall libpcap0.8 -y
sudo ldconfig
sudo dpkg --configure -a
```

### Ajustes al enunciado

La red 192.168.16.0/24 se cambió por 10.13.67.0/24 y se agregó flags:S para alertar al inicio de cada conexión TCP.

## Conclusión

Como IDS, Snort avisó del tráfico sin detenerlo. Como IPS, en línea con NFQUEUE, bloqueó el ping y las conexiones a los tres puertos. Con --queue-bypass el tráfico pasa sin filtrar si Snort no está corriendo. Solo se probó IPv4.

## Estructura de la entrega

```text
practica3-snort/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
