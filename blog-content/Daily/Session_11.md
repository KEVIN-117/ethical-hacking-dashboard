---
title: "11. HTB Academy: identificación de servicios y versiones"
date: 2026-11-05
description: "Práctica local de Nmap para diferenciar el número de puerto de la identificación real de un servicio."
tags:
  - daily
  - htb
  - nmap
  - redes
  - enumeracion-de-servicios
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 11 — Jueves 5 de noviembre

### Identificación de servicios y versiones con Nmap

Esta práctica desarrolla la sección de enumeración de servicios del módulo _Network Enumeration with Nmap_. El ejercicio ejecuta un servidor HTTP local en un puerto no estándar para comparar la asociación habitual entre puerto y servicio con la identificación basada en respuestas.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Referencia técnica:** [Service and Version Detection — Nmap](https://nmap.org/book/man-version-detection.html)  
**Duración estimada:** 90–110 minutos.

**Objetivo:** utilizar `-sV` sobre un puerto conocido del laboratorio, comparar el resultado con una solicitud HTTP manual y explicar qué datos fueron confirmados y cuáles no.

### Preparación y alcance

Se necesita Linux con Nmap y Python 3, además de dos terminales. El objetivo de todos los escaneos será `127.0.0.1:18080`. No cambies el destino a equipos públicos o ajenos al laboratorio.

Un número de puerto se asocia habitualmente con ciertos servicios, pero esa asociación no confirma qué aplicación está escuchando. Nmap puede enviar sondas de protocolo para identificar el servicio y, cuando las respuestas lo permiten, aportar datos de aplicación y versión. [Nmap — Service and Version Detection](https://nmap.org/book/man-version-detection.html)

### Conceptos de la práctica

- **Número de puerto:** punto de comunicación que puede seguir convenciones habituales, pero no determina por sí solo el protocolo real.
- **Detección de servicio (`-sV`):** envía sondas al puerto seleccionado y compara las respuestas con patrones conocidos.
- **Respuesta HTTP:** permite inspeccionar el estado, las cabeceras y el cuerpo que devuelve el servicio.
- **Banner o dato de versión:** información reportada por el servicio o inferida por Nmap; su ausencia no prueba que el servicio carezca de versión.
- **Identificación confirmada:** conclusión limitada a las evidencias observadas; no se infiere una versión exacta cuando la herramienta no la detecta.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–10 min | Revisar alcance y preparar el entorno | Nmap y Python disponibles |
| 10–25 min | Repasar el papel de la detección de versiones | Diferencia entre puerto y servicio comprendida |
| 25–55 min | Levantar el servidor y ejecutar Nmap | Estado y resultado de `-sV` guardados |
| 55–75 min | Consultar el servicio con `curl` | Respuesta HTTP capturada |
| 75–110 min | Comparar evidencias y redactar el informe | Conclusión técnica con límites explícitos |

### Laboratorio local

En la primera terminal, crea un recurso de prueba e inicia el servidor HTTP solo en loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-04/publico
mkdir -p ~/lab-seguridad/nmap-04/evidencias
printf 'Servicio HTTP local para enumeracion\n' > ~/lab-seguridad/nmap-04/publico/index.html
cd ~/lab-seguridad/nmap-04/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

Deja el servidor en ejecución. Si `18080` está ocupado, elige un puerto local libre y reemplázalo en cada comando.

En la segunda terminal, cambia al directorio de evidencias. Primero confirma el estado del puerto sin detección de versiones:

```bash
cd ~/lab-seguridad/nmap-04
nmap -n -sT -p 18080 --reason -oN evidencias/puerto.txt 127.0.0.1
```

Después ejecuta detección de servicio y versión únicamente sobre ese puerto:

```bash
nmap -n -sT -sV -p 18080 --reason -oN evidencias/nmap-servicio.txt 127.0.0.1
```

Por último, consulta el mismo servicio por HTTP y conserva la respuesta:

```bash
curl -i --max-time 5 http://127.0.0.1:18080/ -o evidencias/respuesta-http.txt
```

Compara el resultado de Nmap con la respuesta manual. Registra el protocolo, las cabeceras relevantes, cualquier producto o versión que Nmap identifique y los datos que no pudo confirmar. La ausencia de una versión en la salida no autoriza a adivinarla.

Al terminar, detén el servidor con `Ctrl+C` y conserva las evidencias para el informe.

### Tu misión

1. Explica qué conclusión ofrece el número de puerto antes de ejecutar `-sV`.
2. Describe las opciones `-sT`, `-sV`, `-p`, `--reason`, `-n` y `-oN` utilizadas.
3. Identifica qué servicio informa Nmap y si proporciona un producto o versión.
4. Compara la salida con el estado HTTP y las cabeceras obtenidas mediante `curl`.
5. Distingue la evidencia directa de las inferencias de Nmap.
6. Explica por qué un puerto no estándar puede alojar un servicio HTTP.
7. Registra cualquier dato que no haya podido confirmarse.

### Pistas graduadas

- **Pista 1 — Puerto y servicio:** el número de puerto sugiere una convención; la respuesta de la aplicación aporta evidencia sobre lo que realmente escucha.
- **Pista 2 — Probes:** `-sV` activa sondas de detección de servicio sobre los puertos seleccionados.
- **Pista 3 — Comparación:** revisa el estado, las cabeceras `Server` y el cuerpo de la respuesta HTTP. No trates una cabecera aislada como garantía de identidad.

### Errores frecuentes

- Afirmar que el servicio está confirmado solo por el número de puerto.
- Ejecutar detección de versiones sobre puertos o destinos fuera del laboratorio.
- Interpretar una respuesta HTTP como prueba de que Nmap identificó una versión concreta.
- Inventar detalles cuando la salida no los informa.
- Guardar todas las pruebas en un solo archivo y perder la referencia de cada herramienta.

### Entregable y criterio de logro

Entrega una tabla con **puerto, hipótesis inicial, resultado de Nmap, evidencia de `curl` y conclusión**. Adjunta las salidas guardadas y marca claramente cualquier dato que no se pudo confirmar.

La práctica se considera completada cuando puedes justificar la identificación del servicio con respuestas observables y separar esa evidencia de las convenciones asociadas al puerto.

---
