# Guía: Servicios de Correo con Postfix, relay de Gmail, BIND y msmtp

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

---

## Objetivo

Enviar un correo desde Ubuntu Server con dos métodos:

1. **Método 1:** Postfix con `mailutils` y Gmail como relay (sin zona DNS).
2. **Método 2:** zona DNS `miguel.lan` con BIND, Postfix y el cliente `msmtp`.

Datos del correo de la práctica:

- **Asunto:** `MambruSeFueALaGuerra`
- **Cuerpo:** nombre y matrícula

## Requisitos

- Ubuntu Server con `sudo` e Internet.
- Una cuenta de Gmail con verificación en 2 pasos y una **contraseña de aplicación** (ver el apartado siguiente).
- Para el método 2, la IP del servidor (`hostname -I`). En esta guía se usa `10.13.67.11`; cámbiala por la tuya.

## Contraseña de aplicación de Google

1. Entra a `https://myaccount.google.com/apppasswords` con la cuenta del relay (requiere tener activada la verificación en 2 pasos).
2. Escribe un nombre, por ejemplo `Postfix SO3`, y pulsa **Crear**.
3. Copia el código de 16 caracteres (solo se muestra una vez) y úsalo **sin espacios**.

Notas:

- Si cambias la contraseña de tu cuenta de Google, la contraseña de aplicación se revoca y hay que crear otra.
- No muestres el código en capturas ni lo subas a un repositorio.

---

# Método 1: Relay con Gmail (sin zona DNS)

### Paso 1. Instalar Postfix y mailutils

```bash
sudo apt update
sudo apt install postfix mailutils -y
```

En la pantalla azul elige **Internet Site** y, como *System mail name*, la IP o el hostname del servidor.

### Paso 2. Configurar el relay

```bash
sudo nano /etc/postfix/main.cf
```

1. Busca con `CTRL+W` la línea `relayhost =` (vacía) y **bórrala**, para que no quede doble.
2. Si tu profesor lo pide, cambia `127.0.0.1` por la IP del equipo en `inet_interfaces`.
3. Al final del archivo agrega:

```
relayhost = [smtp.gmail.com]:587
smtp_use_tls = yes
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
```

4. Guarda con `CTRL+O` → ENTER → `CTRL+X`.

Comprueba que `relayhost` aparece una sola vez:

```bash
grep relayhost /etc/postfix/main.cf
```

### Paso 3. Archivo de autenticación

```bash
sudo nano /etc/postfix/sasl_passwd
```

Una sola línea. Atención a los dos puntos entre el correo y el código, y a que el código va sin espacios:

```
[smtp.gmail.com]:587  TU_CORREO@gmail.com:CONTRASEÑA_DE_APLICACION
```

### Paso 4. Proteger el archivo y crear el hash

```bash
sudo chmod 600 /etc/postfix/sasl_passwd
sudo postmap /etc/postfix/sasl_passwd
ls -l /etc/postfix/sasl_passwd*
```

Debe aparecer también `sasl_passwd.db`.

### Paso 5. Reiniciar y habilitar

```bash
sudo systemctl restart postfix
sudo systemctl enable postfix
sudo systemctl status postfix
```

### Paso 6. Enviar el correo

```bash
echo -e "Mi nombre es Miguel Ramírez Meli\nMi matrícula es 2025-1367" | mail -s "MambruSeFueALaGuerra" miguelramirezmeli21@gmail.com
```

Para que el remitente aparezca como **root**, ejecútalo con `sudo`:

```bash
echo -e "Mi nombre es Miguel Ramírez Meli\nMi matrícula es 2025-1367" | sudo mail -s "MambruSeFueALaGuerra" miguelramirezmeli21@gmail.com
```

### Paso 7. Verificar

```bash
mailq
sudo journalctl -u postfix -n 20 --no-pager
```

Esperado: `Mail queue is empty` y, en el log, `status=sent (250 2.0.0 OK)` con `relay=smtp.gmail.com`.

---

# Método 2: Dominio miguel.lan (BIND + Postfix + msmtp)

## Parte A: DNS con BIND

### Paso 1. Instalar BIND

```bash
sudo apt update
sudo apt install bind9 bind9utils dnsutils -y
```

### Paso 2. Declarar la zona

```bash
sudo nano /etc/bind/named.conf.local
```

Al final agrega:

```
zone "miguel.lan" {
    type master;
    file "/etc/bind/db.miguel.lan";
};
```

### Paso 3. Crear el archivo de zona

```bash
sudo cp /etc/bind/db.local /etc/bind/db.miguel.lan
sudo nano /etc/bind/db.miguel.lan
```

Borra el contenido y deja:

```
$TTL    604800
@       IN      SOA     miguel.lan. root.miguel.lan. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns.miguel.lan.
@       IN      MX      10 correo.miguel.lan.
ns      IN      A       10.13.67.11
correo  IN      A       10.13.67.11
```

### Paso 4. Validar y arrancar

```bash
sudo named-checkconf
sudo named-checkzone miguel.lan /etc/bind/db.miguel.lan
sudo systemctl restart bind9
sudo systemctl enable bind9
sudo systemctl status bind9
```

`named-checkzone` debe terminar con `OK`.
En Ubuntu `bind9` es un alias de `named.service`: si `enable bind9` muestra un aviso de alias, no es un error, el servicio queda `enabled`.

### Paso 5. Usar el DNS propio

