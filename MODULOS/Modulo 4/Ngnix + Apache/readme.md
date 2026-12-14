# Práctica 1: Apache con Hosts Virtuales y NGINX en Ubuntu Server

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=flat-square&labelColor=gray)

---

## Objetivo

Instalar y configurar Apache con dos hosts virtuales y un sitio en NGINX sobre Ubuntu Server, cada uno en un puerto distinto, y comprobar su funcionamiento con `curl` y con el navegador.

## Topología

![Topología](topologia.png)

| Sitio | Servidor | Dominio | Puerto | Carpeta |
|---|---|---|---|---|
| holamundo | Apache | holamundo.com | 80 | /var/www/holamundo |
| data | Apache | data.com | 8080 | /var/www/data |
| sitio | NGINX | localhost | 8081 | /var/www/sitio |

Servidor: Ubuntu Server (`miguel`), IP `10.13.67.35`.

---

## Parte 1: Apache y host virtual holamundo

Antes de empezar se instaló Apache con `sudo apt update && sudo apt install apache2 -y` y se verificó con `sudo systemctl status apache2`.

### 1. Directorio y página del sitio

```bash
sudo mkdir -p /var/www/holamundo
sudo nano /var/www/holamundo/index.html
cd /etc/apache2/sites-available
```

![Directorio holamundo](capturas/01_directorio_holamundo.png)

Se crea la carpeta que contendrá el sitio y se edita su `index.html`.
Después se entra a `sites-available`, donde viven los archivos de configuración de los hosts virtuales.

### 2. Archivo de configuración del host virtual

```bash
sudo cp 000-default.conf holamundo.conf
sudo nano holamundo.conf
```

Directivas modificadas: `DocumentRoot /var/www/holamundo`, `ServerName holamundo.com` y `ServerAlias www.holamundo.com`.

![Configuración holamundo.conf](capturas/02_conf_holamundo.png)

El archivo apunta al `DocumentRoot` correcto y define el nombre con el que Apache identifica este sitio.
`ServerAlias` permite que también responda al nombre `www.holamundo.com`.

### 3. Deshabilitar el sitio por defecto

```bash
sudo a2dissite 000-default.conf
```

![Sitio por defecto deshabilitado](capturas/03_default_deshabilitado.png)

Se intenta deshabilitar el sitio `000-default`, y Apache informa que ya estaba deshabilitado.
Así solo queda activo el host virtual propio y el servidor no responde con la página de bienvenida.

### 4. Validar la configuración y recargar

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![configtest y reload](capturas/04_configtest_reload.png)

`configtest` responde `Syntax OK`, por lo que la configuración no tiene errores.
El aviso `AH00558` solo indica que falta definir un `ServerName` global y no afecta el funcionamiento.

### 5. Comprobar sitio activo y resolución de nombre local

```bash
ls /etc/apache2/sites-enabled/
echo "127.0.0.1 holamundo.com www.holamundo.com" | sudo tee -a /etc/hosts
curl http://holamundo.com
```

![sites-enabled, hosts y curl](capturas/05_sites_enabled_curl_holamundo.png)

`sites-enabled` muestra únicamente `holamundo.conf`, lo que confirma que es el único sitio activo.
Con la entrada en `/etc/hosts` el nombre `holamundo.com` resuelve localmente y `curl` devuelve la página del sitio.

### 6. Verificación desde el navegador

![Navegador holamundo](capturas/06_navegador_holamundo.png)

Al abrir `http://10.13.67.35` desde el navegador se muestra la página "Apache Activo" con el nombre del estudiante.
Esto demuestra que el servidor es accesible desde otro equipo de la red.

---

## Parte 2: Segundo host virtual (data) en el puerto 8080

### 7. Directorio y página del sitio data

```bash
sudo mkdir -p /var/www/data
sudo nano /var/www/data/index.html
cat /var/www/data/index.html
```

![Index de data](capturas/07_index_data.png)

Se crea la carpeta del segundo sitio y su página `index.html`.
El comando `cat` confirma que el contenido quedó guardado correctamente.

### 8. Configuración del host virtual data

```bash
cd /etc/apache2/sites-available
sudo cp holamundo.conf data.conf
sudo nano data.conf
```

Directivas modificadas: `<VirtualHost *:8080>`, `DocumentRoot /var/www/data`, `ServerName data.com` y `ServerAlias www.data.com`.

