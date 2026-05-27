# Módulo 4: Soluciones de Enrutamiento

## Solución Ejercicio 4.1: Enrutamiento Estático Básico

### Router1
```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router1
Router1(config)#

! Interfaz LAN
Router1(config)# interface FastEthernet0/0
Router1(config-if)# ip address 192.168.10.1 255.255.255.0
Router1(config-if)# description LAN Local
Router1(config-if)# no shutdown
Router1(config-if)# exit

! Interfaz WAN
Router1(config)# interface Serial0/0/0
Router1(config-if)# ip address 10.0.0.1 255.255.255.252
Router1(config-if)# description Enlace a Router2
Router1(config-if)# no shutdown
Router1(config-if)# exit

! Ruta estática hacia red remota
Router1(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2

! Guardar
Router1(config)# end
Router1# copy running-config startup-config
```

### Router2
```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router2
Router2(config)#

! Interfaz LAN
Router2(config)# interface FastEthernet0/0
Router2(config-if)# ip address 192.168.20.1 255.255.255.0
Router2(config-if)# description LAN Local
Router2(config-if)# no shutdown
Router2(config-if)# exit

! Interfaz WAN
Router2(config)# interface Serial0/0/0
Router2(config-if)# ip address 10.0.0.2 255.255.255.252
Router2(config-if)# description Enlace a Router1
Router2(config-if)# no shutdown
Router2(config-if)# exit

! Ruta estática hacia red remota
Router2(config)# ip route 192.168.10.0 255.255.255.0 10.0.0.1

! Guardar
Router2(config)# end
Router2# copy running-config startup-config
```

### Verificación
```cisco
! Ver tabla de enrutamiento
Router1# show ip route
! Debe mostrar:
! C    192.168.10.0/24 is directly connected, FastEthernet0/0
! C    10.0.0.0/30 is directly connected, Serial0/0/0
! S    192.168.20.0/24 [1/0] via 10.0.0.2

! Probar conectividad
Router1# ping 192.168.20.1
```

## Solución Ejercicio 4.2: Enrutamiento Estático con Ruta por Defecto

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-Internet
Router-Internet(config)#

! Interfaz LAN
Router-Internet(config)# interface FastEthernet0/0
Router-Internet(config-if)# ip address 192.168.1.1 255.255.255.0
Router-Internet(config-if)# description LAN Interna
Router-Internet(config-if)# no shutdown
Router-Internet(config-if)# exit

! Interfaz WAN (hacia ISP)
Router-Internet(config)# interface Serial0/0/0
Router-Internet(config-if)# ip address 203.0.113.1 255.255.255.252
Router-Internet(config-if)# description Enlace a ISP
Router-Internet(config-if)# no shutdown
Router-Internet(config-if)# exit

