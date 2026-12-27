# Práctica 4: SSH con doble factor (Google Authenticator)

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-2FA%20funcionando%2C%20clave%20por%20regenerar-yellow?style=flat-square&labelColor=gray)

## Objetivo

Exigir en SSH un código temporal de Google Authenticator además de la contraseña, y comprobar que se acepta el acceso correcto y se rechaza el incorrecto.

## Topología

![Topología](topologia.png)

| Equipo | Dirección o usuario | Función |
|---|---|---|
| nodo2 (Ubuntu 22.04) | 10.13.67.11, TCP 22, usuario miguel | Servidor SSH con 2FA |
| PC con Windows | Cliente SSH | Pruebas de acceso |
| Celular | Google Authenticator | Genera los códigos |

## Parte 1: Instalación

### 1. Instalar el módulo

```bash
sudo apt update
sudo apt install openssh-server libpam-google-authenticator -y
```
![01_instalacion](capturas/01_instalacion.png)

Se ejecutó la instalación de los dos paquetes.  
Ambos ya estaban en su versión más reciente.

### 2. Respaldar la configuración

```bash
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```
![02_respaldo](capturas/02_respaldo.png)

Se copiaron los dos archivos antes de editarlos.  
Las copias .bak permiten volver atrás.

## Parte 2: Configuración del 2FA

### 3. Generar la clave

```bash
google-authenticator
```
| Pregunta | Respuesta |
|---|---|
| Tokens basados en tiempo | y |
| Actualizar el archivo .google_authenticator | y |
| Impedir reutilizar un código | y |
| Ampliar la ventana de tiempo | y |
| Limitar intentos | y |

Sin captura: la pantalla muestra la clave secreta, el QR y los códigos de emergencia.

Nota: la ventana de tiempo se amplió, lo que acepta más códigos de los necesarios. Lo recomendado es responder n. La respuesta sobre el límite de intentos no quedó visible en una captura publicable.

```bash
ls -l ~/.google_authenticator
```
![03_archivo_2fa](capturas/03_archivo_2fa.png)

Se revisó el archivo creado.  
Solo el usuario miguel puede leerlo.

### 4. Activar el módulo en PAM

```bash
sudo nano /etc/pam.d/sshd
```
```text
auth required pam_google_authenticator.so
```
```bash
grep -n google /etc/pam.d/sshd
```
![04_pam](capturas/04_pam.png)

Se agregó el módulo al inicio del archivo.  
La línea quedó activa en la posición 2.

### 5. Configurar SSH

```bash
sudo nano /etc/ssh/sshd_config
```
```text
ChallengeResponseAuthentication yes
PasswordAuthentication yes
UsePAM yes
KbdInteractiveAuthentication yes
```
```bash
sudo sshd -t
sudo sshd -T | grep -Ei "usepam|passwordauth|kbdinteractive"
sudo systemctl restart ssh
```
![05_sshd](capturas/05_sshd.png)

Se validó la configuración y se reinició SSH.  
PAM, contraseña y autenticación interactiva están en yes.

## Parte 3: Pruebas

### 6. Acceso correcto

```bash
ssh miguel@10.13.67.11
```
![06_acceso_correcto](capturas/06_acceso_correcto.png)

Se entró desde Windows con código y contraseña.  
El servidor pidió ambos y abrió la sesión.

### 7. Acceso rechazado

Se usa un código incorrecto.

```bash
ssh miguel@10.13.67.11
```
![07_acceso_rechazado](capturas/07_acceso_rechazado.png)

Se intentó entrar varias veces con un código incorrecto.  
El servidor negó el acceso y cortó la conexión.

Nota: lo que se escribe no aparece en pantalla. Tras tres intentos, el cliente pasó a pedir solo la contraseña y también fue rechazado.

## Problemas encontrados

### Problema encontrado: la clave quedó expuesta

Durante la práctica se compartieron capturas con la clave secreta, el QR y los códigos de emergencia. No se incluyen en esta entrega.

Solución: regenerar la clave con google-authenticator y reemplazar la entrada del celular. Queda pendiente por decisión del autor, ya que es una máquina de laboratorio sin servicios publicados.

## Conclusión

SSH quedó exigiendo código temporal y contraseña. El acceso correcto funcionó y el incorrecto fue rechazado. Queda pendiente regenerar la clave y reducir la ventana de tiempo. No se probó el acceso con llaves SSH, que no pasa por este código.

## Estructura de la entrega

```text
practica4-2fa/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