![Configuración data.conf](capturas/08_conf_data_8080.png)

Este host virtual escucha en el puerto 8080 y sirve el contenido de `/var/www/data`.
Usar un puerto distinto permite que los dos sitios de Apache convivan sin mezclarse.

### 9. Activar el sitio y registrar el dominio

```bash
sudo a2ensite data.conf
echo "127.0.0.1 data.com www.data.com" | sudo tee -a /etc/hosts
ls /etc/apache2/sites-enabled/
```

![sites-enabled con ambos sitios](capturas/09_sites_enabled_ambos.png)

`sites-enabled` ahora lista `data.conf` y `holamundo.conf`, es decir, los dos hosts virtuales están habilitados.
Cada uno atiende su propio dominio y su propio directorio.

### 10. Habilitar el puerto 8080 en Apache

```bash
sudo nano /etc/apache2/ports.conf
```

Se agrega `Listen 8080` debajo de `Listen 80`.

![ports.conf](capturas/10_ports_conf.png)

Apache solo atiende los puertos declarados con `Listen`, por eso se añade el 8080 junto al 80.
Sin esta línea el host virtual de `data.conf` no recibiría conexiones.

### 11. Validar y reiniciar Apache

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

![configtest y restart](capturas/11_configtest_restart.png)

La validación termina con `Syntax OK` y el servicio se reinicia sin errores.
Se usa `restart` (no `reload`) porque se agregó un puerto nuevo de escucha.

### 12. Verificar los puertos de Apache

```bash
sudo ss -tlnp | grep apache2
```

![ss apache2](capturas/12_ss_apache.png)

Apache aparece escuchando en `*:80` y `*:8080`.
Esto confirma que el servidor ya atiende los dos hosts virtuales.

### 13. Verificación desde el navegador

![Navegador data 8080](capturas/13_navegador_data_8080.png)

Al abrir `http://10.13.67.35:8080` se muestra la página "Sitio Data" con el dominio `data.com` y el nombre del estudiante.
Queda demostrado que el segundo host virtual responde en su propio puerto.

---

## Parte 3: NGINX en el puerto 8081

Se instaló con `sudo apt install nginx -y`.

### 14. Carpeta, página y archivo de configuración

```bash
sudo mkdir -p /var/www/sitio
sudo chown -R $USER:$USER /var/www/sitio
echo "Hola desde NGINX - Miguel Ramírez Meli" > /var/www/sitio/index.html
sudo nano /etc/nginx/sites-available/sitio
```

Contenido de `sitio`:

```nginx
server {
    listen 8081;
    root /var/www/sitio;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

![Carpeta y configuración NGINX](capturas/14_nginx_directorio_conf.png)

Se crea la carpeta del sitio, se le asigna el propietario al usuario actual y se escribe una página simple.
Luego se edita el archivo de configuración con el bloque `server` que escucha en el puerto 8081.

### 15. Activar el sitio y probar la configuración

```bash
sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/sitio /etc/nginx/sites-enabled/
sudo nginx -t
```

![nginx -t](capturas/15_nginx_test.png)

Se elimina el sitio `default` de NGINX (usa el puerto 80, que ya ocupa Apache) y se enlaza el nuevo sitio.
`nginx -t` responde `syntax is ok` y `test is successful`.

### 16. Iniciar y habilitar el servicio

```bash
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

![Estado de NGINX](capturas/16_nginx_status.png)

El servicio queda `enabled` (arranca con el sistema) y en estado `active (running)`.
Se observan el proceso maestro y el proceso trabajador de NGINX.

### 17. Verificar puertos y probar el sitio

```bash
sudo ss -tlnp | grep -E "apache2|nginx"
curl http://localhost:8081
```

![Puertos y curl a NGINX](capturas/17_ss_curl_nginx.png)

El servidor escucha en tres puertos: 80 y 8080 (Apache) y 8081 (NGINX).
`curl` devuelve `Hola desde NGINX - Miguel Ramírez Meli`, lo que confirma que NGINX sirve su sitio.

---

## Conclusión

Se configuró un servidor Ubuntu con dos servidores web conviviendo: Apache con dos hosts virtuales (puertos 80 y 8080) y NGINX en el puerto 8081.
Los tres sitios responden de forma independiente, lo que demuestra cómo separar servicios por puerto y por nombre de dominio.

## Estructura de la entrega

```
readme.md
guia.md
topologia.png
capturas/
```
