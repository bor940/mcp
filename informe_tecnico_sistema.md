# INFORME TÉCNICO DE ANÁLISIS DE SISTEMA ERP-CRM

**Fecha de análisis:** 27 de enero de 2026  
**Sistema analizado:** UbuntuServer  
**Analista:** Sistemas ERP-CRM

---

## 1. IDENTIFICACIÓN DEL SISTEMA

### Sistema Operativo
- **Distribución:** Ubuntu 24.04 LTS
- **Kernel:** Linux 6.8.0-90-generic
- **Arquitectura:** x86_64 (64 bits)
- **Hostname:** UbuntuServer
- **Usuario:** bor

**Evidencia:**
> "Linux 6.8.0-90-generic (UbuntuServer) 	01/26/2026 	_x86_64_	(4 CPU)"

### CPU
- **Modelo:** 11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz
- **Núcleos físicos:** 4 cores
- **Threads por core:** 1
- **Total CPUs:** 4
- **Cache L1d:** 192 KiB (4 instancias)
- **Cache L2:** 5 MiB (4 instancias)
- **Cache L3:** 32 MiB (4 instancias)
- **Virtualización:** KVM (full)

**Evidencia:**
> "CPU(s):                   4"
> "Model name:             11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz"

### Memoria RAM
- **Memoria total:** 11 GB (10984.3 MiB / 11247912 kB)
- **Memoria libre:** ~9.2-9.6 GB
- **Memoria en uso:** ~778 MiB
- **Buffer/Cache:** ~1.1 GB
- **Memoria disponible:** ~10.2 GB

**Evidencia:**
> "MiB Mem :  10984.3 total,   9380.6 free,    777.2 used,   1122.7 buff/cache"
> "MemTotal:       11247912 kB"

### Almacenamiento
- **Disco principal:** /dev/sda2 (ext4)
- **Capacidad total:** 98 GB
- **Espacio usado:** 8.9 GB (10%)
- **Espacio disponible:** 84 GB
- **Punto de montaje:** /

**Evidencia:**
> "Filesystem     Type   Size  Used Avail Use% Mounted on"
> "/dev/sda2      ext4    98G  8.9G   84G  10% /"

### Configuración de Red
- **Interfaz principal:** enp0s3
- **Dirección IP:** 192.168.1.109/24
- **Gateway:** 192.168.1.1
- **DNS:** 80.58.61.250, 80.58.61.254
- **Docker bridge:** br-3ae944a7f8ca (172.18.0.1/16)
- **Docker default:** docker0 (172.17.0.1/16)

**Evidencia:**
> "inet 192.168.1.109/24 metric 100 brd 192.168.1.255 scope global dynamic enp0s3"
> "default via 192.168.1.1 dev enp0s3 proto dhcp src 192.168.1.109 metric 100"

---

## 2. ANÁLISIS DE RENDIMIENTO

### a) CPU - Load Average vs Cores

**Estado actual del load average:**
- Load 1 min: 0.38
- Load 5 min: 0.40
- Load 15 min: 0.21
- Número de cores: 4

**Evaluación:**
El sistema muestra un load average muy bajo comparado con el número de cores disponibles. Con valores máximos de 0.40 sobre 4 cores, el sistema está utilizando menos del 10% de su capacidad de procesamiento.

**Evidencia:**
> "12:33:07 up  3:16,  1 user,  load average: 0.38, 0.40, 0.21"
> "CPU(s):                   4"

**Utilización de CPU:**
- %user: 0.34%
- %system: 2.68%
- %idle: 96.91%
- %iowait: 0.06%

**Evidencia:**
> "avg-cpu:  %user   %nice %system %iowait  %steal   %idle"
> "    0.34    0.01    2.68    0.06    0.00   96.91"

**Conclusión:** El sistema tiene capacidad CPU sobrada. No hay indicios de sobrecarga de procesamiento.

### b) Memoria y Swap

**Estado de Memoria:**
- Memoria utilizada: ~778 MiB de 10.7 GB (7%)
- Memoria disponible: ~10.2 GB (93%)
- Swap total: 2 GB
- Swap en uso: 0 B (0%)

**Evidencia:**
> "Mem:            10Gi       778Mi       9.2Gi        30Mi       1.1Gi         9Gi"
> "Swap:          2.0Gi          0B       2.0Gi"

**Configuración de Swap:**
- Archivo swap: /swapfile (2 GB)
- Swappiness configurado: 10 (optimizado para servidores)
- Estado: Activo y montado

**Evidencia:**
> "vm.swappiness = 10"
> "NAME      TYPE SIZE USED PRIO"
> "/swapfile file   2G   0B   -2"

**Observaciones importantes:**
1. Se realizó configuración de swap durante la sesión de análisis
2. El swappiness se redujo de 60 a 10 para minimizar el uso de swap
3. La configuración se persistió en `/etc/sysctl.d/99-erp.conf`

**Evidencia:**
> "vm.swappiness=10"
> "vm.swappiness = 10"

**Conclusión:** Memoria muy holgada. El sistema no está utilizando swap, lo que indica que la RAM es suficiente para las cargas actuales.

### c) Disco y Riesgo de Saturación

**Utilización de disco:**
- Partición raíz: 10% utilizado (8.9 GB de 98 GB)
- Espacio disponible: 84 GB
- Inodos: No hay indicios de saturación
- Docker volumes: 235.7 MB

