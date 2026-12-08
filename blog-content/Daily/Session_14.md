---
title: "14. HTB Academy: filtrado de puertos y estados en Nmap"
date: 2026-11-12
description: "Práctica local para comparar cómo Nmap informa puertos abiertos, cerrados y filtrados cuando una regla temporal bloquea un único puerto de loopback."
tags:
  - daily
  - htb
  - nmap
  - firewall
  - filtrado-de-puertos
sticker: emoji//1f50d
cover: "/images/article-headers/header-daily-session-2.webp"
---

## Práctica 14 — Jueves 12 de noviembre

### Filtrado de puertos y estados en Nmap

Esta práctica estudia cómo un filtro de paquetes puede cambiar la información que Nmap recibe. Se compararán los estados de un puerto con un servicio activo, uno sin servicio y uno bloqueado por una regla temporal aplicada únicamente a `127.0.0.1`.

**Recurso principal:** [Network Enumeration with Nmap — HTB Academy](https://academy.hackthebox.com/course/preview/network-enumeration-with-nmap)  
**Documentación de referencia:** [Nmap — Port Scanning Basics](https://nmap.org/book/man-port-scanning-basics.html)  
**Duración estimada:** 90–120 minutos.

**Objetivo:** observar los estados `open`, `closed` y `filtered`, relacionarlos con las respuestas de red y documentar las limitaciones de lo que un escaneo permite concluir.

### Preparación y alcance

Se necesita Linux con Nmap, Python 3 y `nftables` disponible. La regla temporal requiere permisos de administrador y modificará solo el tráfico TCP entrante al puerto `18080` por la interfaz loopback. El único destino de los escaneos será `127.0.0.1`, y el alcance se limita a los puertos `18080` y `18081`.

Antes de crear la tabla, comprueba que no exista ya una tabla llamada `inet nmap_session14`. Si existe, elige otro nombre único y sustitúyelo en todos los comandos. La regla de laboratorio no debe aplicarse a interfaces externas ni a otros puertos. Al concluir, se eliminará únicamente la tabla creada para esta práctica.

Nmap describe el estado que observa desde el punto donde se ejecuta el escaneo. Un puerto `open` acepta conexiones; `closed` responde, pero no tiene una aplicación escuchando; `filtered` significa que el filtrado impide determinar si está abierto o cerrado. Estos estados no son propiedades permanentes del puerto y pueden variar según la ubicación del escaneo y las reglas de red. [Nmap — Port Scanning Basics](https://nmap.org/book/man-port-scanning-basics.html)

### Conceptos de la práctica

- **`open`:** una aplicación acepta conexiones en el puerto sondeado.
- **`closed`:** el host responde, pero no hay un servicio escuchando en ese puerto.
- **`filtered`:** Nmap no puede decidir si el puerto está abierto porque un filtro bloquea o altera las sondas o sus respuestas.
- **`--reason`:** agrega a la salida la razón que Nmap atribuye al estado observado.
- **Límite de interpretación:** el resultado describe la visibilidad desde el origen del escaneo; no prueba por sí solo qué regla exacta existe ni dónde está configurada.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–15 min | Revisar alcance y comprobar herramientas | Destino, puertos y nombre de tabla definidos |
| 15–35 min | Iniciar el servicio local | Puerto `18080` escuchando en loopback |
| 35–55 min | Obtener la línea base | Estados de un puerto abierto y otro cerrado guardados |
| 55–80 min | Aplicar la regla temporal y repetir el escaneo | Puerto bloqueado identificado como filtrado |
| 80–120 min | Retirar la regla y analizar resultados | Tabla comparativa y conclusiones documentadas |

### Laboratorio local

En la primera terminal, crea una página sencilla y deja el servidor escuchando solo en `127.0.0.1`:

```bash
mkdir -p ~/lab-seguridad/nmap-07/publico
mkdir -p ~/lab-seguridad/nmap-07/evidencias
printf '%s\n' '<!doctype html><html><head><title>Laboratorio de filtrado</title></head><body>Servidor local de prueba</body></html>' > ~/lab-seguridad/nmap-07/publico/index.html
cd ~/lab-seguridad/nmap-07/publico
python3 -m http.server 18080 --bind 127.0.0.1
```

En la segunda terminal, verifica el nombre de tabla y guarda una línea base de los dos puertos. En esta etapa `18080` debe estar abierto y `18081` cerrado, salvo que otro proceso local lo esté utilizando:

```bash
sudo nft list tables
cd ~/lab-seguridad/nmap-07
nmap -n -Pn -sT -p 18080,18081 --reason -oN evidencias/linea-base.txt 127.0.0.1
```

Si el puerto `18081` aparece abierto, selecciona otro puerto local libre y reemplázalo en los comandos. Si el resultado inicial de `18080` no es `open`, verifica que el servidor sigue activo y ligado a loopback antes de continuar.

Ahora crea una tabla de laboratorio independiente, una cadena de entrada y una única regla de descarte para conexiones TCP a `127.0.0.1:18080` recibidas por loopback:

```bash
sudo nft add table inet nmap_session14
sudo nft add chain inet nmap_session14 input '{ type filter hook input priority 0; policy accept; }'
sudo nft add rule inet nmap_session14 input iifname "lo" ip daddr 127.0.0.1 tcp dport 18080 drop
sudo nft list table inet nmap_session14
```

Repite exactamente el mismo escaneo para comparar el efecto de la regla:

```bash
nmap -n -Pn -sT -p 18080,18081 --reason -oN evidencias/con-filtro.txt 127.0.0.1
```

Cuando termines, elimina solo la tabla creada en esta práctica y confirma que ya no aparece en la lista:

```bash
sudo nft delete table inet nmap_session14
sudo nft list tables
```

Si interrumpes la práctica antes de retirar la regla, ejecuta el comando de eliminación antes de continuar usando el servicio local. No uses `flush ruleset`, ya que borraría reglas ajenas al laboratorio. Finalmente, detén el servidor con `Ctrl+C`.

### Tu misión

1. Registra el estado y la razón informada para cada puerto en la línea base y con la regla activa.
2. Explica por qué el puerto `18080` puede pasar de `open` a `filtered` sin que el servicio haya dejado de ejecutarse.
3. Describe la diferencia entre un puerto cerrado y uno filtrado basándote en las respuestas observadas.
4. Indica qué demuestra `--reason` y qué no permite determinar sobre la ubicación o el diseño del filtro.
5. Confirma que eliminaste la tabla temporal y que el servicio local volvió a ser accesible.
6. Documenta el alcance, las opciones de Nmap y cualquier diferencia respecto a los resultados esperados.

### Pistas graduadas

- **Pista 1 — Línea base:** el servidor escucha en `18080`; `18081` debe permanecer sin servicio.
- **Pista 2 — Filtrado:** la regla descarta silenciosamente las conexiones destinadas al puerto `18080` por loopback.
- **Pista 3 — Interpretación:** `filtered` indica que Nmap no obtuvo información suficiente para distinguir un servicio activo de un puerto cerrado detrás del filtro.

### Errores frecuentes

- Aplicar la regla a una interfaz distinta de `lo` o a un puerto diferente del laboratorio.
- Cambiar el destino o los puertos entre la línea base y el segundo escaneo.
- Confundir `filtered` con `closed` o asumir que el servicio dejó de ejecutarse.
- Atribuir al filtro una ubicación concreta solo a partir del estado reportado por Nmap.
- Olvidar eliminar la tabla temporal o usar `flush ruleset` para limpiar el laboratorio.

### Entregable y criterio de logro

Entrega una tabla con **puerto, estado inicial, estado con la regla, razón reportada e interpretación**. Adjunta las dos salidas de Nmap y confirma la eliminación de la tabla `nmap_session14`.

La práctica se considera completada cuando puedes explicar la diferencia entre `open`, `closed` y `filtered`, delimitar las conclusiones al punto de observación y retirar correctamente la regla temporal.

---
