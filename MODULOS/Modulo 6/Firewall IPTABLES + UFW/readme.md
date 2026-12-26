# Práctica 2: Firewall con iptables y UFW

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completada-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Bloquear y permitir los puertos 21, 22 y 80 con iptables y con UFW, bloquear el ping entrante y comprobar cada cambio desde otra máquina.

## Topología

![Topología](topologia.png)

| Equipo | IP | Función |
|---|---|---|
| nodo2 (Ubuntu) | 10.13.67.11 | Servidor: vsftpd (21), SSH (22), Apache (80) |
| Kali | 10.13.67.10 | Cliente de pruebas: nmap y ping |

| Estado en nmap | Significado |
|---|---|
| open | El servicio responde |
| closed | El equipo responde, pero nada escucha en el puerto |
| filtered | No hay respuesta útil porque un firewall descarta el paquete |

## Parte 1: Preparación

### 1. Instalar y habilitar los servicios

```bash
sudo apt install vsftpd apache2 -y
sudo ufw status
sudo systemctl enable --now vsftpd apache2 ssh
```
![01_instalacion](capturas/01_instalacion.png)

Se pidió instalar vsftpd y apache2.  
Ya estaban instalados: vsftpd 3.0.5 y apache2 2.4.52.

![02_ufw_inicial](capturas/02_ufw_inicial.png)

Se revisó UFW antes de empezar.  
Estaba inactive.

![03_servicios](capturas/03_servicios.png)

Se habilitaron e iniciaron los tres servicios.  
La salida muestra la habilitación de vsftpd, apache2 y ssh.

### 2. Modo legacy, limpieza y puertos

```bash
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
sudo iptables -F
sudo iptables -S
sudo ss -tulpn
```
![04_modo_legacy](capturas/04_modo_legacy.png)

Se cambió iptables al modo legacy.  
La salida confirma que se usa iptables-legacy en modo manual.

![05_politicas](capturas/05_politicas.png)

Se limpiaron las reglas y se revisaron las políticas.  
INPUT, FORWARD y OUTPUT están en ACCEPT; la imagen muestra el inicio de la lista de puertos.

Líneas de la salida de ss (pegada como texto) que muestran los tres puertos:

```text
tcp LISTEN 0.0.0.0:22  users:(("sshd"))
tcp LISTEN *:80        users:(("apache2"))
tcp LISTEN *:21        users:(("vsftpd"))
```

## Parte 2: iptables

### 3. Prueba inicial (Kali)

```bash
nmap -Pn -p 21,22,80 10.13.67.11
```
![06_nmap_inicial](capturas/06_nmap_inicial.png)

Se escaneó la Ubuntu antes de bloquear.  
Los puertos 21, 22 y 80 están open.

