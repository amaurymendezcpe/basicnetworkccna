# Módulo 2: Soluciones de Configuración Básica

## Solución Ejercicio 2.1: Configuración Inicial de Router

```cisco
! Entrar a modo privilegiado
Router> enable
Router#

! Entrar a modo configuración
Router# configure terminal
Router(config)#

! 1. Configurar hostname
Router(config)# hostname Router-Oficina
Router-Oficina(config)#

! 2. Configurar contraseñas
! Contraseña de modo privilegiado
Router-Oficina(config)# enable secret Admin@2024

! Contraseña de consola
Router-Oficina(config)# line console 0
Router-Oficina(config-line)# password Console@123
Router-Oficina(config-line)# login
Router-Oficina(config-line)# exec-timeout 0 0
Router-Oficina(config-line)# logging synchronous
Router-Oficina(config-line)# exit

! Contraseña de líneas VTY
Router-Oficina(config)# line vty 0 4
Router-Oficina(config-line)# password Vty@456
Router-Oficina(config-line)# login
Router-Oficina(config-line)# exit

! 3. Configurar SSH
! Nombre de dominio
Router-Oficina(config)# ip domain-name oficina.local

! Generar claves RSA
Router-Oficina(config)# crypto key generate rsa
! Cuando pregunte, ingresar 2048 bits

! Usuario local
Router-Oficina(config)# username administrador secret Admin@789

! Configurar VTY para SSH
Router-Oficina(config)# line vty 0 4
Router-Oficina(config-line)# transport input ssh
Router-Oficina(config-line)# login local
Router-Oficina(config-line)# exit

! Forzar SSH versión 2
Router-Oficina(config)# ip ssh version 2

! 4. Activar encriptación de contraseñas
Router-Oficina(config)# service password-encryption

! 5. Configurar banner MOTD
Router-Oficina(config)# banner motd #Sistema restringido - Solo personal autorizado#

! 6. Salir y guardar
Router-Oficina(config)# end
Router-Oficina# copy running-config startup-config
```

## Solución Ejercicio 2.2: Configuración de Interfaces de Router

```cisco
Router-Oficina# configure terminal
Router-Oficina(config)#

! Interfaz FastEthernet0/0 - LAN Administración
Router-Oficina(config)# interface FastEthernet0/0
Router-Oficina(config-if)# ip address 192.168.10.1 255.255.255.0
Router-Oficina(config-if)# description LAN Administracion
Router-Oficina(config-if)# no shutdown
Router-Oficina(config-if)# exit

! Interfaz FastEthernet0/1 - LAN Ventas
Router-Oficina(config)# interface FastEthernet0/1
Router-Oficina(config-if)# ip address 192.168.20.1 255.255.255.0
Router-Oficina(config-if)# description LAN Ventas
Router-Oficina(config-if)# no shutdown
Router-Oficina(config-if)# exit

! Interfaz Serial0/0/0 - WAN
Router-Oficina(config)# interface Serial0/0/0
Router-Oficina(config-if)# ip address 10.0.0.1 255.255.255.252
Router-Oficina(config-if)# description Conexion WAN a Sucursal
Router-Oficina(config-if)# no shutdown
Router-Oficina(config-if)# exit

! Verificar configuración
Router-Oficina(config)# end
Router-Oficina# show ip interface brief
```

### Salida esperada de `show ip interface brief`:
```
Interface              IP-Address      OK? Method Status              Protocol
FastEthernet0/0        192.168.10.1    YES manual up                    up
FastEthernet0/1        192.168.20.1    YES manual up                    up
Serial0/0/0            10.0.0.1        YES manual up                    up
```

## Solución Ejercicio 2.3: Configuración de Switch para Gestión Remota

```cisco
! Configuración básica
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-Acceso1
Switch-Acceso1(config)#

! Contraseñas
Switch-Acceso1(config)# enable secret Switch@2024

Switch-Acceso1(config)# line console 0
Switch-Acceso1(config-line)# password Consola@123
Switch-Acceso1(config-line)# login
Switch-Acceso1(config-line)# exit

Switch-Acceso1(config)# line vty 0 15
Switch-Acceso1(config-line)# password Vty@456
Switch-Acceso1(config-line)# login
Switch-Acceso1(config-line)# exit

! Interfaz de gestión
Switch-Acceso1(config)# interface Vlan1
Switch-Acceso1(config-if)# ip address 192.168.10.2 255.255.255.0
Switch-Acceso1(config-if)# no shutdown
Switch-Acceso1(config-if)# exit

! Gateway por defecto
Switch-Acceso1(config)# ip default-gateway 192.168.10.1

! SSH
Switch-Acceso1(config)# ip domain-name oficina.local
Switch-Acceso1(config)# crypto key generate rsa
! 2048 bits
Switch-Acceso1(config)# username admin secret Admin@123
Switch-Acceso1(config)# line vty 0 15
Switch-Acceso1(config-line)# transport input ssh
Switch-Acceso1(config-line)# login local
Switch-Acceso1(config-line)# exit
Switch-Acceso1(config)# ip ssh version 2

! Guardar
Switch-Acceso1(config)# end
Switch-Acceso1# copy running-config startup-config

! Verificar conectividad
Switch-Acceso1# ping 192.168.10.1
```

