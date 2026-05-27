# Módulo 4: Enrutamiento

## 4.1 Conceptos de Enrutamiento

### ¿Qué es un Router?
Un router es un dispositivo de capa 3 (Red) que conecta redes diferentes y toma decisiones de enrutamiento basadas en direcciones IP.

### Tabla de Enrutamiento
- Contiene rutas hacia redes destino
- Cada entrada incluye: red destino, máscara, interfaz de salida, next-hop, métrica
- Se llena mediante rutas directamente conectadas, estáticas o dinámicas

```cisco
! Ver tabla de enrutamiento
Router# show ip route
```

### Tipos de Rutas
- **Directamente Conectada (C)**: Interfaces configuradas y activas
- **Estática (S)**: Configuradas manualmente
- **Dinámica**: Aprendidas mediante protocolos (O, D, R, etc.)

## 4.2 Enrutamiento Estático

### Configuración de Ruta Estática
```cisco
! Sintaxis básica
Router(config)# ip route [red_destino] [mascara] [next_hop | interfaz]

! Ejemplo: Ruta hacia 192.168.20.0/24 vía 10.0.0.2
Router(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2

! Ruta por defecto (gateway de último recurso)
Router(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

### Ruta por Defecto
- Usada cuando no hay ruta específica para un destino
- También llamada "gateway of last resort"
- Se representa como 0.0.0.0/0

### Ventajas y Desventajas
**Ventajas:**
- Simple de configurar
- No consume ancho de banda
- Seguro (no anuncia redes)

**Desventajas:**
- No escala en redes grandes
- No se adapta a cambios automáticamente
- Requiere configuración manual en cada router

## 4.3 Enrutamiento Dinámico

### Protocolos de Enrutamiento
- **Distance Vector**: RIP, EIGRP
- **Link State**: OSPF, IS-IS
- **Balanceado**: BGP

### Métricas Comunes
- **Hop Count**: Número de saltos (RIP)
- **Bandwidth**: Ancho de banda (EIGRP, OSPF)
- **Delay**: Retardo (EIGRP)
- **Cost**: Costo basado en ancho de banda (OSPF)

## 4.4 OSPF (Open Shortest Path First)

### Características
- Protocolo link-state (estado de enlace)
- Estándar abierto (RFC 2328)
- Usa algoritmo Dijkstra (SPF)
- Convergencia rápida
- Soporta VLSM y CIDR

### Áreas OSPF
- **Area 0**: Backbone (todas las áreas deben conectarse a ella)
- **Áreas Normales**: Se conectan al backbone
- **Stub Area**: No recibe rutas externas
- **Totally Stubby**: Solo recibe ruta por defecto

### Configuración OSPF Básica
```cisco
! Habilitar OSPF con Process ID 1
Router(config)# router ospf 1

! Anunciar redes (wildcard mask)
Router(config-router)# network 192.168.10.0 0.0.0.255 area 0
Router(config-router)# network 10.0.0.0 0.0.0.3 area 0

! Configurar Router ID manualmente
Router(config-router)# router-id 1.1.1.1
```

### Wildcard Mask
- Inverso de la máscara de subred
- 255.255.255.0 → 0.0.0.255
- 255.255.255.252 → 0.0.0.3
- 255.255.255.255 → 0.0.0.0 (host específico)

### Comandos de Verificación OSPF
```cisco
Router# show ip route ospf          ! Rutas OSPF
Router# show ip ospf                ! Información OSPF
Router# show ip ospf interface      ! Interfaces OSPF
Router# show ip ospf neighbor       ! Vecinos OSPF
Router# show ip ospf database       ! Base de datos LSDB
```

### Costo OSPF
- Fórmula: Costo = 100,000,000 / Ancho de banda (bps)
- FastEthernet (100 Mbps): Costo 1
- GigabitEthernet (1 Gbps): Costo 1
- Serial T1 (1.544 Mbps): Costo 64

## 4.5 EIGRP (Enhanced Interior Gateway Routing Protocol)

### Características
- Protocolo distance-vector avanzado
- Propietario de Cisco (parcialmente abierto)
- Convergencia rápida (DUAL algorithm)
- Soporta VLSM y CIDR
- Usa número de sistema autónomo (AS)

### Configuración EIGRP Básica
```cisco
! Habilitar EIGRP con AS 100
Router(config)# router eigrp 100

! Anunciar redes
Router(config-router)# network 192.168.10.0
Router(config-router)# network 10.0.0.0

! Desactivar auto-summary (importante)
Router(config-router)# no auto-summary
```

### Comandos de Verificación EIGRP
```cisco
Router# show ip route eigrp           ! Rutas EIGRP
Router# show ip eigrp neighbors       ! Vecinos EIGRP
Router# show ip eigrp topology        ! Topología EIGRP
Router# show ip protocols             ! Información de protocolos
```

### Diferencias OSPF vs EIGRP
| Característica | OSPF | EIGRP |
|----------------|------|-------|
| Tipo | Link-State | Distance-Vector |
| Estándar | Abierto | Cisco (parcial) |
| Convergencia | Rápida | Muy rápida |
| Uso de recursos | Moderado | Bajo |
| Configuración | Compleja | Simple |

## 4.6 Enrutamiento Inter-VLAN

### Router-on-a-Stick
Un router con una interfaz física conectada a un trunk del switch, usando subinterfaces para cada VLAN.

```cisco
! Configuración Router-on-a-Stick
Router(config)# interface FastEthernet0/0
Router(config-if)# no shutdown
Router(config-if)# exit

! Subinterfaz para VLAN 10
Router(config)# interface FastEthernet0/0.10
Router(config-subif)# encapsulation dot1q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit

! Subinterfaz para VLAN 20
Router(config)# interface FastEthernet0/0.20
Router(config-subif)# encapsulation dot1q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit
```

### SVI (Switch Virtual Interface)
Usar un switch Layer 3 con interfaces VLAN para enrutamiento inter-VLAN.

```cisco
Switch(config)# ip routing
Switch(config)# interface Vlan10
Switch(config-if)# ip address 192.168.10.1 255.255.255.0
Switch(config-if)# exit
Switch(config)# interface Vlan20
Switch(config-if)# ip address 192.168.20.1 255.255.255.0
Switch(config-if)# exit
```

## 4.7 Comandos de Verificación de Enrutamiento

```cisco
! Tabla de enrutamiento
Router# show ip route
Router# show ip route [protocolo]

! Información de protocolos
Router# show ip protocols

! Interfaces y sus IPs
Router# show ip interface brief
Router# show interfaces

! Pruebas de conectividad
Router# ping [ip_destino]
Router# traceroute [ip_destino]

! Depuración (usar con precaución)
Router# debug ip routing
Router# debug ip ospf events
Router# debug ip eigrp
Router# undebug all  ! Desactivar todos los debugs
```

---

**Próxima sección**: Ejercicios prácticos de enrutamiento