---
title: "17. HTB Academy: práctica integradora de enumeración con Nmap"
date: 2026-11-19
description: "Ejercicio local que reúne descubrimiento de host, escaneo acotado de puertos, detección de servicios, un script NSE específico y conservación de resultados."
tags:
  - daily
  - htb
  - nmap
  - enumeracion
  - practica-integradora
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 17 — Jueves 19 de noviembre

### Práctica integradora de enumeración con Nmap

Esta práctica reúne las etapas trabajadas en las sesiones anteriores: confirmar que el host de laboratorio está disponible, revisar un conjunto pequeño de puertos, identificar el servicio HTTP, consultar su título con un script NSE específico y guardar evidencia para elaborar un informe breve. Todas las pruebas se ejecutarán contra un servidor local ligado a loopback.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Script de referencia:** [Nmap NSE — `http-title`](https://nmap.org/nsedoc/scripts/http-title.html)  
**Referencia de resultados:** [Nmap — Output](https://nmap.org/book/man-output.html)  
**Duración estimada:** 100–120 minutos.

**Objetivo:** completar una enumeración controlada, justificar cada etapa, contrastar los resultados con una solicitud HTTP y presentar hallazgos reproducibles sin atribuir vulnerabilidades no verificadas.

### Preparación y alcance

Se necesita Linux con Nmap, Python 3 y `curl`. El único destino será `127.0.0.1`. La fase de enumeración de puertos se limitará al rango TCP `18080–18082`. El servidor de prueba escuchará únicamente en `127.0.0.1:18080`.

La secuencia separa el descubrimiento del host de la enumeración de puertos y servicios. Después, un script NSE seleccionado por nombre consulta el título de la página web. La documentación de Nmap indica que `http-title` muestra el título de la página predeterminada del servidor; el script está clasificado como `default`, `discovery` y `safe`. Aun así, se debe revisar el propósito y el alcance de cualquier script antes de usarlo. [Nmap — `http-title`](https://nmap.org/nsedoc/scripts/http-title.html)

### Conceptos de la práctica

- **Descubrimiento:** determina si Nmap observa activo al objetivo antes de la fase de puertos.
- **Alcance de puertos:** seleccionar un rango pequeño limita el tráfico y facilita revisar los resultados.
- **Detección de servicios (`-sV`):** solicita información para identificar el servicio que responde en un puerto abierto.
- **NSE por nombre:** `--script http-title` ejecuta el script elegido, en vez de seleccionar una categoría amplia.
- **Evidencia y conclusión:** los informes normal y XML conservan resultados; una respuesta HTTP independiente permite contrastar el título.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–15 min | Definir alcance y comprobar herramientas | Destino local y rango autorizados registrados |
| 15–30 min | Iniciar el servidor de prueba | Página accesible en loopback |
| 30–45 min | Ejecutar descubrimiento de host | Resultado guardado por separado |
| 45–75 min | Enumerar puertos y servicios con NSE | Estados, servicio y título documentados |
| 75–95 min | Contrastar con `curl` y revisar archivos | Evidencia coherente en Nmap y HTTP |
| 95–120 min | Preparar el informe | Conclusiones reproducibles y acotadas |

### Laboratorio local

En la primera terminal, prepara una página con un título identificable e inicia el servidor ligado solo a loopback:

```bash
mkdir -p ~/lab-seguridad/nmap-10/publico
mkdir -p ~/lab-seguridad/nmap-10/evidencias
printf '%s\n' '<!doctype html><html><head><title>Practica integradora Nmap</title></head><body>Servidor local de enumeracion</body></html>' > ~/lab-seguridad/nmap-10/publico/index.html
cd ~/lab-seguridad/nmap-10/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

En la segunda terminal, registra la versión de Nmap y ejecuta el descubrimiento del único host autorizado:

```bash
cd ~/lab-seguridad/nmap-10
nmap --version | head -n 2 | tee evidencias/version-nmap.txt
nmap -n -sn -oN evidencias/descubrimiento.nmap 127.0.0.1
```

Continúa con la enumeración del rango establecido. La salida normal se conserva para revisión directa y la salida XML para inspección estructurada:

```bash
nmap -n -sT -sV -p 18080-18082 --script http-title --reason \
  -oN evidencias/enumeracion.nmap \
  -oX evidencias/enumeracion.xml \
  127.0.0.1
```

Revisa el puerto `18080`, su estado, el servicio identificado y el resultado de `http-title`. Los puertos `18081` y `18082` deberían aparecer cerrados, salvo que haya procesos locales escuchando en ellos. Si el puerto esperado no aparece, confirma que el servidor siga activo y que la ejecución se haya dirigido a `127.0.0.1`.

Contrasta el título con una petición HTTP directa y guarda la respuesta:

```bash
curl -sS -D evidencias/cabeceras-http.txt -o evidencias/pagina-http.html http://127.0.0.1:18080/
```

Compara el valor de `<title>` en el HTML con el resultado de NSE. Conserva las tres salidas de Nmap, los archivos HTTP y la versión de la herramienta. Detén el servidor con `Ctrl+C` al finalizar.

### Tu misión

1. Explica qué pregunta responde la etapa de descubrimiento y qué información agrega el escaneo de puertos.
2. Documenta los estados observados en `18080–18082` y la identificación del servicio en el puerto abierto.
3. Compara el título informado por NSE con el HTML obtenido por `curl`.
4. Explica por qué se seleccionó un script específico en vez de ejecutar una categoría completa.
5. Indica qué conserva cada archivo de evidencia y por qué se guardó el segundo escaneo en dos formatos.
6. Redacta una conclusión que distinga observaciones, límites y datos que requerirían validación adicional.

### Pistas graduadas

- **Pista 1 — Secuencia:** `-sn` hace el descubrimiento sin escanear puertos; el segundo comando realiza la enumeración definida.
- **Pista 2 — Servicio:** `-sV` intenta identificar el servicio que responde en el puerto abierto.
- **Pista 3 — Comparación:** busca `Practica integradora Nmap` tanto en el resultado de `http-title` como en `pagina-http.html`.

### Errores frecuentes

- Cambiar el objetivo por una dirección que no pertenezca al laboratorio.
- Ejecutar un rango de puertos distinto del autorizado para la práctica.
- Confundir descubrimiento de host con enumeración de puertos.
- Ejecutar categorías NSE amplias cuando el objetivo requiere solo consultar el título HTTP.
- Interpretar la identificación de un servicio como evidencia de una vulnerabilidad.
- Reportar un estado sin indicar el origen, las opciones o el alcance del escaneo.

### Entregable y criterio de logro

Entrega un informe con **alcance, comandos, puertos, estados, servicio, resultado de NSE, contraste con `curl` y limitaciones**. Adjunta `descubrimiento.nmap`, `enumeracion.nmap`, `enumeracion.xml`, `cabeceras-http.txt`, `pagina-http.html` y `version-nmap.txt`.

La práctica se considera completada cuando puedes explicar la secuencia de enumeración, reproducir los resultados en el laboratorio y respaldar cada conclusión con evidencia conservada.

---
