# Módulo 6: Soluciones de Seguridad Básica

## Solución Ejercicio 6.1: Configuración de Port Security

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-Security
Switch-Security(config)#

! Puertos 1-8: Máximo 2 MACs, modo restrict
Switch-Security(config)# interface range FastEthernet0/1 - 8
Switch-Security(config-if-range)# switchport mode access
Switch-Security(config-if-range)# switchport port-security
Switch-Security(config-if-range)# switchport port-security maximum 2
Switch-Security(config-if-range)# switchport port-security violation restrict
Switch-Security(config-if-range)# switchport port-security mac-address sticky
Switch-Security(config-if-range)# exit

! Puertos 9-16: Máximo 1 MAC, modo shutdown
Switch-Security(config)# interface range FastEthernet0/9 - 16
Switch-Security(config-if-range)# switchport mode access
Switch-Security(config-if-range)# switchport port-security
Switch-Security(config-if-range)# switchport port-security maximum 1
Switch-Security(config-if-range)# switchport port-security violation shutdown
Switch-Security(config-if-range)# switchport port-security mac-address sticky
Switch-Security(config-if-range)# exit

! Verificación
Switch-Security(config)# end
Switch-Security# show port-security
Switch-Security# show port-security interface FastEthernet0/1
Switch-Security# show port-security address
```

## Solución Ejercicio 6.2: Configuración de DHCP Snooping

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-DHCP-Snooping
Switch-DHCP-Snooping(config)#

! Habilitar DHCP Snooping globalmente
Switch-DHCP-Snooping(config)# ip dhcp snooping

! Habilitar para VLANs 10, 20, 30
Switch-DHCP-Snooping(config)# ip dhcp snooping vlan 10,20,30

! Configurar puerto 24 como trusted (hacia router-DHCP)
Switch-DHCP-Snooping(config)# interface FastEthernet0/24
Switch-DHCP-Snooping(config-if)# switchport mode trunk
Switch-DHCP-Snooping(config-if)# ip dhcp snooping trust
Switch-DHCP-Snooping(config-if)# exit

! Configurar limitación de tasa en puertos de acceso
Switch-DHCP-Snooping(config)# interface range FastEthernet0/1 - 23
Switch-DHCP-Snooping(config-if-range)# switchport mode access
Switch-DHCP-Snooping(config-if-range)# ip dhcp snooping limit rate 10
Switch-DHCP-Snooping(config-if-range)# exit

! Verificación
Switch-DHCP-Snooping(config)# end
Switch-DHCP-Snooping# show ip dhcp snooping
Switch-DHCP-Snooping# show ip dhcp snooping binding
```

## Solución Ejercicio 6.3: Configuración de Dynamic ARP Inspection (DAI)

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-DAI
Switch-DAI(config)#

! Habilitar DAI para VLANs 10 y 20
Switch-DAI(config)# ip arp inspection vlan 10,20

! Configurar puerto 24 como trusted para ARP
Switch-DAI(config)# interface FastEthernet0/24
Switch-DAI(config-if)# ip arp inspection trust
Switch-DAI(config-if)# exit

! Los puertos de acceso son untrusted por defecto
Switch-DAI(config)# interface range FastEthernet0/1 - 23
Switch-DAI(config-if-range)# switchport mode access
Switch-DAI(config-if-range)# exit

! Verificación
Switch-DAI(config)# end
Switch-DAI# show ip arp inspection vlan 10
Switch-DAI# show ip arp inspection interfaces
```

## Solución Ejercicio 6.4: Configuración de 802.1X

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-802.1X
Switch-802.1X(config)#

! Habilitar AAA
Switch-802.1X(config)# aaa new-model

! Configurar servidor RADIUS
Switch-802.1X(config)# radius-server host 192.168.1.100 key RadiusKey123
Switch-802.1X(config)# radius-server source-ports 1645-1646

! Configurar método de autenticación 802.1X
Switch-802.1X(config)# aaa authentication dot1x default group radius

! Habilitar 802.1X globalmente
Switch-802.1X(config)# dot1x system-auth-control

! Configurar puertos 1-8 para 802.1X
Switch-802.1X(config)# interface range FastEthernet0/1 - 8
Switch-802.1X(config-if-range)# switchport mode access
Switch-802.1X(config-if-range)# authentication port-control auto
Switch-802.1X(config-if-range)# dot1x pae authenticator
Switch-802.1X(config-if-range)# exit

! Verificación
Switch-802.1X(config)# end
Switch-802.1X# show dot1x all
Switch-802.1X# show dot1x interface FastEthernet0/1
```

## Solución Ejercicio 6.5: Configuración de BPDU Guard y Root Guard

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-STP-Security
Switch-STP-Security(config)#

! Configurar PortFast y BPDU Guard en puertos de acceso (1-23)
Switch-STP-Security(config)# interface range FastEthernet0/1 - 23
Switch-STP-Security(config-if-range)# switchport mode access
Switch-STP-Security(config-if-range)# spanning-tree portfast
Switch-STP-Security(config-if-range)# spanning-tree bpduguard enable
Switch-STP-Security(config-if-range)# exit

