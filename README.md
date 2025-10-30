# 🧩 Proyecto M5D2 — Implementación de Servidor RADIUS y SYSLOG

Este proyecto corresponde al módulo **M5D2 del Bootcamp de Seguridad en Redes** de Desafio Latam para Talento Digital, cuyo objetivo es implementar un sistema de autenticación centralizada mediante **RADIUS** y un servicio de **monitoreo centralizado SYSLOG**, integrados con el enrutamiento dinámico OSPFv2 autenticado.

---

## 📜 Objetivos del Desafío

- Implementar autenticación centralizada AAA con **servidor RADIUS**.
- Configurar **OSPFv2 (área 0)** con autenticación MD5 en todos los enlaces WAN.
- Centralizar la recolección de logs mediante un **servidor SYSLOG**.
- Asegurar acceso remoto seguro a todos los dispositivos mediante **SSH v2**.
- Aplicar buenas prácticas de seguridad (contraseñas cifradas, banners, port-security, timestamps).

---

## 🧱 Topología general

![Topología de red](./docs/M5D2_topologia.png)

**Equipos:**

- Routers: R1, R2, R3, R4
- Switch de acceso: SW (C2960)
- Servidor RADIUS → 172.16.22.3
- Servidor SYSLOG → 172.16.12.20

---

## 📂 Estructura del Repositorio

```bash
m5d2-implementacion-radius-pt/
├── docs/
│   ├── Informe.md
│   ├── Comandos.md
│   └── M5D2_topologia.png
├── pkt/
│   └── M5_D2-implementacion-radius.pkt
└── README.md
```

👨‍💻 Autor:
Aldo Yáñez
📍 Santiago, Chile
🌐 [github.com/AldousTheWise](https://github.com/AldousTheWise)

📑 Licencia:
Este proyecto es de uso académico y libre distribución con fines educativos.
© 2025 — Talento Digital para Chile · Seguridad en Redes Bootcamp
