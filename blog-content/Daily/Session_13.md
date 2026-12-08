---
title: "13. HTB Academy: rendimiento y temporización en Nmap"
date: 2026-11-10
description: "Práctica local para observar cómo la temporización y la pausa entre sondas afectan la duración y la interpretación de un escaneo acotado de Nmap."
tags:
  - daily
  - htb
  - nmap
  - rendimiento
  - enumeracion-de-servicios
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 13 — Martes 10 de noviembre

### Rendimiento y temporización en Nmap

Esta práctica examina cómo las opciones de temporización modifican el ritmo de un escaneo y por qué aumentar la velocidad no garantiza mejores resultados. Se realizarán dos escaneos pequeños contra un servidor HTTP local: uno con los valores predeterminados y otro con una pausa explícita entre sondas.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Documentación de referencia:** [Nmap — Timing and Performance](https://nmap.org/book/man-performance.html)  
**Duración estimada:** 90–110 minutos.

**Objetivo:** comparar la duración y los resultados de dos escaneos de alcance idéntico, describir el efecto de `--scan-delay` y reconocer el equilibrio entre rapidez, carga y precisión.

### Preparación y alcance

Se necesita Linux con Nmap y Python 3, además de dos terminales. El único destino será `127.0.0.1`; el sondeo se limitará a cinco puertos TCP del laboratorio. No se deben trasladar estas pruebas a otros equipos o redes sin autorización y un alcance definido.

Nmap adapta su temporización según las respuestas que recibe. Entre sus controles están las plantillas `-T0` a `-T5`, las pausas entre sondas y los límites de tasa. Ajustes demasiado agresivos pueden causar pérdida de respuestas, retransmisiones o resultados incompletos. En esta práctica se evita forzar tasas altas y se observa un retardo explícito en un entorno controlado. [Nmap — Timing and Performance](https://nmap.org/book/man-performance.html)

### Conceptos de la práctica

- **Plantillas de temporización:** `-T0` a `-T5` ofrecen perfiles de ritmo; `-T3` corresponde al perfil normal predeterminado.
- **Pausa entre sondas:** `--scan-delay` espera al menos el intervalo indicado entre sondas dirigidas al mismo host.
- **Duración frente a precisión:** reducir esperas puede acortar un escaneo, pero en redes con latencia, pérdida o límites de respuesta también puede reducir la fiabilidad.
- **Alcance constante:** para comparar opciones, ambas ejecuciones deben conservar destino, puertos y método de escaneo.
- **Medición contextual:** la duración observada en loopback sirve para practicar y no representa el rendimiento de una red real.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–10 min | Confirmar herramientas y alcance | Nmap y objetivo local definidos |
| 10–25 min | Revisar la documentación de temporización | Opciones y límites comprendidos |
| 25–45 min | Iniciar el servicio local | Puerto de prueba disponible en loopback |
| 45–75 min | Ejecutar las dos mediciones | Salidas guardadas con opciones comparables |
| 75–110 min | Interpretar y documentar | Comparación con límites y posibles fuentes de variación |

### Laboratorio local

En la primera terminal, crea una página de prueba e inicia un servidor vinculado únicamente a la interfaz de loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-06/publico
mkdir -p ~/lab-seguridad/nmap-06/evidencias
printf '%s\n' '<!doctype html><html><head><title>Laboratorio de temporización</title></head><body>Servidor local de prueba</body></html>' > ~/lab-seguridad/nmap-06/publico/index.html
cd ~/lab-seguridad/nmap-06/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

Deja el servidor activo. Si el puerto `18080` está ocupado, elige otro puerto local libre y adapta todos los comandos manteniendo el rango de cinco puertos.

En la segunda terminal, registra primero la versión de Nmap y ejecuta el escaneo con temporización predeterminada. El alcance se limita a `18078–18082`:

```bash
cd ~/lab-seguridad/nmap-06
nmap --version | head -n 2 | tee evidencias/version-nmap.txt
time nmap -n -sT -p 18078-18082 --reason -oN evidencias/temporizacion-predeterminada.txt 127.0.0.1
```

Repite el escaneo con el mismo método, destino y puertos, añadiendo una pausa mínima de `200ms` entre sondas al host:

```bash
time nmap -n -sT -p 18078-18082 --scan-delay 200ms --reason -oN evidencias/pausa-200ms.txt 127.0.0.1
```

Anota la duración mostrada por `time`, el estado de cada puerto y las razones que reporta Nmap. La medición puede variar por el sistema operativo, la versión de Nmap y la carga del equipo; por eso, una única ejecución no demuestra una diferencia general de rendimiento.

Al finalizar, detén el servidor con `Ctrl+C` y conserva las salidas junto con las opciones usadas.

### Tu misión

1. Explica qué controles se mantuvieron iguales entre las dos ejecuciones y cuál fue la única opción añadida.
2. Compara la duración observada y los estados de los cinco puertos.
3. Describe por qué `--scan-delay 200ms` puede alargar un escaneo y cuándo podría ser útil respetar una pausa.
4. Explica por qué forzar una tasa alta puede causar resultados menos fiables en una red con pérdida o límites de respuesta.
5. Indica por qué los tiempos medidos en loopback no permiten estimar directamente la duración de un escaneo remoto.
6. Registra el destino, el rango de puertos, la versión de Nmap, las opciones y cualquier variación observada.

### Pistas graduadas

- **Pista 1 — Alcance:** revisa que ambos comandos usen `127.0.0.1`, `-sT` y `-p 18078-18082`.
- **Pista 2 — Temporización:** `--scan-delay 200ms` especifica el intervalo mínimo entre sondas para ese host.
- **Pista 3 — Interpretación:** si las duraciones son parecidas, indícalo; la escala reducida y las condiciones locales pueden ocultar diferencias pequeñas.

### Errores frecuentes

- Cambiar destino, puertos o método de escaneo entre mediciones y atribuir toda diferencia a la temporización.
- Interpretar una ejecución rápida como prueba de que Nmap no perdió respuestas.
- Concluir que el retardo mejora siempre la precisión o que una tasa mayor siempre mejora el rendimiento.
- Generalizar resultados de loopback a equipos remotos.
- Ejecutar escaneos con tasas elevadas o sobre sistemas fuera del alcance autorizado.

### Entregable y criterio de logro

Entrega una tabla con **opciones, destino, puertos, duración, estados observados e interpretación**. Adjunta las dos salidas de Nmap y la versión utilizada.

La práctica se considera completada cuando puedes reproducir ambas ejecuciones, explicar el efecto del retardo y describir cómo el ritmo de sondeo puede influir en el tiempo y en la fiabilidad de los resultados.

---