! Opción: Configurar globalmente para todos los puertos con PortFast
Switch-STP-Security(config)# spanning-tree portfast bpduguard default

! Configurar Root Guard en puerto hacia otro switch (24)
Switch-STP-Security(config)# interface FastEthernet0/24
Switch-STP-Security(config-if)# switchport mode trunk
Switch-STP-Security(config-if)# spanning-tree guard root
Switch-STP-Security(config-if)# exit

! Verificación
Switch-STP-Security(config)# end
Switch-STP-Security# show spanning-tree summary
Switch-STP-Security# show spanning-tree interface FastEthernet0/1 detail
Switch-STP-Security# show spanning-tree interface FastEthernet0/24 detail
```

## Solución Ejercicio 6.6: Seguridad SSH Avanzada

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-SSH-Secure
Router-SSH-Secure(config)#

! Configurar nombre de dominio (necesario para SSH)
Router-SSH-Secure(config)# ip domain-name empresa.local

! Generar claves RSA de 2048 bits
Router-SSH-Secure(config)# crypto key generate rsa modulus 2048

! Configurar SSH versión 2
Router-SSH-Secure(config)# ip ssh version 2

! Configurar timeout y autenticación
Router-SSH-Secure(config)# ip ssh time-out 60
Router-SSH-Secure(config)# ip ssh authentication-retries 3

! Crear usuario local
Router-SSH-Secure(config)# username admin secret Admin@123

! Crear ACL para restringir acceso SSH (solo red de gestión)
Router-SSH-Secure(config)# ip access-list extended MGMT_SSH
Router-SSH-Secure(config-ext-nacl)# permit tcp 192.168.100.0 0.0.0.255 any eq 22
Router-SSH-Secure(config-ext-nacl)# deny tcp any any eq 22
Router-SSH-Secure(config-ext-nacl)# exit

! Configurar líneas VTY
Router-SSH-Secure(config)# line vty 0 4
Router-SSH-Secure(config-line)# access-class MGMT_SSH in
Router-SSH-Secure(config-line)# transport input ssh
Router-SSH-Secure(config-line)# login local
Router-SSH-Secure(config-line)# exit

! Verificación
Router-SSH-Secure(config)# end
Router-SSH-Secure# show ip ssh
Router-SSH-Secure# show ssh
```

## Solución Ejercicio 6.7: Laboratorio Completo de Seguridad

### Switch-Acceso
```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-Acceso
Switch-Acceso(config)#

! ============================================
! 1. Port Security
! ============================================
Switch-Acceso(config)# interface range FastEthernet0/1 - 23
Switch-Acceso(config-if-range)# switchport mode access
Switch-Acceso(config-if-range)# switchport port-security
Switch-Acceso(config-if-range)# switchport port-security maximum 2
Switch-Acceso(config-if-range)# switchport port-security violation restrict
Switch-Acceso(config-if-range)# switchport port-security mac-address sticky
Switch-Acceso(config-if-range)# exit

! ============================================
! 2. DHCP Snooping
! ============================================
Switch-Acceso(config)# ip dhcp snooping
Switch-Acceso(config)# ip dhcp snooping vlan 10,20

Switch-Acceso(config)# interface FastEthernet0/24
Switch-Acceso(config-if)# switchport mode trunk
Switch-Acceso(config-if)# ip dhcp snooping trust
Switch-Acceso(config-if)# exit

Switch-Acceso(config)# interface range FastEthernet0/1 - 23
Switch-Acceso(config-if-range)# ip dhcp snooping limit rate 10
Switch-Acceso(config-if-range)# exit

! ============================================
! 3. DAI
! ============================================
Switch-Acceso(config)# ip arp inspection vlan 10,20

Switch-Acceso(config)# interface FastEthernet0/24
Switch-Acceso(config-if)# ip arp inspection trust
Switch-Acceso(config-if)# exit

! ============================================
! 4. IP Source Guard
! ============================================
Switch-Acceso(config)# interface range FastEthernet0/1 - 23
Switch-Acceso(config-if-range)# ip verify source port-security
Switch-Acceso(config-if-range)# exit

! ============================================
! 5. BPDU Guard
! ============================================
Switch-Acceso(config)# interface range FastEthernet0/1 - 23
Switch-Acceso(config-if-range)# spanning-tree portfast
Switch-Acceso(config-if-range)# spanning-tree bpduguard enable
Switch-Acceso(config-if-range)# exit
```

