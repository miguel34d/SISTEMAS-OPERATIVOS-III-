# Práctica 1: Contenedor NGINX con Docker y volumen persistente

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completada-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Publicar con un contenedor NGINX, en el puerto 8888, una página con nombre y matrícula guardada en un volumen persistente.

## Topología

![Topología](topologia.png)

| Equipo | Dirección y puerto | Función |
|---|---|---|
| dc01 (Ubuntu 22.04) | 10.13.67.11:8888 | Docker y contenedor nginx |
| Contenedor nginx | puerto 80 | Sirve la página |
| PC con navegador | Cliente HTTP | Consulta la página |
| Volumen | /home/website en /usr/share/nginx/html | Guarda la página |

## Parte 1: Preparación

### 1. Instalar Docker

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl status docker
```
![01_instalacion](capturas/01_instalacion.png)

Se pidió instalar docker.io.  
Ya estaba instalado, versión 29.1.3.

![02_servicio](capturas/02_servicio.png)

Se revisó el servicio Docker.  
Está active (running) y habilitado.

### 2. Crear la página

```bash
sudo mkdir -p /home/website
sudo nano /home/website/index.html
```
```text
<html>
<head><meta charset="utf-8"></head>
<body>
<h1>Nombre: Miguel Ramírez Meli</h1>
<h1>Matrícula: 2025-1367</h1>
</body>
</html>
```
![03_pagina](capturas/03_pagina.png)

Se creó la carpeta y se abrió index.html.  
El contenido se comprueba en el navegador en el paso 5.

## Parte 2: Contenedor

### 3. Descargar la imagen

```bash
sudo docker pull nginx:latest
```
![04_pull](capturas/04_pull.png)

Se descargó NGINX desde Docker Hub.  
Las capas se completaron y la imagen quedó disponible.

### 4. Crear el contenedor

```bash
sudo docker run -d --name nginx -p 8888:80 -v /home/website:/usr/share/nginx/html nginx:latest
sudo docker ps -a
```
![05_crear](capturas/05_crear.png)

Se creó el contenedor con puerto y volumen.  
Docker devolvió su identificador.

![06_en_ejecucion](capturas/06_en_ejecucion.png)

Se listaron los contenedores.  
nginx está Up con el puerto 8888 hacia 80.

## Parte 3: Pruebas

### 5. Abrir la página

```text
http://10.13.67.11:8888
```
![07_navegador](capturas/07_navegador.png)

Se abrió la página desde el navegador.  
Muestra el nombre y la matrícula.

### 6. Comprobar la persistencia

```bash
sudo docker rm -f nginx
sudo docker run -d --name nginx -p 8888:80 -v /home/website:/usr/share/nginx/html nginx:latest
```
![08_recrear](capturas/08_recrear.png)

Se eliminó el contenedor y se creó otro.  
El identificador nuevo es distinto.

![09_persistencia](capturas/09_persistencia.png)

Se volvió a abrir la página.  
El contenido se conservó en el volumen.

### 7. Detener el contenedor

```bash
sudo docker stop nginx
sudo docker ps -a
```
![10_detener](capturas/10_detener.png)

Se detuvo el contenedor.  
Aparece Exited (0).

## Problemas encontrados

No hubo errores durante la ejecución. Se ajustó el enunciado: index.html se crea dentro de /home/website, se prueba desde otro equipo por la IP del servidor, el contenedor se detiene al final y se agregó la prueba de persistencia.

## Conclusión

NGINX sirvió la página en el puerto 8888 y el contenido sobrevivió al borrado del contenedor porque está guardado en el servidor. El contenedor quedó detenido.

## Estructura de la entrega

```text
practica1-docker/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
