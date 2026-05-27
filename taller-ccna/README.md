# Taller de Redes CCNA - De Básico a Intermedio

## Descripción
Este taller está diseñado para enseñar los fundamentos y configuraciones intermedias de redes Cisco, cubriendo los temas principales del currículo CCNA.

## Estructura del Taller

### Módulo 1: Fundamentos de Redes
- [ ] Conceptos básicos de redes
- [ ] Modelo OSI y TCP/IP
- [ ] Direccionamiento IP y subnetting
- [ ] Introducción a dispositivos Cisco

### Módulo 2: Configuración Básica de Dispositivos
- [ ] Comandos básicos de IOS
- [ ] Configuración inicial de routers y switches
- [ ] Gestión de archivos y contraseñas
- [ ] Configuración de interfaces

### Módulo 3: Switching
- [ ] Conceptos de switching
- [ ] VLANs (Virtual LANs)
- [ ] Trunking (802.1Q)
- [ ] VTP (VLAN Trunking Protocol)
- [ ] STP (Spanning Tree Protocol)
- [ ] EtherChannel

### Módulo 4: Enrutamiento
- [ ] Conceptos de enrutamiento
- [ ] Enrutamiento estático
- [ ] Enrutamiento dinámico
- [ ] OSPF (Open Shortest Path First)
- [ ] EIGRP (Enhanced Interior Gateway Routing Protocol)

### Módulo 5: Servicios de Red
- [ ] DHCP (Dynamic Host Configuration Protocol)
- [ ] NAT (Network Address Translation)
- [ ] ACLs (Access Control Lists)
- [ ] SNMP y syslog

### Módulo 6: Seguridad Básica
- [ ] Seguridad de puertos
- [ ] Listas de control de acceso
- [ ] VPNs básicas

## Cómo Usar Este Taller

1. **Lea la teoría** en cada archivo de ejercicios
2. **Intente resolver** los ejercicios propuestos
3. **Compare** con las soluciones proporcionadas
4. **Practique** en Packet Tracer o GNS3

## Requisitos
- Cisco Packet Tracer o GNS3
- Conocimientos básicos de informática
- Dedicación y práctica constante

## Archivos del Taller

```
taller-ccna/
├── README.md                    # Este archivo
├── modulos/
│   ├── modulo1-fundamentos/
│   │   ├── teoria.md
│   │   ├── ejercicios.md
│   │   └── soluciones/
│   ├── modulo2-config-basica/
│   │   ├── teoria.md
│   │   ├── ejercicios.md
│   │   └── soluciones/
│   ├── modulo3-switching/
│   │   ├── teoria.md
│   │   ├── ejercicios.md
│   │   └── soluciones/
│   ├── modulo4-enrutamiento/
│   │   ├── teoria.md
│   │   ├── ejercicios.md
│   │   └── soluciones/
│   ├── modulo5-servicios/
│   │   ├── teoria.md
│   │   ├── ejercicios.md
│   │   └── soluciones/
│   └── modulo6-seguridad/
│       ├── teoria.md
│       ├── ejercicios.md
│       └── soluciones/
└── laboratorios/
    └── topologias/
        └── (archivos .pkt para Packet Tracer)
```

## Comandos Cisco Más Utilizados

### Modo Usuario y Privilegiado
```
enable                  # Entrar a modo privilegiado
disable                 # Salir de modo privilegiado
configure terminal      # Entrar a modo configuración
exit                    # Salir del modo actual
end                     # Salir a modo privilegiado
```

### Comandos de Información
```
show running-config     # Mostrar configuración actual
show interfaces         # Mostrar estado de interfaces
show ip interface brief # Resumen de interfaces IP
show version            # Información del sistema
show protocols          # Estado de protocolos
```

### Comandos de Guardado
```
copy running-config startup-config  # Guardar configuración
write memory                        # Forma abreviada
```

---

**¡Comience con el Módulo 1 para aprender los fundamentos!**