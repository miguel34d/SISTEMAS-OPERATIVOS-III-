# Guía: Apache con Hosts Virtuales y NGINX en Ubuntu Server

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

---

## Objetivo

Configurar en Ubuntu Server dos hosts virtuales de Apache y un sitio de NGINX, cada uno en un puerto distinto.

## Resultado final

| Sitio | Servidor | Dominio | Puerto | Carpeta |
|---|---|---|---|---|
| holamundo | Apache | holamundo.com | 80 | /var/www/holamundo |
| data | Apache | data.com | 8080 | /var/www/data |
| sitio | NGINX | localhost | 8081 | /var/www/sitio |

## Requisitos

- Ubuntu Server con acceso `sudo` y conexión a internet.
- Los tres puertos (80, 8080 y 8081) libres.

---

## Parte 1: Apache y host virtual holamundo

### Paso 1. Instalar y verificar Apache

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl status apache2
```

Debe aparecer `active (running)`.

### Paso 2. Crear el sitio

```bash
sudo mkdir -p /var/www/holamundo
echo -e "<p>Primera línea</p>\n<p>Segunda línea</p>" | sudo tee /var/www/holamundo/index.html
```

También puede usarse `sudo nano /var/www/holamundo/index.html` con su propio HTML.

### Paso 3. Crear el host virtual

```bash
cd /etc/apache2/sites-available
sudo cp 000-default.conf holamundo.conf
sudo nano holamundo.conf
```

Dentro del bloque `<VirtualHost *:80>` deben quedar estas directivas:

```apache
ServerAdmin webmaster@localhost
DocumentRoot /var/www/holamundo
ServerName holamundo.com
ServerAlias www.holamundo.com
```

Verifica que la ruta del `DocumentRoot` esté completa:

```bash
grep DocumentRoot holamundo.conf
```

### Paso 4. Deshabilitar el sitio por defecto y activar el nuevo

```bash
sudo a2dissite 000-default.conf
sudo a2ensite holamundo.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

`configtest` debe responder `Syntax OK`. El mensaje `AH00558` es solo un aviso y no afecta.

### Paso 5. Registrar el dominio en `/etc/hosts`

```bash
echo "127.0.0.1 holamundo.com www.holamundo.com" | sudo tee -a /etc/hosts
```

### Paso 6. Probar

```bash
ls /etc/apache2/sites-enabled/
curl http://holamundo.com
```

Debe mostrarse `holamundo.conf` y el contenido de la página.

---

## Parte 2: Segundo host virtual (data) en el puerto 8080

### Paso 7. Crear el sitio

```bash
sudo mkdir -p /var/www/data
sudo nano /var/www/data/index.html
cat /var/www/data/index.html
```

### Paso 8. Crear el host virtual

```bash
cd /etc/apache2/sites-available
sudo cp holamundo.conf data.conf
sudo nano data.conf
```

Modifica estas líneas (incluida la primera del archivo):

```apache
<VirtualHost *:8080>
    DocumentRoot /var/www/data
    ServerName data.com
    ServerAlias www.data.com
```

### Paso 9. Activar el sitio y registrar el dominio

```bash
sudo a2ensite data.conf
echo "127.0.0.1 data.com www.data.com" | sudo tee -a /etc/hosts
```

### Paso 10. Hacer que Apache escuche en el 8080

```bash
sudo nano /etc/apache2/ports.conf
```

Debajo de `Listen 80` agrega:

```apache
Listen 8080
```

### Paso 11. Validar y reiniciar

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

Se usa `restart` porque se añadió un puerto de escucha nuevo.

### Paso 12. Verificar

```bash
sudo ss -tlnp | grep apache2
ls /etc/apache2/sites-enabled/
curl http://holamundo.com
curl http://data.com:8080
```

Debes ver Apache en `:80` y `:8080`, ambos sitios en `sites-enabled` y cada `curl` con su propia página.

---

## Parte 3: NGINX en el puerto 8081

### Paso 13. Instalar

```bash
sudo apt install nginx -y
```

### Paso 14. Crear el sitio

```bash
sudo mkdir -p /var/www/sitio
sudo chown -R $USER:$USER /var/www/sitio
echo "Hola desde NGINX - Miguel Ramírez Meli" > /var/www/sitio/index.html
```

### Paso 15. Crear la configuración

```bash
sudo nano /etc/nginx/sites-available/sitio
```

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

### Paso 16. Activar el sitio

```bash
sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/sitio /etc/nginx/sites-enabled/
sudo nginx -t
```

Se elimina `default` porque escucha en el puerto 80, que ya usa Apache.
`nginx -t` debe responder `syntax is ok` y `test is successful`.

### Paso 17. Iniciar y habilitar

```bash
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

### Paso 18. Verificar

```bash
sudo ss -tlnp | grep -E "apache2|nginx"
curl http://localhost:8081
```

Deben aparecer los puertos 80, 8080 (Apache) y 8081 (NGINX), y `curl` debe devolver el texto del sitio.

---

## Acceso desde otro equipo (opcional)

Para abrir los sitios por nombre desde Windows, agrega esta línea al archivo `C:\Windows\System32\drivers\etc\hosts` (editor como administrador), con la IP de tu servidor:

```
10.13.67.35  holamundo.com www.holamundo.com data.com www.data.com
```

Después abre:

- `http://holamundo.com`
- `http://data.com:8080`
- `http://10.13.67.35:8081`

Si usas `ufw`, permite los puertos con `sudo ufw allow 80,8080,8081/tcp`.

---

## Comandos útiles

| Acción | Comando |
|---|---|
| Habilitar sitio Apache | `sudo a2ensite nombre.conf` |
| Deshabilitar sitio Apache | `sudo a2dissite nombre.conf` |
| Validar Apache | `sudo apache2ctl configtest` |
| Recargar Apache | `sudo systemctl reload apache2` |
| Validar NGINX | `sudo nginx -t` |
| Recargar NGINX | `sudo systemctl reload nginx` |
| Ver puertos en escucha | `sudo ss -tlnp` |
| Logs de Apache | `sudo tail -f /var/log/apache2/error.log` |
| Logs de NGINX | `sudo tail -f /var/log/nginx/error.log` |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| `AH00112: DocumentRoot ... does not exist` | Ruta mal escrita en el `.conf` | Corregir `DocumentRoot` y recargar |
| `curl http://data.com` muestra otro sitio | `data.conf` en puerto distinto al que se consulta | Usar `curl http://data.com:8080` o revisar el `VirtualHost` |
| El puerto 8080 no responde | Falta `Listen 8080` en `ports.conf` | Agregarlo y reiniciar Apache |
| NGINX no arranca | Conflicto de puerto con Apache | Verificar `listen 8081` y borrar el sitio `default` |
| `AH00558` al validar | Falta `ServerName` global | Aviso inofensivo; opcional: `echo "ServerName localhost" \| sudo tee /etc/apache2/conf-available/servername.conf && sudo a2enconf servername` |
