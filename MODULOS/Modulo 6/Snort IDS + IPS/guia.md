# Práctica 3: Snort como IDS e IPS

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Detectar con Snort (IDS) el ping y las conexiones a los puertos 21, 22 y 80, y después bloquear ese mismo tráfico con Snort en línea (IPS).

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Servidor | Ubuntu 22.04, 10.13.67.11, interfaz ens33 |
| Cliente | Kali, 10.13.67.10 |
| HOME_NET | 10.13.67.0/24 |
| Puertos | 21, 22 y 80 TCP, e ICMP |

## Requisitos

- Dos máquinas en la misma red y permisos de sudo.
- Acceso a la consola del servidor. El IPS bloquea conexiones SSH nuevas.
- FTP, SSH y servidor web instalados.

## Pasos

### 1. Instalar

```bash
sudo apt update
sudo apt install snort vsftpd apache2 openssh-server -y
sudo systemctl stop snort
sudo systemctl start vsftpd apache2 ssh
snort -V
ip -br a
```
Cuando pregunte, indica la interfaz ens33 y la red 10.13.67.0/24. Resultado esperado: versión 2.9.x.

### 2. Configurar y escribir las reglas

```bash
sudo nano /etc/snort/snort.conf
```
```text
ipvar HOME_NET 10.13.67.0/24
```
```bash
sudo nano /etc/snort/rules/local.rules
```
```text
alert tcp any any -> $HOME_NET 21 (msg:"TRAFICO hacia FTP puerto 21"; flags:S; sid:1000002; rev:1;)
alert tcp any any -> $HOME_NET 22 (msg:"TRAFICO hacia SSH puerto 22"; flags:S; sid:1000003; rev:1;)
alert tcp any any -> $HOME_NET 80 (msg:"TRAFICO hacia HTTP puerto 80"; flags:S; sid:1000004; rev:1;)
alert icmp any any -> $HOME_NET any (msg:"ALERTA: Trafico ICMP detectado hacia el host"; itype:8; sid:1000001; rev:2;)
```
Guarda con Ctrl+O, Enter y Ctrl+X.

```bash
grep '^ipvar HOME_NET' /etc/snort/snort.conf
sudo snort -T -c /etc/snort/snort.conf -i ens33
```
Resultado esperado: la red correcta y successfully validated the configuration.

### 3. IDS

Servidor:

```bash
sudo snort -A console -q -k none -c /etc/snort/snort.conf -i ens33
```
Cliente:

```bash
ping -c 3 10.13.67.11
nmap -Pn -p 21,22,80 10.13.67.11
```
Resultado esperado: ping respondido, puertos open y alertas en el servidor. Termina con Ctrl+C, no con Ctrl+Z.

### 4. IPS

```bash
snort --daq-list
sudo cp /etc/snort/rules/local.rules /etc/snort/rules/local.rules.ids
sudo nano /etc/snort/rules/local.rules
```
Cambia alert por drop en las cuatro reglas.

```bash
grep drop /etc/snort/rules/local.rules
sudo iptables -I INPUT -p tcp -m multiport --dports 21,22,80 -j NFQUEUE --queue-num 0 --queue-bypass
sudo iptables -I INPUT -p icmp --icmp-type echo-request -j NFQUEUE --queue-num 0 --queue-bypass
sudo snort -A console -q -k none -c /etc/snort/snort.conf -Q --daq nfq --daq-var queue=0
```
Cliente:

```bash
ping -c 3 10.13.67.11
nmap -Pn -p 21,22,80 10.13.67.11
```
Resultado esperado: 100% de pérdida, puertos closed o filtered y alertas [Drop].

### 5. Restaurar

Ctrl+C en Snort y:

```bash
sudo iptables -D INPUT -p tcp -m multiport --dports 21,22,80 -j NFQUEUE --queue-num 0 --queue-bypass
sudo iptables -D INPUT -p icmp --icmp-type echo-request -j NFQUEUE --queue-num 0 --queue-bypass
sudo cp /etc/snort/rules/local.rules.ids /etc/snort/rules/local.rules
sudo iptables -L INPUT -n
```
Resultado esperado: sin reglas NFQUEUE; desde el cliente, ping respondido y puertos open.

### 6. Limpieza opcional

AVISO: purge borra Snort y su configuración. Revisa la lista antes de aceptar. Desactiva vsftpd solo si no lo usas.

```bash
sudo systemctl disable --now vsftpd
sudo apt purge snort snort-common snort-common-libraries snort-rules-default
```

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo iptables -L INPUT -n -v | Ver reglas y contadores |
| snort --daq-list | Ver módulos de captura |
| sudo ss -tulpn | Ver puertos a la escucha |
| ip -br a | Ver interfaces e IP |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| invalid ELF header al instalar | Biblioteca que no se puede cargar | Reinstalar libpcap0.8 y ejecutar sudo dpkg --configure -a |
| snort -T parece congelado en una consola de Windows | Consola en modo Seleccionar | Pulsar Esc o Enter |
| Snort queda como Stopped | Se usó Ctrl+Z | fg y luego Ctrl+C |
| El IPS no bloquea | Snort no está corriendo o las reglas siguen en alert | Revisar el comando y las reglas |

## En caso de reinicio

Las reglas NFQUEUE agregadas a mano se pierden y Snort en consola no vuelve a arrancar solo. Las reglas de local.rules se conservan.

```bash
ip -br a
sudo systemctl start vsftpd apache2 ssh
sudo systemctl stop snort
grep -E '^(alert|drop)' /etc/snort/rules/local.rules
sudo iptables -L INPUT -n
```
Para volver al IDS repite el paso 3. Para el IPS comprueba que las reglas estén en drop, crea de nuevo las reglas NFQUEUE y arranca Snort:

```bash
sudo iptables -I INPUT -p tcp -m multiport --dports 21,22,80 -j NFQUEUE --queue-num 0 --queue-bypass
sudo iptables -I INPUT -p icmp --icmp-type echo-request -j NFQUEUE --queue-num 0 --queue-bypass
sudo snort -A console -q -k none -c /etc/snort/snort.conf -Q --daq nfq --daq-var queue=0
```
Si ejecutaste la limpieza del paso 6, empieza desde el paso 1.
