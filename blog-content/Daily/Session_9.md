---
title: "9. HTB Academy: descubrimiento de hosts y escaneo de puertos"
date: 2026-10-31
description: "Práctica local de Nmap para distinguir la detección de un host del estado de los puertos y servicios."
tags:
  - daily
  - htb
  - nmap
  - redes
  - escaneo-de-puertos
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 9 — Sábado 31 de octubre

### Descubrimiento de hosts y escaneo de puertos con Nmap

Esta práctica amplía el trabajo de la sesión anterior y separa dos preguntas: **¿responde el host?** y **¿hay una aplicación escuchando en el puerto elegido?**. Se utilizará un servidor HTTP local para comparar las respuestas mientras el servicio está activo y después de detenerlo.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Secciones relacionadas:** _Host Discovery_ y _Host and Port Scanning_  
**Duración estimada:** 90–110 minutos.

**Objetivo:** utilizar `-sn` para comprobar si un host responde y un escaneo TCP limitado para revisar el estado de un puerto, documentando por qué ambas observaciones no significan lo mismo.

### Preparación y alcance

El módulo de HTB Academy incluye secciones específicas sobre descubrimiento de hosts y escaneo de puertos. [HTB Academy — Network Enumeration with Nmap](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)

Se necesita Linux con Python 3 y Nmap, además de dos terminales. Todos los escaneos de esta práctica se limitan a `127.0.0.1`; no amplíes el objetivo a redes o equipos ajenos al laboratorio.

### Conceptos de la práctica

- **Descubrimiento de hosts (`-sn`):** determina qué direcciones responden a las sondas de descubrimiento, sin realizar un escaneo de puertos.
- **Escaneo de puertos:** comprueba los puertos seleccionados en un host y clasifica su estado según las respuestas recibidas.
- **Host activo:** una respuesta de descubrimiento indica que el host respondió a las sondas utilizadas; no confirma que un puerto específico esté abierto.
- **`-Pn`:** omite la fase de descubrimiento y trata los objetivos indicados como activos para continuar con el escaneo solicitado. Debe limitarse con cuidado a los hosts autorizados.
- **Alcance:** la dirección, el rango y los puertos que se prueban deben quedar definidos antes de iniciar Nmap.

Nmap puede omitir el escaneo de puertos cuando no detecta un host como activo. Además, algunos filtros pueden bloquear las sondas de descubrimiento; la falta de respuesta no prueba por sí sola que un equipo esté apagado. [Nmap — Host Discovery](https://nmap.org/book/man-host-discovery.html)

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–10 min | Revisar alcance y comprobar herramientas | Objetivo local definido |
| 10–25 min | Repasar descubrimiento de hosts y selección de puertos | Diferencia entre host y puerto comprendida |
| 25–55 min | Escanear el host y el puerto con el servidor activo | Dos evidencias separadas |
| 55–75 min | Detener el servicio y repetir los escaneos | Host activo con el puerto cerrado |
| 75–110 min | Comparar resultados y redactar conclusiones | Informe reproducible |

### Laboratorio local

En la primera terminal, crea un archivo de prueba e inicia un servidor ligado a loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-02/publico
mkdir -p ~/lab-seguridad/nmap-02/evidencias
printf 'Servicio local para practicar descubrimiento y escaneo\n' > ~/lab-seguridad/nmap-02/publico/index.html
cd ~/lab-seguridad/nmap-02/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

Deja el servidor activo. Si el puerto `18080` está ocupado, selecciona uno libre y úsalo en todas las pruebas.

En la segunda terminal, cambia al directorio del laboratorio. Primero ejecuta solo el descubrimiento de host y guarda la salida:

```bash
cd ~/lab-seguridad/nmap-02
nmap -n -sn -oN evidencias/host-activo.txt 127.0.0.1
```

Después escanea únicamente el puerto del servidor:

```bash
nmap -n -sT -p 18080 --reason -oN evidencias/puerto-activo.txt 127.0.0.1
```

Registra por separado el resultado de descubrimiento y el estado del puerto. El primero no enumera puertos; el segundo no reemplaza la explicación sobre cómo se detectó el host.

Detén el servidor con `Ctrl+C` en la primera terminal. Repite ambas pruebas con nombres de salida distintos:

```bash
nmap -n -sn -oN evidencias/host-sin-servicio.txt 127.0.0.1
nmap -n -sT -p 18080 --reason -oN evidencias/puerto-cerrado.txt 127.0.0.1
```

Compara las cuatro salidas y explica por qué el host puede seguir activo aunque el puerto haya pasado de abierto a cerrado. En este laboratorio local, `127.0.0.1` debe responder al descubrimiento; por ello, no se simula el filtrado de sondas de una red externa.

### Tu misión

1. Define el alcance antes de cada ejecución y confirma que el objetivo sea `127.0.0.1`.
2. Explica qué comprueba `-sn` y por qué no informa el estado de los puertos.
3. Explica el propósito de `-sT`, `-p 18080`, `--reason`, `-n` y `-oN`.
4. Compara la salida de descubrimiento con la del escaneo de puerto mientras el servidor está activo.
5. Detén el servidor y repite ambas pruebas sin sobrescribir las evidencias anteriores.
6. Explica qué demuestra que el host responda mientras el puerto esté cerrado.
7. Describe una limitación de este laboratorio frente a un host detrás de un filtro de red.

### Pistas graduadas

- **Pista 1 — Dos fases:** `-sn` hace descubrimiento sin escaneo de puertos. El comando con `-sT -p` consulta el puerto especificado.
- **Pista 2 — Servicio detenido:** el equipo local puede seguir activo aunque ya no haya un proceso escuchando en `18080`.
- **Pista 3 — Sin respuesta:** las sondas pueden quedar bloqueadas. En ese caso, Nmap puede no detectar el host; interpreta el resultado dentro del alcance y las condiciones de red observadas.

### Errores frecuentes

- Interpretar “host activo” como “todos sus puertos están abiertos”.
- Concluir que un host está apagado solo porque no respondió a una sonda.
- Ejecutar `-Pn` contra un rango amplio para compensar resultados sin verificar antes el alcance.
- Cambiar el puerto entre pruebas y comparar resultados que ya no son equivalentes.
- Sobrescribir las salidas de la primera prueba al guardar la segunda.

### Entregable y criterio de logro

Entrega una tabla con **fase, comando, objetivo, resultado y conclusión**. Adjunta las cuatro salidas y explica la diferencia entre descubrimiento de host y escaneo de puertos.

La práctica se considera completada cuando puedes demostrar que la disponibilidad del host y el estado de un puerto son observaciones distintas, y repetir el análisis sin salir del alcance local.

---
