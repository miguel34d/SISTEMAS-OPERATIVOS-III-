# Práctica 2: Servicios de Red y Correo (Postfix, relay de Gmail, BIND y msmtp)

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=flat-square&labelColor=gray)

---

## Objetivo

Configurar el envío de correo desde Ubuntu Server de dos formas y comprobar la entrega del correo de la práctica (asunto `MambruSeFueALaGuerra`, cuerpo con nombre y matrícula):

1. **Método 1 (básico, sin zona DNS):** Postfix con `mailutils`, usando Gmail como relay.
2. **Método 2 (con dominio):** zona DNS `miguel.lan` en BIND, Postfix con el nombre `correo.miguel.lan` y envío con el cliente `msmtp`.

## Topología

![Topología](topologia.png)

| Elemento | Método 1 | Método 2 |
|---|---|---|
| Servidor | Ubuntu Server (`miguel`) | Ubuntu Server (`miguel`), IP `10.13.67.11` |
| DNS | No se usa zona propia | BIND9, zona `miguel.lan` |
| Servidor de correo | Postfix (`miguel.localdomain`) | Postfix (`correo.miguel.lan`, puerto 25) |
| Cliente | Comando `mail` (mailutils) | `msmtp` |
| Salida a Internet | `smtp.gmail.com:587` (TLS + SASL) | `smtp.gmail.com:587` (TLS + SASL) |

---

# Método 1: Relay con Gmail (sin zona DNS)

### 1. Instalar Postfix y mailutils

```bash
sudo apt update
sudo apt install postfix mailutils -y
```

En la pantalla azul del instalador se elige **Internet Site** y, como nombre de correo del sistema, la IP o el hostname del servidor.

![Instalación de postfix y mailutils](capturas/m1_01_instalacion.png)

Se instalan Postfix, mailutils y sus dependencias (15 paquetes nuevos).
Mailutils aporta el comando `mail`, con el que se enviará el correo desde la terminal.

![Fin de la instalación](capturas/m1_02_instalacion_fin.png)

La instalación termina sin errores y sin servicios pendientes de reinicio.
Con esto Postfix queda listo para configurarse.

### 2. Configurar Postfix para usar Gmail como relay

```bash
sudo nano /etc/postfix/main.cf
```

Se elimina el `relayhost =` vacío que trae por defecto (para que no quede doble) y se agregan al final:

```
relayhost = [smtp.gmail.com]:587
smtp_use_tls = yes
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
```

![main.cf con el relay](capturas/m1_03_main_cf.png)

El archivo muestra `relayhost` una sola vez, apuntando a Gmail por el puerto 587.
Las demás líneas activan TLS y la autenticación SASL con el archivo de credenciales.

### 3. Archivo de autenticación (contraseña de aplicación)

```bash
sudo nano /etc/postfix/sasl_passwd
```

```
[smtp.gmail.com]:587  TU_CORREO@gmail.com:CONTRASEÑA_DE_APLICACION
```

Este archivo contiene la contraseña de aplicación de Google, por eso no se muestra en la evidencia.
Se escribe una sola línea: correo, dos puntos y la contraseña de 16 caracteres sin espacios.

### 4. Proteger el archivo, crear el hash y reiniciar

```bash
sudo chmod 600 /etc/postfix/sasl_passwd
sudo postmap /etc/postfix/sasl_passwd
ls -l /etc/postfix/sasl_passwd*
sudo systemctl restart postfix
sudo systemctl status postfix
```

![Permisos, hash y estado de Postfix](capturas/m1_04_sasl_hash_status.png)

Los archivos `sasl_passwd` y `sasl_passwd.db` quedan con permisos `-rw-------`, solo legibles por root.
El servicio aparece `enabled` y `active (exited)`, que es el estado normal de Postfix bajo systemd.

### 5. Enviar el correo de la práctica

```bash
echo -e "Mi nombre es Miguel Ramírez Meli\nMi matrícula es 2025-1367" | mail -s "MambruSeFueALaGuerra" miguelramirezmeli21@gmail.com
mailq
```

![Envío y cola de correo](capturas/m1_05_envio_mailq.png)

El correo se genera con el asunto obligatorio y el cuerpo con nombre y matrícula.
`mailq` muestra el mensaje en la cola de Postfix mientras se entrega a Gmail.

### 6. Verificar la recepción

![Correo recibido, remitente miguel](capturas/m1_06_correo_remitente_miguel.png)

El correo llega a la bandeja con el asunto y el cuerpo correctos.
Como se ejecutó con el usuario normal, Gmail lo muestra con remitente **miguel**.

### 7. Enviar con remitente root

Para que el remitente sea `root`, el mismo comando se ejecuta con `sudo`:

```bash
echo -e "Mi nombre es Miguel Ramírez Meli\nMi matrícula es 2025-1367" | sudo mail -s "MambruSeFueALaGuerra" miguelramirezmeli21@gmail.com
```

