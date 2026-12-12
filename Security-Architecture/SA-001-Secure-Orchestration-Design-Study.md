# SA-001 — Estudio de diseño de orquestación segura

**Estado:** análisis documental inicial, derivado de [AI-001](../Projects/AI-Security-Automation/AI-001-Private-AI-Security-Orchestration.md). No constituye una implementación adicional ni una auditoría independiente.

## Contexto y alcance

Permitir que un LLM local apoye las tareas técnicas sin delegarle acceso arbitrario al sistema operativo. Se analiza el patrón de laboratorio publicado, no una infraestructura de clientes.

## Vista lógica

```mermaid
flowchart LR
    U[Operador] --> L[LLM local]
    L --> B[API / autorización]
    B --> R[Runner controlado]
    R --> T[Herramienta permitida]
    T --> P[Parser]
    P --> L
    B --> A[Auditoría]
```

## Decisiones y requisitos

| Requisito | Decisión analizada | Compromiso |
|---|---|---|
| Limitar ejecución arbitraria | Separar razonamiento y ejecución mediante API | Menor flexibilidad; mayor control |
| Restringir acciones | Lista de elementos permitidos (allowlist) y validación de parámetros | Requiere mantener el catálogo y las reglas |
| Mejorar reproducibilidad | Analizador determinista (parser) antes de la interpretación | Requiere mantenimiento frente a cambios de salida |
| Asegurar trazabilidad | Registro de ejecución y resultados | Necesidad de proteger y retener registros |

Las decisiones anteriores se apoyan en el diseño descrito en AI-001. No se afirma que todos los controles estén probados contra escenarios adversarios.

## Riesgos y validación pendiente

| Escenario | Medida a evaluar | Prueba futura |
|---|---|---|
| Instrucciones no confiables en entradas o resultados | Política fuera del modelo y tratamiento de resultados como datos | Pruebas negativas de inyección de instrucciones (prompt injection) |
| Acción fuera de alcance | Validación de objetivos y argumentos | Rechazo de objetivos no autorizados |
| Exceso de permisos | Privilegio mínimo y aislamiento | Verificación de la identidad y los permisos del entorno de ejecución (runner) |
| Pérdida de trazabilidad | Correlación de solicitud y ejecución | Revisión de registros y fallos |
| Agotamiento de recursos | Tiempos de espera máximos (timeouts) y límites de recursos | Pruebas controladas de capacidad |

## Conclusión

AI-001 documenta una ejecución de extremo a extremo y controles básicos. El estudio identifica decisiones y criterios de aceptación para trabajo futuro; no establece su eficacia en producción ni aceptación formal del riesgo. El siguiente paso es definir y ejecutar pruebas negativas reproducibles.
