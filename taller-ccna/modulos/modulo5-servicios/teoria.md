# Módulo 5: Servicios de Red

## 5.1 DHCP (Dynamic Host Configuration Protocol)

### ¿Qué es DHCP?
Protocolo que asigna automáticamente direcciones IP y otros parámetros de red a los dispositivos.

### Proceso DORA
1. **D**iscover: Cliente busca servidor DHCP
2. **O**ffer: Servidor ofrece IP
3. **R**equest: Cliente solicita IP
4. **A**cknowledge: Servidor confirma asignación

### Configuración de Servidor DHCP en Router

```cisco
! Excluir direcciones (gateway, servidores, etc.)
Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10

! Crear pool DHCP
Router(config)# ip dhcp pool LAN_POOL
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.1.1
Router(dhcp-config)# dns-server 8.8.8.8 8.8.4.4
Router(dhcp-config)# domain-name empresa.local
Router(dhcp-config)# lease 7
Router(dhcp-config)# exit
```

### Comandos de Verificación DHCP
```cisco
Router# show ip dhcp pool          ! Ver pools DHCP
Router# show ip dhcp binding       ! Ver asignaciones
Router# show ip dhcp server statistics
```

### DHCP en Switch Layer 3
```cisco
Switch(config)# service dhcp
Switch(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
Switch(config)# ip dhcp pool VLAN10_POOL
Switch(dhcp-config)# network 192.168.10.0 255.255.255.0
Switch(dhcp-config)# default-router 192.168.10.1
Switch(dhcp-config)# dns-server 8.8.8.8
Switch(dhcp-config)# exit
```

## 5.2 NAT (Network Address Translation)

### Tipos de NAT
- **Static NAT**: Uno a uno (interno ↔ externo)
- **Dynamic NAT**: Pool de IPs públicas
- **PAT/NAT Overload**: Múltiples IPs internas → una IP pública (usa puertos)

### Configuración de PAT (NAT Overload)

```cisco
! Definir red interna (ACL)
Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255

! Configurar NAT
Router(config)# ip nat inside source list 1 interface Serial0/0/0 overload

! Definir interfaces
Router(config)# interface FastEthernet0/0
Router(config-if)# ip nat inside
Router(config-if)# exit

Router(config)# interface Serial0/0/0
Router(config-if)# ip nat outside
Router(config-if)# exit
```

### Configuración de NAT Estático

```cisco
! Mapeo uno a uno
Router(config)# ip nat inside source static 192.168.1.100 203.0.113.100

! Definir interfaces
Router(config)# interface FastEthernet0/0
Router(config-if)# ip nat inside
Router(config-if)# exit

Router(config)# interface Serial0/0/0
Router(config-if)# ip nat outside
Router(config-if)# exit
```

### Configuración de Dynamic NAT

```cisco
! Pool de IPs públicas
Router(config)# ip nat pool PUBLIC_POOL 203.0.113.100 203.0.113.110 netmask 255.255.255.0

! ACL para red interna
Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255

! Configurar NAT
Router(config)# ip nat inside source list 1 pool PUBLIC_POOL

! Definir interfaces
Router(config)# interface FastEthernet0/0
Router(config-if)# ip nat inside
Router(config-if)# exit

Router(config)# interface Serial0/0/0
Router(config-if)# ip nat outside
Router(config-if)# exit
```

### Comandos de Verificación NAT
```cisco
Router# show ip nat translations     ! Ver traducciones
Router# show ip nat statistics       ! Estadísticas NAT
Router# clear ip nat translation *   ! Limpiar traducciones
Router# debug ip nat                 ! Depurar NAT (usar con precaución)
```

## 5.3 ACLs (Access Control Lists)

### Tipos de ACLs
- **Standard**: Filtra por IP origen (1-99, 1300-1999)
- **Extended**: Filtra por IP origen/destino, protocolo, puerto (100-199, 2000-2699)
- **Named**: ACLs con nombre (más descriptivas)

### ACL Standard

```cisco
! Crear ACL
Router(config)# access-list 10 permit 192.168.1.0 0.0.0.255
Router(config)# access-list 10 deny any

! Aplicar a interfaz
Router(config)# interface FastEthernet0/0
Router(config-if)# ip access-group 10 in
Router(config-if)# exit
```

