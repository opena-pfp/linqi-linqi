# DHCP

### 1. Introducción al servicio

#### ¿Qué es?

El **DHCP** (_Dynamic Host Configuration Protocol_ o Protocolo de Configuración Dinámica de Host) es un protocolo de red cliente-servidor que asigna automáticamente a los dispositivos conectados una dirección IP disponible dentro de un rango definido, junto con su máscara de subred, puerta de enlace predeterminada y servidores DNS.

#### ¿Por qué es necesario?

En la **Red 1 — Clientes (`10.0.10.0/24`)**, los equipos de usuario que acceden a la plataforma de Audio Mastering se conectan de forma dinámica. El servicio DHCP es indispensable para:

* Evitar la configuración manual de red en cada equipo cliente.
* Prevenir conflictos de direcciones IP duplicadas en la red.
* Entregar automáticamente la IP del servidor DNS interno (`10.0.10.2`) a todos los clientes para que puedan resolver `app.linqi-linqi.lan` desde el primer segundo.

#### ¿Dónde hay información oficial?

* **Guía oficial DHCP en Pi-hole:** [https://docs.pi-hole.net/guides/dns/dhcp/](https://docs.pi-hole.net/guides/dns/dhcp/)
* **Estándar RFC 2131 (Dynamic Host Configuration Protocol):** [https://datatracker.ietf.org/doc/html/rfc2131](https://datatracker.ietf.org/doc/html/rfc2131)

#### Extras

* **Alcance limitado a Red 1:** El servicio DHCP opera **únicamente** en la subred de clientes (`10.0.10.0/24`). Las redes de Infraestructura (`10.0.20.0/24`) y Servidores/DMZ (`10.0.30.0/24`) utilizan exclusivamente **direccionamiento IP estático** para garantizar la disponibilidad constante de los servicios.
* **Tiempo de concesión (Lease Time):** Configurado a `24 horas`, equilibrando la estabilidad de sesión para los usuarios que editan pistas de audio con la rotación eficiente de direcciones.

***

### 2. Instalación y configuración

#### Detalles de la MV

El servicio DHCP se ejecuta integrado dentro de la misma máquina virtual de infraestructura de red que aloja el DNS:

| Parámetro              | Valor configurado                                     |
| ---------------------- | ----------------------------------------------------- |
| **Servidor**           | `ns1.linqi-linqi.lan` (`10.0.10.2`)                   |
| **Sistema operativo**  | Ubuntu Server 24.04 LTS + Pi-hole                     |
| **Subred**             | Red 1 — Clientes (`10.0.10.0/24`)                     |
| **Rango de concesión** | `10.0.10.100` – `10.0.10.200` (101 hosts disponibles) |
| **Gateway**            | `10.0.10.1`                                           |
| **DNS**                | `10.0.10.2`                                           |

#### Pasos a seguir

1. **Desactivar cualquier servidor DHCP previo en la red virtual:**
   * En el hipervisor (VirtualBox / VMware), comprobar que el servidor DHCP integrado para la red interna `LAN1_Clientes` esté deshabilitado.
2. **Habilitar DHCP en el panel de Pi-hole:**
   * Acceder a `http://pihole.linqi-linqi.lan/admin` (o `http://10.0.10.2/admin`).
   * Navegar a **Settings > DHCP**.
   * Marcar la casilla _**DHCP server enabled**_.
3. **Definir parámetros del ámbito (**_**Scope**_**):**
   * _Range of IP addresses to hand out_**:**&#x20;
     * From `10.0.10.100` to `10.0.10.200`.
   * _Router (gateway) IP address_**:**&#x20;
     * `10.0.10.1`.
   * _**Pi-hole domain name**_**:**&#x20;
     * `linqi-linqi.lan`.
   * _**DHCP lease time**_**:**&#x20;
     * `24` hours.
4. **Guardar y verificar concesiones activas:**
   * Pulsar _**Save**_ en la parte inferior.
   * Encender la MV Cliente y comprobar en la sección _**Currently active DHCP leases**_ de Pi-hole que aparece la MAC del cliente con una IP del rango `.100`–`.200`.
   *   En el cliente Ubuntu, verificar la concesión por terminal:

       ```bash
       ip a
       ip route
       resolvectl status
       ```

***

### 3. Incidencias

| Incidencia Detectada                                          | Causa                                                                                         | Solución Aplicada                                                                                                                                     |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **El cliente recibe una IP fuera de rango (ej. `10.0.2.15`)** | La tarjeta de red de la MV cliente estaba en modo NAT o el DHCP del hipervisor seguía activo. | Se cambió el adaptador de red del cliente a la red interna `LAN1_Clientes` y se desactivó el DHCP nativo del hipervisor.                              |
| **El cliente obtiene IP pero no navega fuera de su subred**   | El campo _Router (gateway)_ en Pi-hole estaba vacío o apuntaba a `.2` en lugar de `.1`.       | Se corrigió el parámetro Gateway en **Settings > DHCP** a `10.0.10.1` y se renovó la concesión en el cliente con `sudo dhclient -r && sudo dhclient`. |
