# Guía de Laboratorios Prácticos - Taller CCNA

## Introducción

Esta guía proporciona instrucciones para crear y practicar con laboratorios en Cisco Packet Tracer o GNS3. Cada laboratorio está diseñado para reforzar los conceptos aprendidos en los módulos teóricos.

## Software Requerido

1. **Cisco Packet Tracer** (Recomendado para principiantes)
   - Gratuito con cuenta de Cisco Networking Academy
   - Ideal para laboratorios CCNA básicos e intermedios
   - Descarga: https://www.netacad.com/courses/packet-tracer

2. **GNS3** (Para laboratorios más avanzados)
   - Gratuito y de código abierto
   - Usa imágenes IOS reales
   - Más complejo pero más realista
   - Descarga: https://www.gns3.com/

## Laboratorio 1: Configuración Básica de Router y Switch

### Objetivo
Practicar configuración inicial de dispositivos Cisco.

### Topología
```
[PC1] --- [Router] --- [Switch] --- [PC2]
```

### Dispositivos
- 1 Router (1941 o 2901)
- 1 Switch (2960)
- 2 PCs
- Cables necesarios

### Pasos
1. Conecte los dispositivos según la topología
2. Configure el router:
   - Hostname: Router1
   - Interfaces con IPs
   - Contraseñas
   - SSH
3. Configure el switch:
   - Hostname: Switch1
   - IP de gestión
   - Contraseñas
4. Configure PCs con IPs estáticas
5. Verifique conectividad con ping

### Habilidades Practicadas
- Navegación en IOS
- Configuración de interfaces
- Configuración de contraseñas
- SSH
- Verificación de conectividad

## Laboratorio 2: VLANs y Trunking

### Objetivo
Implementar segmentación de red con VLANs.

### Topología
```
[PC-VLAN10] --- [Switch1] --- [Switch2] --- [PC-VLAN20]
                   |              |
              [Router] (Router-on-a-Stick)
```

### Dispositivos
- 1 Router
- 2 Switches
- 2-4 PCs

### Pasos
1. Configure VLANs en ambos switches:
   - VLAN 10: Ventas
   - VLAN 20: Administración
2. Configure trunk entre switches
3. Configure router-on-a-stick para inter-VLAN routing
4. Asigne puertos de acceso a VLANs
5. Verifique que PCs en diferentes VLANs puedan comunicarse

### Habilidades Practicadas
- Creación de VLANs
- Configuración de access ports
- Configuración de trunk ports (802.1Q)
- Subinterfaces en router
- Enrutamiento inter-VLAN

## Laboratorio 3: Enrutamiento Estático y OSPF

### Objetivo
Configurar enrutamiento entre múltiples routers.

### Topología
```
[Router1] --- [Router2] --- [Router3]
    |             |             |
 [LAN1]       [LAN2]        [LAN3]
```

### Dispositivos
- 3 Routers
- 3 Switches (opcional, para LANs)
- 3 PCs (una por LAN)

### Pasos
1. Configure interfaces en todos los routers
2. Configure enrutamiento estático:
   - Cada router debe alcanzar todas las redes
3. Elimine rutas estáticas y configure OSPF:
   - Process ID: 1
   - Area: 0
4. Verifique tablas de enrutamiento
5. Pruebe conectividad end-to-end

### Habilidades Practicadas
- Enrutamiento estático
- Enrutamiento dinámico (OSPF)
- Verificación de rutas
- Troubleshooting

## Laboratorio 4: DHCP y NAT

### Objetivo
Configurar servicios DHCP y NAT para acceso a Internet.

### Topología
```
[PCs] --- [Switch] --- [Router] --- [Internet Cloud]
```

### Dispositivos
- 1 Router
- 1 Switch
- 2-4 PCs
- 1 servidor (simulando ISP)

### Pasos
1. Configure el router como servidor DHCP
2. Configure PAT (NAT overload) para acceso a Internet
3. Configure ACLs para controlar tráfico saliente
4. Verifique que PCs obtengan IP automáticamente
5. Pruebe acceso a Internet simulado

### Habilidades Practicadas
- Configuración de DHCP
- NAT/PAT
- ACLs extendidas
- Verificación de servicios

## Laboratorio 5: Seguridad de Switching

### Objetivo
Implementar características de seguridad en switches.

### Topología
```
[PCs] --- [Switch-Acceso] --- [Switch-Distribucion] --- [Router]
```

### Dispositivos
- 2 Switches
- 1 Router
- 2-4 PCs

### Pasos
1. Configure Port Security en switch de acceso
2. Configure DHCP Snooping
3. Configure Dynamic ARP Inspection (DAI)
4. Configure IP Source Guard
5. Configure BPDU Guard y Root Guard
6. Pruebe las características de seguridad