**Evidencia:**
> "/dev/sda2      ext4    98G  8.9G   84G  10% /"
> "Local Volumes   3         3         235.7MB   0B (0%)"

**Rendimiento I/O (iostat):**
- Latencia de lectura promedio: 0.83 ms
- Latencia de escritura promedio: 1.81-2.48 ms
- Utilización del disco: 0.49-7.60%
- %iowait: 0.06% (muy bajo)

**Evidencia:**
> "Device            r/s     rkB/s   rrqm/s  %rrqm r_await rareq-sz"
> "sda          5.45    266.14     1.83  25.11    0.83    48.82"

**Logs del sistema:**
- Tamaño de journals: 186.1 MB

**Evidencia:**
> "Archived and active journals take up 186.1M in the file system."

**Docker y contenedores:**
- Imágenes: 3.544 GB (98% recuperable)
- Contenedores: 1.077 MB
- Volúmenes: 235.7 MB

**Evidencia:**
> "TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE"
> "Images          4         3         3.544GB   3.507GB (98%)"

**Riesgo de saturación:** MUY BAJO. Con 84 GB disponibles y un uso actual de solo 10%, el sistema tiene capacidad para crecer significativamente sin riesgo de llenado.

---

## 3. PROCESOS CRÍTICOS DETECTADOS

### A. Procesos del Host

#### Sistema Base
1. **systemd (PID 1)**
   - Estado: Running
   - CPU time: 0:01.91
   - Memoria: 13 MB
   - Función: Gestor de sistema e inicialización

**Evidencia:**
> "1 root      20   0   22280  13088   9376 S   0.0   0.1   0:01.91 systemd"

2. **dockerd (PID 928)**
   - Estado: Running
   - CPU promedio: 0.66-1.00%
   - Función: Docker daemon
   - Versión: 29.2.0-rc.2

**Evidencia:**
> "928 root      20   0       928[...]   dockerd"
> "Docker daemon commit=f164e50 containerd-snapshotter=true storage-driver=overlayfs version=29.2.0-rc.2"

3. **containerd (PID 899)**
   - Estado: Running
   - CPU promedio: 0.66%
   - Función: Runtime de contenedores

**Evidencia:**
> "899 root      20   0       899[...]   containerd"

4. **sshd (PID 1670)**
   - Estado: Running
   - Usuario: bor (UID 1000)
   - CPU promedio: 1.66%
   - Función: Sesión SSH activa

**Evidencia:**
> "1670 bor       20   0[...]   sshd"

### B. Contenedores Docker

#### Contenedor 1: odoo-dev
- **Container ID:** 1cad559a658d
- **Imagen:** odoo:18.0
- **Estado:** Up 3 hours (healthy)
- **CPU:** 0.04%
- **Memoria:** 231.1 MiB / 10.73 GiB (2.10%)
- **Red:** 3.54MB recibido / 2.33MB enviado
- **Disco:** 146 MB escritos
- **PIDs:** 4
- **Puertos:** 0.0.0.0:8069->8069/tcp, [::]:8069->8069/tcp

**Evidencia:**
> "CONTAINER ID   NAME           CPU %     MEM USAGE / LIMIT     MEM %     NET I/O           BLOCK I/O         PIDS"
> "1cad559a658d   odoo-dev       0.04%     231.1MiB / 10.73GiB   2.10%     3.54MB / 2.33MB   146MB / 0B        4"

**Proceso interno (UID 100):**
- PID 1259: odoo
- CPU promedio: 0.33-0.66%

**Evidencia:**
> "100 1259    0.33    0.33    0.00    0.00    0.66     -  odoo"

#### Contenedor 2: postgres-dev
- **Container ID:** c3dfc9228d82
- **Imagen:** postgres:16-alpine
- **Estado:** Up 3 hours (healthy)
- **CPU:** 0.00%
- **Memoria:** 83.9 MiB / 10.73 GiB (0.76%)
- **Red:** 2.29MB recibido / 3.42MB enviado
- **Disco:** 54.1 MB leídos / 4.54 MB escritos
- **PIDs:** 11
- **Puertos:** 0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp

**Evidencia:**
> "c3dfc9228d82   postgres-dev   0.00%     83.9MiB / 10.73GiB    0.76%     2.29MB / 3.42MB   54.1MB / 4.54MB   11"

#### Docker Compose
- **Proyecto:** odoo18
- **Estado:** running(2)
- **Config:** /home/bor/odoo18/docker-compose.yml

**Evidencia:**
> "NAME                STATUS              CONFIG FILES"
> "odoo18              running(2)          /home/bor/odoo18/docker-compose.yml"

### C. Servicios de Red Activos

**Puertos escuchando:**
- **TCP 22:** SSH (0.0.0.0 y ::)
- **TCP 5432:** PostgreSQL (0.0.0.0 y ::) - Contenedor
- **TCP 8069:** Odoo (0.0.0.0 y ::) - Contenedor
- **UDP 53:** DNS local (127.0.0.53)
- **UDP 68:** DHCP client

**Evidencia:**
> "tcp   LISTEN 0      4096                0.0.0.0:8069      0.0.0.0:*"
> "tcp   LISTEN 0      4096                0.0.0.0:5432      0.0.0.0:*"
> "tcp   LISTEN 0      4096                0.0.0.0:22        0.0.0.0:*"

