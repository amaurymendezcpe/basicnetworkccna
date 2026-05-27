# Módulo 1: Soluciones de Fundamentos

## Solución Ejercicio 1.1: Conversión Binario-Decimal

### 1. Binario a Decimal
- 11000000 = **192** (128+64)
- 10101000 = **168** (128+32+8)
- 11111111 = **255** (128+64+32+16+8+4+2+1)
- 00000000 = **0**

### 2. Decimal a Binario
- 192 = **11000000**
- 168 = **10101000**
- 255 = **11111111**
- 0 = **00000000**

## Solución Ejercicio 1.2: Identificación de Clases

| Dirección IP | Clase | Tipo | Máscara por defecto |
|--------------|-------|------|---------------------|
| 10.0.0.1 | A | Privada | 255.0.0.0 (/8) |
| 172.16.0.1 | B | Privada | 255.255.0.0 (/16) |
| 192.168.1.1 | C | Privada | 255.255.255.0 (/24) |
| 8.8.8.8 | A | Pública | 255.0.0.0 (/8) |
| 172.32.0.1 | B | Pública | 255.255.0.0 (/16) |
| 100.64.0.1 | A | Pública* | 255.0.0.0 (/8) |

*100.64.0.0/10 es un rango especial (CGNAT)

## Solución Ejercicio 1.3: Subnetting Básico

### Datos del problema
- Red original: 192.168.1.0/24
- Subredes necesarias: 4

### Respuestas
1. **Bits prestados**: 2 bits (2² = 4 subredes)
2. **Nueva máscara**: 255.255.255.192 (/26)

### Tabla de subredes

| Subred | Red | Primer Host | Último Host | Broadcast |
|--------|-----|-------------|-------------|-----------|
| 1 | 192.168.1.0/26 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63 |
| 2 | 192.168.1.64/26 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127 |
| 3 | 192.168.1.128/26 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| 4 | 192.168.1.192/26 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |

## Solución Ejercicio 1.4: Navegación en IOS

### Comandos para navegar entre modos

```cisco
! Iniciar en modo usuario
Router>

! Entrar a modo privilegiado
Router> enable
Router#

! Entrar a modo configuración global
Router# configure terminal
Router(config)#

! Entrar a modo configuración de interfaz
Router(config)# interface FastEthernet0/0
Router(config-if)#

! Salir a modo configuración global
Router(config-if)# exit
Router(config)#

! Salir a modo privilegiado
Router(config)# exit
Router#

! Salir a modo usuario
Router# disable
Router>
```

## Solución Ejercicio 1.5: Configuración Básica de Router

### Configuración completa

```cisco
! Entrar a modo privilegiado
Router> enable
Router#

! Entrar a modo configuración
Router# configure terminal
Router(config)#

! Configurar nombre del router
Router(config)# hostname Router1
Router1(config)#

! Configurar contraseña de modo privilegiado
Router1(config)# enable secret cisco123

! Configurar contraseña de consola
Router1(config)# line console 0
Router1(config-line)# password console123
Router1(config-line)# login
Router1(config-line)# exit

! Configurar mensaje MOTD
Router1(config)# banner motd #Acceso autorizado solo#

! Configurar interfaz FastEthernet0/0
Router1(config)# interface FastEthernet0/0
Router1(config-if)# ip address 192.168.1.1 255.255.255.0
Router1(config-if)# no shutdown
Router1(config-if)# exit

! Configurar interfaz FastEthernet0/1
Router1(config)# interface FastEthernet0/1
Router1(config-if)# ip address 10.0.0.1 255.0.0.0
Router1(config-if)# no shutdown
Router1(config-if)# exit

! Salir y guardar configuración
Router1(config)# end
Router1# copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```

## Solución Ejercicio 1.6: Verificación de Configuración

### Comandos de verificación y su interpretación

```cisco
! 1. Ver configuración completa
Router1# show running-config
! Debe mostrar:
! - hostname Router1
! - enable secret (encriptada)
! - line console con password
! - banner motd
! - interfaces con IPs y "no shutdown"

! 2. Ver resumen de interfaces
Router1# show ip interface brief
! Debe mostrar:
! Interface        IP-Address      OK? Method Status Protocol
! FastEthernet0/0  192.168.1.1    YES manual up     up
! FastEthernet0/1  10.0.0.1       YES manual up     up

! 3. Ver información del sistema
Router1# show version
! Muestra: modelo, memoria, versión IOS, configuración register

! 4. Ver protocolos activos
Router1# show protocols
! Muestra protocolos de enrutamiento configurados
```

## Solución Ejercicio 1.7: Configuración Básica de Switch

### Configuración completa

```cisco
! Entrar a modo privilegiado
Switch> enable
Switch#

! Entrar a modo configuración
Switch# configure terminal
Switch(config)#

! Configurar nombre del switch
Switch(config)# hostname Switch1
Switch1(config)#

! Configurar contraseña de modo privilegiado
Switch1(config)# enable secret switch123

! Configurar contraseña de consola
Switch1(config)# line console 0
Switch1(config-line)# password console123
Switch1(config-line)# login
Switch1(config-line)# exit

! Configurar interfaz de gestión (VLAN 1)
Switch1(config)# interface Vlan1
Switch1(config-if)# ip address 192.168.1.2 255.255.255.0
Switch1(config-if)# no shutdown
Switch1(config-if)# exit

! Configurar gateway por defecto
Switch1(config)# ip default-gateway 192.168.1.1

! Salir y guardar configuración
Switch1(config)# end
Switch1# copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```

### Verificación de configuración del switch

```cisco
! Ver configuración
Switch1# show running-config

! Ver interfaz de gestión
Switch1# show interface Vlan1

! Ver gateway
Switch1# show ip default-gateway

! Ver tabla MAC
Switch1# show mac address-table
```

---

**¡Felicidades! Ha completado el Módulo 1. Continúe con el Módulo 2 para aprender configuración básica avanzada.**