## Solución Ejercicio 2.4: Laboratorio de Conectividad Básica

### Configuración Router-Oficina
```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router-Oficina
Router-Oficina(config)# enable secret Admin@2024

Router-Oficina(config)# interface FastEthernet0/0
Router-Oficina(config-if)# ip address 192.168.10.1 255.255.255.0
Router-Oficina(config-if)# no shutdown
Router-Oficina(config-if)# exit

Router-Oficina(config)# interface FastEthernet0/1
Router-Oficina(config-if)# ip address 192.168.20.1 255.255.255.0
Router-Oficina(config-if)# no shutdown
Router-Oficina(config-if)# exit
```

### Configuración Switch-Acceso1
```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-Acceso1
Switch-Acceso1(config)# interface Vlan1
Switch-Acceso1(config-if)# ip address 192.168.10.2 255.255.255.0
Switch-Acceso1(config-if)# no shutdown
Switch-Acceso1(config-if)# exit
Switch-Acceso1(config)# ip default-gateway 192.168.10.1
```

### Configuración Switch-Acceso2
```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch-Acceso2
Switch-Acceso2(config)# interface Vlan1
Switch-Acceso2(config-if)# ip address 192.168.20.2 255.255.255.0
Switch-Acceso2(config-if)# no shutdown
Switch-Acceso2(config-if)# exit
Switch-Acceso2(config)# ip default-gateway 192.168.20.1
```

### Configuración PCs
- **PC1**: IP 192.168.10.10, Máscara 255.255.255.0, Gateway 192.168.10.1
- **PC2**: IP 192.168.20.10, Máscara 255.255.255.0, Gateway 192.168.20.1

### Verificación de Conectividad
```cisco
! Desde PC1
PC1> ping 192.168.10.1    ! Debe responder
PC1> ping 192.168.20.10   ! Debe responder (router enruta entre redes)
PC1> ping 192.168.10.2    ! Debe responder

! Desde Switch-Acceso1
Switch-Acceso1> ping 192.168.10.1   ! Debe responder
```

## Solución Ejercicio 2.5: Gestión de Archivos

```cisco
! 1. Guardar configuración
Router-Oficina# copy running-config startup-config

! 2. Verificar startup-config
Router-Oficina# show startup-config

! 3. Ver archivos en flash
Router-Oficina# dir flash:

! 4. Borrar startup-config (PRECAUCIÓN)
Router-Oficina# erase startup-config

! 5. Recargar (simulado - no ejecutar en producción)
Router-Oficina# reload

! 6. Restaurar desde TFTP (ejemplo)
Router# copy tftp://192.168.10.100/router-backup.cfg running-config
```

## Solución Ejercicio 2.6: Configuración de Telnet

```cisco
Router(config)# line vty 0 4
Router(config-line)# password Legacy@123
Router(config-line)# login
Router(config-line)# transport input telnet
Router(config-line)# exec-timeout 10 0    ! 10 minutos, 0 segundos
Router(config-line)# exit

! Verificar sesiones
Router# show users
Router# show sessions

! Conectar por Telnet desde otro dispositivo
Router# telnet 192.168.10.1
```

## Solución Ejercicio 2.7: Verificación y Troubleshooting

### Comandos de Diagnóstico

```cisco
! 1. Verificar configuración del switch
Switch-Acceso1# show running-config

! 2. Verificar SSH habilitado
Switch-Acceso1# show ip ssh
Switch-Acceso1# show ssh

! 3. Verificar interfaces activas
Switch-Acceso1# show ip interface brief
Switch-Acceso1# show interface Vlan1

! 4. Verificar conectividad
Switch-Acceso1# ping 192.168.10.1
Switch-Acceso1# ping 192.168.10.10

! 5. Revisar logs
Switch-Acceso1# show logging
Switch-Acceso1# show log

! 6. Verificar usuario
Switch-Acceso1# show running-config | include username

! 7. Verificar líneas VTY
Switch-Acceso1# show line vty 0 15
```

### Posibles Problemas y Soluciones

1. **SSH no habilitado**: Verificar `transport input ssh` en líneas VTY
2. **Interfaz Vlan1 apagada**: Ejecutar `no shutdown` en Vlan1
3. **Gateway incorrecto**: Verificar `ip default-gateway`
4. **Contraseña incorrecta**: Verificar configuración de usuarios
5. **Problemas de red**: Verificar IPs y máscaras

---

**¡Felicidades! Ha completado el Módulo 2. Continúe con el Módulo 3 para aprender sobre Switching.**