! Ruta por defecto hacia ISP
Router-Internet(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2

! Guardar
Router-Internet(config)# end
Router-Internet# copy running-config startup-config
```

### Verificación
```cisco
Router-Internet# show ip route
! Debe mostrar:
! S*   0.0.0.0/0 is directly connected, Serial0/0/0
! C    192.168.1.0/24 is directly connected, FastEthernet0/0

! Probar desde un PC en la LAN
PC> ping 8.8.8.8
```

## Solución Ejercicio 4.3: Configuración de OSPF Básico

### Router1
```cisco
Router1(config)# interface Loopback0
Router1(config-if)# ip address 192.168.10.1 255.255.255.0
Router1(config-if)# exit

Router1(config)# interface Serial0/0/0
Router1(config-if)# ip address 10.0.0.1 255.255.255.252
Router1(config-if)# no shutdown
Router1(config-if)# exit

Router1(config)# interface Serial0/0/1
Router1(config-if)# ip address 10.0.0.5 255.255.255.252
Router1(config-if)# no shutdown
Router1(config-if)# exit

! Configurar OSPF
Router1(config)# router ospf 1
Router1(config-router)# router-id 1.1.1.1
Router1(config-router)# network 192.168.10.0 0.0.0.255 area 0
Router1(config-router)# network 10.0.0.0 0.0.0.3 area 0
Router1(config-router)# network 10.0.0.4 0.0.0.3 area 0
Router1(config-router)# exit
```

### Router2
```cisco
Router2(config)# interface Loopback0
Router2(config-if)# ip address 192.168.20.1 255.255.255.0
Router2(config-if)# exit

Router2(config)# interface Serial0/0/0
Router2(config-if)# ip address 10.0.0.2 255.255.255.252
Router2(config-if)# no shutdown
Router2(config-if)# exit

Router2(config)# interface Serial0/0/1
Router2(config-if)# ip address 10.0.0.9 255.255.255.252
Router2(config-if)# no shutdown
Router2(config-if)# exit

! Configurar OSPF
Router2(config)# router ospf 1
Router2(config-router)# router-id 2.2.2.2
Router2(config-router)# network 192.168.20.0 0.0.0.255 area 0
Router2(config-router)# network 10.0.0.0 0.0.0.3 area 0
Router2(config-router)# network 10.0.0.8 0.0.0.3 area 0
Router2(config-router)# exit
```

### Router3
```cisco
Router3(config)# interface Loopback0
Router3(config-if)# ip address 192.168.30.1 255.255.255.0
Router3(config-if)# exit

Router3(config)# interface Serial0/0/0
Router3(config-if)# ip address 10.0.0.6 255.255.255.252
Router3(config-if)# no shutdown
Router3(config-if)# exit

Router3(config)# interface Serial0/0/1
Router3(config-if)# ip address 10.0.0.10 255.255.255.252
Router3(config-if)# no shutdown
Router3(config-if)# exit

! Configurar OSPF
Router3(config)# router ospf 1
Router3(config-router)# router-id 3.3.3.3
Router3(config-router)# network 192.168.30.0 0.0.0.255 area 0
Router3(config-router)# network 10.0.0.4 0.0.0.3 area 0
Router3(config-router)# network 10.0.0.8 0.0.0.3 area 0
Router3(config-router)# exit
```

### Verificación
```cisco
! Ver vecinos OSPF
Router1# show ip ospf neighbor
! Debe mostrar 2 vecinos (Router2 y Router3)

! Ver rutas OSPF
Router1# show ip route ospf
! Debe mostrar rutas hacia 192.168.20.0/24 y 192.168.30.0/24

! Ver base de datos OSPF
Router1# show ip ospf database
```

## Solución Ejercicio 4.4: Configuración de EIGRP

### HQ-Router
```cisco
HQ-Router(config)# interface Loopback0
HQ-Router(config-if)# ip address 10.1.1.1 255.255.255.0
HQ-Router(config-if)# exit

HQ-Router(config)# interface Serial0/0/0
HQ-Router(config-if)# ip address 192.168.100.1 255.255.255.252
HQ-Router(config-if)# no shutdown
HQ-Router(config-if)# exit

HQ-Router(config)# interface Serial0/0/1
HQ-Router(config-if)# ip address 192.168.101.1 255.255.255.252
HQ-Router(config-if)# no shutdown
HQ-Router(config-if)# exit

! Configurar EIGRP
HQ-Router(config)# router eigrp 100
HQ-Router(config-router)# no auto-summary
HQ-Router(config-router)# network 10.0.0.0
HQ-Router(config-router)# network 192.168.100.0
HQ-Router(config-router)# network 192.168.101.0
HQ-Router(config-router)# exit
```

### Sucursal1
```cisco
Sucursal1(config)# interface Loopback0
Sucursal1(config-if)# ip address 172.16.1.1 255.255.0.0
Sucursal1(config-if)# exit

Sucursal1(config)# interface Serial0/0/0
Sucursal1(config-if)# ip address 192.168.100.2 255.255.255.252
Sucursal1(config-if)# no shutdown
Sucursal1(config-if)# exit

! Configurar EIGRP
Sucursal1(config)# router eigrp 100
Sucursal1(config-router)# no auto-summary
Sucursal1(config-router)# network 172.16.0.0
Sucursal1(config-router)# network 192.168.100.0
Sucursal1(config-router)# exit
```

### Sucursal2
```cisco
Sucursal2(config)# interface Loopback0
Sucursal2(config-if)# ip address 172.17.1.1 255.255.255.0
Sucursal2(config-if)# exit

Sucursal2(config)# interface Serial0/0/0
Sucursal2(config-if)# ip address 192.168.101.2 255.255.255.252
Sucursal2(config-if)# no shutdown
Sucursal2(config-if)# exit

! Configurar EIGRP
Sucursal2(config)# router eigrp 100
Sucursal2(config-router)# no auto-summary
Sucursal2(config-router)# network 172.17.0.0
Sucursal2(config-router)# network 192.168.101.0
Sucursal2(config-router)# exit
```

### Verificación
```cisco
! Ver vecinos EIGRP
HQ-Router# show ip eigrp neighbors

! Ver topología EIGRP
HQ-Router# show ip eigrp topology

! Ver rutas EIGRP
HQ-Router# show ip route eigrp
```

## Solución Ejercicio 4.5: Enrutamiento Inter-VLAN (Router-on-a-Stick)

### Switch
```cisco
Switch(config)# vlan 10
Switch(config-vlan)# name Ventas
Switch(config-vlan)# exit
Switch(config)# vlan 20
Switch(config-vlan)# name Administracion
Switch(config-vlan)# exit

! Puerto hacia PCs
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit
Switch(config)# interface FastEthernet0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit

! Puerto trunk hacia router
Switch(config)# interface FastEthernet0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk native vlan 99
Switch(config-if)# exit
```

### Router
```cisco
Router(config)# interface FastEthernet0/0
Router(config-if)# no shutdown
Router(config-if)# exit

! Subinterfaz VLAN 10
Router(config)# interface FastEthernet0/0.10
Router(config-subif)# encapsulation dot1q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit

! Subinterfaz VLAN 20
Router(config)# interface FastEthernet0/0.20
Router(config-subif)# encapsulation dot1q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit
```

### Verificación
```cisco
! Desde PC en VLAN 10 (192.168.10.10)
PC1> ping 192.168.20.10  ! Debe responder

! Ver rutas en router
Router# show ip route
```

## Solución Ejercicio 4.6: Laboratorio Completo de Enrutamiento

### Router-HQ (Router-on-a-Stick + OSPF)
```cisco
Router-HQ(config)# interface FastEthernet0/0
Router-HQ(config-if)# no shutdown
Router-HQ(config-if)# exit

! Subinterfaces para VLANs
Router-HQ(config)# interface FastEthernet0/0.10
Router-HQ(config-subif)# encapsulation dot1q 10
Router-HQ(config-subif)# ip address 192.168.10.1 255.255.255.0
Router-HQ(config-subif)# exit

Router-HQ(config)# interface FastEthernet0/0.20
Router-HQ(config-subif)# encapsulation dot1q 20
Router-HQ(config-subif)# ip address 192.168.20.1 255.255.255.0
Router-HQ(config-subif)# exit

Router-HQ(config)# interface FastEthernet0/0.30
Router-HQ(config-subif)# encapsulation dot1q 30
Router-HQ(config-subif)# ip address 192.168.30.1 255.255.255.0
Router-HQ(config-subif)# exit

! Interfaz hacia sucursal
Router-HQ(config)# interface Serial0/0/0
Router-HQ(config-if)# ip address 10.0.0.1 255.255.255.252
Router-HQ(config-if)# no shutdown
Router-HQ(config-if)# exit

! OSPF
Router-HQ(config)# router ospf 1
Router-HQ(config-router)# router-id 1.1.1.1
Router-HQ(config-router)# network 192.168.10.0 0.0.0.255 area 0
Router-HQ(config-router)# network 192.168.20.0 0.0.0.255 area 0
Router-HQ(config-router)# network 192.168.30.0 0.0.0.255 area 0
Router-HQ(config-router)# network 10.0.0.0 0.0.0.3 area 0
Router-HQ(config-router)# exit
```

### Router-Sucursal (OSPF)
```cisco
Router-Sucursal(config)# interface FastEthernet0/0
Router-Sucursal(config-if)# ip address 192.168.40.1 255.255.255.0
Router-Sucursal(config-if)# no shutdown
Router-Sucursal(config-if)# exit

Router-Sucursal(config)# interface Serial0/0/0
Router-Sucursal(config-if)# ip address 10.0.0.2 255.255.255.252
Router-Sucursal(config-if)# no shutdown
Router-Sucursal(config-if)# exit

Router-Sucursal(config)# router ospf 1
Router-Sucursal(config-router)# router-id 2.2.2.2
Router-Sucursal(config-router)# network 192.168.40.0 0.0.0.255 area 0
Router-Sucursal(config-router)# network 10.0.0.0 0.0.0.3 area 0
Router-Sucursal(config-router)# exit
```

### Verificación Final
```cisco
! Ver tabla de enrutamiento completa
Router-HQ# show ip route

! Ver vecinos OSPF
Router-HQ# show ip ospf neighbor

! Probar conectividad end-to-end
! Desde PC1 (VLAN 10) hacer ping a PC5 (Sucursal)
PC1> ping 192.168.40.10
```

---

**¡Felicidades! Ha completado el Módulo 4. Continúe con el Módulo 5 para aprender sobre Servicios de Red.**