# Práctica 3: Servidor de Impresión (CUPS + PDF)

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Servidor%20OK%20%7C%20Cliente%20Windows%20pendiente-yellow?style=flat-square&labelColor=gray)

---

## Objetivo

Instalar un servidor de impresión con CUPS y la impresora virtual cups-pdf en Ubuntu Server, compartirla en la red y comprobar que genera archivos PDF.

## Alcance de esta entrega

- **Servidor:** completado. CUPS instalado, impresora `so3printer` creada y compartida, prueba de impresión con PDF generado.
- **Cliente Windows:** Windows alcanza el puerto 631 y descubre la impresora compartida, pero no logró instalarla (error "Eso no funcionó"). Esta parte queda documentada como pendiente en la última sección.

## Topología

![Topología](topologia.png)

| Elemento | Valor |
|---|---|
| Servidor | Ubuntu Server (`miguel`), IP `10.13.67.11` |
| Servicio | CUPS 2.4.1, puerto `631/tcp` |
| Impresora | `so3printer` (CUPS-PDF, compartida) |
| Cliente | Windows, IP `10.13.67.1` (adaptador VMnet8) |

---

## Parte 1: Instalación en el servidor

### 1. Instalar CUPS y cups-pdf

```bash
sudo apt update
sudo apt install cups -y
sudo apt install cups-pdf -y
```

![Instalación de CUPS y cups-pdf](capturas/p3_01_instalacion.png)

Se instalaron CUPS y el controlador `printer-driver-cups-pdf`, y se actualizaron los archivos PPD de `cups-pdf`.
La instalación termina sin errores y sin servicios pendientes de reiniciar.

### 2. Acceso remoto y compartición de impresoras

```bash
sudo cupsctl --remote-admin --remote-any --share-printers
sudo usermod -aG lpadmin miguel
```

El primer comando permite administrar CUPS y usar las impresoras desde la red.
El segundo agrega al usuario `miguel` al grupo `lpadmin`, necesario para administrar impresoras desde la interfaz web.

### 3. Firewall, IP del servidor y puerto 631

```bash
sudo ufw allow 631/tcp
hostname -I
sudo ss -tlnp | grep 631
```

![Firewall, IP y puerto 631](capturas/p3_02_ufw_ip_puerto631.png)

La regla del firewall queda actualizada para IPv4 e IPv6, y `hostname -I` muestra la IP del servidor: `10.13.67.11`.
`cupsd` escucha en `0.0.0.0:631` y en `[::]:631`, es decir, acepta conexiones desde la red.

---

## Parte 2: Crear la impresora desde la interfaz web

### 4. Entrar a la interfaz de CUPS

Se abre `http://10.13.67.11:631` en el navegador.

![Interfaz web de CUPS](capturas/p3_03_web_cups.png)

La página de inicio muestra CUPS 2.4.1 con sus secciones para usuarios, administradores y desarrolladores.
Que cargue desde el navegador confirma que el servicio es accesible por IP y puerto.

### 5. Añadir la impresora: elegir CUPS-PDF

En **Administración** → **Añadir impresora** se selecciona la impresora local **CUPS-PDF (Virtual PDF Printer)**.

![Selección de CUPS-PDF](capturas/p3_04_anadir_cups_pdf.png)

CUPS-PDF aparece como impresora local gracias al paquete `cups-pdf` instalado antes.
Es una impresora virtual: en vez de imprimir en papel, genera un archivo PDF.

### 6. Nombre, ubicación y compartir

![Nombre y compartición](capturas/p3_05_nombre_compartir.png)

Se define el nombre `so3printer`, la descripción y ubicación `home`, y se marca **Compartir esta impresora**.
La conexión indicada es `cups-pdf:/`, el backend de la impresora virtual.

### 7. Marca y modelo

![Marca Generic](capturas/p3_06_marca_generic.png)

Se elige la marca **Generic** y, en el siguiente paso, el modelo **Generic CUPS-PDF Printer**, sin cambiar opciones.
Estos datos se confirman más abajo en la página de la impresora (campo *Controlador*).

### 8. Impresora añadida

![Impresora añadida](capturas/p3_07_impresora_anadida.png)

