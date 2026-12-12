# Knowledge Base

Esta sección reúne fundamentos técnicos vinculados a los laboratorios, las investigaciones publicadas y las metodologías de desarrollo profesional del portafolio.

> La Knowledge Base no pretende ser una enciclopedia general de ciberseguridad. Su función es documentar fundamentos que tengan relación directa con evidencia, casos o implementaciones realizadas.

<p align="center">
  <a href="../README.md"><strong>← Portafolio</strong></a> ·
  <a href="../Projects/README.md"><strong>Investigaciones</strong></a> ·
  <a href="../Labs/README.md"><strong>Laboratorio</strong></a>
</p>

---

## Áreas de conocimiento aplicadas

### SIEM & Security Monitoring

- Arquitectura y operación de SIEM.
- Recepción, indexación y correlación de eventos.
- Wazuh Manager, Wazuh Indexer, Wazuh Dashboard y Wazuh Agent.
- Rulesets, alertas y validación de detecciones.

### Windows Security

- Windows Event Logs.
- Sysmon.
- Process Creation.
- PowerShell Logging.
- Relaciones entre procesos padre e hijo (parent-child process relationships).
- Análisis de línea de comandos.

### Linux Security

- Syslog.
- auditd.
- journalctl.
- Procesos, permisos y registros.

### Detection Engineering

- Validación de reglas.
- Lógica de detección.
- Sigma.
- Cobertura y mapeo MITRE ATT&CK.
- Revisión de contenido nativo antes de crear reglas personalizadas.

### Threat Hunting

- Threat Hunting basado en hipótesis.
- Análisis de comportamiento (Behavioral Analysis).
- Correlación de endpoint, usuario, procesos y comandos.
- Threat Hunting basado en MITRE ATT&CK.

### Networking & Infrastructure Security

- TCP/IP, DNS, DHCP, HTTP/HTTPS, SSH, RDP, SMB, LDAP y Kerberos.
- Redes de laboratorio y virtualización.
- Observabilidad y análisis de conectividad.

## Criterio de publicación

Un documento nuevo debe cumplir al menos una de estas condiciones:

1. Explicar una tecnología utilizada en un caso publicado.
2. Documentar una metodología aplicada en una investigación.
3. Registrar un procedimiento técnico validado en laboratorio.
4. Servir como referencia para reproducir o comprender evidencia existente.

La prioridad seguirá siendo mantener una base pequeña, útil y verificable antes que publicar grandes volúmenes de teoría sin aplicación práctica.

## Referencias de desarrollo profesional

- [Security Architecture](../Security-Architecture/README.md): método de documentación de requisitos, decisiones y riesgos.
- [GRC](../Governance-Risk-Compliance/README.md): trazabilidad de requisitos, controles y evidencia.

Estas áreas complementan el conocimiento técnico; se distinguen de la evidencia de laboratorio y no acreditan certificaciones.

## Próxima evolución

A medida que el portafolio crezca, esta sección podrá incorporar documentos independientes sobre temas como:

```text
Knowledge-Base/
├── Wazuh/
├── Windows/
├── Linux/
├── MITRE-ATTACK/
├── Detection-Engineering/
├── Threat-Hunting/
└── Networking/
```

Las carpetas se crearán únicamente cuando exista contenido técnico suficiente para justificarlas.
