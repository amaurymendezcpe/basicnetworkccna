# Módulo 3: Ejercicios de Switching

## Ejercicio 3.1: Configuración Básica de VLANs

### Objetivo
Crear y asignar puertos a VLANs en un switch.

### Escenario
Switch de acceso que necesita las siguientes VLANs:
- VLAN 10: Ventas (puertos 1-8)
- VLAN 20: Administración (puertos 9-16)
- VLAN 30: Sistemas (puertos 17-24)

### Instrucciones
1. Cree las 3 VLANs con sus nombres
2. Asigne los puertos FastEthernet0/1-8 a VLAN 10
3. Asigne los puertos FastEthernet0/9-16 a VLAN 20
4. Asigne los puertos FastEthernet0/17-24 a VLAN 30
5. Verifique la configuración

## Ejercicio 3.2: Configuración de Trunk 802.1Q

### Objetivo
Configurar enlaces trunk entre switches.

### Topología
```
[Switch1] --- [Switch2]
     |              |
   PC1            PC2
```

### Escenario
- Switch1 y Switch2 están conectados por FastEthernet0/24
- Necesitan transportar VLANs 10, 20, 30
- Native VLAN debe ser 99

### Instrucciones
1. Configure el puerto 24 de ambos switches como trunk
2. Establezca native VLAN 99
3. Permita solo VLANs 10, 20, 30, 99
4. Verifique la configuración del trunk

## Ejercicio 3.3: Laboratorio de VLANs y Trunking

### Objetivo
Implementar una red con múltiples VLANs y trunking.

### Topología
```
                    [Router]
                       |
                   [Switch1]
                    /      \
              [Switch2]  [Switch3]
```

### Escenario
- VLAN 10: Ventas (192.168.10.0/24)
- VLAN 20: Administración (192.168.20.0/24)
- VLAN 30: Sistemas (192.168.30.0/24)
- VLAN 99: Gestión (192.168.99.0/24)
- Switch1 es el switch central
- Switch2 y Switch3 son switches de acceso

### Instrucciones
1. Configure todas las VLANs en los 3 switches
2. Configure trunks entre switches
3. Asigne puertos de acceso según corresponda
4. Verifique que dispositivos en la misma VLAN pero diferentes switches puedan comunicarse

## Ejercicio 3.4: Configuración de VTP

### Objetivo
Configurar VTP para gestión centralizada de VLANs.

### Escenario
- Switch1: VTP Server (crea VLANs)
- Switch2: VTP Client (recibe VLANs)
- Switch3: VTP Client (recibe VLANs)
- Dominio: EMPRESA
- Contraseña: VTP@2024

### Instrucciones
1. Configure Switch1 como VTP Server
2. Configure Switch2 y Switch3 como VTP Clients
3. Establezca el dominio y contraseña
4. Cree VLANs en Switch1
5. Verifique que se propaguen a los clients

## Ejercicio 3.5: Configuración de STP/RSTP

### Objetivo
Configurar Spanning Tree Protocol para prevenir loops.

### Topología
```
[Switch1] --- [Switch2]
     |           |
[Switch3] ------+
```

### Escenario
- Todos los switches están interconectados
- Switch1 debe ser el Root Bridge
- Use RSTP para convergencia rápida

### Instrucciones
1. Configure RSTP en todos los switches
2. Establezca Switch1 como Root Bridge (prioridad 4096)
3. Verifique el estado de STP
4. Identifique Root Ports, Designated Ports y Blocking Ports

## Ejercicio 3.6: Configuración de EtherChannel

### Objetivo
Agrupar enlaces físicos en un EtherChannel.

### Topología
```
[Switch1] === [Switch2]
   (4 enlaces)
```

### Escenario
- 4 enlaces FastEthernet entre Switch1 y Switch2
- Usar LACP (802.3ad)
- El EtherChannel debe ser trunk

### Instrucciones
1. Configure EtherChannel con LACP en ambos switches
2. Agrupe FastEthernet0/1-4 en channel-group 1
3. Configure el port-channel como trunk
4. Verifique el estado del EtherChannel

## Ejercicio 3.7: Laboratorio Completo de Switching

### Objetivo
Integrar todos los conceptos de switching.

### Topología
```
                    [Router]
                       |
                   [Switch1] (Core)
                    /      \
              [Switch2]  [Switch3] (Acceso)
```

### Escenario
Empresa con los siguientes requisitos:
- VLAN 10: Ventas (puertos 1-8 en switches de acceso)
- VLAN 20: Administración (puertos 9-16)
- VLAN 30: Sistemas (puertos 17-24)
- VLAN 99: Gestión (switches)
- Trunks entre switches con native VLAN 99
- VTP Server en Switch1, Clients en Switch2 y Switch3
- RSTP con Switch1 como Root
- EtherChannel entre Switch1 y Switch2 (2 enlaces)

### Instrucciones
1. Configure VTP en todos los switches
2. Cree VLANs en Switch1 (Server)
3. Configure trunks entre switches
4. Asigne puertos de acceso
5. Configure RSTP
6. Configure EtherChannel
7. Verifique toda la configuración

---

**Nota**: Las soluciones se encuentran en la carpeta `soluciones/`