### Switch-Distribucion
```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-Distribucion
Switch-Distribucion(config)#

! ============================================
! 1. Root Guard en puertos hacia switches de acceso
! ============================================
Switch-Distribucion(config)# interface FastEthernet0/1
Switch-Distribucion(config-if)# switchport mode trunk
Switch-Distribucion(config-if)# spanning-tree guard root
Switch-Distribucion(config-if)# exit

! ============================================
! 2. DHCP Snooping (trusted ports)
! ============================================
Switch-Distribucion(config)# ip dhcp snooping
Switch-Distribucion(config)# ip dhcp snooping vlan 10,20

Switch-Distribucion(config)# interface FastEthernet0/24
Switch-Distribucion(config-if)# switchport mode trunk
Switch-Distribucion(config-if)# ip dhcp snooping trust
Switch-Distribucion(config-if)# exit

Switch-Distribucion(config)# interface FastEthernet0/1
Switch-Distribucion(config-if)# ip dhcp snooping trust
Switch-Distribucion(config-if)# exit

! ============================================
! 3. DAI (trusted ports)
! ============================================
Switch-Distribucion(config)# ip arp inspection vlan 10,20

Switch-Distribucion(config)# interface FastEthernet0/24
Switch-Distribucion(config-if)# ip arp inspection trust
Switch-Distribucion(config-if)# exit

Switch-Distribucion(config)# interface FastEthernet0/1
Switch-Distribucion(config-if)# ip arp inspection trust
Switch-Distribucion(config-if)# exit
```

### Router
```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-Seguridad
Router-Seguridad(config)#

! ============================================
! 1. SSH Seguro
! ============================================
Router-Seguridad(config)# ip domain-name empresa.local
Router-Seguridad(config)# crypto key generate rsa modulus 2048
Router-Seguridad(config)# ip ssh version 2
Router-Seguridad(config)# ip ssh time-out 60
Router-Seguridad(config)# ip ssh authentication-retries 3
Router-Seguridad(config)# username admin secret Admin@123

! ============================================
! 2. ACL de Gestión
! ============================================
Router-Seguridad(config)# ip access-list extended MGMT_ACCESS
Router-Seguridad(config-ext-nacl)# permit tcp 192.168.100.0 0.0.0.255 any eq 22
Router-Seguridad(config-ext-nacl)# deny tcp any any eq 22
Router-Seguridad(config-ext-nacl)# exit

Router-Seguridad(config)# line vty 0 4
Router-Seguridad(config-line)# access-class MGMT_ACCESS in
Router-Seguridad(config-line)# transport input ssh
Router-Seguridad(config-line)# login local
Router-Seguridad(config-line)# exit

! ============================================
! 3. ACLs de Tráfico
! ============================================
Router-Seguridad(config)# ip access-list extended INTERNET_TRAFFIC
Router-Seguridad(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 any eq 80
Router-Seguridad(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 any eq 443
Router-Seguridad(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 any eq 80
Router-Seguridad(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 any eq 443
Router-Seguridad(config-ext-nacl)# permit udp 192.168.10.0 0.0.0.255 any eq 53
Router-Seguridad(config-ext-nacl)# permit udp 192.168.20.0 0.0.0.255 any eq 53
Router-Seguridad(config-ext-nacl)# permit icmp 192.168.10.0 0.0.0.255 any
Router-Seguridad(config-ext-nacl)# permit icmp 192.168.20.0 0.0.0.255 any
Router-Seguridad(config-ext-nacl)# deny ip any any
Router-Seguridad(config-ext-nacl)# exit

Router-Seguridad(config)# interface FastEthernet0/0
Router-Seguridad(config-if)# ip access-group INTERNET_TRAFFIC out
Router-Seguridad(config-if)# exit

! ============================================
! 4. Guardar configuración
! ============================================
Router-Seguridad(config)# end
Router-Seguridad# copy running-config startup-config
```

### Verificación Final
```cisco
! Switch-Acceso
Switch-Acceso# show port-security
Switch-Acceso# show ip dhcp snooping
Switch-Acceso# show ip arp inspection vlan 10
Switch-Acceso# show ip verify source
Switch-Acceso# show spanning-tree summary

! Switch-Distribucion
Switch-Distribucion# show ip dhcp snooping
Switch-Distribucion# show ip arp inspection vlan 10
Switch-Distribucion# show spanning-tree summary

! Router
Router-Seguridad# show ip ssh
Router-Seguridad# show access-lists
Router-Seguridad# show ip interface FastEthernet0/0
```

---

**¡Felicidades! Ha completado el Módulo 6 y todo el Taller de Redes CCNA.**

## Próximos Pasos Recomendados

1. **Práctica en Packet Tracer/GNS3**: Monte las topologías y practique las configuraciones
2. **Laboratorios adicionales**: Cree sus propios escenarios basados en los ejercicios
3. **Estudio para certificación CCNA**: Este taller cubre muchos temas del examen 200-301
4. **Profundizar en temas avanzados**: IPv6, MPLS, SD-Access, automatización con Python

## Recursos Adicionales

- Cisco Documentation: https://www.cisco.com/c/en/us/support/index.html
- Cisco Learning Network: https://learningnetwork.cisco.com/
- Packet Tracer: https://www.netacad.com/courses/packet-tracer