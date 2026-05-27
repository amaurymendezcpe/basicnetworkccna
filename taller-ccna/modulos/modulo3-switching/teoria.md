# Módulo 3: Switching

## 3.1 Conceptos de Switching

### ¿Qué es un Switch?
Un switch es un dispositivo de capa 2 (Enlace de Datos) que conecta múltiples dispositivos en una red LAN y utiliza direcciones MAC para reenviar frames solo al puerto de destino.

### Tabla MAC
- Los switches aprenden direcciones MAC observando el tráfico entrante
- Cada entrada incluye: MAC, puerto, VLAN, tipo
- Los entries envejecen después de 300 segundos por defecto

```cisco
! Ver tabla MAC
Switch# show mac address-table
```

### Tipos de Puertos
- **Access Port**: Pertenece a una sola VLAN, tráfico sin tag
- **Trunk Port**: Transporta tráfico de múltiples VLANs, usa tagging 802.1Q

## 3.2 VLANs (Virtual LANs)

### Beneficios de las VLANs
- Segmentación lógica de la red
- Mejora de seguridad
- Reducción de dominios de broadcast
- Organización por departamentos/funciones

### Rangos de VLAN
- **Normales**: 1-1005 (1 es default, 1002-1005 son FDDI/Token Ring)
- **Extendidas**: 1006-4094

### Configuración de VLANs

```cisco
! Crear VLANs
Switch(config)# vlan 10
Switch(config-vlan)# name Ventas
Switch(config-vlan)# exit

Switch(config)# vlan 20
Switch(config-vlan)# name Administracion
Switch(config-vlan)# exit

! Asignar puertos a VLANs (Access Port)
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit

! Ver VLANs
Switch# show vlan brief
Switch# show vlan id 10
```

## 3.3 Trunking (802.1Q)

### ¿Qué es Trunking?
El trunking permite que un solo enlace físico transporte tráfico de múltiples VLANs entre switches.

### Configuración de Trunk
```cisco
! Configurar puerto como trunk
Switch(config)# interface FastEthernet0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk native vlan 99
Switch(config-if)# switchport trunk allowed vlan 10,20,30,99
Switch(config-if)# exit

! Ver configuración de trunk
Switch# show interfaces trunk
Switch# show interfaces FastEthernet0/24 switchport
```

### Native VLAN
- VLAN cuyo tráfico viaja sin tag por el trunk
- Por defecto es VLAN 1
- Debe ser la misma en ambos extremos del trunk
- Se recomienda usar una VLAN no utilizada (ej. 99)

## 3.4 VTP (VLAN Trunking Protocol)

### Modos VTP
- **Server**: Crea, modifica, elimina VLANs. Envía/Recibe actualizaciones.
- **Client**: Recibe actualizaciones. No puede modificar VLANs.
- **Transparent**: Reenvía actualizaciones. Puede tener VLANs locales.

### Configuración VTP
```cisco
! Configurar modo VTP
Switch(config)# vtp mode server
Switch(config)# vtp domain MI_EMPRESA
Switch(config)# vtp password secreto123
Switch(config)# vtp version 2

! Ver información VTP
Switch# show vtp status
```

### Mejores Prácticas VTP
- Usar modo transparent en redes pequeñas
- Siempre configurar contraseña VTP
- Usar la misma versión en todos los switches

## 3.5 STP (Spanning Tree Protocol)

### Propósito de STP
- Prevenir loops de capa 2
- Proporcionar redundancia
- Crear un árbol sin loops

### Tipos de STP
- **802.1D**: STP tradicional (lento, 50 segundos)
- **802.1w**: RSTP (Rapid STP, más rápido)
- **802.1s**: MST (Multiple STP)

### Puertos STP
- **Root Port**: Puerto hacia el root bridge
- **Designated Port**: Puerto que reenvía tráfico
- **Blocking Port**: Puerto bloqueado para prevenir loops

### Configuración de RSTP
```cisco
! Habilitar RSTP
Switch(config)# spanning-tree mode rapid-pvst

! Configurar prioridad del bridge
Switch(config)# spanning-tree vlan 1 priority 4096

! Ver STP
Switch# show spanning-tree
Switch# show spanning-tree vlan 1
```

### Root Bridge
- El switch con prioridad más baja se convierte en root
- Prioridad por defecto: 32768
- Valores válidos: múltiplos de 4096 (0, 4096, 8192, ...)

## 3.6 EtherChannel

### ¿Qué es EtherChannel?
Agrupación de múltiples enlaces físicos en un solo enlace lógico para:
- Aumentar ancho de banda
- Proporcionar redundancia
- Balanceo de carga

### Protocolos de EtherChannel
- **PAgP**: Protocolo propietario de Cisco
- **LACP**: Estándar 802.3ad (recomendado)

### Configuración de EtherChannel (LACP)
```cisco
! Crear canal
Switch(config)# interface range FastEthernet0/1 - 4
Switch(config-if-range)# channel-group 1 mode active
Switch(config-if-range)# exit

! Configurar interfaz port-channel
Switch(config)# interface port-channel 1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30
Switch(config-if)# exit

! Ver EtherChannel
Switch# show etherchannel summary
Switch# show lacp neighbor
```

### Modos de EtherChannel
- **PAgP**: auto (negocia), desirable (activo)
- **LACP**: passive (negocia), active (activo)

## 3.7 Comandos de Verificación de Switching

```cisco
! Información de VLANs
Switch# show vlan brief
Switch# show vlan
Switch# show interfaces switchport

! Información de Trunk
Switch# show interfaces trunk
Switch# show interfaces [interface] switchport

! Tabla MAC
Switch# show mac address-table
Switch# show mac address-table dynamic
Switch# show mac address-table address xxxx.xxxx.xxxx

! STP
Switch# show spanning-tree
Switch# show spanning-tree summary
Switch# show spanning-tree detail

! EtherChannel
Switch# show etherchannel summary
Switch# show etherchannel port-channel
```

---

**Próxima sección**: Ejercicios prácticos de switching