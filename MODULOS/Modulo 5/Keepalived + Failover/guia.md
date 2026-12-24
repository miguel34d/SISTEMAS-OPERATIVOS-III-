# Práctica 3: Instalación y configuración de Keepalived

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Publicar una IP flotante con Keepalived (VRRP) entre un servidor MASTER (Ubuntu) y uno BACKUP (Kali), y demostrar con una página web que el servicio pasa de uno a otro.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| MASTER | Ubuntu, 10.13.67.11, ens33, prioridad 150 |
| BACKUP | Kali, 10.13.67.10, eth0, prioridad 100 |
| IP flotante | 10.13.67.200/24 |
| virtual_router_id | 51 |
| Clave VRRP | CONTRASEÑA_VRRP (máximo 8 caracteres) |
| Puerto web | 80/tcp |

## Requisitos

- Dos máquinas en la misma red y permisos de sudo.
- Una IP libre para usar como flotante.
- Una clave propia, igual en ambos nodos. No la subas a un repositorio; PASS viaja sin cifrar.

## Correcciones al script original

| En el script | Corrección |
|---|---|
| Verifica en el navegador sin instalar servidor web | Instalar apache2 |
| Interfaz ens33 en ambos | Usar la interfaz real de cada nodo (ip -br a) |
| 192.168.100.200 | Una IP libre de tu red |
| auth_pass 12345 | Clave propia |

## Pasos

### 1. Instalar (ambos)

```bash
ip -br a
sudo apt update
sudo apt install keepalived apache2 -y
sudo systemctl enable --now apache2
```
Resultado esperado: Apache activo.

### 2. IP libre y firewall

```bash
ping -c 3 10.13.67.200
```
No debe responder. Si usas ufw, en el MASTER:

```bash
sudo ufw allow 80/tcp
sudo ufw allow from 10.13.67.10
sudo ufw show added
```
Si el BACKUP tiene firewall, permite también al MASTER (10.13.67.11) y el puerto 80.

### 3. Página (ambos)

AVISO: reemplaza la página existente; primero respáldala.

```bash
sudo cp -n /var/www/html/index.html /var/www/html/index.original.html
sudo nano /var/www/html/index.html
```
Ubuntu:

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>Practica 3 - Keepalived</title>
<style>
body{background:#0f172a;color:#fff;font-family:sans-serif;text-align:center;padding-top:60px}
#caja{display:inline-block;padding:30px 60px;border:6px solid;border-radius:16px}
h1{font-size:64px;margin:10px}
</style>
</head>
<body>
<div id="caja" style="border-color:#22c55e">
  <p>Práctica 3: Keepalived (VRRP)</p>
  <h1>UBUNTU</h1>
  <h2>MASTER · 10.13.67.11</h2>
  <p>Miguel Ramírez Meli · 2025-1367</p>
</div>
<p id="estado"></p>
<script>
setInterval(async () => {
  const estado = document.getElementById('estado');
  try {
    const r = await fetch('/?t=' + Date.now(), {cache:'no-store', signal:AbortSignal.timeout(1500)});
    const d = new DOMParser().parseFromString(await r.text(), 'text/html');
    document.getElementById('caja').replaceWith(d.getElementById('caja'));
    estado.textContent = 'Última respuesta: ' + new Date().toLocaleTimeString();
  } catch (e) {
    estado.textContent = 'Sin respuesta, reintentando...';
  }
}, 2000);
</script>
</body>
</html>
```

En Kali usa el mismo contenido cambiando el color a #f97316, UBUNTU por KALI y el rol por BACKUP · 10.13.67.10 (ver pagina/index_kali.html).

### 4. Configurar Keepalived

```bash
sudo nano /etc/keepalived/keepalived.conf
```
MASTER:

```text
vrrp_instance VI_1 {
    state MASTER
    interface ens33
    virtual_router_id 51
    priority 150
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass CONTRASEÑA_VRRP
    }
    virtual_ipaddress {
        10.13.67.200/24
    }
}
```

BACKUP:

```text
vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass CONTRASEÑA_VRRP
    }
    virtual_ipaddress {
        10.13.67.200/24
    }
}
```

### 5. Arrancar (ambos)

```bash
sudo systemctl enable keepalived
sudo systemctl restart keepalived
sudo systemctl is-active keepalived apache2
ip -br a
```
Resultado esperado: dos veces active y la .200 solo en el MASTER.

### 6. Demostración

1. Abre http://10.13.67.200: responde UBUNTU.
2. En Ubuntu ejecuta stop, recarga con Ctrl+F5: responde KALI.
3. Ejecuta start, recarga: vuelve UBUNTU.

```bash
sudo systemctl stop keepalived
sudo systemctl start keepalived
```
## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo systemctl status keepalived | Estado del servicio |
| sudo journalctl -u keepalived -n 30 | Ver cambios MASTER/BACKUP |
| ip -br a | Saber quién tiene la IP flotante |
| curl -s http://10.13.67.10 | Ver la página de un nodo |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| La página del BACKUP no carga | Apache inactivo | sudo systemctl enable --now apache2 |
| La .200 aparece en los dos | No se reciben los avisos VRRP | Revisar firewall, interfaz y virtual_router_id |
| Truncating auth_pass | Clave de más de 8 caracteres | Usar 8 o menos |
| La página no cambia sola | Script no cargado o incompleto | Recargar con Ctrl+F5 y revisar el archivo |
| La web falla y la IP no se mueve | Keepalived no vigila Apache | Iniciar Apache o detener Keepalived en ese nodo |

## En caso de reinicio

1. Enciende Ubuntu y después Kali.
2. En ambos, comprueba los servicios:

```bash
sudo systemctl is-active keepalived apache2
```
3. Si alguno no está active:

```bash
sudo systemctl enable --now apache2
sudo systemctl enable --now keepalived
```
4. Comprueba la IP y abre http://10.13.67.200:

```bash
ip -br a
```
Resultado esperado: la .200 en Ubuntu y la página UBUNTU.
