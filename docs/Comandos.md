# ⚙️ Comandos de Configuración — M5D2 Implementación RADIUS

## 🧩 Router R1

```bash
enable secret cisco
service password-encryption
hostname R1
aaa new-model
aaa authentication login RADIUS group radius
aaa authentication login default local
username admin privilege 15 secret cisco
radius server 172.16.22.3
 address ipv4 172.16.22.3 auth-port 1645
 key 123456
ip domain-name redlocal.lab
ip ssh version 2
!
interface Serial0/0/0
 ip address 172.16.11.2 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 OSPFkey123
!
interface Serial0/0/1
 ip address 172.16.21.1 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 OSPFkey123
!
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface Serial0/0/0
 no passive-interface Serial0/0/1
 network 172.16.11.0 0.0.0.255 area 0
 network 172.16.21.0 0.0.0.255 area 0
!
logging 172.16.12.20
logging trap debugging
banner motd ^C
ACCESO RESTRINGIDO. Monitoreado por SYSLOG y AAA RADIUS.
^C
```

## 🧩 Router R2

```bash
hostname R2
service password-encryption
enable secret cisco
username admin privilege 15 secret cisco
ip domain-name redlocal.lab
ip ssh version 2
!
interface GigabitEthernet0/0
 ip address 172.16.22.2 255.255.255.0
!
interface Serial0/0/0
 ip address 172.16.32.2 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 OSPFkey123
!
interface Serial0/0/1
 ip address 172.16.21.2 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 OSPFkey123
!
router ospf 1
 router-id 2.2.2.2
 passive-interface default
 no passive-interface Serial0/0/0
 no passive-interface Serial0/0/1
 network 172.16.21.0 0.0.0.255 area 0
 network 172.16.22.0 0.0.0.255 area 0
 network 172.16.32.0 0.0.0.255 area 0
!
logging 172.16.12.20
logging trap debugging
```

## 🧩 Router R3

```bash
hostname R3
service password-encryption
enable secret cisco
username admin privilege 15 secret cisco
ip ssh version 2
ip domain-name redlocal.lab
!
interface Serial0/0/0
 ip address 172.16.32.3 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 OSPFkey123
 ip nat inside
!
interface Serial0/0/1
 ip address 208.50.0.1 255.255.255.252
 ip nat outside
 clock rate 2000000
!
ip nat inside source list 1 interface Serial0/0/1 overload
ip route 0.0.0.0 0.0.0.0 208.50.0.2
!
access-list 1 permit 172.16.12.0 0.0.0.255
router ospf 1
 router-id 3.3.3.3
 passive-interface default
 no passive-interface Serial0/0/0
 network 172.16.32.0 0.0.0.255 area 0
!
logging 172.16.12.20
logging trap debugging
```

## 🧩 Router R4

```bash
hostname R4
service password-encryption
enable secret cisco
username admin privilege 15 secret cisco
ip ssh version 2
ip domain-name redlocal.lab
!
interface GigabitEthernet0/0
 ip address 172.16.12.1 255.255.255.0
!
interface Serial0/0/0
 ip address 172.16.11.1 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 OSPFkey123
!
router ospf 1
 router-id 4.4.4.4
 passive-interface default
 no passive-interface Serial0/0/0
 network 172.16.11.0 0.0.0.255 area 0
 network 172.16.12.0 0.0.0.255 area 0
!
logging 172.16.12.20
logging trap debugging
```

## 🧩 Switch SW (C2960)

```bash
hostname SW
service password-encryption
enable secret cisco
username admin privilege 15 secret cisco
ip domain-name redlocal.lab
ip ssh version 2
!
interface vlan1
 ip address 172.16.12.10 255.255.255.0
 no shutdown
ip default-gateway 172.16.12.1
!
logging 172.16.12.20
logging trap debugging
!
interface fa0/1
 description **Enlace a R4 Gi0/0**
 switchport mode access
 spanning-tree portfast disable
!
interface range fa0/2 - 24
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
!
line vty 0 15
 login local
 transport input ssh
banner motd ^C
ACCESO RESTRINGIDO. Monitoreado por SYSLOG.
^C
```

**Fin del documento- Comandos validados en Packet Tracer**