![Correo recibido, remitente root](capturas/m1_07_correo_remitente_root.png)

Al enviarlo con `sudo`, Postfix usa el usuario `root` como remitente.
En Gmail el mensaje se muestra ahora como enviado por **root**, que es lo que pedía la práctica.

---

# Método 2: Dominio miguel.lan (BIND + Postfix + msmtp)

## Parte A: DNS con BIND

### 1. Instalar BIND

```bash
sudo apt update
sudo apt install bind9 bind9utils dnsutils -y
```

![Instalación de BIND](capturas/m2_01_instalacion_bind.png)

BIND9, sus utilidades y `dnsutils` ya estaban en su versión más reciente.
`dnsutils` incluye `nslookup`, que se usará para validar la zona.

### 2. Declarar la zona y crear su archivo

```bash
sudo nano /etc/bind/named.conf.local
```

```
zone "miguel.lan" {
    type master;
    file "/etc/bind/db.miguel.lan";
};
```

```bash
sudo cp /etc/bind/db.local /etc/bind/db.miguel.lan
sudo nano /etc/bind/db.miguel.lan
```

![Archivo de zona db.miguel.lan](capturas/m2_02_zona_db.png)

La zona define el registro `SOA`, el servidor de nombres (`NS`) y el servidor de correo (`MX`) como `correo.miguel.lan`.
Los registros `A` de `ns` y `correo` apuntan a la IP del servidor, `10.13.67.11`.

### 3. Validar la zona y arrancar BIND

```bash
sudo named-checkconf
sudo named-checkzone miguel.lan /etc/bind/db.miguel.lan
sudo systemctl restart bind9
sudo systemctl enable bind9
sudo systemctl status bind9
```

![Validación de la zona y estado de BIND](capturas/m2_03_checkzone_bind_status.png)

`named-checkzone` carga la zona (`serial 2`) y responde `OK`.
En Ubuntu `bind9` es un alias de `named.service`: por eso `enable bind9` avisa del alias, pero el estado muestra `enabled` y `active (running)`.

### 4. Configurar el servidor para usar su propio DNS

```bash
sudo nano /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
```

![resolved.conf](capturas/m2_04_resolved_conf.png)

Se define `DNS=127.0.0.1` y `Domains=miguel.lan` bajo la sección `[Resolve]`.
Así las consultas del servidor pasan por BIND y el dominio `miguel.lan` se añade como búsqueda.

### 5. Verificar la resolución

```bash
cat /etc/bind/db.miguel.lan
nslookup correo.miguel.lan
```

![Consulta nslookup](capturas/m2_05_nslookup.png)

`nslookup correo.miguel.lan` devuelve `10.13.67.11`, la IP definida en la zona.
La respuesta llega por el resolver local `127.0.0.53`, que consulta a BIND.

## Parte B: Postfix con el dominio

### 6. Configurar nombres y relay en Postfix

```bash
sudo nano /etc/postfix/main.cf
```

```
myhostname = correo.miguel.lan
mydomain = miguel.lan
myorigin = $mydomain
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 10.13.67.11/32
```

Las líneas del relay a Gmail se mantienen una sola vez, igual que en el método 1.

![main.cf del método 2](capturas/m2_06_main_cf.png)

Postfix toma el nombre `correo.miguel.lan` y el dominio `miguel.lan`, y conserva el relay hacia Gmail.
En esta captura `mynetworks` todavía tenía el valor `10.13.67.11/24`; se corrige más abajo en la sección de problemas.

### 7. Validar y reiniciar Postfix

```bash
sudo postfix check
sudo systemctl restart postfix
sudo systemctl status postfix
sudo ss -tlnp | grep :25
```

![Postfix en el puerto 25](capturas/m2_07_postfix_puerto25.png)

Postfix queda activo y escuchando en el puerto 25 en IPv4 e IPv6 (proceso `master`).
`postfix check` mostró un aviso de `resolv.conf`, que se resuelve en la sección de problemas.

## Parte C: Cliente msmtp

### 8. Instalar msmtp

```bash
sudo apt install msmtp -y
ls -la /home/miguel/
```

![Instalación de msmtp](capturas/m2_08_instalar_msmtp.png)

msmtp ya estaba instalado en su versión más reciente (1.8.16-1).
El listado de `/home/miguel/` confirma el directorio donde se creará la configuración del cliente.

### 9. Configurar msmtp

```bash
nano /home/miguel/.msmtprc
chmod 600 /home/miguel/.msmtprc
ls -la /home/miguel/.msmtprc
```

Contenido de `.msmtprc`:

```
defaults
logfile /home/miguel/.msmtp.log

account postfix
host correo.miguel.lan
port 25
from miguel@miguel.lan
auth off
tls off

account default : postfix
```