CUPS confirma que la impresora `so3printer` se ha añadido con éxito.
A partir de aquí queda disponible para imprimir y para compartirse en la red.

### 9. Estado de la impresora

![Página de so3printer](capturas/p3_08_so3printer_compartida.png)

La impresora aparece como **inactiva, aceptando trabajos, compartida**, con el controlador *Generic CUPS-PDF Printer* y la conexión `cups-pdf:/`.
El enlace de la impresora para los clientes es `http://10.13.67.11:631/printers/so3printer`.

---

## Parte 3: Prueba de impresión en el servidor

### 10. Enviar un trabajo de prueba

```bash
echo "Prueba SO3 - Miguel Ramírez Meli" | lp -d so3printer
sudo ls -R /var/spool/cups-pdf/
```

![Prueba con lp](capturas/p3_09_prueba_lp.png)

El trabajo se acepta con el identificador `so3printer-1`.
La carpeta `ANONYMOUS` está vacía porque el trabajo lo envió un usuario local (`miguel`), cuyo PDF se guarda en su directorio personal.

### 11. Verificar el PDF generado

```bash
ls -la ~/PDF
lpstat -W completed -o
```

![PDF generado](capturas/p3_10_pdf_generado.png)

Se generó el archivo `stdin___el_PDF.pdf` (7906 bytes) en `~/PDF`.
`lpstat` lista el trabajo `so3printer-1` del usuario `miguel` como completado.

### 12. Trabajo completado en la interfaz web

![Trabajo completado](capturas/p3_11_trabajo_completado.png)

La página de `so3printer` muestra el trabajo `so3printer-1` en la lista de trabajos completados, con 1 página.
La impresora vuelve al estado inactiva, aceptando trabajos y compartida.

---

## Parte 4: Cliente Windows (pendiente)

### 13. Conectividad desde Windows

```powershell
Test-NetConnection 10.13.67.11 -Port 631
```

![Test-NetConnection](capturas/p3_12_test_netconnection.png)

`TcpTestSucceeded : True` confirma que Windows llega al puerto 631 del servidor.
El tráfico sale por el adaptador VMware VMnet8 (`10.13.67.1`), lo que descarta problemas de red o de firewall.

### 14. Windows descubre la impresora compartida

![Windows descubre la impresora](capturas/p3_13_windows_descubre.png)

El asistente "Agregar un dispositivo" detecta la impresora compartida como `home @ miguel` (por el campo *Descripción*).
Esto demuestra que la compartición del servidor funciona y es visible en la red.

### 15. La instalación en Windows falla

![Error al instalar en Windows](capturas/p3_14_windows_error.png)

Windows queda en "Conectando" y termina con el mensaje "Eso no funcionó" al instalar la impresora descubierta.
La causa probable está en el cliente Windows (instalación del controlador de la impresora IPP), no en el servidor, que ya imprime correctamente.

**Pasos previstos para completar esta parte** (se detallan en `guia.md`):

1. Verificar que el servicio **Cola de impresión (Print Spooler)** esté en ejecución y en inicio automático.
2. Agregar la impresora como compartida por nombre con `http://10.13.67.11:631/printers/so3printer`.
3. Imprimir un documento y comprobar el PDF en `/var/spool/cups-pdf/` (los trabajos remotos suelen quedar en `ANONYMOUS`).

---

## Problema encontrado durante la instalación

Al instalar `cups` y `cups-pdf`, `apt` mostró `Waiting for cache lock ... held by process (unattended-upgr)`.
Es normal: las actualizaciones automáticas de Ubuntu mantienen bloqueado `dpkg` mientras terminan. La solución fue lanzar la instalación en segundo plano y esperar, sin forzar el bloqueo:

```bash
sudo nohup apt -o DPkg::Lock::Timeout=1800 install cups cups-pdf -y > /tmp/cups-install.log 2>&1 &
tail -f /tmp/cups-install.log
```

## Conclusión

El servidor de impresión quedó operativo: CUPS escucha en el puerto 631, `so3printer` está compartida y la prueba de impresión generó un PDF.
Windows alcanza el servidor y descubre la impresora, pero la instalación del cliente queda pendiente.

## Estructura de la entrega

```
readme.md
guia.md
topologia.png
capturas/
```
