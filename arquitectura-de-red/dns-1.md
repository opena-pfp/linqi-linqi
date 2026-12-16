# DNS

### 1. Introducción al servicio

#### ¿Qué es?

El **DNS** (_Domain Name System_ o Sistema de Nombres de Dominio) es un sistema jerárquico y distribuido que traduce nombres de dominio legibles para las personas (como `app.linqi-linqi.lan`) en direcciones IP numéricas comprensibles por los equipos de red (como `10.0.30.2`).

#### ¿Por qué es necesario?

En nuestra infraestructura, existen múltiples servidores repartidos en distintas subredes (`10.0.10.0/24`, `10.0.20.0/24` y `10.0.30.0/24`). El servicio DNS permite:

* Acceder a la aplicación web (`app.linqi-linqi.lan`), la API (`api.linqi-linqi.lan`) y el panel de administración (`pihole.linqi-linqi.lan`) sin memorizar direcciones IP.
* Facilitar cambios futuros de direccionamiento IP en los servidores sin afectar a los clientes ni al código del frontend.
* Filtrar resoluciones externas no deseadas y mejorar la velocidad de consulta mediante caché local.

#### ¿Dónde hay información oficial?

* **Documentación oficial de Pi-hole:** [https://docs.pi-hole.net/](https://docs.pi-hole.net/)
* **Documentación técnica de dnsmasq (motor DNS/DHCP subyacente):** [https://thekelleys.org.uk/dnsmasq/doc.html](https://thekelleys.org.uk/dnsmasq/doc.html)
* **Estándar RFC 1035 (Domain Names - Implementation and Specification):** [https://datatracker.ietf.org/doc/html/rfc1035](https://datatracker.ietf.org/doc/html/rfc1035)

#### Extras

* **Zona interna `.lan`:** Se ha elegido el dominio raíz `linqi-linqi.lan` en lugar de `.local` para evitar conflictos con el servicio **mDNS / Avahi** (`systemd-resolved`) que incorporan los sistemas Ubuntu por defecto.
* **Resolución hacia Internet (**_**Upstream DNS**_**):** Para dominios externos a la red local, Pi-hole reenvía las peticiones hacia servidores públicos seguros como Cloudflare (`1.1.1.1`) o Google (`8.8.8.8`).

***

### 2. Instalación y Configuración

#### Detalles de la MV

| Parámetro                   | Valor Configurado                            |
| --------------------------- | -------------------------------------------- |
| **Nombre de host (FQDN)**   | `ns1.linqi-linqi.lan`                        |
| **Sistema Operativo**       | Ubuntu Server 24.04 LTS                      |
| **Recursos asignados**      | 1 vCPU, 1 GB RAM, 20 GB Disco                |
| **Adaptador de red**        | Red Interna `LAN1_Clientes` (`10.0.10.0/24`) |
| **Dirección IP (Estática)** | `10.0.10.2`                                  |
| **Máscara**                 | `255.255.255.0`                              |
| **Gateway**                 | `10.0.10.1`                                  |

#### Pasos a seguir

1.  **Actualizar el sistema e instalar Pi-hole mediante el script oficial:**

    ```bash
    sudo apt update && sudo apt upgrade -y
    curl -sSL https://install.pi-hole.net | bash
    ```
2. **Asistente de instalación:**
   * Seleccionar la interfaz de red asociada a `10.0.10.2`.
   * Confirmar la IP estática (`10.0.10.2/24`) y gateway (`10.0.10.1`).
   * Elegir servidor DNS Upstream (ej. `Cloudflare 1.1.1.1`).
   * Instalar la interfaz web de administración (`Admin Web Interface`).
3.  **Configurar contraseña de acceso al panel web:**

    ```bash
    sudo pihole setpassword
    ```
4. **Registrar los dominios internos de la infraestructura:**
   * Acceder desde un navegador a `http://10.0.10.2/admin`.
   * Dirigirse al menú lateral **Local DNS > DNS Records**.
   * Añadir cada dominio (`app.linqi-linqi.lan`, `api.linqi-linqi.lan`, `db.linqi-linqi.lan`, `pihole.linqi-linqi.lan`, `ns1.linqi-linqi.lan`, `samba.linqi-linqi.lan`, `backup.linqi-linqi.lan`) apuntando a su IP estática correspondiente.
5.  **Verificación desde el equipo cliente:**

    ```bash
    nslookup app.linqi-linqi.lan 10.0.10.2
    dig pihole.linqi-linqi.lan
    ```

> **Captura recomendada para GitBook:** Inserta aquí una captura de pantalla de la tabla **Local DNS > DNS Records** en el panel web de Pi-hole y otra de la terminal del cliente ejecutando `nslookup app.linqi-linqi.lan`.

***

### 3. Incidencias

| Incidencia Detectada                                  | Causa                                                                                                   | Solución Aplicada                                                                                                                               |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Conflicto con el puerto 53 durante la instalación** | El servicio nativo `systemd-resolved` de Ubuntu ocupa el puerto `53/UDP` en `127.0.0.53`.               | Se desactivó el stub listener editando `/etc/systemd/resolved.conf` (`DNSStubListener=no`) y reiniciando el servicio antes de arrancar Pi-hole. |
| **El cliente no resuelve dominios `.local`**          | Inicialmente se probó `.local`, pero Ubuntu lo intercepta mediante mDNS multicast sin consultar al DNS. | Se migró toda la zona interna al sufijo `.lan` (`linqi-linqi.lan`).                                                                             |
| **Consultas desde otras subredes bloqueadas**         | Por seguridad, Pi-hole solo responde peticiones de su misma subred (`eth0`) por defecto.                | En **Settings > DNS > Interface settings**, se activó la opción **Permit all origins** (protegida por nuestro firewall interno).                |
