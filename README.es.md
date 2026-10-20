# Homelab Docker Hardening — Acceso a Docker con mínimo privilegio (Documentación)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Docker Socket Proxy](https://img.shields.io/badge/docker--socket--proxy-tecnativa-0db7ed.svg)](https://github.com/Tecnativa/docker-socket-proxy)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420.svg)](https://ubuntu.com)

**Solo documentación.** Este repositorio describe cómo se endureció un servidor Ubuntu autoalojado que ejecuta unos 40 servicios con Docker Compose: quién puede hablar con la API de Docker, cómo se aíslan los contenedores, cómo se exponen los servicios y cómo se mantienen los secretos fuera de Git. **No contiene código fuente de terceros**, ni direcciones ni nombres de host reales, ni secretos. Las imágenes de terceros conservan sus licencias (ver [Software de terceros](#software-de-terceros)).

Repositorio complementario: [`homelab-dns-network`](https://github.com/MihaiGabrielLaudoiu/homelab-dns-network) cubre el DNS y la topología de red. Este repositorio no lo repite; lo enlaza donde ambos se tocan.

---

## Por qué

Montar `/var/run/docker.sock` dentro de un contenedor equivale a root en el host. Muchos stacks autoalojados lo hacen sin pensarlo: dashboards, visores de logs, demonios de actualización, proxies inversos. El objetivo era simple:

1. **Nadie recibe el socket crudo salvo que lo necesite de verdad.**
2. **Quien solo lee el estado de Docker obtiene una vista de solo lectura** de la API, no permisos de escritura.
3. **Cada contenedor corre con el mínimo privilegio que sigue funcionando**, y las excepciones quedan documentadas.
4. **La exposición es deliberada**: solo LAN, loopback o un túnel autenticado. Nunca "publicado por defecto".
5. **Los secretos nunca viven en ficheros Compose ni en Git.**

---

## Arquitectura

```mermaid
flowchart LR
    subgraph Internet
        U[Usuario remoto]
    end
    subgraph LAN[Red doméstica]
        C[Dispositivo cliente]
    end
    subgraph Host[Host Ubuntu]
        T[cloudflared<br/>túnel saliente]
        TS[tailscale<br/>red overlay]
        subgraph AppNet[app_network — bridge]
            DSP[docker-socket-proxy<br/>solo GET, POST=0]
            DZ[dozzle / dashboards<br/>vistas de solo lectura]
            APPS[Servicios de aplicación]
        end
        subgraph Isolated[Redes por stack]
            AG[agents-net]
            BR[browser-net]
        end
        WT[watchtower<br/>demonio de actualización]
        SOCK[(/var/run/docker.sock)]
    end

    U -->|HTTPS vía túnel + auth| T --> APPS
    C -->|solo LAN| APPS
    TS -.->|administración| Host
    DZ -->|tcp, API de lectura| DSP
    DSP -->|montaje ro| SOCK
    WT -->|montaje rw — excepción documentada| SOCK
    AG --- APPS
    BR --- APPS
```

Propiedades clave:

- **Un único punto** habla con la API de Docker en nombre de las herramientas de solo lectura: `docker-socket-proxy`.
- **Redes por stack** (agentes, automatización de navegador, gateway de IA) separadas de la red general de aplicaciones, para que un servicio comprometido no alcance al resto.
- **Solo el túnel** es accesible desde Internet; lo demás es LAN u overlay.

---

## Antes / después

Los números salen de `docker inspect` y de comparar el fichero Compose antes y después del cambio. Son recuentos de líneas, no una auditoría formal.

| Área | Antes | Después | Por qué importa |
|---|---|---|---|
| Proxy de la API de Docker | Corría con `privileged: true` | Sin privilegios, `POST=0` | Un proxy privilegiado anula el sentido del proxy |
| Montajes del socket | Varios contenedores montaban el socket | Solo el proxy (`:ro`); una excepción `rw` documentada (watchtower) | Menos piezas con acceso equivalente a root del host |
| Superficie de la API del proxy | Sin restringir | `CONTAINERS`, `IMAGES`, `NETWORKS`, `INFO`, `STATS` = 1; `POST` = 0 | Inventario de solo lectura, sin crear, ejecutar ni borrar |
| Redes | Una red de aplicaciones plana | Red de aplicaciones más redes dedicadas por stack | El radio de impacto de un servicio comprometido es menor |
| `no-new-privileges` | 14 apariciones en el backup zero-trust | 19 apariciones en el fichero vivo | Impide escalar privilegios vía setuid dentro del contenedor |
| Logs | Driver por defecto en la mayoría | Driver `local` con límite de tamaño en 9 apariciones | Menos riesgo de llenar disco y de filtrar logs |
| Secretos | Ficheros de entorno mayoritariamente `600` | Mismo patrón, **7 literales pendientes** en un fichero Compose (ver abajo) | Un secreto en el historial de Git es permanente |
| Exposición | Muchos servicios con puertos no-loopback | Aún ~17 servicios en direcciones no-loopback (pendiente); el objetivo es LAN o solo túnel | La exposición directa es la vía de ataque más barata |

---

## Cambios, en lenguaje llano

### 1. La API de Docker pasa por un proxy

`tecnativa/docker-socket-proxy` se coloca delante del socket. Se monta en solo lectura y expone solo los grupos de API que necesitan las herramientas de lectura (contenedores, imágenes, redes, estadísticas, info). Los verbos de escritura se desactivan con `POST=0`. Los dashboards que solo *muestran* el estado apuntan al proxy por la red interna, nunca al socket.

### 2. El arreglo "zero trust"

Los backups de Compose de octubre de 2026 muestran el proxy con `privileged: true`, y el backup zero-trust anterior muestra lo mismo. El fichero vivo ya no lo tiene. Frente a esos backups, la configuración actual:

- quita `privileged` del proxy (el contenedor en ejecución reporta `Privileged=false`);
- monta el socket en solo lectura en el proxy y desactiva los endpoints de escritura (`POST=0`);
- hace que los dashboards de solo lectura apunten al proxy en lugar del socket;
- mantiene watchtower sobre el socket crudo, porque necesita recrear contenedores. Es una **excepción conocida y documentada**.

El fichero Compose vivo se modificó por última vez el 2026-11-11.

### 3. Segmentación de red

- `app_network` es un bridge sencillo para el stack general.
- Las redes específicas (gateway de agentes, navegador headless, gateway de IA) son redes `external` que pertenecen a su propio proyecto Compose. Cada servicio se une solo a la red que necesita.
- El modo de red `host` se usa solo donde un servicio necesita las interfaces del host (el conector del túnel y el cliente de la red overlay). Cada uso es una excepción deliberada.

### 4. Mínimo privilegio por contenedor

Aplicado donde la imagen lo permite:

- `security_opt: [no-new-privileges:true]`
- `user: <uid>:<gid>` explícito en servicios con imágenes que corren sin root
- `restart: unless-stopped` y healthchecks en servicios con estado
- `logging` con driver acotado

Pendiente: `cap_drop: [ALL]` y `read_only: true` **no** están aplicados de forma general. Varias imágenes necesitan rutas escribibles o capacidades, y cada una requiere una lista de excepciones probada antes de poder imponerlo.

### 5. Política de exposición (objetivo)

- Las interfaces de administración deberían enlazar a loopback o a una dirección LAN, no a todas las interfaces.
- El acceso público debería pasar solo por el túnel saliente, detrás de una capa de autenticación.
- La administración remota debería usar la red overlay, no un puerto reenviado.
- El reenvío de puertos en el router hacia servicios Docker no forma parte del diseño.

El estado de este objetivo está en [Trabajo pendiente](#trabajo-pendiente-estado-honesto).

### 6. Visibilidad del firewall del host

Las reglas del host se gestionan con UFW. Un pequeño script exporta el estado de UFW en solo lectura a un fichero JSON que lee un dashboard local. Ejecuta `ufw status` mediante `sudo -n` no interactivo, así que nunca pide contraseña y nunca cambia reglas. Las reglas en sí no se publican aquí.

### 7. Secretos

- Los valores viven en ficheros de entorno con modo `600`, propiedad del usuario del servicio, fuera de cualquier repositorio Git.
- Los ficheros Compose referencian `${VAR}` y nunca contienen los valores.
- Los backups de los ficheros Compose se conservan, pero solo en local y no se suben.
- Un secreto que llegó a confirmarse en Git se considera comprometido y se rota; no basta con borrarlo.

---

## Checklist de hardening (reutilizable)

Copia esto a tu propio repo y marca por servicio.

**API de Docker**
- [ ] Ningún contenedor monta `/var/run/docker.sock` salvo que figure en el fichero de excepciones
- [ ] Los consumidores de solo lectura usan un proxy del socket con `POST=0`
- [ ] El propio proxy no es `privileged`
- [ ] El proxy solo es alcanzable desde las redes que lo necesitan

**Runtime de contenedores**
- [ ] `security_opt: [no-new-privileges:true]`
- [ ] `user:` no root donde la imagen lo soporte
- [ ] `cap_drop: [ALL]` con `cap_add` solo para necesidades documentadas
- [ ] `read_only: true` con `tmpfs` para rutas temporales, donde se haya probado
- [ ] `mem_limit` / `pids_limit` en servicios que puedan desbocarse

**Red**
- [ ] Una red por stack; ningún servicio en todas las redes
- [ ] Nada de `network_mode: host` salvo el conector del túnel
- [ ] Interfaces de administración en loopback o LAN, no en `0.0.0.0`
- [ ] Sin reenvío de puertos del router hacia servicios Docker

**Secretos**
- [ ] Sin contraseñas ni tokens literales en ficheros Compose (`grep` en CI o pre-commit)
- [ ] Ficheros de entorno `600`, fuera del repo y listados en `.gitignore`
- [ ] Rotación de secretos tras cualquier commit accidental

**Operación**
- [ ] Healthchecks en servicios con estado
- [ ] Rotación de logs configurada
- [ ] Backup del Compose antes de cada cambio, con nombre fechado
- [ ] Actualizaciones de imagen revisadas (tags fijados en servicios críticos)

---

## Stack y herramientas

| Componente | Función |
|---|---|
| Docker Engine + Compose v2 | Runtime |
| `tecnativa/docker-socket-proxy` | API de Docker filtrada y mayoritariamente de solo lectura |
| `cloudflared` | Túnel solo saliente para las pocas rutas públicas |
| `tailscale` | Acceso overlay para administración |
| UFW | Firewall del host (exportación de estado en solo lectura) |
| Watchtower | Demonio de actualización de imágenes (excepción documentada de socket `rw`) |

---

## Ficheros de este repo

| Fichero | Propósito |
|---|---|
| [`docker-compose.example.yml`](docker-compose.example.yml) | Patrón sanitizado: proxy del socket, servicio endurecido, red por stack |
| [`.env.example`](.env.example) | Solo variables con placeholders |
| [`LICENSE`](LICENSE) | AGPL-3.0 para la documentación |

---

## Trabajo pendiente (estado honesto)

Detectado durante la revisión, aún sin corregir:

- El contenedor del proxy no define todavía `cap_drop`, `no-new-privileges` ni `read_only` (comprobado con `docker inspect`).
- Siguen existiendo siete literales con aspecto de secreto en un fichero Compose; pasarán a ficheros de entorno.
- Algunos ficheros de entorno no están en `600` todavía (legibles por grupo u otros).
- Unos 17 servicios siguen publicando puertos en una dirección no-loopback. Cada uno necesita una decisión: mantener en LAN, enlazar a loopback o pasar detrás del túnel.
- Watchtower mantiene un socket escribible. Se evalúan alternativas (actualizaciones manuales programadas o un actualizador solo por API).

---

## Capturas

No se incluyen capturas de interfaces. Los dashboards muestran nombres de host y direcciones privadas, y el valor de este repo está en las decisiones de configuración, que los diagramas y tablas recogen sin exponer el entorno.

---

## Origen / configuración en este servidor

- El contenedor del proxy del socket se creó el **2026-10-20** (campo `Created` de `docker inspect`). Esa fecha es el commit inicial de este repo.
- Los backups de Compose de octubre de 2026 recogen la configuración anterior al cambio, y el fichero vivo se modificó el 2026-11-11.
- Toda la verificación fue de solo lectura (`docker ps`, `docker inspect`, `diff`, `grep`, `stat`). No se reinició ningún contenedor y no se editó ningún fichero de configuración durante la revisión.

---

## Software de terceros

Docker, Docker Compose, `tecnativa/docker-socket-proxy` (MIT), cloudflared (Apache-2.0), Tailscale (las licencias de cliente varían), UFW (GPL-2.0), Watchtower (MIT) y las imágenes de aplicación listadas en el fichero Compose del servidor pertenecen a sus respectivos autores. **Este repositorio no incluye ni redistribuye su código fuente.** Documenta decisiones de configuración tomadas por el dueño de este homelab.

## Aviso

Documentación con fines educativos y de referencia. Revisa cada ajuste frente a tu propio modelo de amenazas antes de reutilizarlo. Nada de esto sustituye a una auditoría de seguridad.

## Licencia

Documentación: [AGPL-3.0](LICENSE).
