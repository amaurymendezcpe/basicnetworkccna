# Módulo 3: Soluciones de Switching

## Solución Ejercicio 3.1: Configuración Básica de VLANs

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-Acceso
Switch-Acceso(config)#

! Crear VLANs
Switch-Acceso(config)# vlan 10
Switch-Acceso(config-vlan)# name Ventas
Switch-Acceso(config-vlan)# exit

Switch-Acceso(config)# vlan 20
Switch-Acceso(config-vlan)# name Administracion
Switch-Acceso(config-vlan)# exit

Switch-Acceso(config)# vlan 30
Switch-Acceso(config-vlan)# name Sistemas
Switch-Acceso(config-vlan)# exit

! Asignar puertos 1-8 a VLAN 10
Switch-Acceso(config)# interface range FastEthernet0/1 - 8
Switch-Acceso(config-if-range)# switchport mode access
Switch-Acceso(config-if-range)# switchport access vlan 10
Switch-Acceso(config-if-range)# exit

! Asignar puertos 9-16 a VLAN 20
Switch-Acceso(config)# interface range FastEthernet0/9 - 16
Switch-Acceso(config-if-range)# switchport mode access
Switch-Acceso(config-if-range)# switchport access vlan 20
Switch-Acceso(config-if-range)# exit

! Asignar puertos 17-24 a VLAN 30
Switch-Acceso(config)# interface range FastEthernet0/17 - 24
Switch-Acceso(config-if-range)# switchport mode access
Switch-Acceso(config-if-range)# switchport access vlan 30
Switch-Acceso(config-if-range)# exit

