# Aplicación de la IA en redes locales

**Proyecto Intermodular · CFGM Sistemas Microinformáticos y Redes (SMR) · Universae · Curso 2025-2026 · Calificación: 10/10**

Este proyecto estudia cómo la **inteligencia artificial** y la **automatización** pueden ayudar a **detectar intrusiones en una red local**. Para ello simulé una red, generé tráfico normal y malicioso, lo analicé con Wireshark, clasifiqué los patrones con un modelo de IA simulado y automaticé alertas y registro de incidencias con **n8n**. Además incluí medidas de continuidad del servicio (**SAI** y **RAID**).

> *English summary below.*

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

---

## 🇬🇧 English summary

**Applying AI to Local Area Networks.** Capstone project for the Microcomputer Systems & Networks vocational diploma (SMR), graded **10/10**.

I simulated a LAN in **Cisco Packet Tracer**, captured normal and malicious traffic with **Wireshark** (SYN flood, port scanning, ARP spoofing, unauthorised access) and built a simulated **AI classifier** that flagged suspicious traffic. In the simulated environment it reached **92%** accuracy on normal traffic and **87%** on suspicious traffic, with detection in about 5 seconds versus roughly 20 minutes for manual review. **n8n** automated email alerts and incident logging, and a **UPS + RAID** design covered service continuity.

---

**Autora:** Ana Rodríguez Aguilar · [LinkedIn](https://www.linkedin.com/in/ana-rodriguez-aguilar-211496269)