**Conectividad:**
- Ping a 8.8.8.8: 3 de 4 paquetes recibidos (25% packet loss)
- RTT min/avg/max: 27.550/48.419/78.551 ms

**Evidencia:**
> "4 packets transmitted, 3 received, 25% packet loss, time 3140ms"
> "rtt min/avg/max/mdev = 27.550/48.419/78.551/21.826 ms"

---

## 4. EVENTOS RELEVANTES DEL SISTEMA

### Eventos de Arranque (Boot)

**Warnings del kernel:**
1. **Calibración APIC inconsistente**
   - "APIC calibration not consistent with PM-Timer: 142ms instead of 100ms"
   - Impacto: Bajo. Puede afectar levemente la precisión de timers.

**Evidencia:**
> "Jan 26 12:28:46 UbuntuServer kernel: APIC calibration not consistent with PM-Timer: 142ms instead of 100ms"

2. **TSC synchronization fallida**
   - "Measured 252827 cycles TSC warp between CPUs, turning off TSC clock"
   - Impacto: Moderado. El kernel deshabilitó el reloj TSC, usando alternativas menos precisas.

**Evidencia:**
> "Jan 26 12:28:46 UbuntuServer kernel: TSC synchronization [CPU#0 -> CPU#1]:"
> "Jan 26 12:28:46 UbuntuServer kernel: Measured 252827 cycles TSC warp between CPUs, turning off TSC clock."

3. **Configuración MTRR inconsistente**
   - "mtrr: your CPUs had inconsistent variable MTRR settings"
   - Impacto: Bajo. Típico en ambientes virtualizados.

**Evidencia:**
> "Jan 26 12:28:46 UbuntuServer kernel: mtrr: your CPUs had inconsistent variable MTRR settings"

4. **Errores vmwgfx (driver gráfico)**
   - "[drm] *ERROR* vmwgfx seems to be running on an unsupported hypervisor"
   - Impacto: Nulo. El servidor no requiere aceleración gráfica.

**Evidencia:**
> "Jan 26 12:28:48 UbuntuServer kernel: vmwgfx 0000:00:02.0: [drm] *ERROR* vmwgfx seems to be running on an unsupported hypervisor."

### Eventos de Docker

**Inicio de Docker daemon:**
- Fecha: 26 enero 12:28:51
- Inicialización completada exitosamente
- Tiempo de inicio: ~4 segundos

**Evidencia:**
> "Jan 26 12:28:55 UbuntuServer dockerd[928]: time=\"2026-01-26T12:28:55.363147811Z\" level=info msg=\"Daemon has completed initialization\""
> "Jan 26 12:28:55 UbuntuServer systemd[1]: Started docker.service - Docker Application Container Engine."

**Warnings de contenedores:**
- Varios warnings sobre contenedores no montados durante el restore

**Evidencia:**
> "Jan 26 12:28:52 UbuntuServer dockerd[928]: time=\"2026-01-26T12:28:52.893780807Z\" level=warning msg=\"failed to determine if container is already mounted\" container=c3dfc9228d82ead0a3e96b142b3ed8b96cb802453e049b7c11311f6b15587d9f"

**Errores de DNS resolver:**
- Timeouts al resolver smtp.gmail.com e imap.gmail.com
- Impacto: Los contenedores experimentan problemas al conectar con servicios de Gmail

**Evidencia:**
> "Jan 26 09:00:32 UbuntuServer dockerd[1002]: time=\"2026-01-26T09:00:32.315691314Z\" level=error msg=\"[resolver] failed to query external DNS server\" client-addr=\"udp:127.0.0.1:47474\" dns-server=\"udp:127.0.0.53:53\" error=\"read udp 127.0.0.1:47474->127.0.0.53:53: i/o timeout\" question=\";smtp.gmail.com.\tIN\t AAAA\""

### Eventos de Sistema

**PAM module faltante:**
- Error: pam_lastlog.so no encontrado
- Impacto: Bajo. Módulo de logging de último login no disponible.

**Evidencia:**
> "Jan 26 12:28:56 UbuntuServer login[942]: PAM unable to dlopen(pam_lastlog.so): /usr/lib/security/pam_lastlog.so: cannot open shared object file: No such file or directory"

**Workqueue warnings:**
- "drm_fb_helper_damage_work hogged CPU for >10000us"
- Frecuencia: 16 veces
- Impacto: Bajo. Relacionado con framebuffer, no crítico para servidor.

**Evidencia:**
> "Jan 26 12:53:45 UbuntuServer kernel: workqueue: drm_fb_helper_damage_work hogged CPU for >10000us 16 times, consider switching to WQ_UNBOUND"

### Parada previa de Docker (Boot anterior)

**Shutdown controlado:**
- Fecha: 26 enero 10:33:05
- Los contenedores se detuvieron limpiamente
- Consumo total de CPU durante sesión: 21.955s

**Evidencia:**
> "Jan 26 10:33:07 UbuntuServer dockerd[1002]: time=\"2026-01-26T10:33:07.269083035Z\" level=info msg=\"Daemon shutdown complete\""
> "Jan 26 10:33:07 UbuntuServer systemd[1]: docker.service: Consumed 21.955s CPU time."

