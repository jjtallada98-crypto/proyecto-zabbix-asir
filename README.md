# Servidor de Monitorización con Zabbix 7.0 LTS

> Proyecto Final del ciclo formativo de grado superior **ASIR** (Administración de Sistemas Informáticos en Red).

Despliegue de un servidor de monitorización de infraestructura basado en **Zabbix 7.0 LTS**, montado sobre una máquina virtual con **Ubuntu Server 24.04 LTS**, usando **MariaDB** como base de datos y **Apache + PHP** como servidor web para el panel de administración.

---

## Índice

- [Objetivo del proyecto](#objetivo-del-proyecto)
- [Arquitectura](#arquitectura)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Requisitos previos](#requisitos-previos)
- [Fase 1 — Entorno de virtualización](#fase-1--entorno-de-virtualización)
- [Fase 2 — Instalación de Ubuntu Server](#fase-2--instalación-de-ubuntu-server)
- [Fase 3 — Base de datos (MariaDB)](#fase-3--base-de-datos-mariadb)
- [Fase 4 — Instalación de Zabbix](#fase-4--instalación-de-zabbix)
- [Fase 5 — Importación del esquema](#fase-5--importación-del-esquema)
- [Fase 6 — Configuración y arranque](#fase-6--configuración-y-arranque)
- [Fase 7 — Configuración por el frontend web](#fase-7--configuración-por-el-frontend-web)
- [Resultado final](#resultado-final)
- [Posibles mejoras](#posibles-mejoras)

---

## Objetivo del proyecto

Montar desde cero un sistema de **monitorización proactiva** de infraestructura TI. La idea clave es pasar de una administración *reactiva* ("se ha caído el servidor, a ver qué pasó") a una administración *proactiva* ("el disco va por el 85%, lo soluciono antes de que reviente").

Todo el despliegue se realiza dentro de una máquina virtual, de forma que el sistema anfitrión (Windows 11) no se ve afectado en ningún momento, aun disponiendo de un único disco físico.

## Arquitectura

El proyecto se apoya en la **virtualización** para aislar completamente el servidor del equipo anfitrión.

```
┌─────────────────────────────────────────────┐
│  EQUIPO ANFITRIÓN (Windows 11)               │
│                                              │
│   ┌───────────────────────────────────────┐ │
│   │  VirtualBox                           │ │
│   │  ┌─────────────────────────────────┐  │ │
│   │  │  VM: Zabbix-Server              │  │ │
│   │  │  Ubuntu Server 24.04 LTS        │  │ │
│   │  │                                 │  │ │
│   │  │  ┌───────────┐  ┌────────────┐  │  │ │
│   │  │  │ Zabbix    │  │ Apache +   │  │  │ │
│   │  │  │ Server    │  │ PHP        │  │  │ │
│   │  │  └─────┬─────┘  └─────┬──────┘  │  │ │
│   │  │        │              │         │  │ │
│   │  │     ┌──┴──────────────┴──┐      │  │ │
│   │  │     │     MariaDB        │      │  │ │
│   │  │     └────────────────────┘      │  │ │
│   │  └─────────────────────────────────┘  │ │
│   └───────────────────────────────────────┘ │
│                                              │
│   Red NAT (10.0.2.0/24) → salida a internet  │
│   Red Host-Only (192.168.56.0/24) → panel web│
└─────────────────────────────────────────────┘
```

**Configuración de red (doble adaptador):**

| Adaptador | Tipo | Red | Función |
|-----------|------|-----|---------|
| Adaptador 1 | NAT | 10.0.2.0/24 | Salida a internet de la VM (descargas, actualizaciones) |
| Adaptador 2 | Host-Only | 192.168.56.0/24 | Red privada anfitrión ↔ VM (acceso al panel web) |

## Tecnologías utilizadas

- **VirtualBox** — Hipervisor de tipo 2 para la virtualización.
- **Ubuntu Server 24.04 LTS (Noble Numbat)** — Sistema operativo del servidor.
- **Zabbix 7.0 LTS** — Solución de monitorización (versión de soporte extendido hasta 2029).
- **MariaDB 10.11** — Sistema gestor de base de datos.
- **Apache 2 + PHP 8.3** — Servidor web para el frontend.

## Requisitos previos

- Equipo con soporte de virtualización (Intel VT-x / AMD-V) activado en la BIOS.
- Mínimo 8 GB de RAM (se recomiendan 16 GB).
- ~40 GB de espacio libre en disco.

---

## Fase 1 — Entorno de virtualización

Se instala VirtualBox y se crea la máquina virtual con los siguientes recursos:

- **Nombre:** `Zabbix-Server`
- **RAM:** 4096 MB (ampliable a 6144 MB)
- **CPUs:** 2
- **Disco:** 40 GB (dinámico)
- **Red:** Adaptador 1 en NAT + Adaptador 2 en Host-Only

> **Por qué virtualización:** la VM está encapsulada en archivos y solo ve hardware emulado, por lo que no puede dañar el sistema anfitrión. No requiere particionar el disco ni configurar arranque dual.

<!-- Captura: creación de la VM en VirtualBox -->

## Fase 2 — Instalación de Ubuntu Server

Se instala **Ubuntu Server 24.04 LTS** (sin escritorio gráfico, administración por terminal, como un servidor real). Puntos destacados de la instalación:

- Distribución de teclado: **Spanish**.
- Particionado: disco completo con `ext4`, sin LVM (para aprovechar los 40 GB completos).
- Instalación del servidor **OpenSSH** para administración remota.
- Sin Ubuntu Pro (no necesario en entorno de laboratorio).

Tras la instalación, se actualiza el sistema:

```bash
sudo apt update
sudo apt upgrade -y
```

<!-- Captura: sistema Ubuntu arrancado e inicio de sesión -->

## Fase 3 — Base de datos (MariaDB)

Instalación del gestor de base de datos:

```bash
sudo apt install mariadb-server -y
```

Aseguramiento de la instalación (elimina usuarios anónimos, base de datos de prueba y configura la contraseña de root):

```bash
sudo mysql_secure_installation
```

Creación de la base de datos y el usuario específico de Zabbix (principio de mínimo privilegio):

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'TU_CONTRASEÑA';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
QUIT;
```

> El juego de caracteres `utf8mb4` con `COLLATE utf8mb4_bin` es un **requisito obligatorio** de Zabbix.

## Fase 4 — Instalación de Zabbix

Se añade el repositorio oficial de Zabbix (para obtener la versión LTS actual en lugar de la más antigua incluida en Ubuntu):

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-2+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_7.0-2+ubuntu24.04_all.deb
sudo apt update
```

Instalación de los componentes de Zabbix:

```bash
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y
```

| Paquete | Función |
|---------|---------|
| `zabbix-server-mysql` | Motor de Zabbix (recoge datos, procesa, alerta) |
| `zabbix-frontend-php` | Panel web (interfaz PHP) |
| `zabbix-apache-conf` | Configuración para el servidor web Apache |
| `zabbix-sql-scripts` | Scripts SQL con la estructura de la base de datos |
| `zabbix-agent` | Agente para monitorizar el propio servidor |

## Fase 5 — Importación del esquema

Se importa la estructura inicial (203 tablas) en la base de datos, descomprimiendo el script SQL oficial y canalizándolo (*pipe*) hacia MariaDB:

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

Comprobación de que las tablas se han creado correctamente:

```bash
mysql -uzabbix -p zabbix -e "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='zabbix';"
# Resultado esperado: 203
```

## Fase 6 — Configuración y arranque

Se configura la contraseña de la base de datos en el archivo del servidor Zabbix:

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

Parámetros relevantes:

```ini
DBName=zabbix
DBUser=zabbix
DBPassword=TU_CONTRASEÑA
```

Arranque y habilitación de los servicios (para que inicien automáticamente):

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

Verificación del estado:

```bash
sudo systemctl status zabbix-server zabbix-agent apache2 --no-pager
# Buscar: Active: active (running)
```

<!-- Captura: servicios active (running) -->

## Fase 7 — Configuración por el frontend web

Se accede al asistente de instalación web desde el navegador del equipo anfitrión, usando la IP de la red Host-Only:

```
http://192.168.56.101/zabbix
```

Pasos del asistente:

1. **Welcome** — Selección de idioma.
2. **Check of pre-requisites** — Verificación de dependencias (todo `OK`).
3. **Configure DB connection** — Datos de conexión a la base de datos.
4. **Settings** — Nombre del servidor y zona horaria.
5. **Pre-installation summary** — Resumen de la configuración.
6. **Install** — Finalización.

Credenciales por defecto del primer acceso (**cambiar tras el primer login**):

- **Usuario:** `Admin`
- **Contraseña:** `zabbix`

<!-- Captura: asistente web de Zabbix -->
<!-- Captura: dashboard principal de Zabbix funcionando -->

## Resultado final

Servidor de monitorización Zabbix completamente operativo y accesible desde el navegador del equipo anfitrión, con el propio servidor monitorizándose a sí mismo a través del agente local.

<!-- Captura: dashboard con el host "Zabbix server" monitorizado -->

## Posibles mejoras

- [ ] Añadir un host adicional monitorizado (ej. el propio equipo Windows con el agente de Zabbix).
- [ ] Configurar alertas por correo electrónico (ej. aviso al superar el 80 % de uso de disco).
- [ ] Diseñar un dashboard personalizado con gráficas.
- [ ] Configurar cifrado HTTPS (SSL) para el acceso al panel.
- [ ] Documentar una estrategia de copias de seguridad de la base de datos.
- [ ] Monitorización de dispositivos de red mediante SNMP.

---

## Notas de seguridad

> ⚠️ Este proyecto está pensado para un **entorno de laboratorio**. En un entorno de producción se deberían reforzar aspectos como: contraseñas robustas, cifrado HTTPS, reglas de firewall (UFW), y acceso restringido por SSH mediante claves.

---

*Proyecto realizado como parte del ciclo formativo ASIR.*
