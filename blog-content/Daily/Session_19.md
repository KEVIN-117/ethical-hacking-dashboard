---
title: "19. HTB Meow: práctica integradora de Telnet y acceso remoto"
date: 2026-12-05
description: "Práctica guiada de Meow en HTB Starting Point que integra conexión al laboratorio, enumeración de puertos, validación de Telnet, análisis de acceso root sin contraseña y documentación de mitigaciones."
tags:
  - daily
  - htb
  - meow
  - telnet
  - enumeracion
  - credenciales-debiles
sticker: emoji//1f489
cover: "/images/article-headers/header-daily-session-3.webp"
---

## Práctica 19 — Sábado 5 de diciembre

### HTB Meow: práctica integradora de Telnet y acceso remoto

Esta práctica retoma Meow, de HTB Starting Point, para recorrer de forma completa el flujo **alcance → enumeración → validación del servicio → autenticación → evidencia → mitigación**. El objetivo es explicar cómo un servicio Telnet expuesto y una cuenta root sin contraseña permiten el acceso en esta máquina de laboratorio.

**Recurso principal:** [HTB Starting Point — introducción y acceso al laboratorio](https://help.hackthebox.com/en/articles/6007919-introduction-to-starting-point)  
**Protocolo de referencia:** [RFC 854 — Telnet Protocol Specification](https://www.rfc-editor.org/rfc/rfc854)  
**Duración estimada:** 90–120 minutos.

**Objetivo:** completar Meow en el entorno asignado, sustentar cada etapa con evidencia y explicar por qué Telnet y el acceso remoto de root sin contraseña representan una configuración insegura.

### Preparación y alcance

Inicia **Meow** desde HTB Starting Point y utiliza únicamente la dirección IP que la plataforma asigne a esa instancia. Conéctate por OpenVPN o usa Pwnbox, según las opciones disponibles en tu cuenta. La documentación de HTB explica cómo iniciar la máquina, conectarse al laboratorio y detenerla al terminar. [HTB — Starting Point](https://help.hackthebox.com/en/articles/6007919-introduction-to-starting-point)

Ejecuta los comandos solo contra la IP activa de Meow y mientras la máquina esté iniciada. No uses una IP copiada de un writeup ni extiendas el escaneo a otras máquinas. Telnet es un protocolo remoto antiguo; sus credenciales y datos de sesión pueden transmitirse sin protección criptográfica. [RFC 4248 — The telnet URI Scheme](https://www.rfc-editor.org/rfc/rfc4248)

### Conceptos de la práctica

- **Enumeración de puertos:** permite localizar servicios accesibles antes de elegir un cliente para interactuar con ellos.
- **Validación de servicio:** `-sV` ayuda a confirmar qué servicio responde; el número de puerto por sí solo no basta.
- **Telnet:** permite una sesión de terminal remota, pero no cifra por defecto la comunicación.
- **Credencial vacía:** aceptar una contraseña en blanco para una cuenta privilegiada permite autenticación no autorizada.
- **Evidencia y remediación:** registrar las pruebas sin guardar la flag en el informe permite explicar la causa y proponer una corrección concreta.

### Plan de trabajo

| Tiempo | Actividad | Resultado esperado |
| --- | --- | --- |
| 0–15 min | Iniciar Meow y confirmar conectividad | IP asignada y conexión HTB documentadas |
| 15–35 min | Enumerar puertos TCP frecuentes | Servicio accesible identificado |
| 35–50 min | Confirmar Telnet y revisar el alcance | Puerto y protocolo validados |
| 50–75 min | Interactuar con la autenticación del laboratorio | Contexto de acceso comprobado |
| 75–95 min | Localizar y enviar la flag en HTB | Tarea de la plataforma completada |
| 95–120 min | Elaborar el informe y proponer mitigaciones | Causa y recomendaciones justificadas |

### Procedimiento

Crea un directorio para la evidencia y registra la IP que HTB muestra para la máquina activa. Sustituye `IP_DE_HTB` en todos los comandos siguientes:

```bash
mkdir -p ~/lab-seguridad/meow-19/evidencias
cd ~/lab-seguridad/meow-19
ip route get IP_DE_HTB | tee evidencias/ruta.txt
```

Realiza primero un reconocimiento acotado a los 100 puertos TCP más frecuentes:

```bash
nmap -n -sT --top-ports 100 -oN evidencias/puertos-iniciales.nmap IP_DE_HTB
```

Si la conexión no funciona, confirma la IP asignada, que Meow siga activa y que la ruta use la interfaz del laboratorio. No concluyas que el host está apagado solo porque no responda a una prueba de ping.

Cuando aparezca `23/tcp`, valida el servicio y guarda la salida:

```bash
nmap -n -sV -p 23 --reason -oN evidencias/telnet-servicio.nmap IP_DE_HTB
```

Si el puerto 23 no aparece abierto, detén el procedimiento y revisa primero conectividad, dirección objetivo y estado de la máquina. No intentes iniciar sesión contra otros hosts.

Con el servicio confirmado, conéctate por Telnet a la IP asignada:

```bash
telnet IP_DE_HTB 23
```

En el prompt de inicio de sesión del laboratorio, introduce el usuario `root`. Cuando aparezca el prompt de contraseña, prueba una contraseña vacía presionando `Enter`, tal como se plantea en Meow. Si el acceso tiene éxito, confirma el contexto antes de continuar:

```text
whoami
id
pwd
ls -la /root
```

Localiza la flag de la máquina y envíala únicamente en el formulario de tareas de HTB. No la incluyas en el informe, en capturas compartidas ni en el repositorio. Al completar la revisión, cierra la sesión remota con `exit` y detén Meow desde la plataforma.

### Tu misión

1. Registra la IP temporal asignada por HTB, el método de conexión y la ruta utilizada.
2. Explica qué puertos encontró el escaneo inicial y cómo validaste el servicio del puerto 23.
3. Documenta la interacción con Telnet y qué evidencia confirma el contexto de usuario obtenido.
4. Explica por qué el acceso como `root` con contraseña vacía constituye una configuración débil.
5. Describe el riesgo de transmitir credenciales y datos mediante Telnet sin cifrado.
6. Propón mitigaciones: deshabilitar Telnet si no es necesario, impedir el acceso remoto directo de root, exigir autenticación robusta y usar SSH para administración remota.
7. Confirma la finalización de la tarea en HTB sin copiar la flag al informe.

### Pistas graduadas

Abre cada pista solo cuando sea necesaria.

<details>
<summary>Pista 1: conectividad y alcance</summary>

Comprueba que usas la IP mostrada por HTB para la instancia activa y que la ruta sale por la interfaz VPN correcta. Mantén todo el trabajo limitado a esa dirección.

</details>

<details>
<summary>Pista 2: servicio</summary>

El puerto 23/tcp corresponde al servicio que debes validar con `-sV`. Usa un cliente Telnet solo después de confirmar el puerto abierto.

</details>

<details>
<summary>Pista 3: autenticación</summary>

La máquina ilustra el riesgo de una cuenta privilegiada con contraseña vacía. Sigue las preguntas de la plataforma y registra la evidencia del contexto, sin copiar la flag a tus notas.

</details>

### Errores frecuentes

- Conectarse a una dirección antigua o ajena a la instancia activa.
- Omitir la validación del servicio y asumir que todo puerto 23 ofrece Telnet.
- Guardar la flag en archivos de evidencia, capturas o commits.
- Confundir haber obtenido una shell con haber explicado la causa del acceso.
- Considerar que una VPN convierte Telnet en un protocolo cifrado.
- Mantener la máquina de HTB activa después de terminar la práctica.

### Entregable y criterio de logro

Entrega un informe breve con **alcance, IP asignada, ruta, comandos, puerto, servicio, evidencia del contexto, causa del acceso y mitigaciones**. Adjunta `ruta.txt`, `puertos-iniciales.nmap` y `telnet-servicio.nmap`; confirma la tarea de la plataforma sin incluir el valor de la flag.

La práctica se considera completada cuando puedes reconstruir la secuencia con evidencia, explicar la configuración débil de Meow y proponer medidas que eliminen el acceso remoto privilegiado y sustituyan Telnet por una alternativa segura.

---
