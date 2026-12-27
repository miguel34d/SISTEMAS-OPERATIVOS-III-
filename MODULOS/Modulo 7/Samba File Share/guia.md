# Práctica 2: Carpeta compartida con Samba

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Compartir con Samba una carpeta de Ubuntu con 100 archivos, accesible solo para el grupo sistema3, y leer y escribir en ella desde Windows.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Servidor | Ubuntu, 10.13.67.11 |
| Cliente | Windows |
| Usuario y grupo | samba, sistema3 |
| Carpeta | /home/samba/compartida_samba |

## Requisitos

- Permisos de sudo y ambos equipos en la misma red.
- Las contraseñas se escriben cuando se piden. No las captures ni las guardes en un repositorio.

## Pasos

### 1. Instalar

```bash
sudo apt update
sudo apt install samba -y
```
Resultado esperado: termina sin errores.

### 2. Usuario y grupo

```bash
sudo adduser samba
sudo addgroup sistema3
sudo usermod -aG sistema3 samba
sudo smbpasswd -a samba
sudo smbpasswd -e samba
id samba
```
Resultado esperado: id muestra sistema3.

### 3. Carpeta

```bash
sudo mkdir -p /home/samba/compartida_samba
sudo touch /home/samba/compartida_samba/ADRIAN{1..100}.txt
sudo chown -R root:sistema3 /home/samba/compartida_samba
sudo chmod -R 770 /home/samba/compartida_samba
sudo ls /home/samba/compartida_samba | wc -l
```
Resultado esperado: 100.

### 4. Recurso compartido

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo nano /etc/samba/smb.conf
```
Agrega al final:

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
sudo systemctl restart smbd
sudo systemctl enable smbd
```
Resultado esperado: testparm muestra el recurso sin errores.

### 5. Probar desde Windows

```text
\\10.13.67.11\compartida_samba
```
Entra con el usuario samba, edita ADRIAN1.txt y guarda. En el servidor:

```bash
sudo cat /home/samba/compartida_samba/ADRIAN1.txt
```
Resultado esperado: el mismo texto.

### 6. Deshacer la práctica

En Windows:

```text
net use \\10.13.67.11 /delete
```
AVISO: estos comandos borran el usuario, su carpeta personal y los archivos compartidos. Restaura smb.conf solo si hiciste la copia del paso 4; si no, borra la sección con nano.

```bash
sudo cp /etc/samba/smb.conf.bak /etc/samba/smb.conf
sudo systemctl restart smbd
sudo smbpasswd -x samba
sudo deluser --remove-home samba
sudo delgroup sistema3
```

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| testparm -s | Validar smb.conf |
| sudo smbstatus | Ver conexiones activas |
| sudo pdbedit -L | Ver usuarios de Samba |
| sudo systemctl status smbd | Estado del servicio |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| Windows rechaza el acceso | Clave guardada o usuario equivocado | net use \\10.13.67.11 /delete y entrar como samba |
| Entra pero no puede escribir | Permisos de la carpeta | Repetir chown y chmod |
| No encuentra el servidor | Servicio apagado o firewall | Revisar smbd y el puerto 445 |

## En caso de reinicio

Si no deshiciste la práctica, el recurso, el usuario y los archivos se conservan, y smbd queda habilitado.

```bash
sudo systemctl status smbd
testparm -s
```
Si no está activo:

```bash
sudo systemctl start smbd
```
Desde Windows vuelve a abrir la ruta del paso 5.
