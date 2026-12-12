# Cybersecurity Portfolio

**Lenin Fernando Jiménez Herrera**  
Cybersecurity Engineer | IT Infrastructure | Defensive Security

Profesional de TI con trayectoria desde 2011 en infraestructura, sistemas, redes y soporte. Mi enfoque actual es la ingeniería de ciberseguridad: implementación, integración, operación y validación técnica de controles. Mi línea de desarrollo profesional es la arquitectura de ciberseguridad, complementada por conocimientos en desarrollo sobre gobierno, riesgo y cumplimiento (Governance, Risk & Compliance, GRC).

[Perfil profesional](https://github.com/fernando-jimenezh) · [Proyectos](Projects/README.md) · [Laboratorios](Labs/README.md) · [Base de conocimiento](Knowledge-Base/README.md)

## Áreas de trabajo y desarrollo

| Área | Alcance | Estado documental |
|---|---|---|
| [Security Engineering](Security-Engineering/README.md) | Infraestructura, monitoreo, seguridad de red y validación de controles | Evidencia técnica de laboratorio |
| [Security Architecture](Security-Architecture/README.md) | Requisitos, diseño seguro, decisiones y evaluación de alternativas | Desarrollo profesional; estudio inicial |
| [Governance, Risk & Compliance](Governance-Risk-Compliance/README.md) | Riesgos, requisitos, controles y evidencia | Formación complementaria; metodología de referencia |
| [Security Operations](Projects/README.md) | Investigaciones, SIEM, detección y Threat Hunting | Casos documentados |
| [Security Automation](Projects/AI-Security-Automation/README.md) | Automatización y orquestación controlada de herramientas | Proyecto de laboratorio documentado |

## Proyectos destacados

| Proyecto | Resultado documentado |
|---|---|
| [AI-001 — Private AI Security Orchestration](Projects/AI-Security-Automation/AI-001-Private-AI-Security-Orchestration.md) | Integración de un modelo de lenguaje (LLM) local, una API, controles de ejecución y resultados estructurados; validación de extremo a extremo en laboratorio. |
| [CS-001 — PowerShell EncodedCommand](Projects/Case-Studies/CS-001-Investigation-PowerShell-EncodedCommand.md) | Tres pruebas controladas: tres eventos relacionados y una alerta de la regla Wazuh 92057, diferenciando condiciones de detección. |
| [CS-002 — Suspicious Command Prompt](Projects/Case-Studies/CS-002-Suspicious-Command-Prompt-Investigation.md) | Análisis de la relación entre procesos padre e hijo y validación de la regla Wazuh 92004. |
| [CS-003 — Windows Discovery](Projects/Case-Studies/CS-003-Windows-Discovery-Investigation.md) | Evaluación de la cobertura del conjunto de reglas (ruleset) y detección personalizada de un escenario de enumeración. |
| [SA-001 — Estudio de arquitectura de orquestación segura](Security-Architecture/SA-001-Secure-Orchestration-Design-Study.md) | Análisis documental del laboratorio AI-001: requisitos, decisiones, riesgos y validaciones pendientes. No es una implementación nueva. |

Los casos WI, DR, TH y CS representan distintas perspectivas de escenarios relacionados; no se contabilizan como implementaciones independientes.

## Laboratorio técnico

```text
Windows / Linux → agentes y telemetría → Wazuh SIEM
                                           ↓
                              análisis / detección / hunting
Tráfico de red → Suricata IDS → alertas / eve.json
Kali Linux → descubrimiento y evaluación autorizada
LLM local → API y controles → runner Linux → resultados estructurados
```

La integración de Suricata con Wazuh se mantiene como propuesta hasta que se documente la recepción efectiva de eventos en el SIEM. Los proyectos de laboratorio no equivalen a operaciones productivas.

[Ver inventario de laboratorios](Labs/README.md)

## Organización del repositorio

```text
Cybersecurity-Portfolio/
├── Security-Engineering/          # índice de evidencias de ingeniería
├── Security-Architecture/         # estudios y decisiones de diseño
├── Governance-Risk-Compliance/    # metodología complementaria
├── Labs/                          # entornos y pruebas técnicas
├── Projects/                      # casos e investigaciones originales
└── Knowledge-Base/                # fundamentos y referencias
```

## Criterios de documentación

- Identificar objetivo, alcance, entorno y fecha de la evidencia.
- Diferenciar implementación observada, análisis documental, diseño conceptual y actividad planificada.
- Documentar pruebas, resultados, limitaciones y riesgos; no confundir una alerta con un incidente confirmado.
- Utilizar IA como apoyo, sin sustituir la validación técnica.
- Publicar solo información propia, ficticia o anonimizada con autorización; no incluir secretos, datos de terceros ni topologías institucionales.
- Los marcos y metodologías de referencia no implican certificaciones ni conformidad acreditada.

Este portafolio es documentación profesional y técnica, no un catálogo de servicios.

## Tecnologías documentadas

Wazuh · Sysmon · Suricata · Nmap · Windows · Linux · Kali Linux · PowerShell · Bash · Ollama · Open WebUI · REST API · MITRE ATT&CK · Sigma · Git.

© 2026 Lenin Fernando Jiménez Herrera