```bash
sudo nano /etc/systemd/resolved.conf
```

Bajo `[Resolve]`, sin `#` al inicio:

```
DNS=127.0.0.1
Domains=miguel.lan
```

```bash
sudo systemctl restart systemd-resolved
```

### Paso 6. Verificar el DNS

```bash
cat /etc/bind/db.miguel.lan
nslookup correo.miguel.lan
```

Debe responder `Address: 10.13.67.11`.

## Parte B: Postfix con el dominio

### Paso 7. Configurar nombres

Postfix ya debe estar instalado con el relay a Gmail (método 1).

```bash
sudo nano /etc/postfix/main.cf
```

Ajusta o agrega:

```
myhostname = correo.miguel.lan
mydomain = miguel.lan
myorigin = $mydomain
```

Y en `mynetworks` agrega al final la IP del servidor **con máscara /32**:

```
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 10.13.67.11/32
```

Importante: no uses `10.13.67.11/24`. Esa combinación (IP de host con máscara de red) es inválida; para permitir toda la red se escribe `10.13.67.0/24`.

### Paso 8. Aplicar y verificar

```bash
sudo cp /etc/resolv.conf /var/spool/postfix/etc/resolv.conf
sudo postfix check
sudo systemctl restart postfix
sudo systemctl status postfix
sudo ss -tlnp | grep :25
```

`postfix check` no debe mostrar avisos, y Postfix debe escuchar en el puerto 25.

## Parte C: Cliente msmtp

### Paso 9. Instalar

```bash
sudo apt install msmtp -y
ls -la /home/miguel/
```

### Paso 10. Configurar

Sin `sudo`, para que el archivo quede a nombre de `miguel` (msmtp rechaza archivos de otro dueño o con permisos abiertos):

```bash
nano /home/miguel/.msmtprc
```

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

```bash
chmod 600 /home/miguel/.msmtprc
ls -la /home/miguel/.msmtprc
```

Debe verse `-rw-------` y dueño `miguel`.

### Paso 11. Crear el correo de prueba

```bash
cd /home/miguel
nano enviarcorreo.txt
```

```
From: miguel@miguel.lan
To: os3conadrian@gmail.com
Subject: MambruSeFueALaGuerra

Mi nombre es Miguel Ramírez Meli
Mi matrícula es 2025-1367
```

Deja una línea en blanco entre `Subject` y el cuerpo.

### Paso 12. Enviar

```bash
msmtp os3conadrian@gmail.com < enviarcorreo.txt
```

Si no muestra ningún mensaje, Postfix aceptó el correo.

### Paso 13. Verificar

```bash
cat /home/miguel/.msmtp.log
mailq
sudo journalctl -t postfix/smtp -n 10 --no-pager
```

Esperado:

- En el log de msmtp: `smtpstatus=250` y `exitcode=EX_OK`.
- `mailq`: `Mail queue is empty`.
- En Postfix: `status=sent (250 2.0.0 OK)` con `relay=smtp.gmail.com`.

---

## Comandos útiles

| Acción | Comando |
|---|---|
| Ver la configuración efectiva de Postfix | `postconf -n` |
| Ver un parámetro | `postconf mynetworks` |
| Validar Postfix | `sudo postfix check` |
| Ver la cola de correo | `mailq` |
| Vaciar la cola | `sudo postsuper -d ALL` |
| Log de Postfix | `sudo tail -n 30 /var/log/mail.log` |
| Validar BIND | `sudo named-checkconf` |
| Validar la zona | `sudo named-checkzone miguel.lan /etc/bind/db.miguel.lan` |
| Log de msmtp | `cat /home/miguel/.msmtp.log` |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| `535 Authentication failed` | Contraseña de aplicación mal copiada, con espacios, o cuenta distinta | Revisar `sasl_passwd` (formato `correo:codigo`), repetir `postmap` y reiniciar Postfix |
| Línea de `sasl_passwd` con `.` en vez de `:` | Error al escribir entre el correo y el código | Corregir y repetir `postmap` |
| `relayhost` aparece dos veces | No se borró el `relayhost =` vacío | Dejar una sola línea con el relay |
| msmtp: `451 4.3.0 Temporary lookup failure` | `mynetworks` inválido (`10.13.67.11/24`) | Usar `10.13.67.11/32` o `10.13.67.0/24` y reiniciar Postfix |
| `postfix check`: `resolv.conf differ` | La copia de Postfix quedó vieja tras cambiar el DNS | `sudo cp /etc/resolv.conf /var/spool/postfix/etc/resolv.conf` |
| msmtp: `connection refused` | Postfix no escucha en el 25 | Revisar `inet_interfaces = all` y `ss -tlnp \| grep :25` |
| msmtp rechaza `.msmtprc` | Dueño o permisos incorrectos | Crearlo sin `sudo` y aplicar `chmod 600` |
| `nslookup correo.miguel.lan` no resuelve | BIND detenido o `resolved.conf` sin `DNS=127.0.0.1` | Revisar `systemctl status bind9` y repetir el paso 5 |
| `Network is unreachable` hacia IPv6 en el log | El servidor no tiene salida IPv6 | Inofensivo: Postfix entrega por IPv4. Opcional: `inet_protocols = ipv4` |
| El remitente en Gmail no es `miguel@miguel.lan` | Gmail sustituye el remitente por la cuenta del relay | Comportamiento normal |
