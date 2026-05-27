# Módulo 5: Ejercicios de Servicios de Red

## Ejercicio 5.1: Configuración de Servidor DHCP

### Objetivo
Configurar un router como servidor DHCP para una red LAN.

### Escenario
- Red: 192.168.1.0/24
- Gateway: 192.168.1.1
- Rango DHCP: 192.168.1.11 - 192.168.1.254
- DNS: 8.8.8.8, 8.8.4.4
- Dominio: empresa.local
- Lease: 7 días

### Instrucciones
1. Configure el router como servidor DHCP
2. Excluya las direcciones 192.168.1.1 - 192.168.1.10
3. Cree un pool DHCP con los parámetros indicados
4. Verifique la configuración
5. Pruebe que un PC obtiene IP automáticamente

## Ejercicio 5.2: Configuración de PAT (NAT Overload)

### Objetivo
Configurar NAT para permitir que múltiples dispositivos accedan a Internet.

### Topología
```
[LAN: 192.168.1.0/24] --- [Router] --- [Internet]
                              |
                        IP Pública: 203.0.113.1
```

### Escenario
- Red interna: 192.168.1.0/24
- Interfaz interna: FastEthernet0/0
- Interfaz externa: Serial0/0/0 (203.0.113.1/30)
- Usar PAT para compartir la IP pública

### Instrucciones
1. Configure una ACL para identificar la red interna
2. Configure PAT usando la interfaz externa
3. Defina las interfaces inside y outside
4. Verifique el funcionamiento de NAT

## Ejercicio 5.3: Configuración de ACLs Extended

### Objetivo
Crear ACLs para controlar el tráfico de red.

### Escenario
Requisitos de seguridad:
- Permitir HTTP (80) y HTTPS (443) desde LAN hacia Internet
- Permitir DNS (53) UDP desde LAN
- Permitir ICMP (ping) desde LAN
- Denegar todo tráfico desde la red 192.168.2.0/24 hacia LAN
- Permitir SSH solo desde 192.168.1.100 hacia el router
- Denegar todo lo demás

### Instrucciones
1. Cree ACL extended para tráfico LAN-Internet
2. Cree ACL para controlar acceso SSH al router
3. Aplique las ACLs a las interfaces correspondientes
4. Verifique el funcionamiento

## Ejercicio 5.4: Laboratorio de NAT y DHCP

### Objetivo
Integrar DHCP y NAT en una red corporativa.

### Topología
```
[PCs] --- [Switch] --- [Router] --- [ISP]
  |                     |
192.168.1.0/24     203.0.113.0/30
```

### Escenario
- El router debe proveer DHCP a los PCs
- El router debe hacer NAT para acceso a Internet
- El ISP asigna IP dinámica por DHCP en la interfaz WAN

### Instrucciones
1. Configure DHCP para la red interna
2. Configure PAT para la red interna
3. Configure la interfaz WAN para obtener IP por DHCP del ISP
4. Verifique que los PCs obtienen IP y pueden navegar

## Ejercicio 5.5: Configuración de SNMP y Syslog

### Objetivo
Configurar monitoreo y logging de red.

### Escenario
- Servidor SNMP: 192.168.1.100
- Servidor Syslog: 192.168.1.101
- Comunidad SNMP: EMPRESA_RO (solo lectura)
- Ubicación: "Sala de Servidores Principal"
- Contacto: "admin@empresa.com"

### Instrucciones
1. Configure SNMPv2c con la comunidad especificada
2. Configure ubicación y contacto
3. Configure servidor syslog
4. Establezca nivel de logging informational
5. Verifique la configuración

## Ejercicio 5.6: Configuración de NTP

### Objetivo
Sincronizar la hora del router con servidores NTP.

### Escenario
- Servidor NTP primario: pool.ntp.org
- Servidor NTP secundario: 192.168.1.100
- Zona horaria: América/Bogotá (UTC-5)

### Instrucciones
1. Configure los servidores NTP
2. Establezca la zona horaria
3. Verifique la sincronización
4. Configure timestamps para logs

## Ejercicio 5.7: Laboratorio Completo de Servicios

### Objetivo
Integrar todos los servicios de red en una configuración completa.

### Topología
```
[PCs VLAN10] --- [Switch] --- [Router] --- [Internet]
[PCs VLAN20] ---     |          |
                   trunk      PAT
```

### Escenario
- VLAN 10: 192.168.10.0/24 (DHCP)
- VLAN 20: 192.168.20.0/24 (DHCP)
- Router hace router-on-a-stick
- PAT para acceso a Internet
- ACL para permitir solo HTTP, HTTPS, DNS
- SNMP para monitoreo
- NTP para sincronización

### Instrucciones
1. Configure subinterfaces para VLANs
2. Configure pools DHCP para cada VLAN
3. Configure PAT para ambas VLANs
4. Configure ACLs para controlar tráfico
5. Configure SNMP y NTP
6. Verifique toda la configuración

---

**Nota**: Las soluciones se encuentran en la carpeta `soluciones/`