### 4. Bloquear

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
sudo iptables -A INPUT -p tcp --dport 21 -j DROP
sudo iptables -A INPUT -p tcp --dport 22 -j DROP
sudo iptables -L INPUT -n -v
```
![07_reglas_drop](capturas/07_reglas_drop.png)

Se agregaron las tres reglas DROP.  
Los comandos terminaron sin errores.

![08_lista_drop](capturas/08_lista_drop.png)

Se listó la cadena INPUT.  
Aparecen las reglas para 80, 21 y 22.

![09_nmap_bloqueado](capturas/09_nmap_bloqueado.png)

Se repitió el escaneo desde Kali.  
Los tres puertos aparecen filtered.

### 5. Desbloquear

```bash
sudo iptables -D INPUT -p tcp --dport 80 -j DROP
sudo iptables -D INPUT -p tcp --dport 21 -j DROP
sudo iptables -D INPUT -p tcp --dport 22 -j DROP
sudo iptables -L INPUT -n -v
```
![10_quitar_drop](capturas/10_quitar_drop.png)

Se eliminaron las reglas y se listó INPUT.  
La cadena quedó sin reglas.

![11_nmap_desbloqueado](capturas/11_nmap_desbloqueado.png)

Se repitió el escaneo.  
Los tres puertos volvieron a open.

## Parte 3: UFW

### 6. Permitir y activar

```bash
sudo ufw reset
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 21/tcp
sudo ufw enable
sudo ufw status
```
El reset no tiene captura; el estado posterior muestra solo las tres reglas.

![12_ufw_allow](capturas/12_ufw_allow.png)

Se permitieron los puertos y se activó UFW.  
UFW está active con 22, 80 y 21 en ALLOW.

![13_nmap_ufw_allow](capturas/13_nmap_ufw_allow.png)

Se escaneó con las reglas de permiso.  
Los tres puertos están open.

### 7. Bloquear

```bash
sudo ufw deny 80/tcp
sudo ufw deny 22/tcp
sudo ufw deny 21/tcp
sudo ufw reload
sudo ufw status
```
![14_ufw_deny](capturas/14_ufw_deny.png)

Se cambiaron las reglas a deny.  
El estado muestra DENY para los tres puertos, en IPv4 e IPv6.

![15_nmap_ufw_deny](capturas/15_nmap_ufw_deny.png)

Se escaneó desde Kali.  
Los tres puertos aparecen filtered.

### 8. Volver a permitir

```bash
sudo ufw allow 80/tcp
sudo ufw allow 22/tcp
sudo ufw allow 21/tcp
sudo ufw reload
sudo ufw status
```
![16_ufw_restaurado](capturas/16_ufw_restaurado.png)

Se permitieron otra vez los puertos.  
El estado vuelve a mostrar ALLOW.

![17_nmap_ufw_restaurado](capturas/17_nmap_ufw_restaurado.png)

Se escaneó de nuevo.  
Los tres puertos están open.

## Parte 4: Bloqueo de ping

### 9. Antes del bloqueo (Kali)

```bash
ping -c 3 10.13.67.11
```
![18_ping_inicial](capturas/18_ping_inicial.png)

Se hizo ping a la Ubuntu.  
Respondieron los 3 paquetes.

### 10. Bloquear

Se usa -I para que la regla quede antes de las cadenas de UFW.

```bash
sudo iptables -I INPUT -p icmp --icmp-type echo-request -j DROP
sudo iptables -L INPUT -n -v
```
![19_regla_icmp](capturas/19_regla_icmp.png)

Se insertó la regla y se listó INPUT.  
La regla DROP de icmp está en primer lugar.

![20_ping_bloqueado](capturas/20_ping_bloqueado.png)

Se repitió el ping.  
Se perdió el 100% de los paquetes.

### 11. Restaurar

```bash
sudo iptables -D INPUT -p icmp --icmp-type echo-request -j DROP
```
![21_quitar_icmp](capturas/21_quitar_icmp.png)

Se eliminó la regla.  
El comando terminó sin errores.

![22_ping_restaurado](capturas/22_ping_restaurado.png)

Se hizo ping otra vez.  
Volvieron a responder los 3 paquetes.

### 12. Desactivar UFW al terminar

El equipo tiene otros servicios que UFW habría dejado sin acceso.

```bash
sudo ufw disable
sudo ufw status
```
![23_ufw_desactivado](capturas/23_ufw_desactivado.png)

Se desactivó UFW.  
El estado final es inactive.

## Problemas encontrados

No hubo errores durante la ejecución. Se ajustó el enunciado para evitar fallos: UFW desactivado durante las pruebas de puertos con iptables, permisos antes de ufw enable e inserción de la regla de ping con -I.

## Conclusión

Con iptables y con UFW los puertos pasaron de open a filtered y volvieron a open. El ping entrante se bloqueó y se restauró. iptables permite controlar el orden de las reglas y UFW simplifica su administración. El bloqueo de ping se probó solo en IPv4.

## Estructura de la entrega

```text
practica2-firewall/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
