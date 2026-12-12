# Linux Investigations

[← Proyectos](../README.md)

**Estado:** índice metodológico; aún no se han publicado investigaciones individuales de Linux.

## Descripción

La carpeta **Linux Investigations** está destinada a reunir investigaciones técnicas sobre eventos de seguridad generados en sistemas **Linux**, utilizando la telemetría recopilada por **Wazuh SIEM**, **auditd**, **Syslog** y **`journalctl`**.

Cada investigación documenta el proceso de análisis aplicado para comprender el comportamiento observado, validar alertas y determinar si una actividad corresponde a una operación legítima o potencialmente maliciosa.

---

## Objetivos

Esta sección tiene como finalidad:

- Analizar eventos de seguridad en sistemas Linux.
- Documentar investigaciones técnicas.
- Comprender el comportamiento de procesos y servicios.
- Validar alertas generadas por el SIEM.
- Correlacionar eventos provenientes de múltiples fuentes.
- Fortalecer las capacidades de análisis e investigación.

---

## Alcance

Las investigaciones podrán incluir escenarios relacionados con:

- SSH.
- sudo.
- auditd.
- Syslog.
- `journalctl`.
- Bash.
- Cron.
- systemd.
- Gestión de usuarios.
- Procesos.
- Permisos.
- Persistencia.
- Servicios del sistema.
- Actividad administrativa.

Cada caso será documentado de forma independiente.

---

## Metodología

Todas las investigaciones seguirán una metodología uniforme para garantizar consistencia y facilitar su comprensión.

### Estructura

- Resumen ejecutivo.
- Objetivo.
- Escenario.
- Fuente de información.
- Análisis.
- Hallazgos.
- Evaluación.
- Conclusión.
- Mapeo MITRE ATT&CK.
- Competencias desarrolladas.
- Lecciones aprendidas.

---

## Fuentes de información

Las investigaciones podrán utilizar información proveniente de:

- Wazuh Dashboard.
- Wazuh Manager.
- auditd.
- Syslog.
- `journalctl`.
- Bash History.
- Registros del sistema.
- Alertas del SIEM.

---

## Tipos de investigaciones

Algunos ejemplos de investigaciones que formarán parte de esta sección son:

- Inicio de sesión mediante SSH.
- Uso de sudo.
- Creación de nuevos usuarios.
- Modificación de permisos.
- Persistencia mediante cron.
- Ejecución de comandos administrativos.
- Cambios en servicios del sistema.
- Actividad inusual de procesos.
- Escalamiento de privilegios.
- Accesos remotos.

Cada investigación será documentada de forma independiente y basada en eventos generados dentro del laboratorio.

---

## Objetivo del portafolio

Los futuros casos permitirán documentar el análisis de eventos, la validación de alertas y la investigación de actividades en Linux, con evidencia de laboratorio.
