# Módulo 5: Soluciones de Servicios de Red

## Solución Ejercicio 5.1: Configuración de Servidor DHCP

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-DHCP
Router-DHCP(config)#

! Excluir direcciones (gateway y servidores)
Router-DHCP(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10

! Crear pool DHCP
Router-DHCP(config)# ip dhcp pool LAN_POOL
Router-DHCP(dhcp-config)# network 192.168.1.0 255.255.255.0
Router-DHCP(dhcp-config)# default-router 192.168.1.1
Router-DHCP(dhcp-config)# dns-server 8.8.8.8 8.8.4.4
Router-DHCP(dhcp-config)# domain-name empresa.local
Router-DHCP(dhcp-config)# lease 7
Router-DHCP(dhcp-config)# exit

! Configurar interfaz LAN
Router-DHCP(config)# interface FastEthernet0/0
Router-DHCP(config-if)# ip address 192.168.1.1 255.255.255.0
Router-DHCP(config-if)# no shutdown
Router-DHCP(config-if)# exit

! Verificación
Router-DHCP(config)# end
Router-DHCP# show ip dhcp pool
Router-DHCP# show ip dhcp binding
```

## Solución Ejercicio 5.2: Configuración de PAT (NAT Overload)

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-NAT
Router-NAT(config)#

! ACL para identificar red interna
Router-NAT(config)# access-list 1 permit 192.168.1.0 0.0.0.255

! Configurar PAT
Router-NAT(config)# ip nat inside source list 1 interface Serial0/0/0 overload

! Interfaz interna
Router-NAT(config)# interface FastEthernet0/0
Router-NAT(config-if)# ip address 192.168.1.1 255.255.255.0
Router-NAT(config-if)# ip nat inside
Router-NAT(config-if)# no shutdown
Router-NAT(config-if)# exit

! Interfaz externa
Router-NAT(config)# interface Serial0/0/0
Router-NAT(config-if)# ip address 203.0.113.1 255.255.255.252
Router-NAT(config-if)# ip nat outside
Router-NAT(config-if)# no shutdown
Router-NAT(config-if)# exit

! Verificación
Router-NAT(config)# end
Router-NAT# show ip nat translations
Router-NAT# show ip nat statistics
```

## Solución Ejercicio 5.3: Configuración de ACLs Extended

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-ACL
Router-ACL(config)#

! ACL para tráfico LAN-Internet (extended)
Router-ACL(config)# ip access-list extended INTERNET_TRAFFIC
Router-ACL(config-ext-nacl)# permit tcp 192.168.1.0 0.0.0.255 any eq 80
Router-ACL(config-ext-nacl)# permit tcp 192.168.1.0 0.0.0.255 any eq 443
Router-ACL(config-ext-nacl)# permit udp 192.168.1.0 0.0.0.255 any eq 53
Router-ACL(config-ext-nacl)# permit icmp 192.168.1.0 0.0.0.255 any
Router-ACL(config-ext-nacl)# deny ip any any
Router-ACL(config-ext-nacl)# exit

! ACL para bloquear red 192.168.2.0/24
Router-ACL(config)# ip access-list extended BLOCK_NET2
Router-ACL(config-ext-nacl)# deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
Router-ACL(config-ext-nacl)# permit ip any any
Router-ACL(config-ext-nacl)# exit

! ACL para acceso SSH al router
Router-ACL(config)# ip access-list extended SSH_ACCESS
Router-ACL(config-ext-nacl)# permit tcp host 192.168.1.100 any eq 22
Router-ACL(config-ext-nacl)# deny tcp any any eq 22
Router-ACL(config-ext-nacl)# permit ip any any
Router-ACL(config-ext-nacl)# exit

! Aplicar ACLs a interfaces
Router-ACL(config)# interface FastEthernet0/0
Router-ACL(config-if)# ip access-group BLOCK_NET2 in
Router-ACL(config-if)# exit

Router-ACL(config)# interface Serial0/0/0
Router-ACL(config-if)# ip access-group INTERNET_TRAFFIC out
Router-ACL(config-if)# exit

! Aplicar ACL SSH a líneas VTY
Router-ACL(config)# line vty 0 4
Router-ACL(config-line)# access-class SSH_ACCESS in
Router-ACL(config-line)# transport input ssh
Router-ACL(config-line)# exit

! Verificación
Router-ACL(config)# end
Router-ACL# show access-lists
Router-ACL# show ip interface FastEthernet0/0
Router-ACL# show ip interface Serial0/0/0
```

## Solución Ejercicio 5.4: Laboratorio de NAT y DHCP

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-Servicios
Router-Servicios(config)#

! Configurar DHCP
Router-Servicios(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
Router-Servicios(config)# ip dhcp pool LAN_POOL
Router-Servicios(dhcp-config)# network 192.168.1.0 255.255.255.0
Router-Servicios(dhcp-config)# default-router 192.168.1.1
Router-Servicios(dhcp-config)# dns-server 8.8.8.8
Router-Servicios(dhcp-config)# domain-name empresa.local
Router-Servicios(dhcp-config)# lease 7
Router-Servicios(dhcp-config)# exit

! Configurar interfaz LAN
Router-Servicios(config)# interface FastEthernet0/0
Router-Servicios(config-if)# ip address 192.168.1.1 255.255.255.0
Router-Servicios(config-if)# ip nat inside
Router-Servicios(config-if)# no shutdown
Router-Servicios(config-if)# exit

! Configurar interfaz WAN (DHCP del ISP)
Router-Servicios(config)# interface Serial0/0/0
Router-Servicios(config-if)# ip address dhcp
Router-Servicios(config-if)# ip nat outside
Router-Servicios(config-if)# no shutdown
Router-Servicios(config-if)# exit

! Configurar PAT
Router-Servicios(config)# access-list 1 permit 192.168.1.0 0.0.0.255
Router-Servicios(config)# ip nat inside source list 1 interface Serial0/0/0 overload

! Ruta por defecto (se genera automáticamente con DHCP del ISP)
Router-Servicios(config)# ip route 0.0.0.0 0.0.0.0 Serial0/0/0

! Verificación
Router-Servicios(config)# end
Router-Servicios# show ip dhcp binding
Router-Servicios# show ip nat translations
Router-Servicios# show ip interface brief
```

## Solución Ejercicio 5.5: Configuración de SNMP y Syslog

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-Monitor
Router-Monitor(config)#

! Configurar SNMPv2c
Router-Monitor(config)# snmp-server community EMPRESA_RO RO
Router-Monitor(config)# snmp-server community EMPRESA_RW RW

! Configurar ubicación y contacto
Router-Monitor(config)# snmp-server location "Sala de Servidores Principal"
Router-Monitor(config)# snmp-server contact "admin@empresa.com"

! Configurar traps SNMP
Router-Monitor(config)# snmp-server enable traps
Router-Monitor(config)# snmp-server host 192.168.1.100 version 2c EMPRESA_RO

! Configurar Syslog
Router-Monitor(config)# logging 192.168.1.101
Router-Monitor(config)# logging trap informational
Router-Monitor(config)# service timestamps log datetime msec
Router-Monitor(config)# service timestamps debug datetime msec

! Verificación
Router-Monitor(config)# end
Router-Monitor# show snmp
Router-Monitor# show logging
```

## Solución Ejercicio 5.6: Configuración de NTP

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-NTP
Router-NTP(config)#

! Configurar servidores NTP
Router-NTP(config)# ntp server pool.ntp.org
Router-NTP(config)# ntp server 192.168.1.100

! Configurar zona horaria (América/Bogotá, UTC-5)
Router-NTP(config)# clock timezone COT -5
Router-NTP(config)# clock summer-time COT recurring

! Configurar timestamps
Router-NTP(config)# service timestamps log datetime msec localtime show-timezone
Router-NTP(config)# service timestamps debug datetime msec localtime show-timezone

! Verificación
Router-NTP(config)# end
Router-NTP# show ntp status
Router-NTP# show ntp associations
Router-NTP# show clock
```

## Solución Ejercicio 5.7: Laboratorio Completo de Servicios

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-Completo
Router-Completo(config)#

! ============================================
! 1. Configuración de Subinterfaces (Router-on-a-Stick)
! ============================================
Router-Completo(config)# interface FastEthernet0/0
Router-Completo(config-if)# no shutdown
Router-Completo(config-if)# exit

! Subinterfaz VLAN 10
Router-Completo(config)# interface FastEthernet0/0.10
Router-Completo(config-subif)# encapsulation dot1q 10
Router-Completo(config-subif)# ip address 192.168.10.1 255.255.255.0
Router-Completo(config-subif)# ip nat inside
Router-Completo(config-subif)# exit

! Subinterfaz VLAN 20
Router-Completo(config)# interface FastEthernet0/0.20
Router-Completo(config-subif)# encapsulation dot1q 20
Router-Completo(config-subif)# ip address 192.168.20.1 255.255.255.0
Router-Completo(config-subif)# ip nat inside
Router-Completo(config-subif)# exit

! ============================================
! 2. Configuración de DHCP para cada VLAN
! ============================================
! Excluir direcciones VLAN 10
Router-Completo(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
Router-Completo(config)# ip dhcp pool VLAN10_POOL
Router-Completo(dhcp-config)# network 192.168.10.0 255.255.255.0
Router-Completo(dhcp-config)# default-router 192.168.10.1
Router-Completo(dhcp-config)# dns-server 8.8.8.8
Router-Completo(dhcp-config)# domain-name empresa.local
Router-Completo(dhcp-config)# lease 7
Router-Completo(dhcp-config)# exit

! Excluir direcciones VLAN 20
Router-Completo(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.10
Router-Completo(config)# ip dhcp pool VLAN20_POOL
Router-Completo(dhcp-config)# network 192.168.20.0 255.255.255.0
Router-Completo(dhcp-config)# default-router 192.168.20.1
Router-Completo(dhcp-config)# dns-server 8.8.8.8
Router-Completo(dhcp-config)# domain-name empresa.local
Router-Completo(dhcp-config)# lease 7
Router-Completo(dhcp-config)# exit

! ============================================
! 3. Configuración de PAT
! ============================================
Router-Completo(config)# access-list 1 permit 192.168.10.0 0.0.0.255
Router-Completo(config)# access-list 1 permit 192.168.20.0 0.0.0.255
Router-Completo(config)# ip nat inside source list 1 interface Serial0/0/0 overload

! Interfaz externa
Router-Completo(config)# interface Serial0/0/0
Router-Completo(config-if)# ip address 203.0.113.1 255.255.255.252
Router-Completo(config-if)# ip nat outside
Router-Completo(config-if)# no shutdown
Router-Completo(config-if)# exit

! ============================================
! 4. Configuración de ACLs
! ============================================
Router-Completo(config)# ip access-list extended INTERNET_ONLY
Router-Completo(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 any eq 80
Router-Completo(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 any eq 443
Router-Completo(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 any eq 80
Router-Completo(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 any eq 443
Router-Completo(config-ext-nacl)# permit udp 192.168.10.0 0.0.0.255 any eq 53
Router-Completo(config-ext-nacl)# permit udp 192.168.20.0 0.0.0.255 any eq 53
Router-Completo(config-ext-nacl)# permit icmp 192.168.10.0 0.0.0.255 any
Router-Completo(config-ext-nacl)# permit icmp 192.168.20.0 0.0.0.255 any
Router-Completo(config-ext-nacl)# deny ip any any
Router-Completo(config-ext-nacl)# exit

! Aplicar ACL a interfaz externa
Router-Completo(config)# interface Serial0/0/0
Router-Completo(config-if)# ip access-group INTERNET_ONLY out
Router-Completo(config-if)# exit

! ============================================
! 5. Configuración de SNMP
! ============================================
Router-Completo(config)# snmp-server community EMPRESA_RO RO
Router-Completo(config)# snmp-server location "Sala de Servidores"
Router-Completo(config)# snmp-server contact "admin@empresa.com"
Router-Completo(config)# snmp-server enable traps
Router-Completo(config)# snmp-server host 192.168.10.100 version 2c EMPRESA_RO

! ============================================
! 6. Configuración de NTP
! ============================================
Router-Completo(config)# ntp server pool.ntp.org
Router-Completo(config)# clock timezone COT -5
Router-Completo(config)# service timestamps log datetime msec

! ============================================
! 7. Guardar configuración
! ============================================
Router-Completo(config)# end
Router-Completo# copy running-config startup-config
```

### Verificación Final
```cisco
! Verificar DHCP
Router-Completo# show ip dhcp pool
Router-Completo# show ip dhcp binding

! Verificar NAT
Router-Completo# show ip nat translations
Router-Completo# show ip nat statistics

! Verificar ACLs
Router-Completo# show access-lists
Router-Completo# show ip interface Serial0/0/0

! Verificar SNMP
Router-Completo# show snmp

! Verificar NTP
Router-Completo# show ntp status
Router-Completo# show clock
```

---

**¡Felicidades! Ha completado el Módulo 5. Continúe con el Módulo 6 para aprender sobre Seguridad Básica.**