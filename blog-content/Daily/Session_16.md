---
title: "16. HTB Academy: observabilidad de escaneos autorizados"
date: 2026-11-17
description: "Práctica de laboratorio para capturar tráfico TCP de loopback y correlacionar la evidencia de paquetes con una enumeración acotada de Nmap."
tags:
  - daily
  - htb
  - nmap
  - tcpdump
  - monitoreo-de-red
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 16 — Martes 17 de noviembre

### Observabilidad de escaneos autorizados

Esta práctica observa el tráfico que genera una conexión TCP de Nmap y lo correlaciona con el informe del escaneo. Se capturará únicamente tráfico de loopback hacia los puertos del laboratorio. El propósito es reconocer qué evidencia puede ver una herramienta de monitoreo y cuáles son los límites de una captura local.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Referencia de captura:** [tcpdump — manual de Linux](https://www.man7.org/linux/man-pages/man8/tcpdump.8.html)  
**Duración estimada:** 75–100 minutos.

**Objetivo:** registrar una captura acotada, identificar el establecimiento y cierre de conexiones TCP y contrastar esos eventos con los estados informados por Nmap.

### Preparación y alcance

Se necesita Linux con Nmap, Python 3 y `tcpdump`. La captura requiere permisos para observar paquetes. Tanto el servidor como el escaneo estarán limitados a `127.0.0.1` y a los puertos TCP `18080–18082`. No se capturará tráfico de otras interfaces.

Una captura de paquetes permite observar eventos de red que pueden respaldar una revisión de seguridad. En este ejercicio `tcpdump -w` guarda los paquetes en un archivo para analizarlos después y `-r` permite leer esa captura. La evidencia observada depende de la interfaz y del sistema operativo; una captura en loopback no representa lo que vería un sensor situado en otro segmento. [tcpdump — manual de Linux](https://www.man7.org/linux/man-pages/man8/tcpdump.8.html)

### Conceptos de la práctica

- **Captura de paquetes:** registro del tráfico visible desde una interfaz y un filtro determinados.
- **Filtro de captura:** la expresión `tcp portrange 18080-18082` limita el registro a TCP entre los puertos del laboratorio.
- **Archivo PCAP:** permite conservar la evidencia y revisarla una vez terminada la captura.
- **Correlación:** permite comparar paquetes observados con la fecha, el destino, las opciones y los estados del informe Nmap.
- **Alcance de observación:** una captura local no demuestra qué alertas generaría una plataforma IDS/IPS remota ni qué reglas tiene configuradas.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–15 min | Confirmar herramientas e interfaz | `lo`, Nmap y tcpdump disponibles |
| 15–30 min | Iniciar el servidor local | Servicio ligado a loopback |
| 30–55 min | Capturar y ejecutar el escaneo | Archivo PCAP y salida normal generados |
| 55–80 min | Leer la captura y comparar resultados | Conexiones TCP correlacionadas con Nmap |
| 80–100 min | Registrar límites y conclusiones | Evidencia con contexto y alcance definidos |

### Laboratorio local

En la primera terminal, crea la página de prueba e inicia el servidor en loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-09/publico
mkdir -p ~/lab-seguridad/nmap-09/evidencias
printf '%s\n' '<!doctype html><html><head><title>Laboratorio de monitoreo</title></head><body>Servidor local de prueba</body></html>' > ~/lab-seguridad/nmap-09/publico/index.html
cd ~/lab-seguridad/nmap-09/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

En la segunda terminal, confirma que `tcpdump` reconoce la interfaz `lo`:

```bash
sudo tcpdump -D
```

Inicia una captura con filtro limitado al rango del ejercicio:

```bash
cd ~/lab-seguridad/nmap-09
sudo tcpdump -i lo -nn -w evidencias/escaneo-loopback.pcap 'tcp portrange 18080-18082'
```

Mientras tcpdump captura, usa una tercera terminal para ejecutar un escaneo TCP connect pequeño, guardar el resultado normal y registrar la versión de Nmap:

```bash
cd ~/lab-seguridad/nmap-09
nmap --version | head -n 2 | tee evidencias/version-nmap.txt
nmap -n -sT -p 18080-18082 --reason -oN evidencias/escaneo.nmap 127.0.0.1
```

Vuelve a la terminal de tcpdump y detén la captura con `Ctrl+C`. Lee el archivo guardado y muestra los paquetes con sus marcas de tiempo:

```bash
sudo tcpdump -nn -tttt -r evidencias/escaneo-loopback.pcap
```

Busca los eventos TCP asociados con los tres puertos y relaciónalos con el resultado de Nmap. En un escaneo `-sT` puede observarse el intento de conexión y su respuesta; el detalle exacto depende del sistema. Si no aparecen paquetes, confirma que la interfaz capturada sea `lo`, que el filtro coincida con los puertos y que la captura estuviera activa durante el escaneo.

Al terminar, detén el servidor con `Ctrl+C` y conserva el PCAP, la salida normal y la versión de Nmap. La captura está limitada al tráfico de loopback del laboratorio, pero trátala como evidencia y evita añadir en ella tráfico personal.

### Tu misión

1. Describe los paquetes visibles durante los intentos de conexión a los puertos del laboratorio.
2. Relaciona la respuesta observada en la captura con el estado que Nmap informa para cada puerto.
3. Explica cómo se identifican en la captura las marcas de tiempo, los puertos y la dirección del tráfico.
4. Indica qué factores pueden hacer que una captura en loopback difiera de la observación de un sensor externo.
5. Documenta interfaz, filtro de captura, destino, puertos, opciones de Nmap y archivos de evidencia.
6. Explica por qué esta actividad no permite afirmar qué alertaría un IDS/IPS ubicado en otra parte de la red.

### Pistas graduadas

- **Pista 1 — Interfaz:** `tcpdump -D` lista las interfaces de captura; selecciona `lo` para el tráfico dirigido a loopback.
- **Pista 2 — Filtro:** `tcp portrange 18080-18082` incluye los tres puertos TCP usados por el laboratorio.
- **Pista 3 — Correlación:** compara el puerto destino y la respuesta TCP de la captura con el estado de ese mismo puerto en `escaneo.nmap`.

### Errores frecuentes

- Iniciar el escaneo antes de que tcpdump empiece a capturar.
- Capturar en una interfaz distinta de loopback o usar un filtro que no incluya los puertos de prueba.
- Confundir un registro de tráfico con una alerta de IDS/IPS.
- Concluir que una captura vacía prueba que no hubo tráfico sin revisar interfaz, filtro y permisos.
- Ampliar la captura a interfaces o redes que no forman parte del alcance.

### Entregable y criterio de logro

Entrega `escaneo-loopback.pcap`, `escaneo.nmap` y `version-nmap.txt`, junto con una tabla de **puerto, estado, paquete o respuesta observada e interpretación**.

La práctica se considera completada cuando puedes vincular la evidencia de paquetes con la salida de Nmap, explicar las limitaciones de una captura local y mantener documentado el alcance autorizado.

---
