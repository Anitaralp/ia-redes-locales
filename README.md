# Aplicación de la IA en redes locales

**Proyecto Intermodular · CFGM Sistemas Microinformáticos y Redes (SMR) · Universae · Curso 2025-2026 · Calificación: 10/10**

Este proyecto estudia cómo la **inteligencia artificial** y la **automatización** pueden ayudar a **detectar intrusiones en una red local**. Para ello simulé una red, generé tráfico normal y malicioso, lo analicé con Wireshark, clasifiqué los patrones con un modelo de IA simulado y automaticé alertas y registro de incidencias con **n8n**. Además incluí medidas de continuidad del servicio (**SAI** y **RAID**).

🇪🇸 **Español** · [🇬🇧 English version below](#-english-version)

---

## 🎯 Objetivo

Demostrar que la IA y la automatización pueden mejorar la seguridad de una red local frente a los métodos tradicionales basados en reglas fijas y supervisión manual. La IA no sustituye al administrador de sistemas: le sirve de apoyo.

## 🛠️ Herramientas

| Herramienta | Uso en el proyecto |
|---|---|
| **Cisco Packet Tracer** | Diseño y simulación de la red local (router, switches, PCs, servidores DNS y web) |
| **Wireshark** | Captura y análisis de tráfico normal y malicioso (.pcap) |
| **Modelo de IA (simulado)** | Clasificación del tráfico en normal / sospechoso a partir de variables del tráfico |
| **n8n** | Automatización de alertas por correo y registro de incidencias |
| **SAI + RAID** | Continuidad eléctrica y protección de datos (integrados de forma conceptual) |

## 🔬 Metodología

1. **Diseño de la red** en Cisco Packet Tracer, con direccionamiento IP, servicios DNS y web, y pruebas de conectividad.
2. **Generación y captura de tráfico** con Wireshark: tráfico normal (DNS, ARP, ICMP, HTTP) y ataques simulados.
3. **Análisis y clasificación** de más de 30 tipos de paquetes en *normal* o *sospechoso*.
4. **Simulación de un sistema de IA** que clasifica el tráfico según estas variables:

   | Variable | Tráfico normal | Tráfico sospechoso |
   |---|---|---|
   | Paquetes por segundo | Bajo | Muy alto (SYN flood) |
   | Puertos de destino | Comunes | Secuencia ascendente (escaneo) |
   | MAC del emisor | Estable | Variable (ARP spoofing) |
   | Conexiones fallidas | 0-1 | Más de 20 |

5. **Automatización con n8n** de las alertas y del Registro de Actividades e Incidencias (RAI).
6. **Continuidad operativa**: evento simulado de corte eléctrico que el SAI detecta, n8n registra y que termina en un apagado seguro, con los datos protegidos por RAID.

### Flujo de automatización (n8n)

```mermaid
flowchart LR
    A[Captura Wireshark .pcap] --> B[n8n importa el archivo]
    B --> C{IA: ¿patrón sospechoso?}
    C -- No --> D[Tráfico normal]
    C -- Sí --> E[Alerta automática por correo]
    E --> F[Registro en el RAI]
    G[SAI: corte eléctrico simulado] --> H[Alerta + apagado seguro]
    H --> F
```

## 🚨 Ataques analizados

| Ataque | Cómo se detectó |
|---|---|
| **SYN flood** | Proporción anormalmente alta de paquetes SYN sin completar el *handshake* |
| **Escaneo de puertos** | Serie ascendente de puertos de destino en pocos milisegundos |
| **ARP spoofing** | Una misma IP asociada a distintas MAC en momentos diferentes |
| **Accesos no autorizados** | Intentos de conexión a servicios no configurados (*TCP retransmission*) |

También se identificaron vulnerabilidades típicas de una red pequeña: falta de segmentación (todo en una VLAN), configuraciones por defecto y ausencia de listas de control de acceso (ACL).

## 📊 Resultados (entorno simulado)

| Indicador | Resultado |
|---|---|
| Precisión en tráfico normal | **92 %** |
| Detección de tráfico sospechoso | **87 %** |
| Precisión media | **89,5 %** |
| Tiempo medio de detección | **~5 s** con IA + automatización, frente a **~20 min** con revisión manual |

Detección por tipo de ataque: SYN flood 93 % · escaneo de puertos 93 % · ARP spoofing 90 % · acceso no autorizado 88 %.

## 💡 Conclusiones

- La combinación **IA + n8n** detecta antes las anomalías, reduce la intervención manual y deja trazabilidad de cada incidencia.
- **SAI + RAID** completan la seguridad desde el punto de vista físico y de disponibilidad del servicio.
- **Limitaciones:** es un entorno simulado y el modelo de IA es conceptual. Un sistema real necesitaría entrenarse con grandes volúmenes de tráfico real y supervisión humana.
- **Líneas futuras:** probarlo en una red real, entrenar modelos con *datasets* públicos e integrarlo con una plataforma SIEM.

**Autora:** Ana Rodríguez Aguilar · [LinkedIn](https://www.linkedin.com/in/ana-rodriguez-aguilar-211496269)

---

## 🇬🇧 English version

# Applying AI to Local Area Networks

**Capstone project · Microcomputer Systems & Networks vocational diploma (SMR) · Universae · 2025-2026 · Grade: 10/10**

This project explores how **artificial intelligence** and **automation** can help **detect intrusions in a local network**. I simulated a network, generated normal and malicious traffic, analysed it with Wireshark, classified the patterns with a simulated AI model and automated alerts and incident logging with **n8n**. I also added service-continuity measures (**UPS** and **RAID**).

## 🎯 Goal

To show that AI and automation can improve the security of a local network compared with traditional methods based on fixed rules and manual monitoring. AI does not replace the system administrator: it supports them.

## 🛠️ Tools

| Tool | Use in the project |
|---|---|
| **Cisco Packet Tracer** | Design and simulation of the LAN (router, switches, PCs, DNS and web servers) |
| **Wireshark** | Capture and analysis of normal and malicious traffic (.pcap) |
| **AI model (simulated)** | Classification of traffic as normal / suspicious based on traffic features |
| **n8n** | Automated email alerts and incident logging |
| **UPS + RAID** | Power continuity and data protection (included at design level) |

## 🔬 Methodology

1. **Network design** in Cisco Packet Tracer, with IP addressing, DNS and web services, and connectivity tests.
2. **Traffic generation and capture** with Wireshark: normal traffic (DNS, ARP, ICMP, HTTP) and simulated attacks.
3. **Analysis and labelling** of more than 30 packet types as *normal* or *suspicious*.
4. **Simulated AI system** that classifies traffic using these features:

   | Feature | Normal traffic | Suspicious traffic |
   |---|---|---|
   | Packets per second | Low | Very high (SYN flood) |
   | Destination ports | Common | Ascending sequence (scan) |
   | Sender MAC | Stable | Changing (ARP spoofing) |
   | Failed connections | 0-1 | More than 20 |

5. **n8n automation** of alerts and of the Activity and Incident Log.
6. **Service continuity**: a simulated power cut is detected by the UPS, logged by n8n and ends in a safe shutdown, with data protected by RAID.

### Automation flow (n8n)

```mermaid
flowchart LR
    A[Wireshark capture .pcap] --> B[n8n imports the file]
    B --> C{AI: suspicious pattern?}
    C -- No --> D[Normal traffic]
    C -- Yes --> E[Automatic email alert]
    E --> F[Entry in the incident log]
    G[UPS: simulated power cut] --> H[Alert + safe shutdown]
    H --> F
```

## 🚨 Attacks analysed

| Attack | How it was detected |
|---|---|
| **SYN flood** | Abnormally high share of SYN packets that never complete the handshake |
| **Port scanning** | Ascending series of destination ports within a few milliseconds |
| **ARP spoofing** | The same IP mapped to different MAC addresses at different times |
| **Unauthorised access** | Connection attempts to services that are not configured (*TCP retransmission*) |

Typical weaknesses of a small network were also identified: no segmentation (everything on one VLAN), default configurations and no access control lists (ACLs).

## 📊 Results (simulated environment)

| Metric | Result |
|---|---|
| Accuracy on normal traffic | **92%** |
| Detection of suspicious traffic | **87%** |
| Average accuracy | **89.5%** |
| Average detection time | **~5 s** with AI + automation vs **~20 min** with manual review |

Detection by attack type: SYN flood 93% · port scanning 93% · ARP spoofing 90% · unauthorised access 88%.

## 💡 Conclusions

- **AI + n8n** detects anomalies sooner, reduces manual work and keeps a record of every incident.
- **UPS + RAID** cover the physical side of security and service availability.
- **Limitations:** it is a simulated environment and the AI model is conceptual. A real system would need training on large volumes of real traffic and human supervision.
- **Next steps:** test it on a real network, train models on public datasets and integrate it with a SIEM platform.

---

**Author:** Ana Rodríguez Aguilar · [LinkedIn](https://www.linkedin.com/in/ana-rodriguez-aguilar-211496269)