! Verificar
Switch-Acceso(config)# end
Switch-Acceso# show vlan brief
```

## Solución Ejercicio 3.2: Configuración de Trunk 802.1Q

### Configuración en Switch1
```cisco
Switch1(config)# interface FastEthernet0/24
Switch1(config-if)# switchport mode trunk
Switch1(config-if)# switchport trunk native vlan 99
Switch1(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch1(config-if)# exit
```

### Configuración en Switch2
```cisco
Switch2(config)# interface FastEthernet0/24
Switch2(config-if)# switchport mode trunk
Switch2(config-if)# switchport trunk native vlan 99
Switch2(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch2(config-if)# exit
```

### Verificación
```cisco
Switch1# show interfaces trunk
Switch1# show interfaces FastEthernet0/24 switchport
```

## Solución Ejercicio 3.3: Laboratorio de VLANs y Trunking

### Configuración Switch1 (Core)
```cisco
Switch1(config)# vlan 10
Switch1(config-vlan)# name Ventas
Switch1(config-vlan)# exit
Switch1(config)# vlan 20
Switch1(config-vlan)# name Administracion
Switch1(config-vlan)# exit
Switch1(config)# vlan 30
Switch1(config-vlan)# name Sistemas
Switch1(config-vlan)# exit
Switch1(config)# vlan 99
Switch1(config-vlan)# name Gestion
Switch1(config-vlan)# exit

! Configurar trunks
Switch1(config)# interface FastEthernet0/23
Switch1(config-if)# switchport mode trunk
Switch1(config-if)# switchport trunk native vlan 99
Switch1(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch1(config-if)# exit

Switch1(config)# interface FastEthernet0/24
Switch1(config-if)# switchport mode trunk
Switch1(config-if)# switchport trunk native vlan 99
Switch1(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch1(config-if)# exit
```

### Configuración Switch2 (Acceso)
```cisco
Switch2(config)# vlan 10
Switch2(config-vlan)# name Ventas
Switch2(config-vlan)# exit
Switch2(config)# vlan 20
Switch2(config-vlan)# name Administracion
Switch2(config-vlan)# exit
Switch2(config)# vlan 30
Switch2(config-vlan)# name Sistemas
Switch2(config-vlan)# exit
Switch2(config)# vlan 99
Switch2(config-vlan)# name Gestion
Switch2(config-vlan)# exit

! Puerto trunk hacia Switch1
Switch2(config)# interface FastEthernet0/23
Switch2(config-if)# switchport mode trunk
Switch2(config-if)# switchport trunk native vlan 99
Switch2(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch2(config-if)# exit

! Puertos de acceso
Switch2(config)# interface range FastEthernet0/1 - 8
Switch2(config-if-range)# switchport mode access
Switch2(config-if-range)# switchport access vlan 10
Switch2(config-if-range)# exit
```

### Configuración Switch3 (Acceso)
```cisco
Switch3(config)# vlan 10
Switch3(config-vlan)# name Ventas
Switch3(config-vlan)# exit
Switch3(config)# vlan 20
Switch3(config-vlan)# name Administracion
Switch3(config-vlan)# exit
Switch3(config)# vlan 30
Switch3(config-vlan)# name Sistemas
Switch3(config-vlan)# exit
Switch3(config)# vlan 99
Switch3(config-vlan)# name Gestion
Switch3(config-vlan)# exit

! Puerto trunk hacia Switch1
Switch3(config)# interface FastEthernet0/24
Switch3(config-if)# switchport mode trunk
Switch3(config-if)# switchport trunk native vlan 99
Switch3(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch3(config-if)# exit
```

## Solución Ejercicio 3.4: Configuración de VTP

### Switch1 (VTP Server)
```cisco
Switch1(config)# vtp mode server
Switch1(config)# vtp domain EMPRESA
Switch1(config)# vtp password VTP@2024
Switch1(config)# vtp version 2
Switch1(config)# exit

! Crear VLANs
Switch1(config)# vlan 10
Switch1(config-vlan)# name Ventas
Switch1(config-vlan)# exit
Switch1(config)# vlan 20
Switch1(config-vlan)# name Administracion
Switch1(config-vlan)# exit
Switch1(config)# vlan 30
Switch1(config-vlan)# name Sistemas
Switch1(config-vlan)# exit

! Verificar
Switch1# show vtp status
```

### Switch2 y Switch3 (VTP Client)
```cisco
Switch2(config)# vtp mode client
Switch2(config)# vtp domain EMPRESA
Switch2(config)# vtp password VTP@2024
Switch2(config)# vtp version 2
Switch2(config)# exit

! Verificar que recibe VLANs
Switch2# show vtp status
Switch2# show vlan brief
```

## Solución Ejercicio 3.5: Configuración de STP/RSTP

### Switch1 (Root Bridge)
```cisco
Switch1(config)# spanning-tree mode rapid-pvst
Switch1(config)# spanning-tree vlan 1 priority 4096
Switch1(config)# spanning-tree vlan 10 priority 4096
Switch1(config)# spanning-tree vlan 20 priority 4096
Switch1(config)# spanning-tree vlan 30 priority 4096
Switch1(config)# exit

! Verificar
Switch1# show spanning-tree
```

### Switch2 y Switch3
```cisco
Switch2(config)# spanning-tree mode rapid-pvst
Switch2(config)# exit

Switch3(config)# spanning-tree mode rapid-pvst
Switch3(config)# exit
```

### Verificación de Puertos STP
```cisco
! Identificar Root Ports, Designated Ports y Blocking Ports
Switch# show spanning-tree vlan 1
Switch# show spanning-tree summary
```

## Solución Ejercicio 3.6: Configuración de EtherChannel

### Switch1
```cisco
Switch1(config)# interface range FastEthernet0/1 - 4
Switch1(config-if-range)# channel-group 1 mode active
Switch1(config-if-range)# exit

Switch1(config)# interface port-channel 1
Switch1(config-if)# switchport mode trunk
Switch1(config-if)# switchport trunk native vlan 99
Switch1(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch1(config-if)# exit

! Verificar
Switch1# show etherchannel summary
Switch1# show lacp neighbor
```

### Switch2
```cisco
Switch2(config)# interface range FastEthernet0/1 - 4
Switch2(config-if-range)# channel-group 1 mode active
Switch2(config-if-range)# exit

Switch2(config)# interface port-channel 1
Switch2(config-if)# switchport mode trunk
Switch2(config-if)# switchport trunk native vlan 99
Switch2(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch2(config-if)# exit

! Verificar
Switch2# show etherchannel summary
Switch2# show lacp neighbor
```

## Solución Ejercicio 3.7: Laboratorio Completo de Switching

### Switch1 (Core - VTP Server, Root Bridge)
```cisco
! Configuración básica
Switch1(config)# hostname Switch1-Core
Switch1-Core(config)# vtp mode server
Switch1-Core(config)# vtp domain EMPRESA
Switch1-Core(config)# vtp password VTP@2024
Switch1-Core(config)# vtp version 2

! Crear VLANs
Switch1-Core(config)# vlan 10
Switch1-Core(config-vlan)# name Ventas
Switch1-Core(config-vlan)# exit
Switch1-Core(config)# vlan 20
Switch1-Core(config-vlan)# name Administracion
Switch1-Core(config-vlan)# exit
Switch1-Core(config)# vlan 30
Switch1-Core(config-vlan)# name Sistemas
Switch1-Core(config-vlan)# exit
Switch1-Core(config)# vlan 99
Switch1-Core(config-vlan)# name Gestion
Switch1-Core(config-vlan)# exit

! Configurar trunks
Switch1-Core(config)# interface range FastEthernet0/23 - 24
Switch1-Core(config-if-range)# switchport mode trunk
Switch1-Core(config-if-range)# switchport trunk native vlan 99
Switch1-Core(config-if-range)# switchport trunk allowed vlan 10,20,30,99
Switch1-Core(config-if-range)# exit

! RSTP - Root Bridge
Switch1-Core(config)# spanning-tree mode rapid-pvst
Switch1-Core(config)# spanning-tree vlan 1,10,20,30,99 priority 4096

! EtherChannel hacia Switch2
Switch1-Core(config)# interface range FastEthernet0/1 - 2
Switch1-Core(config-if-range)# channel-group 1 mode active
Switch1-Core(config-if-range)# exit
Switch1-Core(config)# interface port-channel 1
Switch1-Core(config-if)# switchport mode trunk
Switch1-Core(config-if)# switchport trunk native vlan 99
Switch1-Core(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch1-Core(config-if)# exit
```

### Switch2 y Switch3 (VTP Client)
```cisco
! Configuración básica
Switch(config)# hostname Switch2-Acceso
Switch2-Acceso(config)# vtp mode client
Switch2-Acceso(config)# vtp domain EMPRESA
Switch2-Acceso(config)# vtp password VTP@2024
Switch2-Acceso(config)# vtp version 2

! RSTP
Switch2-Acceso(config)# spanning-tree mode rapid-pvst

! Puerto trunk hacia Core
Switch2-Acceso(config)# interface FastEthernet0/23
Switch2-Acceso(config-if)# switchport mode trunk
Switch2-Acceso(config-if)# switchport trunk native vlan 99
Switch2-Acceso(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch2-Acceso(config-if)# exit

! Puertos de acceso
Switch2-Acceso(config)# interface range FastEthernet0/1 - 8
Switch2-Acceso(config-if-range)# switchport mode access
Switch2-Acceso(config-if-range)# switchport access vlan 10
Switch2-Acceso(config-if-range)# exit
Switch2-Acceso(config)# interface range FastEthernet0/9 - 16
Switch2-Acceso(config-if-range)# switchport mode access
Switch2-Acceso(config-if-range)# switchport access vlan 20
Switch2-Acceso(config-if-range)# exit

! EtherChannel hacia Core
Switch2-Acceso(config)# interface range FastEthernet0/1 - 2
Switch2-Acceso(config-if-range)# channel-group 1 mode active
Switch2-Acceso(config-if-range)# exit
Switch2-Acceso(config)# interface port-channel 1
Switch2-Acceso(config-if)# switchport mode trunk
Switch2-Acceso(config-if)# switchport trunk native vlan 99
Switch2-Acceso(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch2-Acceso(config-if)# exit
```

### Verificación Final
```cisco
! Verificar VLANs
Switch1-Core# show vlan brief

! Verificar VTP
Switch1-Core# show vtp status

! Verificar trunks
Switch1-Core# show interfaces trunk

! Verificar STP
Switch1-Core# show spanning-tree

! Verificar EtherChannel
Switch1-Core# show etherchannel summary
```

---

**¡Felicidades! Ha completado el Módulo 3. Continúe con el Módulo 4 para aprender sobre Enrutamiento.**