---

## 5. DIAGNÓSTICO TÉCNICO RAZONADO

### Estado General del Sistema

El sistema UbuntuServer se encuentra en un **estado operativo óptimo** con margen considerable de recursos. El análisis revela:

1. **Capacidad de procesamiento sobrada:** Con un load average de 0.38 sobre 4 cores disponibles y CPU idle al 96.91%, el sistema está procesando cargas muy ligeras. Los procesos críticos (Docker, Odoo, PostgreSQL) muestran consumos mínimos de CPU.

**Evidencia:**
> "%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni,100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st"

2. **Memoria ampliamente disponible:** De los 11 GB de RAM instalada, solo se utilizan 778 MiB (~7%), dejando más de 10 GB disponibles. El swap de 2 GB está completamente sin usar, confirmando que la memoria física es suficiente.

**Evidencia:**
> "Mem:            10Gi       778Mi       9.2Gi        30Mi       1.1Gi         9Gi"
> "Swap:          2.0Gi          0B       2.0Gi"

3. **Almacenamiento sin riesgo:** Con 84 GB libres de 98 GB totales (10% de uso), el sistema tiene margen para varios años de crecimiento orgánico, incluso considerando el espacio que ocupan las imágenes Docker (3.5 GB).

**Evidencia:**
> "/dev/sda2      ext4    98G  8.9G   84G  10% /"

### Análisis de la Plataforma ERP-CRM (Odoo)

El sistema está ejecutando **Odoo 18.0** en contenedor Docker junto con PostgreSQL 16:

1. **Contenedor Odoo estable:** El proceso consume solo 231 MiB de memoria (2.1% del total) y muestra CPU prácticamente nula (0.04%). El estado "healthy" indica que los health checks pasan correctamente.

**Evidencia:**
> "1cad559a658d   odoo-dev       0.04%     231.1MiB / 10.73GiB   2.10%     3.54MB / 2.33MB   146MB / 0B        4"

2. **Base de datos eficiente:** PostgreSQL consume solo 83.9 MiB (0.76%) con 11 procesos activos. El bajo uso indica que la base de datos está correctamente dimensionada para la carga actual.

**Evidencia:**
> "c3dfc9228d82   postgres-dev   0.00%     83.9MiB / 10.73GiB    0.76%     2.29MB / 3.42MB   54.1MB / 4.54MB   11"

3. **Conectividad operativa:** Ambos servicios están expuestos correctamente (puerto 8069 para Odoo, 5432 para PostgreSQL) y accesibles desde la red.

**Evidencia:**
> "tcp   LISTEN 0      4096                0.0.0.0:8069      0.0.0.0:*"
> "tcp   LISTEN 0      4096                0.0.0.0:5432      0.0.0.0:*"

### Puntos de Mejora Identificados

1. **Configuración de swap optimizada:** Durante el análisis se ajustó el swappiness de 60 a 10, lo cual es apropiado para servidores. Esta configuración se persistió correctamente.

**Evidencia:**
> "vm.swappiness = 10"
> "vm.swappiness=10"

2. **Problemas de conectividad externa:** Se detectaron timeouts DNS al resolver dominios de Gmail, lo que podría afectar funcionalidades de correo electrónico del ERP. La pérdida de paquetes del 25% en el ping a 8.8.8.8 sugiere problemas intermitentes de red.

**Evidencia:**
> "4 packets transmitted, 3 received, 25% packet loss, time 3140ms"

3. **Warnings del kernel menores:** Los warnings de APIC, TSC y vmwgfx son típicos de entornos virtualizados y no afectan la operación, pero denotan una configuración de hipervisor no óptima.

4. **Límite de file descriptors:** El límite de 1024 file descriptors por proceso podría ser insuficiente para un ERP en crecimiento.

**Evidencia:**
> "ulimit -n"
> "1024"

### Valoración de Riesgos

**Riesgos BAJOS identificados:**
- Capacidad de procesamiento: Sin riesgo a corto/medio plazo
- Memoria: Sin riesgo, margen amplio
- Almacenamiento: Sin riesgo, 84 GB disponibles
- Estabilidad de contenedores: Operación normal

**Riesgos MODERADOS identificados:**
- Conectividad de red externa (pérdida de paquetes)
- Límite de file descriptors para crecimiento futuro
- Falta de módulo PAM (logging limitado)

**Sin riesgos ALTOS identificados**

### Conclusión del Diagnóstico

El sistema está **correctamente dimensionado y operando dentro de parámetros normales**. Los recursos disponibles superan ampliamente la demanda actual, proporcionando un colchón significativo para crecimiento. La plataforma Odoo está funcionando de manera eficiente y estable. Los únicos puntos de atención son la conectividad de red y ajustes preventivos para escalar en el futuro.

---

## 6. CINCO ACCIONES RECOMENDADAS

### Acción 1: Investigar y Resolver Problemas de Conectividad de Red

**a) Qué hacer:**
1. Revisar configuración del adaptador de red enp0s3
2. Verificar estado del gateway 192.168.1.1
3. Analizar logs de red con `dmesg | grep -i network`
4. Ejecutar diagnóstico continuo: `ping -c 100 8.8.8.8` y `mtr -r 8.8.8.8`
5. Revisar configuración DNS en `/etc/resolv.conf` y systemd-resolved

