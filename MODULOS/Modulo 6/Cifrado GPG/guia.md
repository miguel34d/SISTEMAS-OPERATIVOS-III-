# Práctica 1: Cifrado de archivos con GnuPG

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Generar un par de claves GPG, cifrar un archivo, borrar el original y recuperarlo descifrando.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Destinatario | miguel |
| Correo | TU_CORREO@gmail.com |
| Frase de paso | FRASE_DE_PASO (no se guarda en archivos) |
| Carpeta | ~/cifrado |

## Requisitos

- Una sola máquina Linux con permisos de sudo para instalar.
- No usar sudo con gpg.

## Pasos

### 1. Instalar

```bash
sudo apt install gnupg2 -y
gpg --version
```
Resultado esperado: muestra la versión.

### 2. Generar la clave

```bash
gpg --full-generate-key
gpg --list-keys
```
Respuestas: 1 (RSA y RSA), Enter (3072), 1y, y, tu nombre, tu correo, Enter, O. El nombre debe incluir Miguel. Resultado esperado: la clave con subclave [E].

### 3. Crear el archivo

```bash
mkdir -p cifrado
cd cifrado
nano archivo.txt
```
Guarda con Ctrl+O, Enter y Ctrl+X.

### 4. Cifrar

```bash
gpg -e -r "miguel" archivo.txt
ls
cat archivo.txt
cat archivo.txt.gpg
reset
```
Resultado esperado: aparece archivo.txt.gpg, ilegible. reset limpia la terminal.

### 5. Verificar que puedes descifrar

```bash
gpgconf --kill gpg-agent
export GPG_TTY=$(tty)
gpg -d archivo.txt.gpg
```
Resultado esperado: pide la frase y muestra el texto.

### 6. Borrar y recuperar

AVISO: rm no tiene papelera. Ejecútalo solo si el paso 5 funcionó.

```bash
rm archivo.txt
ls
gpg -d archivo.txt.gpg > descifrado_CORREGIDO.txt
cat descifrado_CORREGIDO.txt
ls
```
Resultado esperado: el texto recuperado. Si el archivo de salida ya existe, el símbolo > lo sobrescribe.

## Seguridad extra

Estas medidas son adicionales al enunciado. No se ejecutaron en la práctica; los comandos se probaron aparte con una clave temporal en GnuPG 2.4.4 (la práctica usó 2.2.27).

### Permisos

```bash
chmod 700 ~/.gnupg ~/cifrado
chmod 600 ~/cifrado/*
```

Solo tu usuario podrá entrar a las carpetas y leer los archivos.

### Firmar y cifrar

```bash
cd ~/cifrado
gpg -s -e -a -r "miguel" -o firmado.asc descifrado_CORREGIDO.txt
gpg -d firmado.asc
```

Resultado esperado: el texto y el mensaje Good signature. La firma permite detectar cambios y saber quién lo creó.

### Comprobar integridad

```bash
sha256sum descifrado_CORREGIDO.txt > descifrado.sha256
sha256sum -c descifrado.sha256
```

### Respaldo de claves

```bash
gpg --armor --export miguel > publica.asc
gpg --armor -o privada.asc --export-secret-keys miguel
```

AVISO: privada.asc permite descifrar tus archivos. Guárdala fuera del equipo (por ejemplo en una USB), no la subas a GitHub ni la compartas. Haz lo mismo con el certificado de revocación de ~/.gnupg/openpgp-revocs.d/.

### Olvidar la frase de paso

```bash
gpgconf --kill gpg-agent
```

Úsalo al terminar para que GPG vuelva a pedir la frase.

### Borrado del texto en claro

AVISO: no se puede deshacer. Comprueba antes que puedes descifrar.

```bash
shred -u descifrado_CORREGIDO.txt
```

En discos SSD y sistemas de archivos con journaling, shred no garantiza el borrado.

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| gpg --list-keys | Claves públicas |
| gpg --list-secret-keys | Claves privadas |
| gpg -e -r NOMBRE archivo | Cifrar |
| gpg -d archivo.gpg | Descifrar |
| gpg -c archivo | Cifrar solo con contraseña |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| No public key | El nombre de -r no coincide | Revisar gpg --list-keys |
| Inappropriate ioctl for device | No puede pedir la frase | export GPG_TTY=$(tty) |
| No pide la frase | El agente la recuerda | gpgconf --kill gpg-agent |
| Terminal con símbolos raros | cat sobre un archivo binario | reset |

## En caso de reinicio

No hay servicios que iniciar: las claves y los archivos quedan guardados.

```bash
cd ~/cifrado
ls
export GPG_TTY=$(tty)
gpg -d archivo.txt.gpg
```
