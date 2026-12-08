---
title: "18. HTB Academy: Nmap avanzado — sistema operativo, NSE y metodología"
date: 2026-12-03
description: "Práctica local de enumeración avanzada que combina detección de sistema operativo, selección de un script NSE y documentación metodológica de resultados y limitaciones."
tags:
  - daily
  - htb
  - nmap
  - deteccion-de-sistema-operativo
  - fingerprinting
  - nse
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 18 — Jueves 3 de diciembre

### Nmap avanzado: sistema operativo, NSE y metodología

Esta práctica combina tres decisiones de una enumeración avanzada: delimitar el alcance, seleccionar una comprobación NSE concreta y evaluar la detección de sistema operativo mediante huellas TCP/IP. Las pruebas se ejecutarán contra un servicio HTTP local en `127.0.0.1`; las estimaciones de Nmap se contrastarán con la información del entorno y se documentarán con sus límites. Un resultado aproximado o inconcluso también es un resultado válido.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Documentación de referencia:** [Nmap — OS Detection](https://nmap.org/book/man-os-detection.html)  
**Duración estimada:** 75–100 minutos.

**Objetivo:** aplicar una metodología reproducible para enumerar servicios y sistema operativo, elegir un script NSE específico y separar observaciones verificables de estimaciones.

### Preparación y alcance

Se necesita Linux con Nmap, Python 3 y permisos de administrador para el escaneo de huella TCP/IP. El único objetivo será `127.0.0.1` y el escaneo se limitará a los puertos TCP `18080–18082`. El servicio web se vinculará únicamente a loopback.

Nmap estima el sistema operativo comparando características de las respuestas TCP/IP con huellas conocidas. La calidad de la detección depende de las respuestas disponibles; tener al menos un puerto abierto y otro cerrado suele mejorar las condiciones para la prueba. Un resultado aproximado no confirma por sí solo el sistema operativo ni la versión. Para NSE, se usará `http-title`, que consulta el título de la página web predeterminada y está clasificado como `default`, `discovery` y `safe`. [Nmap — OS Detection](https://nmap.org/book/man-os-detection.html) · [Nmap — `http-title`](https://nmap.org/nsedoc/scripts/http-title.html)

### Conceptos de la práctica

- **Fingerprinting:** inferencia del sistema operativo a partir de características de la pila de red.
- **`-O`:** solicita a Nmap que intente detectar el sistema operativo del objetivo.
- **Selección de NSE:** usar `--script http-title` limita la consulta a una función concreta y documentada.
- **Calidad de la evidencia:** la detección es más útil cuando Nmap puede observar respuestas de puertos abiertos y cerrados.
- **Coincidencia y confianza:** una posible coincidencia es una estimación; puede haber varias, baja confianza o ningún resultado.
- **Validación independiente:** comparar con `uname` y `/etc/os-release` en este laboratorio ayuda a evaluar la estimación local, aunque un contenedor puede compartir el kernel del host.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–15 min | Confirmar alcance y permisos | Objetivo y tres puertos registrados |
| 15–30 min | Iniciar el servicio local | Puerto `18080` abierto en loopback |
| 30–50 min | Ejecutar la detección `-O` | Huella y mensajes de Nmap guardados |
| 50–70 min | Enumerar el servicio y ejecutar `http-title` | Servicio y título documentados |
| 70–85 min | Registrar información local del entorno | Datos de referencia conservados |
| 85–110 min | Comparar resultados y límites | Conclusión metodológica reproducible |

### Laboratorio local

En la primera terminal, inicia un servidor web que escuche solo en loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-11/publico
mkdir -p ~/lab-seguridad/nmap-11/evidencias
printf '%s\n' '<!doctype html><html><head><title>Laboratorio de fingerprinting</title></head><body>Servidor local de prueba</body></html>' > ~/lab-seguridad/nmap-11/publico/index.html
cd ~/lab-seguridad/nmap-11/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

En la segunda terminal, registra la versión de Nmap y ejecuta la detección únicamente contra loopback y el rango definido. El escaneo requiere permisos de administrador para enviar las sondas necesarias:

```bash
cd ~/lab-seguridad/nmap-11
nmap --version | head -n 2 | tee evidencias/version-nmap.txt
sudo nmap -n -O -p 18080-18082 --reason \
  -oN evidencias/deteccion-os.nmap \
  -oX evidencias/deteccion-os.xml \
  127.0.0.1
```

Conserva cualquier línea de advertencia, nivel de confianza, posibles coincidencias o mensaje que indique que no se pudo identificar el sistema. Comprueba el estado de los puertos: `18080` debe estar abierto y los otros dos normalmente cerrados, salvo que otros procesos locales los estén utilizando.

Antes de interpretar la huella, realiza una enumeración de servicio acotada y ejecuta únicamente el script seleccionado:

```bash
nmap -n -sT -sV -p 18080-18082 --script http-title --reason \
  -oN evidencias/servicios-nse.nmap \
  -oX evidencias/servicios-nse.xml \
  127.0.0.1
```

Anota la identificación del servicio HTTP y compara el título informado con `Laboratorio de fingerprinting` en la página local. El script NSE aporta una observación sobre la página, no una conclusión sobre la seguridad del servicio.

En otra terminal, registra la información del sistema local para contrastarla con la estimación:

```bash
cd ~/lab-seguridad/nmap-11
uname -sr | tee evidencias/kernel-local.txt
if [ -r /etc/os-release ]; then cat /etc/os-release | head -n 6 | tee evidencias/distribucion-local.txt; else printf '%s\n' 'No disponible: /etc/os-release' | tee evidencias/distribucion-local.txt; fi
```

Compara la salida de Nmap con esos datos y señala si existe una coincidencia, si la estimación es parcial o si no hubo detección. Si trabajas dentro de un contenedor, registra que su sistema de archivos y el kernel usado pueden proceder de capas distintas. No fuerces una coincidencia con `--osscan-guess`; el objetivo es analizar la evidencia que produjo la ejecución inicial.

Al terminar, detén el servidor con `Ctrl+C` y conserva las salidas de Nmap y los datos de referencia.

### Tu misión

1. Explica el orden de la metodología: delimitar el objetivo, enumerar los puertos, seleccionar una comprobación de servicio y evaluar la huella del sistema.
2. Registra los estados de los puertos y explica si las condiciones observadas eran adecuadas para la prueba de sistema operativo.
3. Compara la identificación de HTTP y el título de NSE con la página local.
4. Compara la estimación de Nmap con `uname` y `/etc/os-release`, indicando coincidencias o diferencias.
5. Explica por qué el resultado de loopback no debe usarse como confirmación de una versión exacta y por qué el título HTTP no demuestra la seguridad del servicio.
6. Documenta destino, rango, opciones, versión de Nmap y mensajes de confianza o advertencia.
7. Describe cómo un contenedor puede afectar la comparación entre la distribución visible y el kernel observado.

### Pistas graduadas

- **Pista 1 — Opción:** `-O` activa la detección de sistema operativo.
- **Pista 2 — Puertos:** la documentación de Nmap indica que la detección suele mejorar cuando se encuentran puertos TCP abiertos y cerrados.
- **Pista 3 — Conclusión:** un resultado sin coincidencia o con varias posibilidades no es un fallo que debas ocultar; describe lo que Nmap pudo observar y sus límites.

### Errores frecuentes

- Ejecutar el escaneo contra una dirección distinta de `127.0.0.1`.
- Omitir permisos de administrador y no registrar el efecto en la detección.
- Interpretar una posible coincidencia como certeza o como identificación exacta de versión.
- Ignorar los estados de los puertos que condicionan la calidad de la huella.
- Confundir la distribución instalada en un contenedor con el kernel que responde a las sondas.
- Repetir con opciones de conjetura agresiva y presentar ese resultado como una medición equivalente.

### Entregable y criterio de logro

Entrega `servicios-nse.nmap`, `servicios-nse.xml`, `deteccion-os.nmap`, `deteccion-os.xml`, `version-nmap.txt`, `kernel-local.txt` y `distribucion-local.txt`, junto con una tabla de **puerto, estado, servicio, resultado NSE, estimación de Nmap y nivel de confianza o limitación**.

La práctica se considera completada cuando puedes reproducir la secuencia, explicar qué evidencia aporta cada etapa y comunicar con claridad cuándo un resultado es una observación del servicio o una estimación incierta del sistema operativo.

---
