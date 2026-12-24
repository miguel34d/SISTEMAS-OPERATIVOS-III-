# Sincronización de Archivos con rsync, SSH y crontab

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=flat-square&labelColor=gray)

---

## Objetivo

Sincronizar una carpeta entre dos nodos Linux con `rsync` sobre SSH, configurar el acceso sin contraseña con clave pública y automatizar la sincronización cada minuto con `cron`.

## Topología

![Topología](topologia.png)

| Elemento | Nodo 1 | Nodo 2 |
|---|---|---|
| Sistema | Ubuntu Server (`miguel`) | Kali Linux (`kali`) |
| Usuario | `miguel` | `miguel1367` |
| IP | No capturada | `10.13.67.13` |
| Carpeta | `~/ENVIO` (origen) | `~/Desktop` (destino) |

---

## Parte 1: Preparación en los dos nodos

### 1. Instalar OpenSSH y rsync

```bash
sudo apt install openssh-server openssh-client rsync -y
```

![Nodo 1: instalación](capturas/r_01_instalacion_nodo1.png)

En el Nodo 1 (Ubuntu), OpenSSH (servidor y cliente) y rsync ya estaban en su versión más reciente.
Estos tres paquetes son los que permiten conectarse por SSH y sincronizar archivos.

![Nodo 2: instalación](capturas/r_04_instalacion_nodo2.png)

En el Nodo 2 (Kali) ocurre lo mismo: OpenSSH y rsync están instalados y actualizados.
El resto de paquetes que menciona el mensaje son de Python y no afectan a la práctica.

### 2. Habilitar y comprobar el servicio SSH

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

![Nodo 1: habilitar SSH](capturas/r_02_ssh_enable_nodo1.png)

El servicio SSH se habilita y se inicia a la vez con `enable --now` en el Nodo 1.
Así el servicio queda arrancando automáticamente con el sistema.

![Nodo 1: estado de SSH](capturas/r_03_ssh_status_nodo1.png)

SSH aparece `enabled` y `active (running)`, escuchando en el puerto 22 en IPv4 e IPv6.
El log muestra además una conexión aceptada por contraseña, lo que confirma que el servidor responde.

![Nodo 2: habilitar SSH](capturas/r_05_ssh_enable_nodo2.png)

Se ejecuta el mismo comando en Kali para habilitar e iniciar el servicio SSH.
El Nodo 2 debe tener SSH activo para recibir las conexiones de rsync.

![Nodo 2: estado de SSH](capturas/r_06_ssh_status_nodo2.png)

En Kali, SSH también está `enabled` y `active (running)`, escuchando en el puerto 22.
Con SSH activo en ambos nodos, ya se pueden conectar entre sí.

---

## Parte 2: Preparar origen y destino

### 3. Crear los 100 archivos en el Nodo 1

```bash
mkdir ~/ENVIO
cd ~/ENVIO
touch SO{1..100}.txt
ls | wc -l
```

![Creación de archivos](capturas/r_07_crear_archivos.png)

La expansión `SO{1..100}.txt` crea los archivos `SO1.txt` a `SO100.txt` de una sola vez.
`ls | wc -l` confirma que la carpeta contiene exactamente 100 archivos.

### 4. Crear la carpeta de destino en el Nodo 2

```bash
mkdir -p ~/Desktop
```

![Carpeta Desktop en Kali](capturas/r_08_desktop_nodo2.png)

Se asegura que exista `~/Desktop` en Kali, que será el destino de la sincronización.
La opción `-p` evita error si la carpeta ya existe.

---

## Parte 3: Primera sincronización con rsync

### 5. Enviar los archivos al Nodo 2

```bash
rsync -av ~/ENVIO/ miguel1367@10.13.67.13:/home/miguel1367/Desktop/
```

![Primer rsync: huella y contraseña](capturas/r_09_primer_rsync_inicio.png)

