---
title: "10. HTB Academy: selección y alcance de puertos con Nmap"
date: 2026-11-03
description: "Práctica local de Nmap para comparar puertos específicos, listas, rangos y puertos frecuentes sin ampliar el alcance."
tags:
  - daily
  - htb
  - nmap
  - redes
  - escaneo-de-puertos
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 10 — Martes 3 de noviembre

### Selección de puertos y alcance del escaneo con Nmap

Esta práctica se centra en decidir **qué puertos escanear** y cómo dejar esa decisión documentada. Se comparará un puerto específico, una lista pequeña, un rango acotado y una selección de puertos frecuentes, siempre contra un servicio local controlado.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Referencia técnica:** [Port Specification and Scan Order — Nmap](https://nmap.org/book/man-port-specification.html)  
**Duración estimada:** 90 minutos.

**Objetivo:** elegir y justificar una lista o rango de puertos, comparar la cobertura de `--top-ports` y guardar cada resultado por separado.

### Preparación y alcance

La opción `-p` permite especificar puertos individuales o rangos y reemplaza la selección predeterminada. `--top-ports` elige los puertos más frecuentes según la base de servicios de Nmap. Ninguna de las dos opciones convierte el escaneo en una evaluación completa de seguridad. [Nmap — Port Specification and Scan Order](https://nmap.org/book/man-port-specification.html)

Se necesita Linux y Nmap. La práctica se limita a `127.0.0.1`; no cambies el objetivo por una dirección pública ni por sistemas que no administras.

### Conceptos de la práctica

- **Puerto específico (`-p 18080`):** consulta solo el puerto indicado.
- **Lista (`-p 18080,18081,18082`):** consulta exactamente los puertos enumerados.
- **Rango (`-p 18078-18082`):** consulta cada puerto comprendido entre los extremos.
- **Puertos frecuentes (`--top-ports 20`):** consulta los 20 puertos con mayor frecuencia registrada en `nmap-services`; no equivale a escanear todos los puertos.
- **Alcance del escaneo:** conjunto de hosts, protocolos y puertos que una ejecución realmente consulta.
- **Cobertura:** los resultados solo permiten conclusiones sobre el conjunto consultado desde el punto de origen utilizado.

Por defecto, Nmap escanea los 1.000 puertos TCP más comunes. La lista exacta de puertos cambia al especificar `-p` o `--top-ports`. [Nmap — Port Scanning Basics](https://nmap.org/book/man-port-scanning-basics.html)

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–10 min | Revisar el alcance y preparar el servidor local | Objetivo y servicio definidos |
| 10–25 min | Repasar sintaxis de `-p` y `--top-ports` | Diferencias entre puerto, lista y rango comprendidas |
| 25–60 min | Ejecutar escaneos acotados y guardar resultados | Salidas independientes para comparar |
| 60–75 min | Analizar qué cubrió cada ejecución | Cobertura y límites identificados |
| 75–90 min | Redactar el reporte | Elección de escaneo justificada |

### Laboratorio local

En la primera terminal, crea el recurso de prueba e inicia el servidor solo en loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-03/publico
mkdir -p ~/lab-seguridad/nmap-03/evidencias
printf 'Servicio local para practicar la selección de puertos\n' > ~/lab-seguridad/nmap-03/publico/index.html
cd ~/lab-seguridad/nmap-03/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

Deja la terminal abierta. Si `18080` ya está ocupado, utiliza un puerto local libre y actualízalo en todas las pruebas.

En una segunda terminal, cambia al directorio del laboratorio. Ejecuta cada escaneo con un archivo de salida diferente:

```bash
cd ~/lab-seguridad/nmap-03
nmap -n -sT -p 18080 --reason -oN evidencias/puerto-especifico.txt 127.0.0.1
nmap -n -sT -p 18080,18081,18082 --reason -oN evidencias/lista.txt 127.0.0.1
nmap -n -sT -p 18078-18082 --reason -oN evidencias/rango.txt 127.0.0.1
nmap -n -sT --top-ports 20 --reason -oN evidencias/top-20.txt 127.0.0.1
```

Para cada ejecución, anota qué puertos se consultaron, qué estado informó Nmap y si apareció el puerto `18080`. Puede haber otros servicios locales escuchando en puertos frecuentes; registra cualquier resultado inesperado sin modificarlo ni investigarlo fuera de esta práctica.

Al terminar, detén el servidor con `Ctrl+C` y repite solo el escaneo del puerto específico, guardando la salida con otro nombre. Compara el estado con el resultado obtenido mientras el servidor estaba activo.

### Tu misión

1. Explica la diferencia entre `-p 18080`, una lista de puertos, un rango y `--top-ports 20`.
2. Comprueba si la selección de puertos frecuentes incluye el puerto alto usado por el servidor.
3. Justifica cuál de las cuatro opciones ofrece la cobertura necesaria para cada pregunta del laboratorio.
4. Registra por qué una selección limitada puede dejar puertos sin comprobar.
5. Compara el resultado del puerto `18080` con el servidor activo y detenido.
6. Mantén intactos los archivos de salida para que cada escaneo pueda revisarse.

### Pistas graduadas

- **Pista 1 — Sintaxis:** `-p` acepta números separados por comas o un rango con guion.
- **Pista 2 — Puertos frecuentes:** `--top-ports 20` usa una selección basada en frecuencia; no garantiza que incluya un puerto personalizado como `18080`.
- **Pista 3 — Alcance:** si un puerto no aparece en la lista, rango o selección consultada, el resultado no permite afirmar su estado.

### Errores frecuentes

- Confundir `--top-ports 20` con un escaneo completo.
- Suponer que una lista de puertos representa todos los puertos de un servicio.
- Cambiar simultáneamente el host y los puertos, perdiendo la comparación.
- Sobrescribir resultados al reutilizar el mismo archivo de salida.
- Interpretar un puerto alto abierto como prueba de vulnerabilidad.
- Ampliar el escaneo fuera del objetivo local autorizado.

### Entregable y criterio de logro

Entrega una tabla con **tipo de selección, puertos consultados, estados observados, salida guardada y conclusión sobre cobertura**. Explica por qué una selección de puertos debe responder a una pregunta concreta y delimitarse antes de ejecutar Nmap.

La práctica se considera completada cuando puedes escoger entre un puerto, una lista, un rango o puertos frecuentes, justificar la elección y reconocer qué quedó fuera del escaneo.

---
