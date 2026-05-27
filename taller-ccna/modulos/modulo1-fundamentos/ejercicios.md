# Módulo 1: Ejercicios de Fundamentos

## Ejercicio 1.1: Conversión Binario-Decimal

### Objetivo
Practicar la conversión entre números binarios y decimales, fundamental para entender direccionamiento IP.

### Instrucciones
Convierta los siguientes números:

1. Binario a Decimal:
   - 11000000
   - 10101000
   - 11111111
   - 00000000

2. Decimal a Binario:
   - 192
   - 168
   - 255
   - 0

## Ejercicio 1.2: Identificación de Clases de Direcciones IP

### Objetivo
Identificar la clase de diferentes direcciones IP y determinar si son públicas o privadas.

### Instrucciones
Para cada dirección IP, indique:
- Clase (A, B, C, D, E)
- Si es pública o privada
- Máscara de subred por defecto

Direcciones:
1. 10.0.0.1
2. 172.16.0.1
3. 192.168.1.1
4. 8.8.8.8
5. 172.32.0.1
6. 100.64.0.1

## Ejercicio 1.3: Subnetting Básico

### Objetivo
Practicar la división de redes en subredes más pequeñas.

### Escenario
Tiene la red 192.168.1.0/24 y necesita crear 4 subredes.

### Instrucciones
1. ¿Cuántos bits necesita tomar prestados?
2. ¿Cuál es la nueva máscara de subred?
3. Liste las 4 subredes con:
   - Dirección de red
   - Primer host usable
   - Último host usable
   - Dirección de broadcast

## Ejercicio 1.4: Navegación en IOS

### Objetivo
Familiarizarse con los diferentes modos de operación de IOS.

### Instrucciones
En Packet Tracer o GNS3:
1. Agregue un router a la topología
2. Encienda el router
3. Navegue por los siguientes modos:
   - Modo usuario
   - Modo privilegiado
   - Modo configuración global
   - Modo configuración de interfaz
4. Regrese a modo usuario usando `exit` en cada paso

## Ejercicio 1.5: Configuración Básica de un Router

### Objetivo
Realizar la configuración inicial de un router Cisco.

### Escenario
Debe configurar un router con:
- Nombre: Router1
- Contraseña de modo privilegiado: cisco123
- Contraseña de consola: console123
- Mensaje del día (MOTD): "Acceso autorizado solo"
- Interfaces:
  - FastEthernet0/0: 192.168.1.1/24
  - FastEthernet0/1: 10.0.0.1/8

### Instrucciones
1. Configure el nombre del router
2. Establezca las contraseñas
3. Configure el mensaje MOTD
4. Configure las interfaces con las IPs indicadas
5. Active las interfaces
6. Guarde la configuración

## Ejercicio 1.6: Verificación de Configuración

### Objetivo
Usar comandos show para verificar la configuración del router.

### Instrucciones
Después de completar el ejercicio 1.5, ejecute:
1. `show running-config` - Verifique toda la configuración
2. `show ip interface brief` - Verifique el estado de interfaces
3. `show version` - Verifique información del sistema
4. `show protocols` - Verifique protocolos activos

## Ejercicio 1.7: Configuración Básica de un Switch

### Objetivo
Realizar la configuración inicial de un switch Cisco.

### Escenario
Debe configurar un switch con:
- Nombre: Switch1
- Contraseña de modo privilegiado: switch123
- Contraseña de consola: console123
- IP de gestión: 192.168.1.2/24 en VLAN 1
- Gateway por defecto: 192.168.1.1

### Instrucciones
1. Configure el nombre del switch
2. Establezca las contraseñas
3. Configure la interfaz de gestión (VLAN 1)
4. Configure el gateway por defecto
5. Guarde la configuración

---

**Nota**: Las soluciones a estos ejercicios se encuentran en la carpeta `soluciones/`