![Configuración de msmtp y permisos](capturas/m2_10_msmtprc_chmod.png)

El cliente envía al servidor `correo.miguel.lan` por el puerto 25, sin autenticación ni TLS porque es un enlace local.
El archivo queda con permisos `-rw-------` (600), como exige msmtp.

### 10. Crear el correo de prueba

```bash
cd /home/miguel
nano enviarcorreo.txt
```

![Contenido de enviarcorreo.txt](capturas/m2_09_enviarcorreo_txt.png)

El archivo contiene las cabeceras `From`, `To` y `Subject`, una línea en blanco y el cuerpo con nombre y matrícula.
El asunto es el obligatorio de la práctica y el destinatario es la cuenta del profesor.

### 11. Primer envío: error 451

```bash
msmtp os3conadrian@gmail.com < enviarcorreo.txt
```

![Error 451](capturas/m2_11_error_451.png)

msmtp llegó a Postfix, pero este rechazó el destinatario con `451 4.3.0 Temporary lookup failure`.
El error viene de Postfix y no del DNS, como se comprueba en la siguiente sección.

## Problema encontrado y solución

El log de Postfix indicó el origen del rechazo:

```
warning: mynetworks: non-null host address bits in "10.13.67.11/24", perhaps you should use "10.13.67.0/24" instead
NOQUEUE: reject: RCPT from unknown[10.13.67.11]: 451 4.3.0 ... Temporary lookup failure
```

La red permitida estaba mal escrita: `10.13.67.11/24` mezcla una IP de host con una máscara de red.
Postfix no reconocía al cliente como red local y rechazaba el correo.

**Solución:** se cambió `mynetworks` a `10.13.67.11/32` (solo el propio servidor).
Además, se sincronizó la copia de `resolv.conf` que usa Postfix en su entorno aislado, para eliminar el aviso de `postfix check`:

```bash
sudo cp /etc/resolv.conf /var/spool/postfix/etc/resolv.conf
sudo postfix check
sudo systemctl restart postfix
```

![postfix check sin avisos](capturas/m2_12_postfix_check_limpio.png)

`postfix check` ya no muestra ningún aviso y el servicio se reinicia sin errores.
La copia de `resolv.conf` y la configuración de red quedaron consistentes.

![mynetworks corregido](capturas/m2_13_mynetworks.png)

`postconf mynetworks` muestra ahora `10.13.67.11/32`, un valor válido.
Con esto Postfix reconoce al cliente local y acepta el correo de msmtp.

## Verificación del envío

```bash
msmtp os3conadrian@gmail.com < enviarcorreo.txt
cat /home/miguel/.msmtp.log
mailq
sudo journalctl -t postfix/smtp -n 10 --no-pager
```

![Log de msmtp](capturas/m2_16_msmtp_log.png)

Las dos primeras líneas son los intentos fallidos (`451`, `EX_UNAVAILABLE`) y la tercera es el envío corregido a `os3conadrian@gmail.com`.
Ese envío termina con `250 2.0.0 Ok: queued` y `exitcode=EX_OK`; las siguientes líneas son pruebas posteriores a cuentas propias.

![Log de Postfix con status=sent](capturas/m2_17_journal_sent.png)

Postfix registra la entrega a `os3conadrian@gmail.com` con `relay=smtp.gmail.com:587` y `status=sent (250 2.0.0 OK)`.
Los mensajes `Network is unreachable` hacia IPv6 son inofensivos: Postfix reintenta por IPv4 y entrega.

![Cola vacía y .msmtprc](capturas/m2_14_mailq_msmtprc.png)

`mailq` responde `Mail queue is empty`: no quedó ningún mensaje pendiente.
El `cat` confirma el contenido de `.msmtprc` usado por el cliente.

![Archivos del directorio personal](capturas/m2_15_ls_home.png)

Se ven `enviarcorreo.txt`, el log `.msmtp.log` y `.msmtprc` con permisos `-rw-------`.
Los tres archivos corresponden a los pasos del cliente msmtp.

### Correo recibido

![Correo recibido por el profesor](capturas/m2_18_correo_recibido.png)

El correo `MambruSeFueALaGuerra` está en la bandeja de `os3conadrian` con el nombre y la matrícula en el cuerpo.
Gmail muestra como remitente la cuenta autenticada en el relay, no `miguel@miguel.lan`: es el comportamiento normal de Gmail.

---

## Conclusión

Se enviaron los correos de la práctica con dos métodos: relay directo a Gmail con `mailutils` y un esquema con dominio propio (`miguel.lan`) donde BIND resuelve `correo.miguel.lan`, Postfix actúa como servidor y msmtp como cliente.
Durante el método 2 se resolvió un error `451` causado por una red mal definida en `mynetworks`, lo que muestra la importancia de leer los logs de Postfix.

## Estructura de la entrega

```
readme.md
guia.md
topologia.png
capturas/
```
