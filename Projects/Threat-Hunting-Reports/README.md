# Threat Hunting Reports

[← Proyectos](../README.md)

## Descripción

La carpeta **Threat Hunting Reports** reúne los reportes técnicos generados durante las actividades de **Threat Hunting** realizadas dentro del laboratorio de ciberseguridad.

Cada reporte documenta el proceso de investigación seguido para validar una hipótesis, analizar la información recopilada por **Wazuh SIEM** y determinar la existencia o ausencia de comportamientos potencialmente maliciosos.

El objetivo es demostrar una metodología de investigación estructurada, apoyada en el análisis de telemetría y el marco **MITRE ATT&CK**.

---

## Documentos publicados

- [TH 001 PowerShell EncodedCommand](TH-001-PowerShell-EncodedCommand.md).
- [TH 002 LOLBins Activity](TH-002-LOLBins-Activity.md).
- [TH 003 Windows Discovery Commands](TH-003-Windows-Discovery-Commands.md).

## Objetivos

Esta sección tiene como finalidad:

- Documentar ejercicios de Threat Hunting.
- Formular hipótesis de investigación.
- Analizar eventos de seguridad.
- Correlacionar información proveniente de diferentes fuentes.
- Validar hallazgos.
- Documentar los resultados obtenidos.

---

## Alcance

Los reportes podrán estar relacionados con actividades como:

- Ejecución de PowerShell.
- Uso de LOLBins.
- Creación de procesos.
- Persistencia.
- Escalamiento de privilegios.
- Credential Access.
- Defense Evasion.
- Actividad administrativa inusual.
- Cambios en servicios del sistema.
- Eventos de autenticación.

Cada reporte será desarrollado de forma independiente.

---

## Metodología

Todos los reportes seguirán una metodología uniforme para garantizar consistencia y facilitar su comprensión.

### Estructura

- Resumen ejecutivo.
- Hipótesis de investigación.
- Objetivo.
- Escenario.
- Fuentes de información.
- Metodología.
- Análisis.
- Hallazgos.
- Conclusión.
- Mapeo MITRE ATT&CK.
- Competencias desarrolladas.
- Lecciones aprendidas.

---

## Fuentes de información

Los reportes podrán utilizar información proveniente de:

- Wazuh Dashboard.
- Wazuh Manager.
- Sysmon.
- Windows Event Logs.
- auditd.
- Syslog.
- `journalctl`.
- Alertas del SIEM.
- Registros del sistema operativo.

---

## Tipos de informes

Algunos ejemplos de ejercicios que formarán parte de esta sección son:

- Investigación de actividad inusual en PowerShell.
- Búsqueda de ejecución de LOLBins.
- Identificación de intentos de persistencia.
- Detección de procesos anómalos.
- Investigación de autenticaciones sospechosas.
- Validación de reglas de detección.
- Correlación de eventos entre múltiples equipos.

Cada reporte será documentado de forma independiente y basado en eventos generados dentro del laboratorio.

---

## Objetivo del portafolio

Los reportes documentados en esta sección representan la aplicación práctica de metodologías de Threat Hunting sobre escenarios reales o simulados, permitiendo demostrar capacidades de investigación, análisis y documentación técnica dentro de un entorno Blue Team.
