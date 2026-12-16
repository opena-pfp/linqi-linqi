# Tecnologías utilizadas

El desarrollo y despliegue de la plataforma web de **Audio Mastering** se apoya en una arquitectura dividida en tres capas: aplicación web, servicios de red e infraestructura virtualizada.

### 1. WebApp

| Frontend (Interfaz / Procesamiento)                                                                                           | Backend                                                                             | Servidor Web                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------- |
| HTML5, CSS3, JavaScript / React y Web Audio API                                                                               | Node.js (API REST) y PostgreSQL                                                     | Nginx                         |
| Procesamiento en tiempo real de archivos **MP3** mediante efectos encadenados y sistema de pop-ups y desplegables educativos. | Gestionar usuarios, presets de masterización, glosario técnico y guías paso a paso. | Servidor web y proxy inverso. |

### 2. Infraestructura y servicios de red

<table><thead><tr><th width="183">Router/Firewall</th><th width="203">Servidor DNS/DHCP</th><th width="147">Cliente de pruebas</th><th width="197">Servicios planificados (Próximas fases)</th></tr></thead><tbody><tr><td>Ubuntu Server 24.04 LTS</td><td>Pi-hole (Ubuntu Server 24.04 LTS)</td><td>Ubuntu Desktop</td><td><ul><li>SAMBA</li><li>Backups</li></ul></td></tr><tr><td>Aislar las 3 subredes internas y gestionar el acceso NAT hacia Internet (WAN)</td><td>Asignación dinámica de direcciones IP en la subred de clientes y resolución de dominios internos bajo la zona <code>linqi-linqi.lan</code></td><td>-</td><td>Servidor de archivos compartidos y sistema automatizado de copias de seguridad.</td></tr><tr><td></td><td></td><td></td><td></td></tr></tbody></table>
