# Práctica 1: Contenedor NGINX con Docker y volumen persistente

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Publicar con un contenedor NGINX, en el puerto 8888, una página con nombre y matrícula guardada en un volumen persistente.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Servidor | Ubuntu 22.04, 10.13.67.11 |
| Puerto | 8888 en el servidor, 80 en el contenedor |
| Carpeta | /home/website |
| Contenedor | nginx |

## Requisitos

- Permisos de sudo, internet para descargar la imagen y el puerto 8888 libre.

## Pasos

### 1. Instalar

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl status docker
```
Resultado esperado: active (running). Sal con q.

### 2. Página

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
Guarda con Ctrl+O, Enter y Ctrl+X.

### 3. Contenedor

```bash
sudo docker pull nginx:latest
sudo docker run -d --name nginx -p 8888:80 -v /home/website:/usr/share/nginx/html nginx:latest
sudo docker ps -a
curl http://127.0.0.1:8888
```
Resultado esperado: estado Up y el HTML.

### 4. Navegador

```text
http://10.13.67.11:8888
```
Resultado esperado: nombre y matrícula.

### 5. Persistencia

AVISO: rm -f borra el contenedor. La carpeta se conserva.

```bash
sudo docker rm -f nginx
sudo docker run -d --name nginx -p 8888:80 -v /home/website:/usr/share/nginx/html nginx:latest
curl http://127.0.0.1:8888
```
Resultado esperado: la misma página.

### 6. Detener

```bash
sudo docker stop nginx
sudo docker ps -a
```
Resultado esperado: Exited.

### 7. Deshacer la práctica (opcional)

AVISO: borra el contenedor, la imagen y la página.

```bash
sudo docker rm -f nginx
sudo docker rmi nginx:latest
sudo rm /home/website/index.html
sudo rmdir /home/website
```

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo docker ps -a | Ver contenedores |
| sudo docker logs nginx | Ver registros |
| sudo docker images | Ver imágenes |
| sudo docker inspect nginx | Ver volumen y puertos |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| Error 403 | index.html no está en /home/website | Crear el archivo en esa ruta |
| El nombre nginx ya está en uso | Ya existe el contenedor | sudo docker start nginx |
| Puerto ocupado | Otro servicio usa 8888 | sudo ss -tulpn |
| Acentos mal escritos | Falta la codificación | Agregar meta charset utf-8 |

## En caso de reinicio

Docker arranca solo, pero el contenedor no, porque se creó sin política de reinicio. La página y la imagen se conservan.

```bash
sudo systemctl status docker
sudo docker start nginx
sudo docker ps -a
curl http://127.0.0.1:8888
```
Si el contenedor no existe, ejecuta otra vez el comando run del paso 3.
