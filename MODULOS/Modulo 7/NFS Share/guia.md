# Práctica 1: Servidor NFS y montaje automático

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Compartir por NFS una carpeta de Ubuntu con 100 archivos, escribir en ella desde Kali y montarla automáticamente al arrancar.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Servidor | Ubuntu 10.13.67.11, usuario miguel |
| Cliente | Kali 10.13.67.10, usuario miguel1367 |
| Red autorizada | 10.13.67.0/24 |
| Origen | /home/miguel/OS3 |
| Destino | /home/miguel1367/CARPETA_DESTINO |

## Requisitos

- Dos máquinas en la misma red y permisos de sudo.
- El mismo uid en el usuario de cada máquina.

## Pasos

### 1. Servidor: instalar y crear archivos

```bash
sudo apt update
sudo apt install nfs-kernel-server -y
mkdir /home/miguel/OS3
cd /home/miguel/OS3
ls
touch ADRIAN{1..100}.txt
ls | wc -l
id
```
Resultado esperado: el primer ls vacío y después 100.

### 2. Servidor: exportar

```bash
sudo nano /etc/exports
```
Agrega, sin espacio antes del paréntesis:

```text
/home/miguel/OS3 10.13.67.0/24(rw,sync,no_subtree_check)
```
```bash
sudo exportfs -ra
sudo exportfs -v
sudo systemctl restart nfs-kernel-server
```
Resultado esperado: la carpeta con 10.13.67.0/24 y rw.

### 3. Cliente: montar

```bash
sudo apt update
sudo apt install nfs-common -y
id
mkdir /home/miguel1367/CARPETA_DESTINO
sudo mount 10.13.67.11:/home/miguel/OS3 /home/miguel1367/CARPETA_DESTINO
ls /home/miguel1367/CARPETA_DESTINO
```
Resultado esperado: los 100 archivos.

### 4. Probar la escritura

Cliente:

```bash
nano /home/miguel1367/CARPETA_DESTINO/ADRIAN99.txt
```
Guarda con Ctrl+O, Enter y Ctrl+X. Servidor:

```bash
cat /home/miguel/OS3/ADRIAN99.txt
```
Resultado esperado: el mismo texto.

### 5. Cliente: montaje automático

Un error en fstab puede afectar el arranque. Haz una copia primero.

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```
```text
10.13.67.11:/home/miguel/OS3  /home/miguel1367/CARPETA_DESTINO  nfs  defaults,_netdev,nofail  0  0
```
```bash
cd ~
sudo umount /home/miguel1367/CARPETA_DESTINO
sudo systemctl daemon-reload
sudo mount -a
df -h
sudo reboot
```
Después del reinicio:

```bash
df -h
cat /home/miguel1367/CARPETA_DESTINO/ADRIAN99.txt
```
Resultado esperado: el recurso montado y el texto visible.

### 6. Deshacer la práctica

Primero el cliente. Edita fstab y borra la línea NFS:

```bash
cd ~
sudo umount /home/miguel1367/CARPETA_DESTINO
sudo nano /etc/fstab
sudo systemctl daemon-reload
rmdir /home/miguel1367/CARPETA_DESTINO
```
Luego el servidor. Borra la línea de OS3 en exports. AVISO: rm elimina los archivos y lo que hayas escrito en ellos.

```bash
cd ~
sudo nano /etc/exports
sudo exportfs -ra
sudo exportfs -v
rm /home/miguel/OS3/ADRIAN{1..100}.txt
rmdir /home/miguel/OS3
```

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo exportfs -v | Ver carpetas exportadas |
| showmount -e 10.13.67.11 | Ver exportaciones desde el cliente |
| findmnt -t nfs,nfs4 | Ver montajes NFS |
| id | Ver el uid del usuario |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| access denied al montar | La IP del cliente no está en la red exportada | Revisar /etc/exports y ejecutar exportfs -ra |
| Permission denied al escribir | uid distinto en cada máquina | Igualar uid o permisos de la carpeta |
| El montaje se queda esperando | Servidor apagado o bloqueo del firewall | Revisar red, servicio y puerto 2049 |
| No monta al arrancar | La red o el servidor no estaban listos | Ejecutar sudo mount -a |
| target is busy al desmontar | Una terminal está dentro de la carpeta | Ejecutar cd ~ |

## En caso de reinicio

Si no deshiciste la práctica, la exportación y la línea de fstab se conservan. Enciende primero el servidor y después el cliente.

Servidor:

```bash
sudo systemctl enable --now nfs-kernel-server
sudo exportfs -v
```
Cliente:

```bash
sudo mount -a
df -h
ls /home/miguel1367/CARPETA_DESTINO
```
