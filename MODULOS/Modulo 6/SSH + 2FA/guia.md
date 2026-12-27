# Práctica 4: SSH con doble factor (Google Authenticator)

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Exigir en SSH un código temporal de Google Authenticator además de la contraseña, y comprobar que se acepta el acceso correcto y se rechaza el incorrecto.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Servidor | Ubuntu 22.04, 10.13.67.11 |
| Usuario | miguel |
| Puerto | 22 TCP |

## Requisitos

- Acceso sudo y a la consola del servidor.
- Un celular con Google Authenticator.
- Hora correcta en el servidor y en el celular.

AVISO: con esta configuración, un usuario sin 2FA generado no puede entrar por SSH. Deja una sesión abierta hasta terminar las pruebas.

## Pasos

### 1. Instalar y revisar la hora

```bash
sudo apt update
sudo apt install openssh-server libpam-google-authenticator -y
timedatectl
```
Resultado esperado: System clock synchronized: yes.

### 2. Respaldar

```bash
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```
Resultado esperado: sin mensajes.

### 3. Generar la clave (sin sudo)

```bash
google-authenticator
```
| Pregunta | Respuesta |
|---|---|
| Tokens basados en tiempo | y |
| Actualizar el archivo .google_authenticator | y |
| Impedir reutilizar un código | y |
| Ampliar la ventana de tiempo | n |
| Limitar intentos | y |

La clave secreta, el QR y los códigos de emergencia equivalen a una contraseña: no los captures, no los envíes y no subas el archivo .google_authenticator a un repositorio. Guarda los códigos de emergencia fuera del servidor.

```bash
clear
ls -l ~/.google_authenticator
grep '^"' ~/.google_authenticator
```
Resultado esperado: permisos -r-------- y opciones como RATE_LIMIT y DISALLOW_REUSE. El segundo comando muestra solo las opciones, no la clave.

### 4. PAM

```bash
sudo nano /etc/pam.d/sshd
```
Al inicio del archivo:

```text
auth required pam_google_authenticator.so
```
```bash
grep -n google /etc/pam.d/sshd
```
Resultado esperado: la línea, sin # delante.

### 5. SSH

```bash
sudo nano /etc/ssh/sshd_config
```
Ajusta estas líneas, antes de cualquier bloque Match:

```text
ChallengeResponseAuthentication yes
PasswordAuthentication yes
UsePAM yes
KbdInteractiveAuthentication yes
```
ChallengeResponseAuthentication es el nombre antiguo de KbdInteractiveAuthentication. Revisa también /etc/ssh/sshd_config.d/, porque puede tener prioridad.

```bash
sudo sshd -t
sudo sshd -T | grep -Ei "usepam|passwordauth|kbdinteractive"
sudo systemctl restart ssh
```
Resultado esperado: sshd -t sin mensajes y las opciones en yes.

### 6. Probar

```bash
ssh miguel@10.13.67.11
```
Resultado esperado: pide Verification code y Password, y entra. Con un código incorrecto responde Permission denied o corta la conexión.

### 7. Volver atrás (desactiva el 2FA)

```bash
sudo cp /etc/pam.d/sshd.bak /etc/pam.d/sshd
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl restart ssh
```

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo systemctl status ssh | Ver el estado de SSH |
| sudo tail -n 20 /var/log/auth.log | Ver intentos de acceso |
| timedatectl | Ver la hora y la sincronización |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| No pide el código | KbdInteractiveAuthentication en no, o acceso con llave | Revisar sshd -T |
| Rechaza un código correcto | Hora desfasada o código ya usado | Sincronizar la hora y esperar el siguiente |
| Too many authentication failures | Varios intentos fallidos | Reconectar y esperar 30 segundos |
| Clave expuesta | Captura o copia del QR o códigos | Ejecutar google-authenticator de nuevo |

## En caso de reinicio

La configuración y la clave se conservan: no hay que repetir los pasos. Comprueba el servicio y la hora:

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh
timedatectl
sudo sshd -T | grep -Ei "usepam|kbdinteractive"
```
Si no puedes entrar, usa la consola del servidor y ejecuta el paso 7.
