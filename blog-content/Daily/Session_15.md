---
title: "15. HTB Academy: guardar y revisar resultados de Nmap"
date: 2026-11-14
description: "Práctica local para guardar una misma enumeración en formato normal y XML, comprobar que ambos archivos corresponden al escaneo y documentar su alcance."
tags:
  - daily
  - htb
  - nmap
  - resultados
  - documentacion
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 15 — Sábado 14 de noviembre

### Guardar y revisar resultados de Nmap

Esta práctica se centra en conservar los resultados de un escaneo de forma que puedan revisarse y compartirse después. Se ejecutará una enumeración pequeña contra un servidor HTTP local y se guardará la misma ejecución en formato normal y XML. Después se comprobarán el alcance, los estados y los datos de servicio de ambos archivos.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Documentación de referencia:** [Nmap — Output](https://nmap.org/book/man-output.html)  
**Duración estimada:** 75–100 minutos.

**Objetivo:** seleccionar formatos de salida adecuados, conservar evidencia reproducible y explicar cuándo conviene revisar la salida normal o procesar XML.

### Preparación y alcance

Se necesita Linux con Nmap, Python 3 y un editor de texto o visor XML. El único objetivo será `127.0.0.1`; el escaneo se limitará a tres puertos TCP consecutivos, `18080–18082`. El servidor de prueba escuchará solamente en loopback.

Nmap ofrece salida normal (`-oN`) y XML (`-oX`), entre otros formatos. El formato normal resulta cómodo para lectura directa y XML es adecuado para validación y procesamiento con herramientas. La salida grepable (`-oG`) está obsoleta; en esta práctica se priorizan formatos que permitan conservar y revisar los resultados con claridad. [Nmap — Output](https://nmap.org/book/man-output.html)

### Conceptos de la práctica

- **Salida interactiva:** aparece en la terminal durante la ejecución y facilita observar el escaneo en curso.
- **Salida normal (`-oN`):** conserva un informe legible para revisión manual.
- **Salida XML (`-oX`):** conserva datos estructurados que pueden validarse o procesarse con software.
- **Mismo escaneo, varios formatos:** Nmap puede guardar una ejecución en más de un formato mediante opciones de salida distintas.
- **Trazabilidad:** el nombre del archivo y las notas deben indicar qué se escaneó, cuándo y con qué opciones.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–10 min | Verificar alcance y herramientas | Nmap y destino local confirmados |
| 10–30 min | Iniciar el servidor de prueba | Servicio escuchando en `127.0.0.1:18080` |
| 30–50 min | Ejecutar una enumeración y guardar ambos formatos | Archivos normal y XML generados |
| 50–75 min | Revisar y contrastar las salidas | Estados y servicio comparados |
| 75–100 min | Registrar evidencias y conclusiones | Informe breve reproducible |

### Laboratorio local

En la primera terminal, prepara una página de prueba e inicia el servidor enlazado a loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-08/publico
mkdir -p ~/lab-seguridad/nmap-08/evidencias
printf '%s\n' '<!doctype html><html><head><title>Laboratorio de resultados</title></head><body>Servidor local para Nmap</body></html>' > ~/lab-seguridad/nmap-08/publico/index.html
cd ~/lab-seguridad/nmap-08/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

En la segunda terminal, registra la versión de Nmap y ejecuta una detección acotada de servicio sobre los tres puertos del laboratorio. Las opciones `-oN` y `-oX` guardan esta misma ejecución en formatos normal y XML:

```bash
cd ~/lab-seguridad/nmap-08
nmap --version | head -n 2 | tee evidencias/version-nmap.txt
nmap -n -sT -sV -p 18080-18082 --reason \
  -oN evidencias/escaneo.nmap \
  -oX evidencias/escaneo.xml \
  127.0.0.1
```

Revisa la salida normal y busca los puertos `18080`, `18081` y `18082`. Salvo que otro proceso los use, se espera que `18080` aparezca abierto y asociado con HTTP, mientras los otros dos aparezcan cerrados.

Comprueba que el XML sea válido y extrae de él los puertos y estados. El siguiente comando usa la biblioteca estándar de Python y no modifica el archivo:

```bash
python3 -c 'import xml.etree.ElementTree as ET; root=ET.parse("evidencias/escaneo.xml").getroot(); [print(p.get("portid"), p.find("state").get("state"), (p.find("service").get("name") if p.find("service") is not None else "sin nombre de servicio")) for p in root.findall(".//port")]'
```

Compara esa información con `evidencias/escaneo.nmap`. Anota cualquier diferencia de presentación y confirma que ambos formatos describen el mismo host, puertos y ejecución. Al finalizar, detén el servidor con `Ctrl+C` y conserva los archivos de evidencia.

### Tu misión

1. Explica qué conserva la salida normal y qué ventaja ofrece el XML para el procesamiento estructurado.
2. Confirma que ambas salidas corresponden al mismo destino y a los mismos tres puertos.
3. Compara el estado y el nombre de servicio informado para cada puerto.
4. Registra la versión de Nmap, el comando ejecutado y la fecha de la práctica.
5. Explica por qué la salida grepable está obsoleta y qué formato usarías para automatizar el análisis.
6. Describe cualquier desviación de los resultados esperados sin inferir vulnerabilidades a partir del estado de un puerto.

### Pistas graduadas

- **Pista 1 — Formatos:** `-oN` guarda salida normal y `-oX` guarda salida XML.
- **Pista 2 — Validación:** `ElementTree.parse` informa un error si el archivo no contiene XML válido.
- **Pista 3 — Comparación:** las etiquetas XML pueden tener otra estructura que el informe normal, pero deben referirse al mismo destino y a los mismos puertos.

### Errores frecuentes

- Ejecutar dos escaneos distintos y asumir que necesariamente producirán los mismos resultados.
- Guardar archivos en un directorio distinto al indicado y luego comparar evidencia antigua.
- Tratar el reconocimiento de un servicio como confirmación de su versión exacta o de una vulnerabilidad.
- Editar manualmente el XML antes de validar o analizarlo.
- Usar `-oG` como formato nuevo de automatización sin considerar que está obsoleto.

### Entregable y criterio de logro

Entrega los archivos `escaneo.nmap`, `escaneo.xml` y `version-nmap.txt`, junto con una tabla de **puerto, estado, servicio, evidencia en cada formato e interpretación**.

La práctica se considera completada cuando puedes volver a consultar los resultados sin repetir el escaneo, comprobar que el XML es válido y explicar qué formato conviene para revisión manual o análisis automatizado.

---
