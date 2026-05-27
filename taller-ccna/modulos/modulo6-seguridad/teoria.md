# Módulo 6: Seguridad Básica

## 6.1 Seguridad de Puertos (Port Security)

### ¿Qué es Port Security?
Característica de switches Cisco que limita el número de direcciones MAC permitidas en un puerto, previniendo ataques de inundación MAC.

### Configuración Básica

```cisco
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 2
Switch(config-if)# switchport port-security violation restrict
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# exit
```

### Modos de Violación
- **Protect**: Descarta paquetes desconocidos, no genera log
- **Restrict**: Descarta paquetes, genera log y SNMP trap
- **Shutdown**: Desactiva el puerto, genera log y SNMP trap

### Comandos de Verificación
```cisco
Switch# show port-security                    ! Ver configuración general
Switch# show port-security interface FastEthernet0/1
Switch# show port-security address            ! Ver direcciones MAC aprendidas
Switch# show port-security interface [interface] detail
```

## 6.2 DHCP Snooping

### Propósito
Prevenir ataques de rogue DHCP servers (servidores DHCP no autorizados).

### Configuración

```cisco
! Habilitar DHCP Snooping globalmente
Switch(config)# ip dhcp snooping

! Habilitar para VLANs específicas
Switch(config)# ip dhcp snooping vlan 10,20,30

! Configurar puertos de confianza (hacia servidor DHCP legítimo)
Switch(config)# interface FastEthernet0/24
Switch(config-if)# ip dhcp snooping trust
Switch(config-if)# exit

! Los puertos de acceso son automáticamente untrusted
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# exit
```

### Limitar tasa de paquetes DHCP
```cisco
Switch(config)# interface FastEthernet0/1
Switch(config-if)# ip dhcp snooping limit rate 10
Switch(config-if)# exit
```

### Verificación
```cisco
Switch# show ip dhcp snooping
Switch# show ip dhcp snooping binding
```

## 6.3 Dynamic ARP Inspection (DAI)

### Propósito
Prevenir ataques de ARP spoofing/poisoning.

### Configuración

```cisco
! Habilitar DAI para VLANs
Switch(config)# ip arp inspection vlan 10,20,30

! Configurar puertos de confianza (hacia otros switches/routers)
Switch(config)# interface FastEthernet0/24
Switch(config-if)# ip arp inspection trust
Switch(config-if)# exit

! Configurar puertos de acceso (untrusted por defecto)
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# exit
```

### Verificación
```cisco
Switch# show ip arp inspection vlan 10
Switch# show ip arp inspection interfaces
```

## 6.4 IP Source Guard

### Propósito
Prevenir ataques de IP spoofing filtrando tráfico basado en la tabla de DHCP snooping.

### Configuración

```cisco
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# ip verify source port-security
Switch(config-if)# exit
```

### Verificación
```cisco
Switch# show ip verify source
Switch# show ip verify source interface FastEthernet0/1
```

## 6.5 802.1X (Autenticación de Puertos)

### Propósito
Autenticar dispositivos antes de permitir acceso a la red.

### Configuración del Switch (Autenticador)

```cisco
! Habilitar AAA
Switch(config)# aaa new-model

! Configurar servidor RADIUS
Switch(config)# radius-server host 192.168.1.100 key SecretKey123
Switch(config)# radius-server source-ports 1645-1646

! Configurar método de autenticación 802.1X
Switch(config)# aaa authentication dot1x default group radius

! Habilitar 802.1X globalmente
Switch(config)# dot1x system-auth-control

! Configurar puertos para 802.1X
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# authentication port-control auto
Switch(config-if)# dot1x pae authenticator
Switch(config-if)# exit
```

### Verificación
```cisco
Switch# show dot1x all
Switch# show dot1x interface FastEthernet0/1
```

## 6.6 BPDU Guard y Root Guard

### BPDU Guard
Protege contra la introducción accidental de switches no autorizados.

```cisco
! Configurar en puertos de acceso (PortFast + BPDU Guard)
Switch(config)# interface FastEthernet0/1
Switch(config-if)# spanning-tree portfast
Switch(config-if)# spanning-tree bpduguard enable
Switch(config-if)# exit

! O globalmente para todos los puertos con PortFast
Switch(config)# spanning-tree portfast bpduguard default
```

### Root Guard
Previene que un switch no autorizado se convierta en Root Bridge.

```cisco
Switch(config)# interface FastEthernet0/24
Switch(config-if)# spanning-tree guard root
Switch(config-if)# exit
```

### Verificación
```cisco
Switch# show spanning-tree summary
Switch# show spanning-tree interface FastEthernet0/1 detail
```

## 6.7 Seguridad en SSH

### Mejores Prácticas SSH

```cisco
! Usar SSH versión 2
Router(config)# ip ssh version 2

! Configurar timeout y autenticación
Router(config)# ip ssh time-out 60
Router(config)# ip ssh authentication-retries 3

! Usar claves fuertes (mínimo 2048 bits)
Router(config)# crypto key generate rsa modulus 2048

! Deshabilitar versiones antiguas
Router(config)# no ip ssh version 1
```

## 6.8 ACLs para Seguridad

### Restringir Acceso de Gestión

```cisco
! Permitir SSH solo desde red de gestión
Router(config)# ip access-list extended MGMT_ACCESS
Router(config-ext-nacl)# permit tcp 192.168.100.0 0.0.0.255 any eq 22
Router(config-ext-nacl)# deny tcp any any eq 22
Router(config-ext-nacl)# exit

Router(config)# line vty 0 4
Router(config-line)# access-class MGMT_ACCESS in
Router(config-line)# transport input ssh
Router(config-line)# exit
```

### Bloquear Tráfico Específico

```cisco
! Bloquear ICMP desde Internet
Router(config)# access-list 100 deny icmp any any
Router(config)# access-list 100 permit ip any any
```

## 6.9 Switch Security Best Practices

### Configuración Segura de Switch

```cisco
! Deshabilitar puertos no utilizados
Switch(config)# interface range FastEthernet0/20 - 24
Switch(config-if-range)# shutdown
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 999
Switch(config-if-range)# exit

! Deshabilitar protocolos innecesarios
Switch(config)# no cdp run
Switch(config)# no lldp run

! Configurar Native VLAN diferente de VLAN 1
Switch(config)# interface FastEthernet0/24
Switch(config-if)# switchport trunk native vlan 999
Switch(config-if)# exit
```

## 6.10 Comandos de Verificación de Seguridad

```cisco
! Port Security
Switch# show port-security
Switch# show port-security interface [interface]

! DHCP Snooping
Switch# show ip dhcp snooping
Switch# show ip dhcp snooping binding

! DAI
Switch# show ip arp inspection vlan [vlan-id]
Switch# show ip arp inspection interfaces

! 802.1X
Switch# show dot1x all
Switch# show dot1x interface [interface]

! STP Security
Switch# show spanning-tree summary
Switch# show spanning-tree detail

! SSH
Router# show ip ssh
Router# show ssh

! ACLs
Router# show access-lists
Router# show ip interface [interface]
```

---

**Próxima sección**: Ejercicios prácticos de seguridad básica