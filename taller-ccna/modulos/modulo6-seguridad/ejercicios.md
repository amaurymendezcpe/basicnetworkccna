# Módulo 6: Ejercicios de Seguridad Básica

## Ejercicio 6.1: Configuración de Port Security

### Objetivo
Configurar seguridad de puertos en un switch para prevenir ataques de inundación MAC.

### Escenario
- Puertos 1-8: Máximo 2 direcciones MAC, modo restrict
- Puertos 9-16: Máximo 1 dirección MAC, modo shutdown
- Usar MAC addresses sticky para aprendizaje automático

### Instrucciones
1. Configure port security en los puertos 1-8 con máximo 2 MACs
2. Configure port security en los puertos 9-16 con máximo 1 MAC
3. Habilite MAC addresses sticky
4. Verifique la configuración

## Ejercicio 6.2: Configuración de DHCP Snooping

### Objetivo
Implementar DHCP snooping para prevenir servidores DHCP no autorizados.

### Topología
```
[PCs] --- [Switch] --- [Router-DHCP]
           |
      [Rogue DHCP]
```

### Escenario
- VLANs 10, 20, 30 necesitan protección
- Puerto 24 (hacia router) es de confianza
- Puertos 1-23 son de acceso (untrusted)
- Limitar tasa de paquetes DHCP a 10 por segundo

### Instrucciones
1. Habilite DHCP snooping globalmente
2. Configure DHCP snooping para las VLANs 10, 20, 30
3. Configure el puerto 24 como trusted
4. Configure limitación de tasa en puertos de acceso
5. Verifique la configuración

## Ejercicio 6.3: Configuración de Dynamic ARP Inspection (DAI)

### Objetivo
Prevenir ataques de ARP spoofing usando DAI.

### Escenario
- VLANs 10, 20 necesitan protección DAI
- Puerto 24 (hacia router) es de confianza
- Puertos de acceso son untrusted

### Instrucciones
1. Habilite DAI para las VLANs 10 y 20
2. Configure el puerto 24 como trusted para ARP
3. Verifique la configuración
4. Pruebe que ARP funciona correctamente

## Ejercicio 6.4: Configuración de 802.1X

### Objetivo
Implementar autenticación 802.1X para acceso a la red.

### Escenario
- Servidor RADIUS: 192.168.1.100
- Clave compartida: RadiusKey123
- Puertos 1-8 requieren autenticación 802.1X
- Modo: auto (puerto en modo unauthorized hasta autenticar)

### Instrucciones
1. Habilite AAA en el switch
2. Configure el servidor RADIUS
3. Configure método de autenticación 802.1X
4. Habilite 802.1X globalmente
5. Configure puertos para 802.1X
6. Verifique la configuración

## Ejercicio 6.5: Configuración de BPDU Guard y Root Guard

### Objetivo
Proteger la topología STP contra cambios no autorizados.

### Escenario
- Puertos de acceso (1-23): PortFast + BPDU Guard
- Puerto hacia otro switch (24): Root Guard
- Prevenir que switches no autorizados se conviertan en root

### Instrucciones
1. Configure PortFast en puertos de acceso
2. Configure BPDU Guard en puertos de acceso
3. Configure Root Guard en puerto hacia otros switches
4. Verifique la configuración STP

## Ejercicio 6.6: Seguridad SSH Avanzada

### Objetivo
Configurar SSH de manera segura en routers.

### Escenario
- Solo SSH versión 2
- Claves RSA de 2048 bits
- Timeout de 60 segundos
- Máximo 3 intentos de autenticación
- Acceso solo desde red de gestión (192.168.100.0/24)

### Instrucciones
1. Configure SSH versión 2
2. Genere claves RSA de 2048 bits
3. Configure timeout y reintentos
4. Cree ACL para restringir acceso SSH
5. Aplique ACL a líneas VTY
6. Verifique la configuración

## Ejercicio 6.7: Laboratorio Completo de Seguridad

### Objetivo
Integrar todas las características de seguridad en una red corporativa.

### Topología
```
[PCs VLAN10] --- [Switch-Acceso] --- [Switch-Distribucion] --- [Router]
[PCs VLAN20] ---        |                                      |
                     Trunk                                  Internet
```

### Escenario
Requisitos de seguridad:
- Port Security en todos los puertos de acceso (máx 2 MACs, restrict)
- DHCP Snooping en VLANs 10, 20
- DAI en VLANs 10, 20
- IP Source Guard en puertos de acceso
- BPDU Guard en puertos de acceso
- Root Guard en puertos hacia otros switches
- SSH seguro en router (solo red gestión)
- ACLs para controlar tráfico

### Instrucciones
1. Configure seguridad en switch de acceso:
   - Port Security
   - DHCP Snooping
   - DAI
   - IP Source Guard
   - BPDU Guard
2. Configure seguridad en switch de distribución:
   - Root Guard
   - DHCP Snooping (trusted ports)
   - DAI (trusted ports)
3. Configure seguridad en router:
   - SSH seguro
   - ACLs de gestión
   - ACLs de tráfico
4. Verifique toda la configuración

---

**Nota**: Las soluciones se encuentran en la carpeta `soluciones/`