La primera conexión pide aceptar la huella del Nodo 2 (`yes`) y la contraseña del usuario `miguel1367`.
A continuación rsync construye la lista de archivos y empieza a enviarlos.

![Primer rsync: resultado](capturas/r_10_primer_rsync_fin.png)

La lista termina en `SO99.txt` y rsync resume lo enviado: `sent 5.753 bytes`.
`total size is 0` es normal, porque los archivos creados con `touch` están vacíos.

### 6. Verificar en el Nodo 2

```bash
ls ~/Desktop | wc -l
ls ~/Desktop
```

![Conteo en Kali](capturas/r_11_nodo2_conteo_101.png)

El destino contiene 101 archivos: los 100 sincronizados más un archivo que ya existía en el escritorio de Kali (`academy-regular.ovpn`).
Eso explica el 101 en lugar del 100 esperado.

![Lista en Kali](capturas/r_12_nodo2_lista.png)

En el listado aparecen `SO1.txt` a `SO100.txt` junto con el archivo preexistente.
Los archivos del Nodo 1 llegaron completos al Nodo 2.

### 7. Eliminar los archivos del Nodo 2

```bash
rm -rf ~/Desktop/*
ls ~/Desktop
```

![Borrado en Kali](capturas/r_13_nodo2_borrado.png)

Se borra todo el contenido de `~/Desktop` en Kali (zsh pide confirmación al eliminar más de 100 archivos) y el `ls` posterior sale vacío.
Con el destino limpio se puede comprobar que una nueva sincronización lo restaura.

---

## Parte 4: Sincronización incremental

### 8. Sincronizar sin cambios

```bash
rsync -av ~/ENVIO/ miguel1367@10.13.67.13:/home/miguel1367/Desktop/
```

![rsync sin cambios](capturas/r_14_rsync_sin_cambios.png)

Con el destino ya al día, rsync no lista ningún archivo: solo intercambia la lista y termina (`sent 1.846 bytes`).
Esto muestra que rsync transfiere únicamente las diferencias.

### 9. Editar un archivo y sincronizar

```bash
nano ~/ENVIO/SO1.txt
cat ENVIO/SO1.txt
rsync -av ~/ENVIO/ miguel1367@10.13.67.13:/home/miguel1367/Desktop/
```

![Sincronización incremental de SO1.txt](capturas/r_15_edicion_so1_incremental.png)

Después de editar `SO1.txt` (contenido de 18 bytes), rsync transfiere **solo ese archivo** (`total size is 18`).
Los otros 99 archivos no cambiaron y no se vuelven a enviar.
Al inicio aparece un `Permission denied, please try again.`, que fue una contraseña mal escrita; en el segundo intento la conexión se acepta.

### 10. Borrar el destino y restaurar

```bash
rm -rf ~/Desktop/*
ls ~/Desktop | wc -l
```

![Conteo y borrado](capturas/r_16_nodo2_conteo_borrado.png)

Antes de borrar, Kali tenía exactamente 100 archivos; zsh pide confirmación y se eliminan todos.
El `ls` final no muestra nada.

![Destino vacío](capturas/r_17_nodo2_vacio.png)

`ls ~/Desktop | wc -l` devuelve `0`: el destino quedó vacío y listo para recibir de nuevo los archivos.

---

## Problema encontrado: No route to host

Al intentar restaurar, el Nodo 1 no pudo llegar al Nodo 2:

![Error No route to host](capturas/r_18_error_no_route.png)

`ssh: connect to host 10.13.67.13 port 22: No route to host` indica un problema de conectividad entre los nodos, no de rsync ni de la contraseña.
Cuando el Nodo 2 volvió a responder, se repitió el mismo comando.

![rsync restaurado](capturas/r_19_rsync_restaurado.png)

Esta vez rsync envía de nuevo todos los archivos (`sent 5.786 bytes`, `total size is 18`).
El 18 corresponde al contenido que se agregó a `SO1.txt`.

![Kali con 100 archivos](capturas/r_20_nodo2_100.png)

