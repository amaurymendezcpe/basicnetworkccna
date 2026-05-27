# Módulo 1: Fundamentos de Redes

## 1.1 Conceptos Básicos de Redes

### ¿Qué es una Red de Computadoras?
Una red de computadoras es un conjunto de dispositivos interconectados que pueden comunicarse entre sí para compartir recursos e información.

### Tipos de Redes por Alcance
- **PAN (Personal Area Network)**: Red de área personal (Bluetooth)
- **LAN (Local Area Network)**: Red de área local (oficina, casa)
- **MAN (Metropolitan Area Network)**: Red de área metropolitana
- **WAN (Wide Area Network)**: Red de área amplia (Internet)

### Topologías de Red
- **Bus**: Todos los dispositivos comparten un mismo cable
- **Estrella**: Todos los dispositivos se conectan a un punto central
- **Anillo**: Los dispositivos forman un círculo
- **Malla**: Cada dispositivo se conecta a todos los demás

## 1.2 Modelo OSI y TCP/IP

### Modelo OSI (7 Capas)
1. **Física**: Transmisión de bits a través del medio
2. **Enlace de Datos**: Control de acceso al medio, MAC
3. **Red**: Enrutamiento, IP
4. **Transporte**: Control de flujo, TCP/UDP
5. **Sesión**: Establecimiento de sesiones
6. **Presentación**: Formato de datos, cifrado
7. **Aplicación**: Interfaces de usuario, HTTP, FTP

### Modelo TCP/IP (4 Capas)
1. **Acceso a Red**: Combina física y enlace
2. **Internet**: Equivale a la capa de red
3. **Transporte**: TCP y UDP
4. **Aplicación**: Combina sesión, presentación y aplicación

## 1.3 Direccionamiento IP

### Direcciones IPv4
- Formato: 32 bits, notación decimal punteada (192.168.1.1)
- Clases: A, B, C, D, E
- Privadas: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16

### Máscaras de Subred
- Definen la porción de red y host
- Ejemplo: 255.255.255.0 (/24)
- Permiten dividir redes grandes en subredes más pequeñas

### Subnetting
Proceso de dividir una red en subredes más pequeñas para:
- Mejorar el rendimiento
- Aumentar la seguridad
- Optimizar el uso de direcciones

## 1.4 Introducción a Dispositivos Cisco

### Tipos de Dispositivos
- **Routers**: Conectan redes diferentes, toman decisiones de enrutamiento
- **Switches**: Conectan dispositivos en la misma red, operan en capa 2
- **Hubs**: Repetidores multi-puerto (obsoletos)

### Modos de Operación de IOS
1. **Modo Usuario** (`>`): Comandos básicos de visualización
2. **Modo Privilegiado** (`#`): Todos los comandos de visualización
3. **Modo Configuración Global** (`(config)#`): Configuración del dispositivo
4. **Modos Específicos**: Configuración de interfaces, líneas, etc.

### Estructura de Comandos Cisco
```
Router>              # Modo usuario
Router> enable       # Entrar a modo privilegiado
Router#              # Modo privilegiado
Router# configure terminal    # Entrar a configuración global
Router(config)#      # Modo configuración global
Router(config)# hostname R1   # Cambiar nombre
R1(config)#          # Nombre cambiado
```

## 1.5 Comandos Básicos de Verificación

```cisco
! Comandos de información básica
show version                    ! Información del sistema
show running-config             ! Configuración actual
show startup-config             ! Configuración guardada
show interfaces                 ! Estado de todas las interfaces
show ip interface brief         ! Resumen de interfaces IP
show protocols                  ! Estado de protocolos de enrutamiento
```

---

**Próxima sección**: Ejercicios prácticos de fundamentos