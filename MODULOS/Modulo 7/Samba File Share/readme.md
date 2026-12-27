# Práctica 2: Carpeta compartida con Samba

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completada-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Compartir con Samba una carpeta de Ubuntu con 100 archivos, accesible solo para el grupo sistema3, y leer y escribir en ella desde Windows.

## Topología

![Topología](topologia.png)

| Equipo | IP o usuario | Función |
|---|---|---|
| nodo2 (Ubuntu) | 10.13.67.11 | Servidor Samba, servidor independiente (sin dominio) |
| PC con Windows | Cliente SMB | Acceso a la carpeta |
| Usuario samba | Grupo sistema3 | Único grupo autorizado |

## Parte 1: Usuario y carpeta

### 1. Instalar Samba

```bash
sudo apt update
sudo apt install samba -y
```
![01_instalacion](capturas/01_instalacion.png)

Se pidió instalar Samba.  
Ya estaba instalado, versión 4.15.13.

### 2. Crear el usuario y el grupo

```bash
sudo adduser samba
sudo addgroup sistema3
sudo usermod -aG sistema3 samba
sudo smbpasswd -a samba
sudo smbpasswd -e samba
id samba
```
![02_adduser](capturas/02_adduser.png)

Se creó el usuario samba.  
Quedó con uid 1001 y carpeta /home/samba.

![03_smbpasswd](capturas/03_smbpasswd.png)

Se agregó samba a sistema3 y se creó su clave de Samba.  
El usuario quedó agregado y habilitado.

![04_id_samba](capturas/04_id_samba.png)

Se revisaron los grupos del usuario.  
samba pertenece a sistema3.

### 3. Crear la carpeta y los archivos

```bash
sudo mkdir -p /home/samba/compartida_samba
sudo touch /home/samba/compartida_samba/ADRIAN{1..100}.txt
sudo chown -R root:sistema3 /home/samba/compartida_samba
sudo chmod -R 770 /home/samba/compartida_samba
sudo ls /home/samba/compartida_samba | wc -l
```
![05_carpeta](capturas/05_carpeta.png)

Se crearon los archivos y se asignaron los permisos.  
Hay 100 archivos, propiedad de root y sistema3 con 770.

## Parte 2: Compartir

### 4. Configurar el recurso

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo nano /etc/samba/smb.conf
```
Al final del archivo:

```text
[compartida_samba]
   path = /home/samba/compartida_samba
   browseable = yes
   read only = no
   guest ok = no
   valid users = @sistema3
```
```bash
testparm -s
```
![06_testparm](capturas/06_testparm.png)

Se validó la configuración.  
Carga sin errores y aparece compartida_samba para @sistema3.

### 5. Reiniciar y habilitar el servicio

```bash
sudo systemctl restart smbd
sudo systemctl enable smbd
```
![07_servicio](capturas/07_servicio.png)

Se reinició Samba y se habilitó al arranque.  
Los comandos terminaron sin errores.

## Parte 3: Pruebas desde Windows

### 6. Entrar a la carpeta

En el Explorador, con el usuario samba:

```text
\\10.13.67.11\compartida_samba
```
![08_explorador](capturas/08_explorador.png)

Se abrió el recurso por la IP del servidor.  
Se ven los archivos ADRIAN1 a ADRIAN100.

### 7. Escribir en un archivo

Abrir ADRIAN1.txt, escribir y guardar.

![09_editar](capturas/09_editar.png)

Se escribió una línea desde Windows.  
La captura se tomó antes de guardar (asterisco en el título).

### 8. Verificar en Ubuntu

```bash
sudo cat /home/samba/compartida_samba/ADRIAN1.txt
```
![10_verificar](capturas/10_verificar.png)

Se leyó el archivo en el servidor.  
Contiene el texto escrito desde Windows.

## Problemas encontrados

No hubo errores durante la ejecución. Se ajustó el enunciado: IP 10.13.67.11, rutas completas en lugar de cd, permisos 770 en lugar de 777, y se quitaron el recurso de un solo usuario y los comandos repetidos.

## Conclusión

Windows leyó y escribió en la carpeta compartida usando el usuario samba. El servidor es independiente, sin dominio. No se probó el rechazo de un usuario fuera de sistema3.

## Estructura de la entrega

```text
practica2-samba/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
