# TH-003 — Threat Hunting: Windows Discovery Commands

[← Proyectos](../README.md) · [Índice de la sección](README.md)

## Resumen ejecutivo

Durante las actividades de Threat Hunting se investigó la ejecución de comandos nativos de reconocimiento en Windows, utilizando como punto de partida la ejecución de **whoami.exe** registrada por Sysmon.

El objetivo fue determinar si la actividad observada correspondía a un evento aislado o formaba parte de una secuencia más amplia de reconocimiento dentro del entorno monitoreado.

La investigación confirmó que la actividad estuvo limitada al laboratorio y no se identificaron indicadores adicionales de compromiso.

---

## Objetivo

Realizar una actividad de Threat Hunting sobre comandos de reconocimiento en Windows para identificar posibles patrones asociados a la fase de Discovery descrita por MITRE ATT&CK.

---

## Hipótesis de investigación

Los atacantes suelen ejecutar comandos nativos de Windows para obtener información del sistema antes de realizar acciones posteriores.

Hipótesis:

> Si un atacante ejecuta comandos de reconocimiento, deberían existir múltiples eventos relacionados con herramientas nativas como whoami, hostname, ipconfig, systeminfo, net.exe o cmd.exe.

---

## Entorno

| Componente | Valor |
|-----------|-------|
| Sistema operativo | Windows 11 |
| SIEM | Wazuh 4.14.5 |
| Telemetría | Sysmon |
| Hipervisor | VirtualBox |

---

## Metodología de investigación

La investigación comenzó a partir de la ejecución controlada de **whoami.exe**.

Posteriormente, se realizaron búsquedas para determinar:

- Ejecuciones de whoami.
- Procesos padre asociados.
- Usuario ejecutor.
- Endpoint afectado.
- Eventos Sysmon relacionados.

---

## Consultas de Threat Hunting

### Ejecuciones de whoami

```kql
data.win.eventdata.image:*whoami.exe*
```

Resultado:

- 1 evento observado.

---

### Proceso padre

```kql
data.win.eventdata.parentImage:*cmd.exe*
```

Resultado:

- El proceso padre identificado fue **cmd.exe**.

---

### Línea de comandos

```kql
data.win.eventdata.commandLine:whoami
```

Resultado:

- La ejecución coincidió con el comando esperado.

---

### Usuario

```kql
data.win.eventdata.user:*
```

Resultado:

Usuario observado:

```
DESKTOP-7CLFI8R\lab
```

---

### Endpoint

```kql
agent.name:W11-Lab
```

Resultado:

La actividad quedó limitada al equipo de laboratorio.

---

## Hallazgos

La investigación permitió determinar que:

- Se registró una única ejecución de whoami.exe.
- La ejecución fue iniciada desde cmd.exe.
- No se identificaron múltiples comandos de reconocimiento consecutivos.
- No hubo evidencia de movimiento lateral.
- No se observaron mecanismos de persistencia.
- No se detectó actividad posterior asociada.

---

## Indicadores revisados

### Proceso

```
whoami.exe
```

### Proceso padre

```
cmd.exe
```

### Usuario

```
DESKTOP-7CLFI8R\lab
```

### Endpoint

```
W11-Lab
```

---

## Evaluación de Threat Hunting

La actividad corresponde a una prueba controlada del laboratorio.

Aunque **whoami.exe** es una herramienta legítima de administración, también es utilizada durante la fase de reconocimiento por numerosos marcos ofensivos y actores maliciosos.

La investigación no identificó evidencia suficiente para considerar la actividad como un compromiso del sistema.

---

## MITRE ATT&CK

| Táctica | Técnica |
|----------|-----------|
| Discovery | T1033 – System Owner/User Discovery |

---

## Recomendaciones

- Correlacionar whoami con otros comandos de reconocimiento.
- Revisar la secuencia completa de procesos padre e hijos.
- Monitorear ejecuciones repetitivas desde PowerShell o cmd.exe.
- Correlacionar con conexiones de red y eventos posteriores.
- Identificar patrones de Discovery ejecutados en un corto intervalo de tiempo.

---

## Lecciones aprendidas

- Una única herramienta de reconocimiento rara vez constituye evidencia suficiente de un compromiso.
- Threat Hunting permite ampliar el contexto de una alerta individual.
- La correlación entre procesos aporta información valiosa para reconstruir la actividad.
- Los comandos nativos de Windows deben analizarse siempre dentro de su contexto operacional.

---

## Conclusión

La actividad de Threat Hunting confirmó que la ejecución de **whoami.exe** correspondió a una acción aislada realizada dentro del laboratorio.

No se identificaron indicadores adicionales de reconocimiento, persistencia o compromiso que justificaran elevar la criticidad del evento.

La investigación permitió validar la utilidad de Sysmon y Wazuh para identificar y contextualizar actividades de Discovery dentro de un entorno Windows.

---

## Referencias

- Microsoft Sysmon
- MITRE ATT&CK – T1033

---

## Proyectos relacionados

- [WI-003 — whoami Enumeration](../Windows-Investigations/WI-003-whoami-Enumeration.md)
- [DR-003 — Detect whoami Enumeration](../Detection-Rules/DR-003-Detect-whoami-Enumeration.md)
- [CS-003 — Windows Discovery Investigation](../Case-Studies/CS-003-Windows-Discovery-Investigation.md)
