# Práctica 1: Servidor NFS y montaje automático

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completada-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Compartir por NFS una carpeta de Ubuntu con 100 archivos, escribir en ella desde Kali y montarla automáticamente al arrancar.

## Topología

![Topología](topologia.png)

| Equipo | IP | Usuario | Función |
|---|---|---|---|
| nodo2 (Ubuntu) | 10.13.67.11 | miguel (uid 1000) | Servidor NFS, carpeta /home/miguel/OS3 |
| Kali | 10.13.67.10 | miguel1367 (uid 1000) | Cliente NFS, carpeta CARPETA_DESTINO |

## Parte 1: Servidor

### 1. Instalar el servidor NFS

```bash
sudo apt install nfs-kernel-server -y
```
![01_instalacion_servidor](capturas/01_instalacion_servidor.png)

Se pidió instalar nfs-kernel-server.  
Ya estaba instalado en su versión más reciente.

### 2. Crear la carpeta y los archivos

```bash
mkdir /home/miguel/OS3
cd /home/miguel/OS3
ls
touch ADRIAN{1..100}.txt
ls | wc -l
id
```
![02_crear_archivos](capturas/02_crear_archivos.png)

Se creó OS3 y después los archivos ADRIAN1 a ADRIAN100.  
El primer ls no devuelve nada: la carpeta estaba vacía.

![03_conteo_e_id](capturas/03_conteo_e_id.png)

Se contaron los archivos y se revisó el usuario.  
Hay 100 archivos y el uid de miguel es 1000.

### 3. Exportar la carpeta

```bash
sudo nano /etc/exports
```
```text
/home/miguel/OS3 10.13.67.0/24(rw,sync,no_subtree_check)
```
![04_exports](capturas/04_exports.png)

Se agregó la carpeta para la red del laboratorio.  
El acceso es de lectura y escritura para 10.13.67.0/24.

```bash
sudo exportfs -ra
sudo exportfs -v
sudo systemctl restart nfs-kernel-server
```
![05_exportfs](capturas/05_exportfs.png)

Se aplicaron y listaron las exportaciones.  
OS3 aparece exportada con rw y root_squash.

![06_reinicio_servicio](capturas/06_reinicio_servicio.png)

Se reinició el servicio NFS.  
El comando terminó sin errores.

## Parte 2: Cliente

### 4. Instalar el cliente

```bash
sudo apt install nfs-common -y
id
```
![07_instalacion_cliente](capturas/07_instalacion_cliente.png)

Se pidió instalar nfs-common.  
Ya estaba instalado.

![08_id_kali](capturas/08_id_kali.png)

Se revisó el usuario de Kali.  
El uid es 1000, igual que en el servidor.

### 5. Montar el recurso

```bash
mkdir /home/miguel1367/CARPETA_DESTINO
sudo mount 10.13.67.11:/home/miguel/OS3 /home/miguel1367/CARPETA_DESTINO
ls /home/miguel1367/CARPETA_DESTINO
```
![09_montaje](capturas/09_montaje.png)

Se creó la carpeta de destino y se montó el recurso.  
El montaje no devolvió errores.

![10_archivos_montados](capturas/10_archivos_montados.png)

Se listó la carpeta montada.  
Se ven los archivos ADRIAN del servidor.

### 6. Escribir desde Kali

```bash
nano /home/miguel1367/CARPETA_DESTINO/ADRIAN99.txt
```
![11_editar](capturas/11_editar.png)

Se escribió una línea en ADRIAN99.txt.  
La captura se tomó antes de guardar (asterisco en el título).

### 7. Verificar en el servidor

```bash
cat /home/miguel/OS3/ADRIAN99.txt
```
![12_verificar_servidor](capturas/12_verificar_servidor.png)

Se leyó el archivo en Ubuntu.  
Contiene el texto escrito desde Kali.

## Parte 3: Montaje automático

### 8. Configurar fstab

```bash
sudo nano /etc/fstab
```
```text
10.13.67.11:/home/miguel/OS3  /home/miguel1367/CARPETA_DESTINO  nfs  defaults,_netdev,nofail  0  0
```
![13_fstab](capturas/13_fstab.png)

Se agregó la línea del montaje con _netdev y nofail.  
La captura se tomó antes de guardar; el paso 9 demuestra que se guardó.

### 9. Probar sin reiniciar

```bash
cd ~
sudo umount /home/miguel1367/CARPETA_DESTINO
sudo systemctl daemon-reload
sudo mount -a
df -h
```
![14_probar_fstab](capturas/14_probar_fstab.png)

Se desmontó la carpeta y se ejecutó mount -a.  
No aparecen errores.

![15_df_antes](capturas/15_df_antes.png)

Se revisaron los montajes.  
La carpeta NFS volvió a montarse desde fstab.

### 10. Reiniciar y comprobar

```bash
sudo reboot
```
![16_reinicio_kali](capturas/16_reinicio_kali.png)

Se reinició la Kali.  
La imagen muestra la pantalla de arranque.

```bash
df -h
cat /home/miguel1367/CARPETA_DESTINO/ADRIAN99.txt
```
![17_df_despues](capturas/17_df_despues.png)

Se revisaron los montajes tras el arranque.  
El recurso está montado en CARPETA_DESTINO.

![18_cat_despues](capturas/18_cat_despues.png)

Se leyó ADRIAN99.txt desde Kali.  
El texto se conserva y es accesible tras el reinicio.

## Problemas encontrados

No hubo errores durante la ejecución. Se ajustó el enunciado: red 10.13.67.0/24, usuarios miguel y miguel1367, opciones _netdev y nofail en fstab, y prueba con mount -a antes de reiniciar.

## Conclusión

Kali leyó y escribió en la carpeta compartida por Ubuntu, y el montaje se recuperó solo después del reinicio. La escritura funcionó porque ambos usuarios tienen uid 1000. NFS con sec=sys no cifra ni autentica usuarios, así que conviene usarlo solo en redes de confianza.

## Estructura de la entrega

```text
practica1-nfs/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
