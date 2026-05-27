# Módulo 2: Configuración Básica de Dispositivos

## 2.1 Comandos Básicos de IOS

### Modos de Acceso
```cisco
! Modo usuario (limitado)
Router>

! Modo privilegiado (todos los comandos show)
Router> enable
Router#

! Modo configuración global
Router# configure terminal
Router(config)#
```

### Comandos de Ayuda
```cisco
?                    ! Lista todos los comandos disponibles
com?                 ! Lista comandos que empiezan con "com"
command ?            ! Muestra opciones para el comando
command <TAB>        ! Autocompletar comando
```

### Comandos de Edición de Línea
```
Ctrl+A               ! Inicio de línea
Ctrl+E               ! Fin de línea
Ctrl+U               ! Borrar línea
Ctrl+R               ! Reescribir línea
Ctrl+Z               ! Salir a modo privilegiado
```

## 2.2 Configuración de Interfaces

### Interfaces de Router
```cisco
! Entrar a configuración de interfaz
Router(config)# interface FastEthernet0/0
Router(config-if)# 

! Configurar IP y máscara
Router(config-if)# ip address 192.168.1.1 255.255.255.0

! Activar interfaz
Router(config-if)# no shutdown

! Configurar descripción
Router(config-if)# description Conexion a LAN Ventas

! Salir
Router(config-if)# exit
```

### Interfaces de Switch
```cisco
! Los switches no necesitan IP en interfaces físicas
! Solo se configura la interfaz de gestión (VLAN)

Switch(config)# interface Vlan1
Switch(config-if)# ip address 192.168.1.2 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit

! Configurar gateway por defecto
Switch(config)# ip default-gateway 192.168.1.1
```

## 2.3 Gestión de Archivos

### Ver Archivos en Flash
```cisco
Router# dir flash:
Router# show flash
```

### Copiar Configuraciones
```cisco
! Guardar configuración actual
Router# copy running-config startup-config

! Copiar desde TFTP
Router# copy tftp running-config
Router# copy tftp startup-config

! Copiar a TFTP
Router# copy running-config tftp
Router# copy startup-config tftp
```

### Borrar Configuración
```cisco
! Borrar configuración de inicio
Router# erase startup-config
Router# erase nvram:

! Recargar dispositivo
Router# reload
```

## 2.4 Configuración de Contraseñas

### Contraseña de Modo Privilegiado
```cisco
! Contraseña encriptada (recomendada)
Router(config)# enable secret cisco123

! Contraseña sin encriptar (no recomendada)
Router(config)# enable password cisco123
```

### Contraseña de Consola
```cisco
Router(config)# line console 0
Router(config-line)# password console123
Router(config-line)# login
Router(config-line)# exec-timeout 0 0    ! Sin timeout
Router(config-line)# logging synchronous ! Sincronizar logs
Router(config-line)# exit
```

### Contraseña de Líneas VTY (Telnet/SSH)
```cisco
Router(config)# line vty 0 4
Router(config-line)# password vty123
Router(config-line)# login
Router(config-line)# transport input telnet  ! Solo Telnet
! o
Router(config-line)# transport input ssh     ! Solo SSH
Router(config-line)# exit
```

### Encriptar Contraseñas
```cisco
! Encriptar todas las contraseñas en texto plano
Router(config)# service password-encryption
```

## 2.5 Configuración de SSH

### Pasos para Configurar SSH
```cisco
! 1. Configurar nombre de dominio
Router(config)# ip domain-name ejemplo.com

! 2. Generar claves RSA
Router(config)# crypto key generate rsa
! Preguntará por longitud (mínimo 768 bits, recomendado 2048)

! 3. Configurar usuario local
Router(config)# username admin secret admin123

! 4. Configurar líneas VTY para SSH
Router(config)# line vty 0 4
Router(config-line)# transport input ssh
Router(config-line)# login local
Router(config-line)# exit

! 5. (Opcional) Forzar versión SSH 2
Router(config)# ip ssh version 2
```

### Verificación SSH
```cisco
Router# show ip ssh
Router# show ssh
```

## 2.6 Configuración de Telnet

```cisco
! Configurar líneas VTY para Telnet
Router(config)# line vty 0 4
Router(config-line)# password vty123
Router(config-line)# login
Router(config-line)# transport input telnet
Router(config-line)# exit
```

## 2.7 Mensaje del Día (MOTD)

```cisco
! Configurar banner MOTD
Router(config)# banner motd #Bienvenido al Router. Acceso autorizado solo.#

! El caracter # es el delimitador
! Puede usarse cualquier caracter que no esté en el mensaje
```

## 2.8 Configuración de Hostname

```cisco
Router(config)# hostname Router1
Router1(config)# 
```

## 2.9 Comandos de Verificación

```cisco
! Ver configuración actual
Router# show running-config

! Ver configuración guardada
Router# show startup-config

! Ver interfaces y sus estados
Router# show ip interface brief

! Ver detalles de una interfaz específica
Router# show interface FastEthernet0/0

! Ver usuarios conectados
Router# show users

! Ver sesiones activas
Router# show sessions

! Ver información del sistema
Router# show version

! Ver espacio en flash
Router# show flash
```

## 2.10 Recuperación de Contraseñas

### Método General
1. Reiniciar el router
2. Interrumpir el boot (Ctrl+Break)
3. Cambiar register de configuración a 0x2142
4. Reiniciar
5. Copiar startup-config a running-config
6. Cambiar contraseñas
7. Restaurar register a 0x2102
8. Guardar configuración

---

**Próxima sección**: Ejercicios prácticos de configuración básica