### ACL Extended

```cisco
! Permitir HTTP desde red interna a Internet
Router(config)# access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 80

! Permitir DNS
Router(config)# access-list 100 permit udp 192.168.1.0 0.0.0.255 any eq 53

! Permitir ICMP (ping)
Router(config)# access-list 100 permit icmp 192.168.1.0 0.0.0.255 any

! Denegar todo lo demás
Router(config)# access-list 100 deny ip any any

! Aplicar
Router(config)# interface Serial0/0/0
Router(config-if)# ip access-group 100 out
Router(config-if)# exit
```

### ACLs con Nombre

```cisco
! ACL Standard con nombre
Router(config)# ip access-list standard ADMIN_ACCESS
Router(config-std-nacl)# permit 192.168.1.0 0.0.0.255
Router(config-std-nacl)# deny any
Router(config-std-nacl)# exit

! ACL Extended con nombre
Router(config)# ip access-list extended INTERNET_ACCESS
Router(config-ext-nacl)# permit tcp 192.168.1.0 0.0.0.255 any eq 80
Router(config-ext-nacl)# permit tcp 192.168.1.0 0.0.0.255 any eq 443
Router(config-ext-nacl)# permit udp 192.168.1.0 0.0.0.255 any eq 53
Router(config-ext-nacl)# deny ip any any
Router(config-ext-nacl)# exit
```

### Reglas Importantes de ACLs
1. Se procesan de arriba hacia abajo
2. La primera coincidencia detiene el procesamiento
3. Hay un "deny any" implícito al final
4. El orden de las reglas es crítico

### Comandos de Verificación ACL
```cisco
Router# show access-lists              ! Ver todas las ACLs
Router# show ip access-lists           ! Ver ACLs IP
Router# show ip interface FastEthernet0/0  ! Ver ACLs aplicadas
```

## 5.4 SNMP (Simple Network Management Protocol)

### Configuración SNMP

```cisco
! Configurar comunidad (versión 2c)
Router(config)# snmp-server community PUBLIC_RO RO    ! Solo lectura
Router(config)# snmp-server community PUBLIC_RW RW    ! Lectura/escritura

! Configurar ubicación y contacto
Router(config)# snmp-server location "Sala de Servidores"
Router(config)# snmp-server contact "admin@empresa.com"

! Configurar traps
Router(config)# snmp-server enable traps
Router(config)# snmp-server host 192.168.1.100 version 2c PUBLIC_RO
```

### SNMPv3 (Más seguro)

```cisco
! Crear usuario SNMPv3
Router(config)# snmp-server group ADMIN v3 priv
Router(config)# snmp-server user admin ADMIN v3 auth sha Admin@123 priv aes 128 Secret@123
```

## 5.5 Syslog

### Configuración de Syslog

```cisco
! Configurar servidor syslog
Router(config)# logging 192.168.1.100

! Establecer nivel de logging
Router(config)# logging trap informational

! Niveles de logging (0-7)
! 0-emergencies, 1-alerts, 2-critical, 3-errors, 4-warnings
! 5-notifications, 6-informational, 7-debugging

! Configurar timestamp
Router(config)# service timestamps log datetime msec
Router(config)# service timestamps debug datetime msec
```

### Verificación de Syslog
```cisco
Router# show logging              ! Ver configuración y buffer
Router# show logging | include [pattern]  ! Filtrar logs
```

## 5.6 NTP (Network Time Protocol)

### Configuración de NTP

```cisco
! Configurar servidor NTP
Router(config)# ntp server pool.ntp.org
Router(config)# ntp server 192.168.1.100

! Configurar zona horaria
Router(config)# clock name-zone AMERICA/BOGOTA -5

! Verificar sincronización
Router# show ntp status
Router# show ntp associations
```

## 5.7 Comandos de Verificación de Servicios

```cisco
! DHCP
Router# show ip dhcp pool
Router# show ip dhcp binding
Router# show ip dhcp server statistics

! NAT
Router# show ip nat translations
Router# show ip nat statistics

! ACLs
Router# show access-lists
Router# show ip interface [interface]

! SNMP
Router# show snmp

! Syslog
Router# show logging

! NTP
Router# show ntp status
Router# show ntp associations
```

---

**Próxima sección**: Ejercicios prácticos de servicios de red