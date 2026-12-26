# Práctica 2: Firewall con iptables y UFW

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Bloquear y permitir los puertos 21, 22 y 80 con iptables y con UFW, bloquear el ping entrante y comprobar cada cambio desde otra máquina.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Servidor | Ubuntu, 10.13.67.11 |
| Cliente | Kali, 10.13.67.10 |
| Puertos | 21, 22 y 80 TCP |

## Requisitos

- Dos máquinas en la misma red y permisos de sudo.
- Acceso a la consola del servidor. No hagas esta práctica solo por SSH: se bloquea el puerto 22.
- AVISO: iptables -F y ufw reset borran reglas existentes.

## Pasos

### 1. Guardar el estado y preparar (servidor)

```bash
sudo ufw status
sudo ufw show added
sudo iptables-save > ~/iptables-antes.txt
sudo ufw disable
sudo apt install vsftpd apache2 openssh-server -y
sudo systemctl enable --now vsftpd apache2 ssh
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
sudo iptables -F
sudo iptables -S
sudo ss -tulpn
```
Resultado esperado: INPUT en ACCEPT y los tres puertos escuchando. Si INPUT está en DROP, no continúes sin revisarlo.

### 2. Prueba inicial (cliente)

```bash
nmap -Pn -p 21,22,80 10.13.67.11
```
Resultado esperado: open.

### 3. Bloquear con iptables y probar

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
sudo iptables -A INPUT -p tcp --dport 21 -j DROP
sudo iptables -A INPUT -p tcp --dport 22 -j DROP
```
```bash
nmap -Pn -p 21,22,80 10.13.67.11
```
Resultado esperado: filtered.

### 4. Desbloquear y probar

```bash
sudo iptables -D INPUT -p tcp --dport 80 -j DROP
sudo iptables -D INPUT -p tcp --dport 21 -j DROP
sudo iptables -D INPUT -p tcp --dport 22 -j DROP
```
```bash
nmap -Pn -p 21,22,80 10.13.67.11
```
Resultado esperado: open.

### 5. UFW: permitir

```bash
sudo ufw reset
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 21/tcp
sudo ufw enable
sudo ufw status
```
Resultado esperado: ALLOW y puertos open.

### 6. UFW: bloquear

```bash
sudo ufw deny 80/tcp
sudo ufw deny 22/tcp
sudo ufw deny 21/tcp
sudo ufw reload
sudo ufw status
```
Resultado esperado: DENY y puertos filtered.

### 7. UFW: restaurar

```bash
sudo ufw allow 80/tcp
sudo ufw allow 22/tcp
sudo ufw allow 21/tcp
sudo ufw reload
sudo ufw status
```
Resultado esperado: open.

### 8. Ping

```bash
ping -c 3 10.13.67.11            # cliente
sudo iptables -I INPUT -p icmp --icmp-type echo-request -j DROP   # servidor
ping -c 3 10.13.67.11            # cliente: 100% de pérdida
sudo iptables -D INPUT -p icmp --icmp-type echo-request -j DROP   # servidor
ping -c 3 10.13.67.11            # cliente: responde
```

### 9. Dejar el servidor como estaba

```bash
sudo ufw disable
sudo ufw status
sudo update-alternatives --auto iptables
```
Si no necesitas FTP, que viaja sin cifrar:

```bash
sudo systemctl disable --now vsftpd
```

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo iptables -L INPUT -n -v --line-numbers | Ver reglas y contadores |
| sudo ufw status numbered | Ver reglas de UFW numeradas |
| sudo ss -tulpn | Ver puertos a la escucha |

| Estado en nmap | Significado |
|---|---|
| open | El servicio responde |
| closed | El equipo responde, pero nada escucha en el puerto |
| filtered | No hay respuesta útil porque un firewall descarta el paquete |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| La regla DROP no bloquea | Hay una regla ACCEPT antes | Insertar con -I |
| Se cortó la sesión SSH | Puerto 22 bloqueado | Entrar por consola y quitar la regla |
| Otros servicios dejan de responder | UFW activo bloquea lo no permitido | Permitir el puerto o desactivar UFW |
| El puerto aparece closed | El servicio no está corriendo | systemctl status del servicio |

## En caso de reinicio

Las reglas puestas con iptables a mano se pierden al reiniciar. El estado de UFW (activo o inactivo) y el modo legacy se conservan.

```bash
sudo systemctl is-active vsftpd apache2 ssh
sudo ufw status
sudo iptables -S
```
Para repetir un bloqueo, ejecuta otra vez las reglas del paso que necesites.
