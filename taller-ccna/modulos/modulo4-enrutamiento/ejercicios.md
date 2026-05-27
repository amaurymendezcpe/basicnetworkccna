# Módulo 4: Ejercicios de Enrutamiento

## Ejercicio 4.1: Enrutamiento Estático Básico

### Objetivo
Configurar enrutamiento estático entre dos routers.

### Topología
```
[Router1] --- [Router2]
   |              |
192.168.10.0/24  192.168.20.0/24
```

### Escenario
- Router1 tiene la red 192.168.10.0/24
- Router2 tiene la red 192.168.20.0/24
- Enlace entre routers: 10.0.0.0/30
  - Router1: 10.0.0.1
  - Router2: 10.0.0.2

### Instrucciones
1. Configure las interfaces de ambos routers
2. Configure rutas estáticas para alcanzar la red remota
3. Verifique conectividad con ping
4. Verifique la tabla de enrutamiento

## Ejercicio 4.2: Enrutamiento Estático con Ruta por Defecto

### Objetivo
Configurar una ruta por defecto para acceso a Internet.

### Topología
```
[LAN] --- [Router] --- [ISP]
         192.168.1.0/24    |
                        203.0.113.0/30
```

### Escenario
- Router conecta LAN 192.168.1.0/24 a Internet
- Interfaz hacia ISP: 203.0.113.1/30
- Gateway del ISP: 203.0.113.2

### Instrucciones
1. Configure la interfaz LAN (192.168.1.1/24)
2. Configure la interfaz WAN (203.0.113.1/30)
3. Configure ruta por defecto hacia el ISP
4. Verifique que la LAN puede alcanzar Internet

## Ejercicio 4.3: Configuración de OSPF Básico

### Objetivo
Configurar OSPF en una red de 3 routers.

### Topología
```
        [Router1]
         /     \
    [Router2] [Router3]
```

### Escenario
- Todos los routers en Área 0
- Router1: 192.168.10.0/24, 10.0.0.0/30, 10.0.0.4/30
- Router2: 192.168.20.0/24, 10.0.0.0/30, 10.0.0.8/30
- Router3: 192.168.30.0/24, 10.0.0.4/30, 10.0.0.8/30

### Instrucciones
1. Configure las interfaces de todos los routers
2. Habilite OSPF proceso 1 en todos los routers
3. Anuncie todas las redes en área 0
4. Verifique adyacencias OSPF
5. Verifique que todas las rutas se aprenden

## Ejercicio 4.4: Configuración de EIGRP

### Objetivo
Configurar EIGRP en una red corporativa.

### Topología
```
[HQ-Router] --- [Sucursal1]
      |
[Sucursal2]
```

### Escenario
- AS de EIGRP: 100
- HQ-Router: 10.0.0.0/8 (red corporativa)
- Sucursal1: 172.16.0.0/16
- Sucursal2: 172.17.0.0/16
- Enlaces serial: 192.168.100.0/30, 192.168.101.0/30

### Instrucciones
1. Configure las interfaces de todos los routers
2. Habilite EIGRP AS 100 en todos los routers
3. Desactive auto-summary
4. Anuncie todas las redes
5. Verifique vecinos EIGRP
6. Verifique la tabla de topología

## Ejercicio 4.5: Enrutamiento Inter-VLAN (Router-on-a-Stick)

### Objetivo
Configurar enrutamiento entre VLANs usando router.

### Topología
```
[PC-VLAN10] --- [Switch] --- [Router]
[PC-VLAN20] ---     |          |
                   trunk     subinterfaces
```

### Escenario
- VLAN 10: 192.168.10.0/24 (Ventas)
- VLAN 20: 192.168.20.0/24 (Administración)
- Router: FastEthernet0/0 conectado a trunk
- Switch: puerto trunk hacia router

### Instrucciones
1. Configure VLANs en el switch
2. Configure puerto trunk en el switch
3. Configure subinterfaces en el router
4. Verifique que PCs en diferentes VLANs pueden comunicarse

## Ejercicio 4.6: Laboratorio Completo de Enrutamiento

### Objetivo
Integrar switching y enrutamiento en una red corporativa.

### Topología
```
                    [Router-HQ]
                   /     |     \
            [SW1]      [SW2]   [Router-Sucursal]
             / \        / \           |
         PC1   PC2   PC3  PC4       [SW3]
                                      |
                                     PC5
```

### Escenario
- HQ: VLAN 10 (Ventas), VLAN 20 (Admin), VLAN 30 (Sistemas)
- Sucursal: VLAN 40 (Operaciones)
- Router-HQ hace router-on-a-stick para VLANs
- Enlace HQ-Sucursal: 10.0.0.0/30
- OSPF en toda la red (área 0)

### Instrucciones
1. Configure VLANs en todos los switches
2. Configure trunks entre switches y router
3. Configure subinterfaces en Router-HQ
4. Configure interfaces en Router-Sucursal
5. Habilite OSPF en ambos routers
6. Verifique conectividad end-to-end

---

**Nota**: Las soluciones se encuentran en la carpeta `soluciones/`