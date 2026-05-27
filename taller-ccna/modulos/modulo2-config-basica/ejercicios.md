# Módulo 2: Ejercicios de Configuración Básica

## Ejercicio 2.1: Configuración Inicial de Router

### Objetivo
Realizar la configuración inicial completa de un router Cisco.

### Escenario
Debe configurar un router para una pequeña oficina con los siguientes parámetros:
- Nombre: Router-Oficina
- Contraseña privilegiado: Admin@2024
- Contraseña consola: Console@123
- Contraseña VTY: Vty@456
- Dominio: oficina.local
- Usuario local: administrador / Admin@789
- MOTD: "Sistema restringido - Solo personal autorizado"
- Servicio de encriptación de contraseñas activado

### Instrucciones
1. Configure el hostname
2. Establezca todas las contraseñas
3. Configure SSH (no Telnet)
4. Active el servicio de encriptación
5. Configure el banner MOTD
6. Guarde la configuración

## Ejercicio 2.2: Configuración de Interfaces de Router

### Objetivo
Configurar múltiples interfaces en un router.

### Escenario
El router tiene 3 interfaces que deben configurarse:
- FastEthernet0/0: 192.168.10.1/24 - LAN Administración
- FastEthernet0/1: 192.168.20.1/24 - LAN Ventas
- Serial0/0/0: 10.0.0.1/30 - Conexión WAN (simulada)

### Instrucciones
1. Configure cada interfaz con su IP correspondiente
2. Añada descripciones apropiadas
3. Active todas las interfaces
4. Verifique el estado con `show ip interface brief`

## Ejercicio 2.3: Configuración de Switch para Gestión Remota

### Objetivo
Configurar un switch para que sea gestionable remotamente.

### Escenario
Switch de acceso que necesita:
- Nombre: Switch-Acceso1
- IP de gestión: 192.168.10.2/24 (VLAN 1)
- Gateway: 192.168.10.1
- Contraseñas:
  - Privilegiado: Switch@2024
  - Consola: Consola@123
  - VTY: Vty@456
- SSH habilitado
- Dominio: oficina.local
- Usuario: admin / Admin@123

### Instrucciones
1. Configure hostname y contraseñas
2. Configure la interfaz de gestión
3. Configure SSH
4. Verifique conectividad haciendo ping desde el router

## Ejercicio 2.4: Laboratorio de Conectividad Básica

### Objetivo
Establecer conectividad básica entre dispositivos.

### Topología
```
[PC1] --- [Switch-Acceso1] --- [Router-Oficina] --- [Switch-Acceso2] --- [PC2]
  |              |                    |                    |              |
192.168.10.10  192.168.10.2      192.168.10.1        192.168.20.2    192.168.20.10
```

### Instrucciones
1. Configure el router como en ejercicio 2.2
2. Configure Switch-Acceso1 (192.168.10.2/24)
3. Configure Switch-Acceso2 (192.168.20.2/24)
4. Configure PCs con IPs estáticas
5. Verifique conectividad:
   - PC1 debe hacer ping a PC2
   - PC1 debe hacer ping a Router-Oficina
   - Switch-Acceso1 debe hacer ping a Router-Oficina

## Ejercicio 2.5: Gestión de Archivos de Configuración

### Objetivo
Practicar operaciones con archivos de configuración.

### Instrucciones
1. Guarde la configuración actual del router
2. Verifique el contenido de startup-config
3. Borre startup-config
4. Recargue el router (simulado)
5. Restaure la configuración desde un backup TFTP (simulado)

## Ejercicio 2.6: Configuración de Telnet (Legado)

### Objetivo
Configurar acceso Telnet para dispositivos legacy.

### Escenario
Un dispositivo antiguo solo soporta Telnet. Configure:
- Líneas VTY 0-4 para Telnet
- Contraseña: Legacy@123
- Timeout de 10 minutos
- Mensaje de bienvenida específico para Telnet

### Instrucciones
1. Configure líneas VTY para Telnet
2. Establezca timeout de 10 minutos
3. Pruebe conexión Telnet desde otro dispositivo
4. Verifique sesiones activas

## Ejercicio 2.7: Verificación y Troubleshooting

### Objetivo
Desarrollar habilidades de verificación y diagnóstico.

### Escenario
Un usuario reporta que no puede conectarse al switch por SSH.

### Instrucciones
1. Verifique configuración del switch
2. Verifique que SSH esté habilitado
3. Verifique que las interfaces estén activas
4. Verifique conectividad de red
5. Revise logs del sistema
6. Documente los comandos usados para diagnóstico

---

**Nota**: Las soluciones se encuentran en la carpeta `soluciones/`