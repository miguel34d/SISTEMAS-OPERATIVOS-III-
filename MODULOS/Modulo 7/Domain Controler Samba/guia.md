# Práctica 3: Controlador de dominio con Samba

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Convertir Ubuntu en controlador del dominio miguel.local con Samba y unir un equipo Windows que inicie sesión con un usuario del dominio.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Controlador | dc01.miguel.local, 10.13.67.11 |
| Puerta de enlace | 10.13.67.2 |
| Interfaz | ens33 |
| Realm y dominio | MIGUEL.LOCAL, MIGUEL |
| Contraseñas | CONTRASEÑA_ADMIN, CONTRASEÑA_USUARIO |

## Requisitos

- Ubuntu 22.04 y una VM con Windows Pro o Enterprise en la misma red.
- Un snapshot de la VM de Ubuntu antes de empezar. La práctica cambia red, DNS y nombre.
- Trabajar desde la consola de la VM.
- No guardes las contraseñas en capturas ni en un repositorio.

## Pasos

### 1. Nombre y servicios

AVISO: este comando apaga Samba compartido y el clúster.

```bash
ip route
ls /etc/netplan
sudo hostnamectl set-hostname dc01.miguel.local
sudo systemctl disable --now smbd nmbd winbind keepalived pacemaker corosync
```
Resultado esperado: anota la puerta de enlace y el archivo de ens33.

### 2. IP fija

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```
```text
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses: [10.13.67.11/24]
      routes:
        - to: default
          via: 10.13.67.2
      nameservers:
        addresses: [8.8.8.8]
        search: [miguel.local]
```
```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```
```text
network: {config: disabled}
```
```bash
sudo netplan try
ip -br a
```
Resultado esperado: configuración aceptada y 10.13.67.11.

### 3. Hosts

```bash
sudo nano /etc/hosts
```
```text
127.0.0.1 localhost
10.13.67.11 dc01.miguel.local dc01
```
Quita la línea 127.0.1.1.

### 4. DNS temporal

```bash
sudo systemctl disable --now systemd-resolved
sudo rm /etc/resolv.conf
sudo nano /etc/resolv.conf
```
```text
nameserver 8.8.8.8
```
### 5. Paquetes y puerto 53

```bash
sudo apt update
sudo apt install samba winbind samba-dsdb-modules samba-vfs-modules krb5-user dnsutils
sudo systemctl disable --now named
sudo ss -tulpn | grep ':53 '
```
En Kerberos usa MIGUEL.LOCAL y dc01.miguel.local. Si BIND no existe, omite su línea. Resultado esperado: el último comando no muestra nada.

### 6. Crear el dominio

```bash
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.antes-dc
sudo samba-tool domain provision --interactive
```
| Pregunta | Respuesta |
|---|---|
| Realm | MIGUEL.LOCAL |
| Domain | MIGUEL |
| Server Role | dc |
| DNS backend | SAMBA_INTERNAL |
| DNS forwarder | 8.8.8.8 |
| Administrator password | CONTRASEÑA_ADMIN |

La contraseña necesita mayúsculas, minúsculas y números.

### 7. Samba, Kerberos y DNS

```bash
sudo nano /etc/samba/smb.conf
```
Dentro de [global]:

```text
interfaces = lo ens33
bind interfaces only = yes
```
```bash
sudo cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
sudo nano /etc/resolv.conf
```
```text
nameserver 127.0.0.1
search miguel.local
```
```bash
sudo systemctl unmask samba-ad-dc
sudo systemctl enable --now samba-ad-dc
sudo reboot
```
### 8. Verificar y crear el usuario

```bash
sudo systemctl status samba-ad-dc
nslookup dc01.miguel.local
kinit Administrator@MIGUEL.LOCAL
klist
sudo samba-tool user create mramirez
sudo samba-tool user list
```
Resultado esperado: servicio active, IP correcta, ticket krbtgt y mramirez en la lista.

### 9. Unir Windows

Pon 10.13.67.11 como DNS del adaptador y ejecuta:

```bash
nslookup miguel.local
sysdm.cpl
```
Cambiar, Dominio miguel.local, con Administrator. Reinicia y entra como MIGUEL\mramirez.

```bash
whoami
echo %logonserver%
```
Resultado esperado: miguel\mramirez y \\DC01.

### 10. Deshacer la práctica

Primero en Windows: sysdm.cpl, Cambiar, Grupo de trabajo WORKGROUP, y DNS automático. Necesitas la clave de una cuenta local. Después revierte la Ubuntu al snapshot en VMware. Revertir borra todo lo hecho desde el snapshot.

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo samba-tool user list | Ver usuarios |
| sudo samba-tool user setpassword USUARIO | Cambiar una contraseña |
| sudo samba-tool computer list | Ver equipos unidos |
| sudo journalctl -u samba-ad-dc -n 50 | Ver registros |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| samba-ad-dc en failed | Puerto ocupado u otro servicio de Samba activo | Revisar el registro, liberar el puerto y reiniciar |
| Password incorrect en kinit | Contraseña mal escrita | Repetir o usar setpassword |
| Windows no encuentra el dominio | El DNS no apunta al controlador | Usar 10.13.67.11 como DNS |
| La red vuelve a DHCP | cloud-init reescribe netplan | Crear el archivo del paso 2 |

## En caso de reinicio

El dominio, los usuarios y la IP se conservan. Enciende primero el controlador y después Windows. Comprueba en Ubuntu:

```bash
ip -br a
cat /etc/resolv.conf
sudo systemctl status samba-ad-dc
sudo ss -tulpn | grep ':53 '
nslookup dc01.miguel.local
```
Si el servicio está en failed:

```bash
sudo systemctl restart samba-ad-dc
sudo journalctl -u samba-ad-dc -n 50
```
