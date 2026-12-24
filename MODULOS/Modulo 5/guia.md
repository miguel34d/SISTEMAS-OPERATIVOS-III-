# Guía: Sincronización de Archivos con rsync, SSH y crontab

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

---

## Objetivo

Sincronizar una carpeta del Nodo 1 hacia el Nodo 2 con `rsync` sobre SSH, acceder sin contraseña con clave pública y automatizar la tarea cada minuto con `cron`.

## Datos usados en la guía

| Dato | Nodo 1 (origen) | Nodo 2 (destino) |
|---|---|---|
| Sistema | Ubuntu Server | Kali Linux |
| Usuario | `miguel` | `miguel1367` |
| IP | la tuya (`hostname -I`) | `10.13.67.13` |
| Carpeta | `/home/miguel/ENVIO` | `/home/miguel1367/Desktop` |

Cambia usuario e IP por los de tu práctica. Usa siempre el **mismo usuario y la misma IP** del Nodo 2 en todos los comandos y en el script.

---

## Parte 1: Preparación (en los dos nodos)

### Paso 1. Instalar OpenSSH y rsync

```bash
sudo apt update
sudo apt install openssh-server openssh-client rsync -y
```

### Paso 2. Habilitar y comprobar SSH

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh
hostname -I
```

SSH debe estar `active (running)` y escuchando en el puerto 22.

---

## Parte 2: Origen y destino

### Paso 3. Nodo 1: crear los 100 archivos

```bash
mkdir ~/ENVIO
cd ~/ENVIO
touch SO{1..100}.txt
ls | wc -l
```

Debe salir `100`.

### Paso 4. Nodo 2: carpeta de destino

```bash
mkdir -p ~/Desktop
```

---

## Parte 3: Primera sincronización

### Paso 5. Nodo 1: enviar los archivos

```bash
rsync -av ~/ENVIO/ miguel1367@10.13.67.13:/home/miguel1367/Desktop/
```

La primera vez pide aceptar la huella (`yes`) y la contraseña del Nodo 2. Importante: la barra final en `ENVIO/` hace que se copie el **contenido** de la carpeta y no la carpeta misma.

### Paso 6. Nodo 2: verificar

```bash
ls ~/Desktop | wc -l
ls ~/Desktop
```

Debe haber 100 archivos (más cualquier archivo que ya existiera en el escritorio).

### Paso 7. Nodo 2: eliminar los archivos

```bash
rm -rf ~/Desktop/*
ls ~/Desktop
```

Cuidado: `rm -rf ~/Desktop/*` borra **todo** el contenido del escritorio, incluso archivos que no son de la práctica. Si Desktop tiene archivos tuyos, bórralos solo por patrón: `rm -f ~/Desktop/SO*.txt`.

---

## Parte 4: Sincronización incremental

### Paso 8. Nodo 1: volver a sincronizar

```bash
rsync -av ~/ENVIO/ miguel1367@10.13.67.13:/home/miguel1367/Desktop/
```

Vuelven los 100 archivos, porque el destino quedó vacío.

### Paso 9. Nodo 1: editar el primero y sincronizar otra vez

```bash
nano ~/ENVIO/SO1.txt
cat ~/ENVIO/SO1.txt
rsync -av ~/ENVIO/ miguel1367@10.13.67.13:/home/miguel1367/Desktop/
```

rsync transfiere **solo `SO1.txt`**: esa es la sincronización incremental, que envía únicamente lo que cambió.

---

## Parte 5: Acceso SSH sin contraseña

### Paso 10. Nodo 1: crear la clave y copiarla

```bash
ssh-keygen
ssh-copy-id miguel1367@10.13.67.13
ssh miguel1367@10.13.67.13 "hostname"
```

- En `ssh-keygen` pulsa ENTER en todas las preguntas (sin frase de contraseña).
- `ssh-copy-id` pide la contraseña por última vez.
- El último comando debe responder `kali` sin pedir contraseña.

Sin este paso, `cron` no puede sincronizar, porque no hay nadie que escriba la contraseña.

---

## Parte 6: Script y cron

### Paso 11. Nodo 1: crear un archivo nuevo

```bash
cd ~/ENVIO
touch SO101.txt
nano SO101.txt
```

### Paso 12. Nodo 1: crear el script

```bash
cd ~
nano sincronizacion.sh
```

Contenido:

```bash
#!/bin/bash
rsync -avz /home/miguel/ENVIO/ miguel1367@10.13.67.13:/home/miguel1367/Desktop/
```

Usa rutas absolutas en el script: `cron` no usa tu carpeta actual ni `~` de la misma forma que tu terminal.

### Paso 13. Dar permisos y probar a mano

```bash
chmod +x ~/sincronizacion.sh
pwd
ls -l ~/sincronizacion.sh
~/sincronizacion.sh
```

Debe verse `-rwxrwxr-x` y rsync debe transferir solo `SO101.txt`, sin pedir contraseña.

### Paso 14. Programar cada minuto

```bash
crontab -e
```

La primera vez elige `nano`. Agrega al final:

```
* * * * * /home/miguel/sincronizacion.sh >> /home/miguel/sync.log 2>&1
```

Guarda con `CTRL+O` → ENTER → `CTRL+X` y comprueba:

```bash
crontab -l
```

Significado de la línea:

| Campo | Valor | Significado |
|---|---|---|
| Minuto | `*` | Cada minuto |
| Hora | `*` | Cada hora |
| Día del mes | `*` | Todos los días |
| Mes | `*` | Todos los meses |
| Día de la semana | `*` | Todos los días de la semana |
| Comando | `/home/miguel/sincronizacion.sh` | Script a ejecutar |
| `>> sync.log 2>&1` | | Guarda la salida y los errores en un log |

### Paso 15. Verificar que cron funciona

```bash
sudo systemctl status cron
tail ~/sync.log
```

`cron` debe estar `active (running)`. El archivo `sync.log` lo crea cron en su primera ejecución, así que espera 1 o 2 minutos. Si `cron` está detenido:

```bash
sudo systemctl enable --now cron
```

Otra comprobación:

```bash
sudo journalctl -u cron -n 20 --no-pager
```

Deben verse líneas `CMD (/home/miguel/sincronizacion.sh ...)` cada minuto.

### Paso 16. Nodo 2: comprobar el resultado

```bash
cat ~/Desktop/SO101.txt
ls ~/Desktop | wc -l
```

Debe mostrar el contenido de `SO101.txt` y 101 archivos.

### Paso 17. Prueba de que cron sincroniza solo

En el Nodo 1:

```bash
touch ~/ENVIO/SO102.txt
```

Espera 1 o 2 minutos y en el Nodo 2:

```bash
ls ~/Desktop | grep SO102
ls ~/Desktop | wc -l
```

Debe aparecer `SO102.txt` y 102 archivos. Como no ejecutaste el script a mano, queda demostrado que lo ejecutó cron.

### Paso 18. Detener la tarea al terminar

```bash
crontab -r
```

Esto elimina todas las tareas del `crontab` de tu usuario. Hazlo **después** de tomar las capturas, para que no siga sincronizando cada minuto.

---

## Comandos útiles

| Acción | Comando |
|---|---|
| Sincronizar mostrando el progreso | `rsync -avz --progress origen/ usuario@ip:/destino/` |
| Simular sin copiar nada | `rsync -avn origen/ usuario@ip:/destino/` |
| Borrar en el destino lo que no existe en el origen | `rsync -av --delete origen/ usuario@ip:/destino/` |
| Ver las tareas de cron | `crontab -l` |
| Editar las tareas de cron | `crontab -e` |
| Ver el log de la sincronización | `tail -f ~/sync.log` |
| Ver la IP de un nodo | `hostname -I` |
| Probar la conexión al puerto SSH | `nc -zv 10.13.67.13 22` |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| `No route to host` en el puerto 22 | El Nodo 1 no llega al Nodo 2 (IP cambiada, máquina apagada o red caída) | Revisar `hostname -I` en el Nodo 2, `ping` desde el Nodo 1 y que SSH esté activo; repetir con la IP correcta |
| `Permission denied, please try again` | Contraseña mal escrita | Reintentar; si persiste, revisar el usuario del Nodo 2 |
| El destino tiene 101 archivos en vez de 100 | Ya había otro archivo en `Desktop` | Normal; los archivos de la práctica son los `SO*.txt` |
| rsync no transfiere nada | El destino ya está al día | Es lo esperado; solo se envían los cambios |
| `cron` no crea `sync.log` | Aún no pasó un minuto o el servicio está detenido | Esperar y revisar `sudo systemctl status cron` |
| `cron` ejecuta pero falla | Rutas relativas, falta clave SSH o el script sin permisos | Usar rutas absolutas, repetir el Paso 10 y el `chmod +x` |
| Pide contraseña en cada rsync | No se instaló la clave pública | Repetir `ssh-copy-id` y comprobar con `ssh usuario@ip "hostname"` |
| `zsh: sure you want to delete...` en Kali | Confirmación de zsh al borrar muchos archivos | Responder `y` |
