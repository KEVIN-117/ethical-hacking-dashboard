---
title: "12. HTB Academy: introducción a Nmap Scripting Engine"
date: 2026-11-07
description: "Práctica local de NSE con el script http-title para inspeccionar una página y contrastar sus resultados con una respuesta HTTP."
tags:
  - daily
  - htb
  - nmap
  - nse
  - enumeracion-de-servicios
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 12 — Sábado 7 de noviembre

### Introducción a Nmap Scripting Engine (NSE)

Esta práctica introduce NSE mediante un único script que consulta el título de una página web. El objetivo es comprender qué información agrega un script, revisar su alcance y compararla con una solicitud HTTP manual en un servidor local.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Script utilizado:** [`http-title`](https://nmap.org/nsedoc/scripts/http-title.html)  
**Duración estimada:** 90–110 minutos.

**Objetivo:** ejecutar un script NSE específico contra `127.0.0.1`, interpretar su salida y explicar por qué no se deben lanzar categorías amplias de scripts sobre objetivos sin autorización.

### Preparación y alcance

Se necesita Linux con Nmap, Python 3 y `curl`, además de dos terminales. El único objetivo de los escaneos será el servidor HTTP que se inicia en `127.0.0.1:18080`.

NSE permite seleccionar scripts por nombre, categoría o directorio. Nmap advierte que los scripts no se ejecutan en un entorno aislado y recomienda no usar scripts de terceros sin confiar en su autoría o revisar su contenido. En esta práctica se usa únicamente `http-title`, clasificado por Nmap como `default`, `discovery` y `safe`. [Nmap — NSE Usage](https://nmap.org/book/nse-usage.html) · [Nmap — http-title](https://nmap.org/nsedoc/scripts/http-title.html)

### Conceptos de la práctica

- **NSE:** motor de scripting que amplía la enumeración de hosts y servicios mediante scripts de Nmap.
- **Script por nombre:** `--script http-title` ejecuta el script indicado, en vez de seleccionar un conjunto amplio.
- **Título HTTP:** `http-title` consulta la página predeterminada del servidor e informa su título si lo encuentra.
- **Evidencia independiente:** una petición hecha con `curl` permite comparar la salida de NSE con la respuesta HTTP recibida.
- **Alcance y riesgo:** cada script puede enviar solicitudes distintas; revisa su documentación y úsalo solo dentro del alcance autorizado.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–10 min | Confirmar herramientas y alcance | Nmap, Python y destino local definidos |
| 10–25 min | Leer la documentación de `http-title` | Propósito y límites del script comprendidos |
| 25–55 min | Iniciar el servidor y ejecutar el script | Título detectado y salida guardada |
| 55–75 min | Comparar con una solicitud `curl` | Respuesta HTTP conservada |
| 75–110 min | Analizar resultados y redactar el informe | Conclusión reproducible y alcance documentado |

### Laboratorio local

En la primera terminal, crea una página HTML con un título identificable e inicia el servidor ligado a loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-05/publico
mkdir -p ~/lab-seguridad/nmap-05/evidencias
printf '%s\n' '<!doctype html><html><head><title>Laboratorio NSE</title></head><body>Pagina local de prueba</body></html>' > ~/lab-seguridad/nmap-05/publico/index.html
cd ~/lab-seguridad/nmap-05/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

Mantén el servidor activo. Si el puerto `18080` ya está ocupado, elige un puerto local libre y reemplázalo en todos los comandos.

En la segunda terminal, consulta la descripción del script y ejecuta primero la detección del servicio junto con NSE, limitando la prueba al puerto del laboratorio:

```bash
cd ~/lab-seguridad/nmap-05
nmap --script-help http-title
nmap -n -sT -sV -p 18080 --script http-title -oN evidencias/nse-http-title.txt 127.0.0.1
```

Registra si la salida contiene el título de la página y qué puerto identificó Nmap como HTTP.

Después, solicita la misma página con `curl`, guardando las cabeceras y el cuerpo por separado:

```bash
curl -s -D evidencias/cabeceras-http.txt -o evidencias/cuerpo-http.html http://127.0.0.1:18080/
```

Compara el título informado por NSE con el documento HTML guardado y revisa las cabeceras de la respuesta. Si no coinciden, registra la diferencia y comprueba que ambas pruebas utilizaron la misma URL y el mismo servidor.

Al finalizar, detén el servidor con `Ctrl+C` y conserva las evidencias.

### Tu misión

1. Explica la función del script `http-title` y los datos que intenta obtener.
2. Describe por qué `-sV` acompaña la selección del puerto en este escaneo.
3. Compara la salida de NSE con las cabeceras y el cuerpo obtenidos mediante `curl`.
4. Registra cualquier resultado inesperado sin inferir una vulnerabilidad.
5. Explica por qué seleccionar `http-title` ofrece un alcance más claro que lanzar una categoría completa.
6. Documenta el objetivo, el puerto, las opciones y los archivos de evidencia.

### Pistas graduadas

- **Pista 1 — Ayuda:** `nmap --script-help http-title` describe el propósito del script antes de ejecutarlo.
- **Pista 2 — Detección:** `-sV` ayuda a Nmap a identificar el servicio HTTP aunque use un puerto no estándar.
- **Pista 3 — Comparación:** busca `<title>Laboratorio NSE</title>` en el cuerpo guardado por `curl` y compáralo con la salida del script.

### Errores frecuentes

- Lanzar `-sC`, `-A` o categorías como `vuln` sin revisar el alcance y los scripts seleccionados.
- Ejecutar NSE contra una dirección distinta a la del laboratorio.
- Tratar el resultado de un script como prueba de vulnerabilidad.
- Asumir que el script encontró el título sin revisar la respuesta HTTP.
- Modificar la página o el servidor entre las dos pruebas.

### Entregable y criterio de logro

Entrega una tabla con **script, destino, puerto, dato informado, evidencia de `curl` e interpretación**. Adjunta la salida de Nmap, las cabeceras y el cuerpo de la respuesta.

La práctica se considera completada cuando puedes explicar qué consultó el script, reproducir el resultado y delimitar sus conclusiones al servidor local evaluado.

---
