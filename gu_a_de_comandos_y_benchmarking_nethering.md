# Guía de Comandos y Benchmarking — NETHERING

Documentación técnica de referencia para la monitorización de hardware, administración de contenedores Docker de Minecraft, instalación de herramientas de carga y ejecución de pruebas de estrés con **BotMark** en el nodo **VM1** de **NETHERING**.

---

## Índice
1. [Monitorización de Recursos de la Máquina (VM1)](#1-monitorización-de-recursos-de-la-máquina-vm1)
2. [Gestión y Diagnóstico de Servidores (Docker)](#2-gestión-y-diagnóstico-de-servidores-docker)
3. [Instalación y Verificación de BotMark](#3-instalación-y-verificación-de-botmark)
4. [Preparación del Servidor para Pruebas de Estrés](#4-preparación-del-servidor-para-pruebas-de-estrés)
5. [Batería de Pruebas de Carga con Bots (BotMark)](#5-batería-de-pruebas-de-carga-con-bots-botmark)
6. [Metodología de Calibración y Umbrales de Referencia](#6-metodología-de-calibración-y-umbrales-de-referencia)
7. [Solución de Problemas Frecuentes](#7-solución-de-problemas-frecuentes)

---

## 1. Monitorización de Recursos de la Máquina (VM1)

Comandos para auditar el estado físico del host antes, durante y después de las pruebas de carga.

* **Ver uso total de memoria RAM y Swap en formato legible (GB/MB):**
  ```bash
  free -h
  ```

* **Ver consumo en vivo de CPU, RAM y procesos del sistema operativo:**
  ```bash
  htop
  ```
  > *Nota: Si `htop` no está instalado en el sistema, utiliza `top`.*

* **Ver consumo de CPU, RAM e I/O de red en tiempo real por cada contenedor Docker:**
  ```bash
  docker stats
  ```
  > *Pulsa `Ctrl + C` para salir. Añade `--no-stream` (`docker stats --no-stream`) para obtener una lectura instantánea sin refresco continuo.*

* **Ver espacio libre y ocupado en el sistema de archivos principal:**
  ```bash
  df -h /
  ```

* **Comprobar el número de núcleos (vCPUs) disponibles en VM1:**
  ```bash
  nproc
  ```

---

## 2. Gestión y Diagnóstico de Servidores (Docker)

En **NETHERING**, cada instancia de Minecraft se ejecuta dentro de un contenedor Docker (`nethering_<ID>`).

* **Listar los servidores activos actualmente (nombre, estado y puertos expuestos):**
  ```bash
  docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
  ```

* **Listar todos los servidores (incluidos los detenidos o en papelera):**
  ```bash
  docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.CreatedAt}}"
  ```

* **Consultar variables clave del contenedor (`SERVER_PORT`, `ONLINE_MODE`, `VERSION`, `MEMORY`):**
  ```bash
  docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' nethering_51 | grep -E "SERVER_PORT|ONLINE_MODE|VERSION|MEMORY"
  ```
  > *Importante: Aunque el servidor haya sido desplegado para Bedrock (puerto UDP `19132+`), internamente corre un motor Java TCP en el puerto indicado por `SERVER_PORT`.*

* **Encender, apagar o reiniciar un servidor manualmente:**
  ```bash
  docker start nethering_51
  docker stop nethering_51
  docker restart nethering_51
  ```

* **Consultar las últimas líneas del registro del servidor (filtrando mensajes periódicos de RCON):**
  ```bash
  docker logs --tail 30 nethering_51 | grep -v "Thread RCON"
  ```

* **Verificar la versión exacta del motor Minecraft cargado en el contenedor:**
  ```bash
  docker logs nethering_51 2>&1 | grep "Starting minecraft server version"
  ```

* **Ejecutar comandos de consola dentro del servidor sin abrir el panel web:**
  ```bash
  docker exec nethering_51 rcon-cli "list"
  docker exec nethering_51 rcon-cli "tps"
  ```

---

## 3. Instalación y Verificación de BotMark

**BotMark** es una herramienta escrita en Rust diseñada para simular clientes reales de Minecraft (físicas, movimiento, saltos, chat y paquetes de red).

* **Obtener la URL del último binario compilado para Linux x86_64 desde GitHub:**
  ```bash
  curl -s https://api.github.com/repos/Pumpkin-MC/BotMark/releases/latest | grep "browser_download_url"
  ```

* **Descargar e instalar el binario en `/usr/local/bin/botmark`:**
  ```bash
  cd /tmp && rm -f botmark* && curl -L -o botmark "<URL_DE_LINUX_X86_64>" && chmod +x botmark && mv botmark /usr/local/bin/botmark
  ```
  > *Si el archivo descargado tiene extensión `.tar.gz`, descomprímelo primero con `tar -xzf` antes de moverlo.*

* **Verificar versión y argumentos disponibles:**
  ```bash
  botmark --version
  botmark --help
  ```

---

## 4. Preparación del Servidor para Pruebas de Estrés

Para que los bots simulados puedan conectarse sin cuentas oficiales de Microsoft y no sean expulsados por las protecciones anti-cheat de Paper/Spigot, es necesario ajustar `server.properties` en el contenedor objetivo.

> *Sustituye `nethering_51` por el nombre del contenedor de pruebas y espera ~20 segundos tras el reinicio hasta que `docker ps` lo marque como `(healthy)`.*

* **Activar modo prueba (`online-mode=false`, `allow-flight=true`, `max-players=100`):**
  ```bash
  docker exec nethering_51 sed -i -e 's/online-mode=true/online-mode=false/g' -e 's/allow-flight=false/allow-flight=true/g' -e 's/max-players=20/max-players=100/g' /data/server.properties && docker restart nethering_51
  ```

* **Verificar que los cambios se han aplicado correctamente en `server.properties`:**
  ```bash
  docker exec nethering_51 grep -E "online-mode|allow-flight|max-players" /data/server.properties
  ```

* **Restaurar modo seguro tras finalizar el benchmark (`online-mode=true`, `max-players=20`):**
  ```bash
  docker exec nethering_51 sed -i -e 's/online-mode=false/online-mode=true/g' -e 's/max-players=100/max-players=20/g' /data/server.properties && docker restart nethering_51
  ```

---

## 5. Batería de Pruebas de Carga con Bots (BotMark)

> *Sustituye `25577` por el puerto TCP (`SERVER_PORT`) del contenedor que estés evaluando. Pulsa `Ctrl + C` en la terminal para detener la prueba y desconectar todos los bots de golpe.*

### Nivel 1: Prueba de conectividad y carga base (15 bots estáticos)
Verifica que el servidor acepta conexiones simultáneas sin rechazar paquetes de login:
```bash
botmark --ip 127.0.0.1:25577 --count 15 --delay 500 --enable_spam_message false --enable_physics false --enable_movement false
```

### Nivel 2: Carga realista de jugadores activos (25 bots con físicas y movimiento)
Simula jugadores reales explorando, saltando y calculando colisiones/gravedad en el mundo:
```bash
botmark --ip 127.0.0.1:25577 --count 25 --delay 400 --enable_spam_message false --enable_movement true --enable_jumping true --enable_physics true
```

### Nivel 3: Prueba de estrés alto (50 bots con prioridad de proceso reducida)
Al ejecutarse en la misma máquina (`VM1`), `nice -n 15` evita que el proceso de los bots compita por ciclos de CPU contra el contenedor Docker del servidor:
```bash
nice -n 15 botmark --ip 127.0.0.1:25577 --count 50 --delay 400 --enable_spam_message false --enable_movement true --enable_jumping true
```

### Nivel 4: Saturación de red y chat (30 bots enviando mensajes periódicos)
Evalúa el impacto del procesamiento de chat y broadcast de paquetes en el hilo principal:
```bash
botmark --ip 127.0.0.1:25577 --count 30 --delay 400 --enable_spam_message true --spam_message "Test de carga NETHERING" --spam_message_delay_min 1500 --spam_message_delay_max 2500
```

---

## 6. Metodología de Calibración y Umbrales de Referencia

Para calibrar la asignación automática de recursos (RAM y CPU) en el asistente de despliegue (`nuevo.php`), ejecuta cada nivel de carga durante **60–90 segundos** y registra las métricas desde **Consola y Control** (`consola.php`):

| Métrica | Método de lectura | Umbral óptimo (sin lag) | Punto de corte (saturación) |
| :--- | :--- | :--- | :--- |
| **TPS (Ticks/s)** | Comando `tps` en terminal | `19.5 – 20.0 TPS` | `< 18.5 TPS` (retraso perceptible en entidades/bloques) |
| **CPU Normalizada** | Tarjeta **Consumo CPU** en panel | `< 85%` del límite asignado | `> 95%` sostenido durante más de 30 segundos |
| **Memoria RAM** | Tarjeta **Consumo RAM** en panel | `< 85%` de la RAM asignada | `> 92%` (riesgo de pausas largas del *Garbage Collector* o *OOMKill*) |

---

## 7. Solución de Problemas Frecuentes

* **`Connection refused (os error 111)` al lanzar BotMark:**
  * **Causa:** El servidor de Minecraft aún está iniciando tras un `docker restart` o estás apuntando al puerto UDP de Bedrock (`19132+`) en lugar del puerto TCP de Java (`SERVER_PORT`).
  * **Solución:** Espera a que `docker ps` muestre `(healthy)` y verifica el puerto TCP con `docker inspect`.

* **`ERROR [botmark::client] Kicking in Play State`:**
  * **Causa:** El servidor expulsa a los bots por movimientos bruscos (`Moved wrongly!` / `Floating`) o por incompatibilidad entre la versión del servidor y el protocolo de BotMark (`1.21.11`).
  * **Solución:** Asegúrate de tener `allow-flight=true` en `server.properties` o lanza BotMark desactivando las físicas agresivas (`--enable_physics false`).

* **Los bots no pasan de 20 jugadores conectados:**
  * **Causa:** El límite por defecto `max-players=20` sigue activo en `server.properties`.
  * **Solución:** Ejecuta el comando de preparación de la [Sección 4](#4-preparación-del-servidor-para-pruebas-de-estrés) para ampliarlo a `100`.