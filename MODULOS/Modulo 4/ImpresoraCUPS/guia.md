# Guía: Servidor de Impresión con CUPS y cups-pdf

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

---

## Objetivo

Instalar un servidor de impresión con CUPS y la impresora virtual cups-pdf en Ubuntu Server, compartirla en la red y conectarla desde un cliente Windows.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| IP del servidor | `10.13.67.11` (la tuya se obtiene con `hostname -I`) |
| Nombre de la impresora | `so3printer` |
| Puerto de CUPS | `631/tcp` |
| Enlace de la impresora | `http://10.13.67.11:631/printers/so3printer` |

Usa el mismo nombre (`so3printer`) en el servidor y en Windows, y la IP real de tu servidor en todas las URL.

---

# Parte 1: Servidor (Ubuntu)

### Paso 1. Instalar CUPS y cups-pdf

```bash
sudo apt update
sudo apt install cups -y
sudo apt install cups-pdf -y
sudo systemctl status cups
```

El servicio debe estar `active (running)`.

Si `apt` muestra `Waiting for cache lock ... (unattended-upgr)`, las actualizaciones automáticas están usando `dpkg`. Espera sin cancelar con `CTRL+C`, o lanza la instalación en segundo plano:

```bash
sudo nohup apt -o DPkg::Lock::Timeout=1800 install cups cups-pdf -y > /tmp/cups-install.log 2>&1 &
tail -f /tmp/cups-install.log
```

### Paso 2. Acceso remoto y compartir impresoras

```bash
sudo cupsctl --remote-admin --remote-any --share-printers
sudo usermod -aG lpadmin miguel
```

Comprueba que quedó activo:

```bash
cupsctl
```

Debe incluir `_remote_any=1` y `_share_printers=1`.

### Paso 3. Firewall

```bash
sudo ufw status
sudo ufw allow 631/tcp
```

Si `ufw` está `inactive`, el puerto ya está abierto.

### Paso 4. IP del servidor y puerto

```bash
hostname -I
sudo ss -tlnp | grep 631
```

Debe aparecer `cupsd` escuchando en `0.0.0.0:631`.

### Paso 5. Crear la impresora desde el navegador

Abre `http://10.13.67.11:631` (cambia la IP por la tuya).

1. **Administración** → **Añadir impresora** (te pide usuario y contraseña de `miguel`).
2. Selecciona **CUPS-PDF (Virtual PDF Printer)** → Siguiente.
3. Nombre: `so3printer`. Descripción y ubicación: `home` (o la que prefieras). Marca **Compartir esta impresora** → Siguiente.
4. Marca: **Generic** → Siguiente.
5. Modelo: **Generic CUPS-PDF Printer** → **Añadir impresora**.
6. No cambies las opciones predeterminadas y guarda.
7. Copia el enlace de la impresora: `http://10.13.67.11:631/printers/so3printer`.

### Paso 6. Probar en el servidor

```bash
lpstat -p -d
echo "Prueba SO3 - Miguel Ramírez Meli" | lp -d so3printer
ls -la ~/PDF
lpstat -W completed -o
```

Debe aparecer un `.pdf` en `~/PDF` y el trabajo `so3printer-1` como completado.

Dónde se guarda el PDF según quién imprime:

- Usuario local de Ubuntu (`miguel`): `~/PDF`.
- Usuario remoto (por ejemplo, de Windows): `/var/spool/cups-pdf/ANONYMOUS/` o una carpeta con su nombre de usuario.

```bash
sudo ls -R /var/spool/cups-pdf/
```

---

# Parte 2: Cliente Windows

### Paso 7. Comprobar la conectividad

En PowerShell:

```powershell
Test-NetConnection 10.13.67.11 -Port 631
```

Debe decir `TcpTestSucceeded : True`. (El `ping` solo prueba la red; imprimir usa el puerto 631.)

### Paso 8. Cola de impresión

1. `Win + R` → `services.msc` → ENTER.
2. Busca **Cola de impresión (Print Spooler)**.
3. Si está detenido: clic derecho → **Iniciar**. Si está en ejecución: clic derecho → **Reiniciar**.
4. Doble clic → **Tipo de inicio: Automático** → Aplicar → Aceptar.

### Paso 9. Agregar la impresora de red

1. **Panel de control** → **Dispositivos e impresoras** → **Agregar una impresora**.
2. No elijas la impresora que Windows descubre sola (`home @ miguel`): puede fallar con "Eso no funcionó".
3. Pulsa **La impresora que quiero no está en la lista**.
4. Marca **Seleccionar una impresora compartida por nombre** y escribe:

```
http://10.13.67.11:631/printers/so3printer
```

5. Si pide driver: fabricante **Microsoft** → **Microsoft PS Class Driver**. Si no aparece, **Generic** → **Generic / Text Only**.
6. Siguiente hasta **Finalizar**.

Si Windows rechaza el enlace, activa **Cliente de impresión de Internet** en *Panel de control → Programas → Activar o desactivar las características de Windows → Servicios de impresión y documentos*, reinicia la **Cola de impresión** y repite.

Para evitar la búsqueda automática, el asistente clásico se abre con `Win + R`:

```
rundll32 printui.dll,PrintUIEntry /il
```

### Paso 10. Probar la impresión

1. Abre el Bloc de notas o Word con un texto con tu nombre.
2. Imprime con `so3printer`.
3. En el servidor:

```bash
sudo ls -R /var/spool/cups-pdf/
```

---

## Comandos útiles

| Acción | Comando |
|---|---|
| Estado de CUPS | `sudo systemctl status cups` |
| Reiniciar CUPS | `sudo systemctl restart cups` |
| Listar impresoras | `lpstat -p -d` |
| Todo el estado | `lpstat -t` |
| Trabajos completados | `lpstat -W completed -o` |
| Cancelar todos los trabajos | `cancel -a so3printer` |
| Log de errores | `sudo tail -n 30 /var/log/cups/error_log` |
| PDFs de usuarios remotos | `sudo ls -R /var/spool/cups-pdf/` |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| `Waiting for cache lock` al instalar | Actualizaciones automáticas usando `dpkg` | Esperar o instalar en segundo plano con `DPkg::Lock::Timeout`; no forzar el bloqueo |
| La web de CUPS pide usuario y no entra | El usuario no está en `lpadmin` | `sudo usermod -aG lpadmin miguel` y volver a iniciar sesión |
| No abre `http://IP:631` desde otro equipo | CUPS solo en local o puerto cerrado | `sudo cupsctl --remote-admin --remote-any --share-printers` y `sudo ufw allow 631/tcp` |
| El PDF no está en `ANONYMOUS` | El trabajo lo envió un usuario local | Buscarlo en `~/PDF` |
| El PDF de Windows no está en `~/PDF` | Windows usa otro usuario, que no existe en Ubuntu | Revisar `/var/spool/cups-pdf/ANONYMOUS/` o la carpeta con su nombre |
| Windows: "Eso no funcionó" con `home @ miguel` | Falla la instalación automática del controlador | Agregarla por nombre con la URL (Paso 9) |
| `ping` responde pero no imprime | El ping no usa el puerto 631 | Probar `Test-NetConnection IP -Port 631` |
| PowerShell: "requiere elevación" | Ventana sin permisos de administrador | Abrir PowerShell con clic derecho → Ejecutar como administrador |