### Habilidades Practicadas
- Port Security
- DHCP Snooping
- DAI
- IP Source Guard
- STP Security

## Laboratorio 6: Red Corporativa Completa

### Objetivo
Integrar todos los conceptos en una red corporativa completa.

### Topología
```
                    [ISP Router]
                         |
                    [Firewall/Router Borde]
                         |
              [Router Core/Distribucion]
                    /     |     \
            [SW1]      [SW2]   [SW3]
             / \        / \     / \
           PC1 PC2    PC3 PC4 PC5 PC6
```

### Dispositivos
- 2 Routers
- 3 Switches
- 6 PCs
- 1 servidor (opcional)

### Escenario
Empresa con:
- Sede principal con 3 departamentos (VLANs)
- Conexión a Internet
- Servicios DHCP internos
- NAT para acceso externo
- Seguridad en switches
- Enrutamiento OSPF

### Configuraciones Requeridas

#### Router Borde
- NAT/PAT para acceso a Internet
- ACLs de seguridad
- SSH seguro
- Ruta por defecto hacia ISP

#### Router Core
- OSPF para enrutamiento interno
- Subinterfaces para router-on-a-stick (si es necesario)
- DHCP para cada VLAN

#### Switches
- VLANs para cada departamento
- Trunks entre switches
- Port Security
- DHCP Snooping
- DAI
- BPDU Guard

### Verificación
1. Todos los PCs deben obtener IP por DHCP
2. PCs en diferentes VLANs deben poder comunicarse
3. Todos los PCs deben poder acceder a Internet simulado
4. Las características de seguridad deben estar activas
5. OSPF debe tener todas las rutas

## Consejos para Laboratorios

### En Packet Tracer
1. Use el modo "Simulation" para ver el flujo de paquetes
2. Agregue notas a la topología con direcciones IP
3. Guarde versiones de su trabajo
4. Use el "Activity Wizard" para crear ejercicios autoevaluables

### En GNS3
1. Use snapshots antes de hacer cambios grandes
2. Configure consolas separadas para cada dispositivo
3. Use Wireshark integrado para capturar tráfico
4. Guarde proyectos completos regularmente

### Troubleshooting General
1. Verifique siempre el estado de interfaces (`show ip interface brief`)
2. Revise tablas de enrutamiento (`show ip route`)
3. Use `ping` y `traceroute` para verificar conectividad
4. Verifique configuraciones con `show running-config`
5. Revise logs con `show logging`

## Evaluación de Laboratorios

Para cada laboratorio, verifique:

### Configuración
- [ ] Todos los dispositivos están configurados
- [ ] Las IPs son correctas
- [ ] Las contraseñas están establecidas
- [ ] Los servicios están habilitados

### Conectividad
- [ ] Ping entre dispositivos locales
- [ ] Ping entre dispositivos remotos
- [ ] Acceso a servicios (DHCP, Internet)

### Seguridad
- [ ] Contraseñas encriptadas
- [ ] SSH configurado
- [ ] ACLs aplicadas
- [ ] Características de seguridad activas

### Verificación
- [ ] Comandos show ejecutados
- [ ] Salidas interpretadas correctamente
- [ ] Problemas identificados y resueltos

## Recursos Adicionales

### Comandos Útiles para Laboratorios

```cisco
! Guardar configuración
copy running-config startup-config
write memory

! Ver estado de interfaces
show ip interface brief
show interfaces status

! Ver conectividad
ping [ip]
traceroute [ip]

! Ver configuración
show running-config
show startup-config

! Ver enrutamiento
show ip route
show ip protocols
show ip ospf neighbor

! Ver switching
show vlan brief
show interfaces trunk
show mac address-table

! Ver servicios
show ip dhcp binding
show ip nat translations
show access-lists
```

### Sitios para Practicar

1. **Cisco Packet Tracer Activities**: Actividades oficiales de Cisco
2. **Boson NetSim**: Simulador comercial con laboratorios guiados
3. **INE Free Labs**: Laboratorios gratuitos de INE
4. **Jeremy's IT Lab**: Laboratorios gratuitos en YouTube

## Próximos Pasos

Después de completar estos laboratorios:

1. **Cree sus propios laboratorios** basados en escenarios reales
2. **Practique troubleshooting** intencionalmente rompiendo configuraciones
3. **Estudie para la certificación CCNA** con laboratorios adicionales
4. **Explore tecnologías avanzadas** como IPv6, MPLS, SD-Access

---

**¡La práctica constante es la clave para dominar las redes Cisco!**