**b) Por qué:**
La pérdida de paquetes del 25% detectada afecta la fiabilidad de las comunicaciones del ERP. Los timeouts al resolver dominios de Gmail indican que funcionalidades de correo electrónico pueden estar fallando intermitentemente, lo que impacta la operativa del negocio (envío de facturas, notificaciones, etc.).

**Evidencia del problema:**
> "4 packets transmitted, 3 received, 25% packet loss, time 3140ms"
> "level=error msg=\"[resolver] failed to query external DNS server\" [...] error=\"read udp 127.0.0.1:47474->127.0.0.53:53: i/o timeout\""

**c) Riesgo si no se hace:**
- **Nivel:** MEDIO-ALTO
- Pérdida de correos electrónicos críticos del negocio
- Fallos intermitentes en integraciones externas del ERP
- Timeouts en operaciones de usuarios
- Degradación de experiencia de usuario

**d) Impacto de la acción:**
- **Positivo:** Estabilización completa de comunicaciones
- **Tiempo estimado:** 1-2 horas de diagnóstico
- **Interrupción:** Mínima (no requiere detener servicios)
- **Dificultad:** Media

---

### Acción 2: Aumentar Límite de File Descriptors para Odoo y PostgreSQL

**a) Qué hacer:**
1. Editar `/etc/security/limits.conf` y agregar:
   ```
   odoo soft nofile 65536
   odoo hard nofile 65536
   postgres soft nofile 65536
   postgres hard nofile 65536
   * soft nofile 4096
   * hard nofile 65536
   ```

2. Editar la unidad de systemd de Docker en `/etc/systemd/system/docker.service.d/override.conf`:
   ```
   [Service]
   LimitNOFILE=65536
   ```