`ls ~/Desktop | wc -l` devuelve `100`: los archivos se restauraron completos.

---

## Parte 5: Acceso SSH sin contraseña

### 11. Generar la clave y copiarla al Nodo 2

```bash
ssh-keygen
ssh-copy-id miguel1367@10.13.67.13
ssh miguel1367@10.13.67.13 "hostname"
```

![ssh-keygen](capturas/r_21_ssh_keygen.png)

`ssh-keygen` genera el par de claves RSA de 3072 bits en `~/.ssh/id_rsa` e `id_rsa.pub`, sin frase de contraseña.
La clave pública es la que se instalará en el Nodo 2.

![ssh-copy-id](capturas/r_22_ssh_copy_id.png)

`ssh-copy-id` pide la contraseña por última vez e instala la clave pública en el Nodo 2 (`Number of key(s) added: 1`).
A partir de ahora, el Nodo 2 reconoce al Nodo 1 por su clave.

![SSH sin contraseña](capturas/r_23_ssh_sin_password.png)

El comando `hostname` se ejecuta en el Nodo 2 y responde `kali` sin pedir contraseña.
Esto es indispensable para que cron pueda sincronizar sin intervención.

---

## Parte 6: Script y tarea programada

### 12. Crear un archivo nuevo

```bash
cd ~/ENVIO
touch SO101.txt
nano SO101.txt
```

![Contenido de SO101.txt](capturas/r_24_so101_contenido.png)

Se crea `SO101.txt` y se le escribe un texto en nano.
Este será el archivo que se sincronice con el script.

### 13. Crear y ejecutar el script de sincronización

```bash
nano ~/sincronizacion.sh
chmod +x ~/sincronizacion.sh
pwd
ls -l ~/sincronizacion.sh
~/sincronizacion.sh
```

Contenido de `sincronizacion.sh`:

```bash
#!/bin/bash
rsync -avz /home/miguel/ENVIO/ miguel1367@10.13.67.13:/home/miguel1367/Desktop/
```

![Script y ejecución](capturas/r_25_script_ejecucion.png)

El script queda con permisos de ejecución (`-rwxrwxr-x`) en `/home/miguel`.
Al ejecutarlo no pide contraseña y transfiere solo `SO101.txt` (`total size is 26`).

### 14. Programar la tarea cada minuto

```bash
crontab -e
```

Línea agregada:

```
* * * * * /home/miguel/sincronizacion.sh >> /home/miguel/sync.log 2>&1
```

```bash
crontab -l
```

![crontab](capturas/r_26_crontab.png)

`crontab -l` muestra la tarea al final del archivo: los cinco asteriscos significan "cada minuto".
La salida del script (y sus errores) se guarda en `/home/miguel/sync.log`.

### 15. Verificar en el Nodo 2

```bash
cat ~/Desktop/SO101.txt
ls ~/Desktop | wc -l
```

![SO101.txt en Kali](capturas/r_27_nodo2_so101.png)

El archivo `SO101.txt` está en Kali con el mismo contenido escrito en el Nodo 1.
El destino suma 101 archivos: `SO1.txt` a `SO100.txt` y `SO101.txt`.

---

## Nota sobre la verificación de cron

Esta evidencia muestra la tarea programada (`crontab -l`) y la llegada de `SO101.txt` al Nodo 2, pero no incluye el contenido de `sync.log` ni una prueba de que cron hiciera una ejecución por sí mismo.
Para comprobarlo, la guía incluye los pasos con `systemctl status cron`, `tail ~/sync.log` y la prueba con un archivo nuevo (`SO102.txt`).

## Conclusión

Se sincronizó una carpeta entre dos nodos con rsync, comprobando que solo se transfieren las diferencias, y se configuró el acceso SSH por clave para eliminar la contraseña.
Con ello se dejó programado un script que repite la sincronización cada minuto con cron.

## Estructura de la entrega

```
readme.md
guia.md
topologia.png
capturas/
```
