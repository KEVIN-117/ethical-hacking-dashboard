---
title: "8. HTB Academy: fundamentos de enumeración con Nmap"
date: 2026-10-29
description: "Práctica local de Nmap para identificar estados de puertos, comprobar un servicio y conservar resultados reproducibles."
tags:
  - daily
  - htb
  - nmap
  - redes
  - enumeracion
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 8 — Jueves 29 de octubre

### Fundamentos de enumeración de red con Nmap

Esta práctica introduce un flujo básico de enumeración: definir el objetivo autorizado, seleccionar un puerto, observar su estado y guardar la evidencia. El ejercicio utiliza un servidor HTTP local para comparar los resultados antes y después de detenerlo.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Dificultad del módulo:** Easy  
**Duración estimada:** 110 minutos.

**Objetivo:** explicar qué evidencia permite a Nmap clasificar un puerto como abierto o cerrado y producir resultados que otra persona pueda revisar.

### Preparación y alcance

El módulo oficial de HTB Academy cubre los fundamentos de Nmap, el descubrimiento de hosts, el escaneo de puertos, el guardado de resultados y la enumeración de servicios. Esta sesión se limita a los conceptos introductorios y a un servicio local controlado. [HTB Academy — Network Enumeration with Nmap](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)

Se necesita Linux con Python 3, Nmap y dos terminales. Confirma que Nmap esté instalado:

```bash
nmap --version
```

El único objetivo de los escaneos de esta práctica será `127.0.0.1`. No sustituyas esa dirección por una IP pública ni por equipos ajenos al laboratorio.

### Conceptos de la práctica

- **Enumeración:** recopilación ordenada de información sobre un objetivo dentro de un alcance autorizado.
- **Puerto abierto:** Nmap observa que una aplicación está aceptando conexiones en ese puerto.
- **Puerto cerrado:** el equipo responde, pero no hay una aplicación escuchando en el puerto consultado.
- **Puerto filtrado:** un filtro de red impide que Nmap determine si el puerto está abierto o cerrado.
- **Escaneo TCP connect (`-sT`):** solicita al sistema operativo establecer una conexión TCP para clasificar el puerto.
- **Evidencia de escaneo:** incluye el objetivo, las opciones utilizadas, el resultado guardado y la interpretación.

Los estados describen lo que Nmap puede observar desde el punto de escaneo; no son propiedades absolutas del puerto y pueden variar con la ruta o los filtros de red. [Nmap — Port Scanning Basics](https://nmap.org/book/man-port-scanning-basics.html)

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–10 min | Comprobar el entorno y revisar el alcance | Nmap disponible y objetivo definido |
| 10–30 min | Estudiar fundamentos del módulo | Opciones básicas y estados comprendidos |
| 30–65 min | Levantar y escanear el servidor local | Estado del puerto y salida guardada |
| 65–90 min | Detener el servicio y repetir la prueba | Comparación entre puerto abierto y cerrado |
| 90–110 min | Analizar evidencias y redactar el informe | Conclusión reproducible y límites identificados |

### Laboratorio local

Prepara una carpeta con un archivo de prueba. En la primera terminal, inicia el servidor ligado solo a loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-01/publico
mkdir -p ~/lab-seguridad/nmap-01/evidencias
printf 'Servicio local de laboratorio\n' > ~/lab-seguridad/nmap-01/publico/index.html
cd ~/lab-seguridad/nmap-01/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

Mantén esta terminal abierta. Si el puerto `18080` ya está ocupado, elige un puerto local libre y úsalo de forma consistente en todos los comandos siguientes.

En la segunda terminal, sitúate en la carpeta del laboratorio y consulta la ayuda de Nmap para identificar las opciones `-n`, `-sT`, `-p`, `--reason` y `-oN`:

```bash
cd ~/lab-seguridad/nmap-01
nmap --help
```

Con el servidor activo, ejecuta un escaneo limitado al puerto del laboratorio y guarda el resultado:

```bash
nmap -n -sT -p 18080 --reason -oN evidencias/servidor-activo.txt 127.0.0.1
```

Registra el estado que informa Nmap y la razón indicada. Después identifica el servicio en ese mismo puerto:

```bash
nmap -n -sT -sV -p 18080 -oN evidencias/servicio.txt 127.0.0.1
```

La detección de versiones envía sondas para obtener información adicional; contrasta el resultado con el servidor que levantaste y no infieras una versión que la salida no confirme.

Detén el servidor con `Ctrl+C` en la primera terminal. Repite el escaneo de puerto, guardándolo en otro archivo:

```bash
nmap -n -sT -p 18080 --reason -oN evidencias/servidor-detenido.txt 127.0.0.1
```

Compara ambos resultados. Explica qué cambió y qué no puedes concluir solo con estas dos pruebas.

### Tu misión

1. Define el objetivo y el puerto antes de cada escaneo.
2. Describe para qué sirve cada opción utilizada.
3. Registra el estado observado con el servidor activo y la evidencia que lo respalda.
4. Repite el escaneo después de detenerlo y compara las salidas.
5. Distingue un puerto cerrado de uno filtrado; no los trates como sinónimos.
6. Identifica qué añade `-sV` respecto al escaneo de puerto.
7. Conserva ambos archivos de salida y redacta una conclusión que otra persona pueda reproducir.

### Pistas graduadas

- **Pista 1 — Alcance:** `127.0.0.1` apunta al propio equipo. Mantén la dirección y el puerto del laboratorio en todos los comandos.
- **Pista 2 — Estado:** un puerto abierto indica que hay una aplicación aceptando conexiones; un puerto cerrado responde sin que haya un servicio escuchando.
- **Pista 3 — Evidencia:** compara el estado, la razón y la hora de cada escaneo. La opción `-oN` guarda una salida legible en un archivo.

### Errores frecuentes

- Escanear rangos o direcciones que no forman parte del laboratorio.
- Interpretar `open` como prueba de vulnerabilidad.
- Confundir el número de puerto con una identificación confirmada del servicio.
- Suponer que `filtered` significa lo mismo que `closed`.
- Sobrescribir la primera evidencia en vez de guardar cada resultado por separado.
- Ejecutar `-sV` sobre objetivos no autorizados o sin necesidad.

### Entregable y criterio de logro

Entrega una tabla con **objetivo, puerto, opciones, estado, evidencia y conclusión**. Adjunta o referencia las salidas de ambos escaneos y explica la diferencia entre puerto abierto, cerrado y filtrado.

La práctica se considera completada cuando puedes repetir el procedimiento, justificar la clasificación de Nmap y separar lo observado de lo que aún no se puede afirmar.

---