3. Reiniciar servicios:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart docker
   ```

4. Verificar con `ulimit -n` desde el contenedor de Odoo

**b) Por qué:**
El límite actual de 1024 file descriptors es insuficiente para un ERP en crecimiento. Odoo, al atender múltiples usuarios concurrentes, abrir conexiones de base de datos, archivos de sesión, logs y conexiones de red, puede fácilmente superar este límite causando errores "Too many open files" que detienen el servicio.

**Evidencia del límite actual:**
> "ulimit -n"
> "1024"

**c) Riesgo si no se hace:**
- **Nivel:** MEDIO
- Caídas del servicio ERP bajo carga con error "Too many open files"
- Imposibilidad de aceptar nuevas conexiones de usuarios
- Fallos en procesamiento de trabajos en background
- Pérdida de datos en transacciones

**d) Impacto de la acción:**
- **Positivo:** Capacidad para escalar a 50+ usuarios concurrentes sin problemas
- **Tiempo estimado:** 30 minutos
- **Interrupción:** Requiere reinicio de Docker (downtime ~2 minutos)
- **Dificultad:** Baja

---

### Acción 3: Implementar Monitorización Proactiva con Prometheus + Grafana

**a) Qué hacer:**
1. Desplegar stack de monitorización usando Docker Compose:
   ```yaml
   # prometheus.yml
   services:
     prometheus:
       image: prom/prometheus:latest
       volumes:
         - ./prometheus.yml:/etc/prometheus/prometheus.yml
         - prometheus_data:/prometheus
       ports:
         - "9090:9090"
     
     grafana:
       image: grafana/grafana:latest
       ports:
         - "3000:3000"
       environment:
         - GF_SECURITY_ADMIN_PASSWORD=<password_seguro>
       volumes:
         - grafana_data:/var/lib/grafana
     
     node_exporter:
       image: prom/node-exporter:latest
       ports:
         - "9100:9100"
     
     cadvisor:
       image: gcr.io/cadvisor/cadvisor:latest
       volumes:
         - /:/rootfs:ro
         - /var/run:/var/run:ro
         - /sys:/sys:ro
         - /var/lib/docker/:/var/lib/docker:ro
       ports:
         - "8080:8080"
   ```

2. Configurar alertas para:
   - CPU > 80% durante 5 minutos
   - Memoria disponible < 2 GB
   - Espacio en disco < 20 GB
   - Contenedores caídos
   - Network packet loss > 5%

3. Crear dashboards para:
   - Métricas de sistema (CPU, RAM, Disco, Red)
   - Métricas de Docker (contenedores, recursos)
   - Métricas de aplicación (tiempos de respuesta Odoo)

**b) Por qué:**
Actualmente no existe monitorización proactiva del sistema. El análisis manual realizado es reactivo y requiere conexión SSH. Una plataforma de monitorización permite:
- Detectar problemas antes de que afecten a usuarios
- Analizar tendencias de crecimiento de recursos
- Establecer alertas automáticas
- Mantener histórico de métricas para capacity planning

**c) Riesgo si no se hace:**
- **Nivel:** MEDIO
- Detección tardía de problemas (cuando usuarios ya reportan)
- Imposibilidad de hacer capacity planning basado en datos
- Falta de visibilidad de rendimiento de Odoo
- Tiempo de resolución de incidentes elevado por falta de datos

**d) Impacto de la acción:**
- **Positivo:** Visibilidad completa 24/7, alertas proactivas, histórico de métricas
- **Tiempo estimado:** 3-4 horas implementación inicial + 2 horas configuración alertas
- **Interrupción:** Ninguna (servicios adicionales)
- **Dificultad:** Media
- **Recursos adicionales:** ~500 MB RAM, ~5 GB disco

---

### Acción 4: Implementar Backup Automatizado de PostgreSQL y Volúmenes Docker

**a) Qué hacer:**
1. Crear script de backup diario `/usr/local/bin/backup-odoo.sh`:
   ```bash
   #!/bin/bash
   BACKUP_DIR="/backup/odoo"
   DATE=$(date +%Y%m%d_%H%M%S)
   
   # Backup de PostgreSQL
   docker exec postgres-dev pg_dump -U odoo -d postgres > \
     ${BACKUP_DIR}/postgres_${DATE}.sql
   
   # Backup de filestore de Odoo
   docker run --rm -v odoo18_odoo-dev-data:/data -v ${BACKUP_DIR}:/backup \
     alpine tar czf /backup/filestore_${DATE}.tar.gz /data
   
   # Retener solo últimos 30 días
   find ${BACKUP_DIR} -type f -mtime +30 -delete
   
   # Backup externo (opcional)
   # rsync -avz ${BACKUP_DIR} remote-server:/backups/odoo/
   ```

2. Configurar crontab:
   ```bash
   0 2 * * * /usr/local/bin/backup-odoo.sh >> /var/log/backup-odoo.log 2>&1
   ```

3. Crear directorio de backup:
   ```bash
   sudo mkdir -p /backup/odoo
   sudo chown -R bor:bor /backup
   ```

4. Probar restauración de un backup

**b) Por qué:**
Actualmente no se detecta ninguna estrategia de backup. En un sistema ERP que almacena datos críticos del negocio (facturas, inventarios, clientes, pedidos), la ausencia de backups representa un riesgo catastrófico. Una falla de hardware, corrupción de datos o error humano podría resultar en pérdida total de información.

**c) Riesgo si no se hace:**
- **Nivel:** CRÍTICO
- Pérdida total de datos ante fallo de hardware
- Imposibilidad de recuperación ante corrupción de base de datos
- Imposibilidad de recuperar ante eliminación accidental de datos
- No conformidad con normativas de protección de datos (GDPR)
- Pérdida de continuidad de negocio

**d) Impacto de la acción:**
- **Positivo:** Protección completa de datos, RPO de 24 horas, capacidad de restauración
- **Tiempo estimado:** 2 horas implementación + 1 hora prueba de restauración
- **Interrupción:** Ninguna (backups en caliente)
- **Dificultad:** Baja-Media
- **Recursos adicionales:** ~2 GB disco por día (60 GB para 30 días de retención)

---

### Acción 5: Configurar Limpieza Automática de Logs y Docker Prune

**a) Qué hacer:**
1. Configurar rotación de logs de journald editando `/etc/systemd/journald.conf`:
   ```
   [Journal]
   SystemMaxUse=500M
   SystemMaxFileSize=50M
   MaxRetentionSec=2month
   ```

2. Aplicar configuración:
   ```bash
   sudo systemctl restart systemd-journald
   ```

3. Crear script de limpieza Docker `/usr/local/bin/docker-cleanup.sh`:
   ```bash
   #!/bin/bash
   # Eliminar contenedores detenidos
   docker container prune -f
   
   # Eliminar imágenes sin usar
   docker image prune -a -f --filter "until=168h"
   
   # Eliminar volúmenes huérfanos
   docker volume prune -f
   
   # Eliminar redes no utilizadas
   docker network prune -f
   
   # Limpiar build cache
   docker builder prune -f --keep-storage=2GB
   
   echo "$(date): Docker cleanup completed" >> /var/log/docker-cleanup.log
   ```

4. Configurar ejecución semanal:
   ```bash
   sudo chmod +x /usr/local/bin/docker-cleanup.sh
   echo "0 3 * * 0 /usr/local/bin/docker-cleanup.sh" | sudo tee -a /etc/crontab
   ```

5. Configurar rotación de logs de Docker en `/etc/docker/daemon.json`:
   ```json
   {
     "log-driver": "json-file",
     "log-opts": {
       "max-size": "10m",
       "max-file": "3"
     }
   }
   ```

6. Reiniciar Docker:
   ```bash
   sudo systemctl restart docker
   ```

**b) Por qué:**
Los logs del sistema ya ocupan 186.1 MB y crecerán con el tiempo. Docker puede acumular imágenes antiguas (actualmente 3.5 GB con 98% recuperable), contenedores detenidos y volúmenes huérfanos que desperdician espacio. Sin limpieza automática, eventualmente se llenará el disco causando fallos del sistema.

**Evidencia:**
> "Archived and active journals take up 186.1M in the file system."
> "Images          4         3         3.544GB   3.507GB (98%)"

**c) Riesgo si no se hace:**
- **Nivel:** MEDIO
- Crecimiento descontrolado de logs hasta llenar disco
- Acumulación de imágenes Docker obsoletas
- Riesgo de quedarse sin espacio en disco a largo plazo
- Degradación de rendimiento por disco lleno

**d) Impacto de la acción:**
- **Positivo:** Gestión automática de espacio, prevención de llenado de disco
- **Tiempo estimado:** 1 hora implementación
- **Interrupción:** Reinicio de Docker (downtime ~2 minutos)
- **Dificultad:** Baja
- **Ahorro de espacio:** Variable, estimado 1-2 GB recuperables inmediatamente

---

## 7. ACCIONES QUE NO SE RECOMIENDAN EN PRODUCCIÓN Y POR QUÉ

### 1. NO REINICIAR SERVICIOS SIN PLANIFICACIÓN

**Qué NO hacer:**
- `sudo systemctl restart docker` sin previo aviso
- `docker-compose down && docker-compose up` en horario laboral
- Reinicio del servidor con `reboot` sin mantenimiento programado

**Por qué NO hacerlo:**
Los contenedores de Odoo y PostgreSQL están activos con usuarios potencialmente conectados. Un reinicio abrupto causaría:
- Desconexión inmediata de todos los usuarios
- Pérdida de transacciones en curso
- Posible corrupción de datos si hay escrituras activas en PostgreSQL
- Interrupción de trabajos programados (crons de Odoo)

**Evidencia del estado activo:**
> "NAMES          IMAGE                STATUS                 PORTS"
> "odoo-dev       odoo:18.0            Up 3 hours (healthy)"
> "postgres-dev   postgres:16-alpine   Up 3 hours (healthy)"

**Alternativa correcta:**
1. Planificar ventana de mantenimiento
2. Notificar a usuarios con anticipación
3. Deshabilitar nuevos logins en Odoo
4. Esperar que usuarios terminen sesiones activas
5. Verificar que no hay trabajos en ejecución
6. Realizar backup previo
7. Proceder con reinicio

---

### 2. NO MODIFICAR CONFIGURACIÓN DE RED SIN TESTING

**Qué NO hacer:**
- Cambiar MTU del adaptador de red
- Modificar tabla de ruteo sin backup
- Cambiar configuración DNS en producción directamente
- Deshabilitar IPv6 abruptamente
- Modificar configuración de Docker bridge sin planificación

**Por qué NO hacerlo:**
Cualquier error en configuración de red puede dejar el sistema completamente inaccesible. Con pérdida de paquetes del 25% ya detectada, cambios adicionales sin testing podrían empeorar la situación.

**Evidencia de configuración de red crítica:**
> "inet 192.168.1.109/24 metric 100 brd 192.168.1.255 scope global dynamic enp0s3"
> "inet 172.18.0.1/16 brd 172.18.255.255 scope global br-3ae944a7f8ca"

**Riesgo específico:**
Si se pierde conectividad de red, el acceso SSH se cortará y no habrá forma remota de revertir cambios. Se requeriría acceso físico o consola del hipervisor.

**Alternativa correcta:**
1. Documentar configuración actual
2. Crear entorno de testing idéntico
3. Probar cambios en testing primero
4. Tener acceso alternativo (consola) preparado
5. Realizar cambios fuera de horario laboral
6. Tener plan de rollback documentado

---

### 3. NO ELIMINAR IMÁGENES O VOLÚMENES DOCKER SIN VERIFICACIÓN

**Qué NO hacer:**
- `docker system prune -a --volumes` sin verificar
- `docker volume rm` de volúmenes en uso
- `docker rmi` de imágenes de contenedores activos
- Eliminar manualmente directorios de `/var/lib/docker`

**Por qué NO hacerlo:**
Los contenedores de Odoo y PostgreSQL almacenan datos persistentes en volúmenes Docker. Eliminar volúmenes equivocados causaría:
- Pérdida TOTAL de la base de datos PostgreSQL
- Pérdida de archivos adjuntos de Odoo (filestore)
- Pérdida de configuraciones y módulos custom
- Imposibilidad de recuperación sin backup

**Evidencia de volúmenes activos:**
> "Local Volumes   3         3         235.7MB   0B (0%)"

**Riesgo CRÍTICO:**
Los 235.7 MB de volúmenes contienen datos insustituibles del negocio. Su eliminación sería catastrófica.

**Alternativa correcta:**
1. Listar volúmenes: `docker volume ls`
2. Inspeccionar cada volumen: `docker volume inspect <nombre>`
3. Verificar que NO estén en uso: `docker ps -a --filter volume=<nombre>`
4. Realizar backup previo de volúmenes importantes
5. Solo eliminar volúmenes huérfanos confirmados
6. Usar `--filter "dangling=true"` para mayor seguridad

---

### 4. NO MODIFICAR CONFIGURACIÓN DE MEMORIA/SWAP AGRESIVAMENTE

**Qué NO hacer:**
- Establecer `vm.swappiness=0` (deshabilita swap completamente)
- Reducir tamaño de swap sin verificar uso
- Modificar parámetros de memoria sin entender impacto
- Cambiar `vm.overcommit_memory` sin análisis
- Establecer límites de memoria muy restrictivos a contenedores

**Por qué NO hacerlo:**
Con swappiness=0, el kernel nunca usaría swap, lo que puede causar OOM killer (Out of Memory) que termina procesos abruptamente. Dado que PostgreSQL es sensible a terminación abrupta, esto podría causar corrupción de base de datos.

**Evidencia de configuración actual:**
> "vm.swappiness = 10"
> "Swap:          2.0Gi          0B       2.0Gi"

El valor de 10 es apropiado. Valores más bajos son arriesgados.

**Riesgo específico:**
- swappiness=0: PostgreSQL puede ser terminado por OOM killer durante operaciones grandes
- Swap muy pequeño: Sin buffer ante pico temporal de memoria
- Límites de memoria en contenedores: Aplicación puede crash si supera límite

**Alternativa correcta:**
1. Mantener swappiness entre 10-20 para servidores
2. Dimensionar swap entre 1x-2x RAM (actualmente bien con 2 GB)
3. Monitorizar uso de memoria antes de cambios
4. Realizar cambios incrementales
5. Probar bajo carga antes de aplicar permanentemente

---

### 5. NO ACTUALIZAR VERSIONES MAYORES SIN TESTING EXHAUSTIVO

**Qué NO hacer:**
- Actualizar Odoo de 18.0 a 19.0 directamente en producción
- Actualizar PostgreSQL de versión mayor sin plan de migración
- Actualizar Docker/Ubuntu sin verificar compatibilidad
- Aplicar `apt full-upgrade` sin revisión de paquetes
- Actualizar imágenes Docker con `latest` en producción

**Por qué NO hacerlo:**
Odoo y PostgreSQL tienen cambios significativos entre versiones mayores. Una actualización sin planificación puede causar:
- Incompatibilidades de módulos custom
- Cambios en schema de base de datos
- Breaking changes en APIs
- Fallos en módulos de terceros
- Pérdida de funcionalidades

**Evidencia de versiones actuales:**
> "odoo-dev       odoo:18.0            Up 3 hours (healthy)"
> "postgres-dev   postgres:16-alpine   Up 3 hours (healthy)"

**Riesgo específico:**
Odoo es especialmente sensible a actualizaciones. Cada versión mayor requiere proceso de migración de base de datos que puede fallar si hay módulos incompatibles.

**Alternativa correcta:**
1. Crear clon completo del entorno (VM + datos)
2. Probar actualización en clon
3. Ejecutar suite de pruebas completa
4. Verificar todos los módulos custom
5. Revisar CHANGELOG y breaking changes
6. Planificar migración de datos si necesario
7. Tener plan de rollback (backup pre-actualización)
8. Programar actualización fuera de horario laboral
9. Realizar backup inmediato antes de actualizar producción
10. Monitorizar intensamente post-actualización

**Evidencia de riesgo:**
Una actualización fallida de Odoo podría dejar el ERP inoperativo por días mientras se resuelven incompatibilidades.

---

### 6. NO MODIFICAR CONFIGURACIONES DE SEGURIDAD SIN EVALUACIÓN

**Qué NO hacer:**
- Deshabilitar firewall (`ufw disable`) "para probar"
- Abrir PostgreSQL a Internet (0.0.0.0:5432)
- Deshabilitar AppArmor o SELinux
- Ejecutar contenedores como root sin necesidad
- Cambiar permisos a 777 para "solucionar" problemas
- Compartir credenciales de base de datos

**Por qué NO hacerlo:**
El sistema expone servicios críticos:
- Puerto 8069 (Odoo): Contiene datos sensibles del negocio
- Puerto 5432 (PostgreSQL): Acceso directo a toda la base de datos
- Puerto 22 (SSH): Acceso administrativo completo

**Evidencia de puertos expuestos:**
> "tcp   LISTEN 0      4096                0.0.0.0:8069      0.0.0.0:*"
> "tcp   LISTEN 0      4096                0.0.0.0:5432      0.0.0.0:*"

**Riesgo CRÍTICO:**
- PostgreSQL expuesto: Acceso no autorizado a datos sensibles (GDPR)
- Firewall deshabilitado: Ataques de fuerza bruta en SSH
- Permisos laxos: Escalación de privilegios
- Credenciales compartidas: Pérdida de trazabilidad de auditoría

**Alternativa correcta:**
1. Implementar firewall con reglas restrictivas
2. PostgreSQL solo accesible desde red Docker interna
3. Implementar fail2ban para protección SSH
4. Usar certificados SSL/TLS para Odoo
5. Rotar contraseñas regularmente
6. Implementar autenticación de dos factores
7. Limitar acceso SSH por IP si es posible
8. Auditar logs de acceso regularmente

---

## RESUMEN EJECUTIVO

**Estado general:** El sistema está operando de manera óptima con amplio margen de recursos. Los indicadores principales (CPU: 96% idle, RAM: 93% libre, Disco: 90% libre) demuestran un dimensionamiento adecuado para la carga actual.

**Riesgos principales identificados:**
1. Falta de backups automatizados (CRÍTICO)
2. Problemas de conectividad de red (MEDIO-ALTO)
3. Ausencia de monitorización proactiva (MEDIO)
4. Límite de file descriptors bajo (MEDIO)
5. Limpieza de logs no automatizada (BAJO)

**Priorización de acciones:**
1. **Inmediato (24-48h):** Implementar backups automatizados
2. **Corto plazo (1 semana):** Resolver problemas de red y aumentar límite de FDs
3. **Medio plazo (2-4 semanas):** Implementar monitorización y limpieza automatizada

**Conclusión:** El sistema está en condiciones operativas excelentes, pero requiere mejoras en las prácticas de administración (backups, monitorización) para garantizar continuidad de negocio a largo plazo.

---

**Documento generado:** 28 de enero de 2026  
**Analista:** Sistema de Análisis ERP-CRM  
**Próxima revisión recomendada:** 3 meses