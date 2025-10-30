# 🧾 Informe Técnico — M5D2 Implementación RADIUS

## 1. Topología general:

![Topologia](M5D2_topologia.png)

La red consta de cuatro routers (R1–R4), un switch de acceso (SW C2960), y dos servidores:

- **RADIUS:** 172.16.22.3/24 — autenticación AAA centralizada.
- **SYSLOG:** 172.16.12.20/24 — registro de eventos y auditoría.  
  El enrutamiento se basa en **OSPFv2 área 0**, con autenticación **MD5** en los enlaces WAN.

---

## 2. Objetivos:

- Implementar **AAA RADIUS** para autenticación de administradores.
- Configurar **SYSLOG** para monitoreo centralizado de eventos.
- Establecer **OSPFv2** autenticado entre routers.
- Garantizar **acceso remoto seguro (SSH v2)** en todos los dispositivos.
- Aplicar medidas de **seguridad de gestión y capa 2**.

---

## 3. OSPFv2:

- Área 0 configurada en todos los routers.
- Autenticación MD5 con clave `OSPFkey123`.
- Interfaces LAN marcadas como pasivas.
- Conectividad verificada con `ping` entre todos los routers.

**Ejemplo de configuración:**

```bash
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 passive-interface default
 no passive-interface Serial0/0/0
 no passive-interface Serial0/0/1
 network 172.16.11.0 0.0.0.255 area 0
 network 172.16.21.0 0.0.0.255 area 0
```

## 4. Autenticación AAA con RADIUS:

El router R1 actúa como cliente AAA, enviando solicitudes al servidor RADIUS (172.16.22.3).

```bash
aaa new-model
aaa authentication login RADIUS group radius
aaa authentication login default local
radius server 172.16.22.3
 address ipv4 172.16.22.3 auth-port 1645
 key 123456
line vty 0 4
 login authentication RADIUS
 transport input ssh
```

**- Prueba exitosa:**

```bash
R1#test aaa group radius admin cisco legacy
User was successfully authenticated
```

## 5. Monitoreo centralizado (SYSLOG)

Todos los routers y el switch envían logs al servidor SYSLOG (172.16.12.20).

```bash
service timestamps log datetime msec
service timestamps debug datetime msec
logging trap debugging
logging 172.16.12.20
```

**- Verificación:**

```bash
%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on Serial0/0/0 from LOADING to FULL
%SYS-5-CONFIG_I: Configured from console by admin on vty0 (172.16.12.10)
```

## 6. Seguridad y acceso remoto

- Acceso remoto únicamente por SSH v2.
- Contraseñas cifradas con service password-encryption.
- Banner legal uniforme:

```bash
ACCESO RESTRINGIDO. Monitoreado por SYSLOG y AAA RADIUS.
```

- Usuario local **admin** en todos los equipos (privilege 15, secret hash). Password: **cisco**
- Logs con timestamps.

## 7. Switch de acceso SW (C2960)

- Gestión VLAN1: 172.16.12.10/24
- Gateway: 172.16.12.1 (R4)
- SSH v2 + autenticación local.
- Port-security: máx. 2 MAC sticky, violación restrict.
- BPDU Guard y PortFast activados.
- SYSLOG: 172.16.12.20.

**Ejemplo de configuración:**

```bash
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
```

## 8. Pruebas y evidencias

```bash
R1#ping 172.16.22.3      → OK
R1#ping 172.16.12.20     → OK
R3#show ip ospf neighbor → FULL con R2 y R4
R1#show logging          → Mensajes enviados al servidor
```

## 9. Conclusión

La red cumple satisfactoriamente los objetivos planteados:

- Autenticación AAA operativa y respaldada localmente.
- Monitoreo SYSLOG activo y centralizado.
- OSPFv2 seguro y estable.
- SSH implementado en todos los dispositivos.
- Seguridad de capa 2 aplicada en el switch.

✅ Proyecto completado con éxito.
(Informe referencial en el canvas del archivo pkt)
