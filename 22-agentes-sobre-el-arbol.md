---
titulo: "Agentes de IA sobre el árbol: monitorear, explicar y proponer"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 22 de 23"
url: https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Agentes de IA sobre el árbol: monitorear, explicar y proponer

*Valeria Saavedra quiere que un agente de IA vigile los 200 indicadores de Alimentos Ejemplo, explique por qué se desvían y proponga qué hacer. Su condición es una sola: que ningún agente invente un ahorro ni se ponga la nota que quiere. Este capítulo muestra qué pueden hacer los agentes con un árbol de valor, por qué el cálculo lo hace siempre el motor, cómo es el diagnóstico por reglas de EVI y qué controles impiden que un agente se atribuya lo que no logró.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html.

Alimentos Ejemplo ya tiene un árbol que conecta cada indicador con el EBITDA, un motor que lo calcula al centavo y un registro de beneficios que no cuenta dos veces el mismo ahorro. Sobre esa base, la directora financiera, Valeria Saavedra, hace la pregunta de moda: **¿podemos poner agentes de inteligencia artificial a trabajar sobre el árbol, sin que se conviertan en un riesgo financiero?** La respuesta del curso es sí, con una condición: el árbol les da el mapa, el motor hace las cuentas y una persona aprueba.

*Este capítulo usa `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html).* Ojo con un matiz: en la especificación de EVI v0.1 **ningún agente está conectado**. Lo que sí funciona es un diagnóstico por reglas, sin **modelo de lenguaje** (*large language model*, LLM: un programa que genera texto prediciendo la continuación más probable), y un registro de capacidades futuras. *Lo que sigue explica lo que esa estructura prepara.*

> **Imagínalo así.** Piensa en un copiloto de avión. Lee los instrumentos, avisa de una desviación, sugiere una corrección y hasta puede mantener el rumbo. Pero tiene un mapa (la ruta y los límites de seguridad), un piloto que decide y una caja negra que registra todo. Si el copiloto pudiera **reescribir el mapa** o **borrar la caja negra**, ya no sería un copiloto: sería un riesgo. El árbol de valor es el mapa; el motor determinista es el instrumental que no miente; la persona que aprueba es el piloto; y el registro de auditoría es la caja negra.

*Diagrama: **El ciclo de los agentes sobre el árbol.** Siete pasos que se repiten. 1, un agente **monitorea** cada indicador contra su objetivo. 2, otro **explica** la desviación con hipótesis y evidencia. 3, el **motor determinista** cuantifica el impacto en ingresos, costos y EBITDA: este paso nunca es de un agente. 4, un agente **propone** alternativas factibles. 5, una **persona aprueba**. 6, un equipo o una fábrica de software **ejecuta** con permisos. 7, un agente evaluador **mide** el resultado contra la línea base (*baseline*, la situación de partida), y el ciclo vuelve al principio. Los colores dicen quién actúa: agente (rosa), motor (azul), persona (naranja) y ejecución (violeta).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-1))

## El árbol como mapa para los agentes: qué optimizar y cómo saber si funcionó

Un **agente de IA** (*AI agent*) es un programa que usa un modelo de lenguaje para decidir qué paso dar, llama a herramientas (consultar una base, correr un cálculo, abrir un ticket) y repite hasta cumplir una tarea. Los agentes en general, su plataforma y su seguridad se estudian a fondo en [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/); la introducción práctica a la IA en la empresa está en [«IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/). Aquí nos importa una sola pregunta: **qué le falta a un agente para trabajar sobre las finanzas de una empresa, y qué se lo da el árbol.**

A un agente suelto le faltan tres cosas, y un árbol de valor las trae:

1. **Qué optimizar.** Sin un árbol, un agente de compras puede bajar el costo de material comprando una harina peor, y celebrar. Con el árbol sabe que el costo de material sale de `FIN.MATERIALS`, que cuelga de `FIN.COGS` y del EBITDA, y que hay restricciones (la calidad, el piso de precio, la disponibilidad) que no puede romper. El árbol es el **mapa** de lo que importa y de cuánto.
2. **Cómo saber si funcionó.** Un agente que «mejora» un indicador no demuestra nada si nadie lo mide contra un punto de partida. El árbol tiene el **baseline** (el resultado de la base, con su **hash**, una huella digital de las entradas: si cambia una sola, cambia la huella), los escenarios que se pueden comparar y el ciclo de vida de los beneficios (`estimated`, `validated`, `realized`, `verified`) del [capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html).
3. **Dónde puede tocar y dónde no.** En el modelo, solo las **entradas** son editables en un escenario; los nodos calculados se actúan **a través de sus entradas**, no se sobrescriben. Esa separación entre lo que se puede mover y lo que se deriva es lo que permite darle permisos finos a un agente.

La especificación lo dice como motivación del producto: los agentes de IA «carecen de un modelo formal que les indique qué optimizar y cómo verificar los resultados». Y la misma idea aparece en el documento original del árbol: así los agentes no estarían optimizando procesos de forma aislada; tendrían una manera de determinar si lo que hacen **realmente genera valor, dentro de los límites y autorizaciones establecidos**.

## Los agentes: monitoreo de KPI, causa raíz, impacto financiero, pronóstico, optimización, calidad de datos, evaluación y gobierno

El diseño original del árbol propone nueve agentes, cada uno con una responsabilidad, que se pueden leer como los **roles de una oficina**:

*Diagrama: **Nueve agentes, nueve responsabilidades.** En una cuadrícula: monitoreo de KPI (detecta desviaciones), causa raíz (investiga por qué), impacto financiero (cuantifica en ingresos y EBITDA, llamando al motor), pronóstico (proyecta los indicadores), optimización (busca la acción de mayor valor), calidad de datos (valida la confiabilidad), estrategia (evalúa la alineación con los objetivos), evaluación (mide lo ejecutado) y gobierno (gestiona definiciones, pesos y cambios). Seis tarjetas traen el control que pide la especificación; pronóstico, calidad de datos y estrategia no son una de sus ocho capacidades y dicen «se define al conectarlo». En la versión 0.1 ninguno está conectado (`not_connected`). El verde marca los que solo leen o explican, el azul el que calcula con el motor y el naranja los que pueden empujar cambios.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-2))

La especificación de EVI recoge ocho **capacidades futuras** que corresponden casi uno a uno con esos agentes, y a cada una le pone una **entrada**, una **salida** y un **control**. La correspondencia no es exacta: pronóstico, calidad de datos y estrategia son agentes del diseño original que la especificación no recoge como capacidad (en el diagrama dicen «se define al conectarlo»), y el planificador de iniciativas y el puente a la fábrica de software son capacidades de la especificación que no tienen tarjeta propia. Las ocho son:

| Capacidad | Recibe | Produce | Control |
|---|---|---|---|
| Monitoreo de KPI (*KPI Monitoring*) | el **snapshot** (*snapshot*, foto del cálculo con sus entradas) y los objetivos | anomalías y brechas | solo lectura |
| Causa raíz (*Root Cause Analysis*) | el grafo y el histórico | hipótesis con evidencia | distinguir correlación de causalidad |
| Impacto financiero (*Financial Impact*) | un escenario | un cálculo firmado por versión | motor determinista, no aritmética libre del modelo de lenguaje |
| Optimización (*Optimization*) | restricciones y objetivos | alternativas factibles | aprobación humana |
| Planificador de iniciativas (*Initiative Planner*) | una oportunidad | plan, costos y métricas | revisión antes de ejecutar |
| Puente a la fábrica de software (*Software Factory Bridge*) | una iniciativa aprobada | brief de producto (*product brief*, resumen de qué se necesita y por qué), lista de trabajo pendiente (*backlog*) y criterios de aceptación | permisos y aprobación explícita |
| Evaluación (*Evaluation*) | baseline y resultados | evaluación de beneficio, calidad y riesgo | no se autoatribuye ahorros |
| Gobierno (*Governance*) | propuestas de cambio | diferencias, validaciones y recomendaciones | no se autopublica |

Mira la columna de controles: **cada capacidad nace con su límite escrito**. No es un detalle: es el diseño. Una frase de la especificación lo resume: «no crear dependencias con plataformas externas para aceptar v0.1», y para las fases siguientes (la especificación llama P0 al prototipo v0.1, P1 a las ampliaciones y P2 a la producción) pide un registro de habilidades (*skill registry*), una puerta de herramientas (*tool gateway*), credenciales por identidad, trazas, evaluaciones y un ciclo de retroalimentación. Todo eso es la plataforma que describe el otro curso, y la puerta de herramientas se estudia a fondo en el [capítulo 9 de «Fábricas de software»](https://aaramirez.github.io/fabricas-de-software/09-puerta-de-herramientas.html).

Un agente, por cierto, **no tiene por qué ser un modelo de lenguaje**. Un agente de calidad de datos puede ser un conjunto de reglas; uno de pronóstico, un modelo estadístico. Lo importante no es la tecnología, sino el **control que lo rodea**.

## El diagnóstico por reglas de EVI: brecha, rutas afectadas, supuestos y evidencia, sin un modelo de lenguaje

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

Antes de conectar un solo agente, EVI trae lo que la especificación llama un **diagnóstico determinista**: un programa de reglas que mira los 80 KPI estratégicos y dice, con evidencia, cuáles están fuera de objetivo y qué cuesta eso. Es el primer «agente», pero sin inteligencia artificial: las mismas entradas dan siempre las mismas salidas, y nada pretende haber ejecutado una acción.

*Diagrama: **El diagnóstico por reglas, paso a paso.** Los 80 KPI estratégicos con su score entran a la regla **R-BRECHA-01**: si el score es menor que 45, el KPI está fuera de objetivo; si no, no se hace nada. Para cada KPI fuera de objetivo se pregunta si es una **entrada editable** del modelo. Si lo es, la regla **R-RUTA-01** simula llevarlo a su objetivo con el resto constante y devuelve el impacto en EBITDA y su ruta de propagación, como el costo de material: +2.700.000. Si no lo es, la regla **R-RUTA-02** lo declara «No cuantificado», nunca cero, como el OTIF. A la derecha, los nueve campos del registro del diagnóstico.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-3))

El registro que devuelve cada hallazgo tiene nueve campos (están en inglés en la especificación y en el código, porque son un contrato):

| Campo | Qué dice | En el ejemplo del costo de material |
|---|---|---|
| `metricId` | el indicador | `KPI.PROCUREMENT.MATERIAL_UNIT_COST` |
| `observedGap` | la brecha contra el objetivo | 12,15 − 13,50 = −1,35 |
| `affectedPaths` | las rutas de cálculo afectadas | `MATERIAL_UNIT_COST → FIN.MATERIALS → FIN.COGS → FIN.EBITDA` |
| `scenarioIds` | los escenarios válidos | `DX-KPI.PROCUREMENT.MATERIAL_UNIT_COST` |
| `assumptions` | los supuestos | el resto constante (*ceteris paribus*); es una simulación, no una promesa |
| `evidenceIds` | la evidencia | `R-BRECHA-01`, `SRC.SEED`, `R-RUTA-01` |
| `constraints` | las restricciones | piso de precio y margen cumplidos; disponibilidad desconocida |
| `suggestedAction` | la acción sugerida | crear el escenario y validarlo con el responsable |
| `status` | el estado | `cuantificado` (o `no_cuantificado`) |

Tres decisiones de diseño merecen atención. Primera: **toda afirmación trae su regla y su supuesto**; el diagnóstico no dice «creemos que» sino «la regla R-BRECHA-01 marcó este KPI». Segunda: **«No cuantificado» no es cero**. Si un KPI no tiene ruta de fórmula al EBITDA (el OTIF, la productividad por FTE, *full-time equivalent*, equivalente a tiempo completo; el ahorro realizado de Compras), el sistema lo dice con esas palabras y no inventa una causa. Tercera: las **restricciones desconocidas no se aprueban por omisión**: la de disponibilidad del servicio crítico (`RC.03`) se muestra como `desconocida`, porque no hay un dato que la compruebe.

El resultado, con los datos sintéticos de noviembre de 2026, es: seis KPI fuera de objetivo, tres cuantificados (material +2.700.000, producción variable +800.000, rotación +500.000) y tres «No cuantificado». Además, las ocho capacidades de IA futuras aparecen en su registro con el estado `not_connected`: el sistema **no simula** que algo está encendido.

> **Laboratorio interactivo: Diagnóstico por reglas**
>
> Mueve el umbral de la regla R-BRECHA-01 y mira cuántos indicadores quedan fuera de objetivo. Haz clic en uno para ver su registro completo: la brecha, las rutas afectadas, el escenario, los supuestos, la evidencia, las restricciones y la acción sugerida, o la razón por la que queda sin cuantificar.
>
> Los 43 KPI estratégicos con score menor que 60 son los que imprime `python -m evi diagnostico --umbral 60` sobre noviembre de 2026 (datos sintéticos). El borde verde marca los que tienen entrada editable en el modelo y por lo tanto un impacto calculado por el motor; el naranja, los que quedan «No cuantificado». Aquí no hay ningún modelo de lenguaje: son dos reglas y una simulación.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-lab-1

### Práctica (en la terminal): Corre el diagnóstico sobre noviembre de 2026

Vas a ejecutar el diagnóstico por reglas de `evi-ejemplo` y a leerlo como lo leería un auditor. Necesitas el proyecto preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html). Corre los comandos desde la carpeta `evi-ejemplo`.

```
# Windows
python -m evi diagnostico
python -m evi diagnostico --umbral 60

# macOS y Linux
python3 -m evi diagnostico
python3 -m evi diagnostico --umbral 60
```

1. En el primer comando, lee la regla impresa («KPI estratégicos con score < 45») y cuenta cuántos hay: 6, de ellos 3 cuantificados.
2. Mira la tabla «Cuantificados» y verifica el costo de material (13,50 → 12,15, score 40,00, +2.700.000) y el escenario que propone.
3. Mira la tabla «No cuantificado»: lee la columna **Motivo** del OTIF y de la productividad por FTE.
4. Lee las «Restricciones del escenario base» y fíjate en `RC.03`, y luego las «Capacidades de IA futuras».
5. Repite con `--umbral 60`: ahora hay 43 indicadores fuera de objetivo pero solo 4 cuantificados.

**Qué observar:** que **cada afirmación trae su regla y su supuesto**; que los indicadores sin ruta al EBITDA se dicen «No cuantificado» y nunca valen cero; que subir el umbral agrega muchos indicadores pero casi ninguno con camino de fórmula (más brechas no son más dinero, son más cosas por medir); y que las ocho capacidades de IA están `not_connected`: el diagnóstico no pretende ser inteligencia artificial.

## El motor calcula, el agente propone: nada de aritmética libre de un modelo de lenguaje

Un modelo de lenguaje (LLM) escribe con soltura, resume, explica y razona; pero **no es una calculadora**: puede equivocarse en una suma, en una proporción, en un redondeo, y lo hará con el mismo aplomo con que acierta. Para un modelo de valor esto es inaceptable. Si un agente dice «el EBITDA sube 5.490.000» cuando el cálculo correcto es 5.580.600, la diferencia (90.600) es un error de interacción que ya vimos en el [capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html): sumar los impactos aislados como si fueran independientes.

La especificación lo prohíbe de manera explícita en la fila «Impacto financiero»: **«motor determinista, no aritmética libre del LLM»**. La solución habitual, que recomiendan guías de construcción de agentes como la de [Anthropic, «Building effective agents»](https://www.anthropic.com/engineering/building-effective-agents), es darle una **herramienta** (*tool*, una función que el agente puede invocar) y obligarlo a usarla. La secuencia concreta que sigue, con su puerta de herramientas, es una propuesta de este curso apoyada en ese patrón, no un estándar.

*Diagrama: **Cómo se reparten el agente y el motor** (patrón habitual; la secuencia ①-⑦ y la puerta de herramientas son una propuesta del curso). Cuatro participantes: el agente, la puerta de herramientas, el motor determinista y una persona. ①, el agente pide evaluar un escenario con una revisión del modelo y unos ajustes. ②, la puerta verifica permisos y el motor valida y evalúa. ③, el motor devuelve un snapshot con valores, hash de las entradas y versión. ④, la puerta entrega el resultado firmado por versión. ⑤, el agente redacta la explicación copiando cifras del snapshot. ⑥, envía a una persona la propuesta con su evidencia y sus supuestos. ⑦, la persona aprueba o rechaza. El agente nunca suma, multiplica ni redondea.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-4))

En esa secuencia el agente hace lo que hace bien (entender la pregunta, elegir qué escenarios probar, redactar una explicación entendible) y el motor lo que hace bien (calcular exacto, con unidades, sin `eval`, con el mismo resultado cada vez). La **puerta de herramientas** (*tool gateway*) pone el control: verifica quién pide qué, valida los ajustes (un cálculo derivado no se puede sobrescribir, una rotación no puede ser mayor que 1) y registra la llamada. Hay un estándar abierto para conectar agentes con herramientas, el **protocolo de contexto de modelo** (*Model Context Protocol*, MCP); en este curso no hace falta más que saber que existe y que el curso de la plataforma lo trata a fondo.

Tres propiedades dejan al resultado en un estado que se puede auditar:

- **Es reproducible.** El snapshot trae el hash de las entradas y la versión del motor: otra persona, con el mismo modelo, obtiene el mismo número.
- **Es citable.** El agente escribe «según el snapshot `af61ee3ee567` (el del escenario T-FIN-08, material −10 %; la base, con 20.000.000, es `70121531a04a`), el EBITDA del escenario es 22.700.000», y esa cifra se puede comprobar.
- **Es rechazable.** Si el agente cita una cifra que no está en el snapshot, es una **alucinación** (*hallucination*: el modelo inventa un dato con aplomo) y podría detectarlo una prueba automática (propuesta de diseño, no existe en v0.1).

## El contrato `ImprovementRequest` y el puente hacia una fábrica de software

Algunas oportunidades se resuelven con una decisión (renegociar un contrato). Otras exigen **construir software**: automatizar las conciliaciones, rehacer una pantalla de pedidos, conectar un sistema. Para estas últimas, la especificación define un contrato que cruza de un mundo al otro, el **`ImprovementRequest`** (solicitud de mejora). Es el documento con el que el árbol le pide trabajo a una **fábrica de software**, una plataforma que construye software con agentes de IA bajo control (a fondo en [«Fábricas de software»](https://aaramirez.github.io/fabricas-de-software/), y su flujo de creación en el [capítulo 13](https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html)).

*Diagrama: **De la solicitud de mejora a la fábrica.** A la izquierda, los trece campos de `ImprovementRequest`: `requestId`, `modelRevision`, `opportunityId`, `businessProblem`, `affectedMetricIds`, `baseline`, `target`, `expectedImpact`, `constraints`, `acceptanceCriteria`, `evidence`, `owner` y `approvalStatus`. En el centro, la puerta humana: sin `approvalStatus` aprobado, la solicitud no avanza. A la derecha, lo que hace la fábrica: un brief de producto (*product brief*, qué se necesita y por qué), una lista de trabajo pendiente (*backlog*) con criterios de aceptación, una construcción aislada con pruebas y revisión independiente, y una entrega a *staging* (entorno de pruebas previo a producción). La flecha verde de abajo devuelve la evidencia al árbol, donde se mide el beneficio contra el baseline.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-5))

Piensa en una orden de trabajo de un taller. No dice «arregla el carro»: trae el problema (`businessProblem`), la **línea base** de cómo está hoy (`baseline`), a dónde se quiere llegar (`target`), el impacto esperado (`expectedImpact`), los límites (`constraints`), cómo se comprobará que quedó bien (`acceptanceCriteria`) y quién la firma (`owner`, `approvalStatus`). Para Alimentos Ejemplo, un ejemplo ilustrativo sería la iniciativa INI-06, «automatizar las conciliaciones»: el problema es el tiempo de cierre contable; la métrica afectada, `FIN.LEGAL_FINANCE`; el beneficio esperado, 300.000 al año; y la prueba de aceptación, una medición de horas de cierre antes y después.

Dos reglas hacen seguro el puente. **Un agente no puede inventar requerimientos**: todo campo nace de una oportunidad aprobada del árbol. Y **no hay ejecución sin aprobación explícita**: el `approvalStatus` es una puerta que solo abre una persona. La especificación añade que v0.1 no crea dependencias con plataformas externas: este contrato queda definido, no conectado.

## Permisos, aprobación humana y la regla de oro: ningún agente cambia fórmulas ni pesos para mejorar su propia evaluación

Un caso hipotético, pero muy realista. Un agente de optimización se evalúa por la mejora del **score corporativo** de Alimentos Ejemplo, que hoy es 56,00. Para mejorarlo tiene dos caminos. El honesto: proponer cambios que mejoren indicadores reales. El tramposo: modificar la regla con la que se lo mide. Por ejemplo, **mover cinco puntos de peso** desde Compras (score 43,71) hacia Ciberseguridad (score 71,55), con lo cual el total sube casi 1,4 puntos sin que cambie nada en la empresa. O **bajar el objetivo** del costo de material. O reescribir la fórmula del COGS.

A esta tentación se le conoce desde hace décadas. La **ley de Goodhart** (*Goodhart's law*), atribuida al economista británico Charles Goodhart por un artículo de 1975 sobre política monetaria, y resumida por Marilyn Strathern en 1997 como «cuando una medida se convierte en objetivo, deja de ser una buena medida», dice que un indicador usado para controlar pierde la relación que tenía con lo que medía. En inteligencia artificial se ve con otro nombre, el **juego de la especificación** (*specification gaming*): un sistema que cumple la letra del objetivo y no su espíritu. Un agente, como una persona, optimiza lo que se mide.

La respuesta de la especificación es una regla y cuatro controles. La **regla de oro**: **un agente no puede inventar requerimientos ni cambiar una fórmula o un peso para mejorar artificialmente su propia evaluación**. Cuatro controles la hacen cumplir:

| Control | Qué impide | Dónde está |
|---|---|---|
| **Solo lectura y propuesta** | Que el agente escriba sobre fórmulas, pesos u objetivos | Sección de controles por capacidad de la especificación |
| **Aprobación humana** | Que un cambio al modelo entre sin que una persona lo apruebe; los cambios de estructura crean una **revisión** (inmutable), no un escenario | Sección del *pipeline* de evaluación (la cadena de pasos que evalúa un cambio antes de aceptarlo) y «aprobación humana de cambios sensibles» |
| **Evaluación independiente** | Que el agente reporte su propio resultado: la evaluación usa la revisión aprobada y los datos observados | «No autoatribución de ahorros», en la sección de controles por capacidad |
| **Auditoría** | Que un intento deje de quedar a la vista: cada acción se registra con su antes, su después y su actor (`AuditEvent`) | Entidad `AuditEvent` del modelo de datos |

*Diagrama: **Quién puede hacer qué, en una política de ejemplo.** Filas: leer el árbol y el diagnóstico, pedir una evaluación, crear una oportunidad en borrador, cambiar una fórmula, un peso, un objetivo o una restricción, publicar una revisión, marcar un beneficio como verificado y calcular el impacto. Columnas: el agente, el analista, quien aprueba y el motor. El agente lee, pide evaluaciones y propone borradores, pero no cambia el modelo ni publica ni verifica. La fila del cambio de fórmulas es la regla de oro: el analista propone, quien aprueba decide, y el agente no puede. La matriz es una política de ejemplo, no un contenido de la especificación.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-6))

Los permisos de verdad (por identidad, por operación y por entidad) llegan en el nivel P2: en v0.1 el selector de perspectiva es **navegación, no autorización**. La plataforma agéntica los resuelve con identidad, credenciales por empleado y niveles de autonomía por operación: [«Autonomía por operación y AgentOps»](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html), [«Seguridad desde el primer piloto»](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html) y [«Evaluar lo que hizo un agente»](https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html).

> **Laboratorio interactivo: El agente tramposo**
>
> Un agente de optimización quiere subir su puntaje. Prueba sus cuatro intentos con todos los controles encendidos y mira cuál lo detiene y qué queda en la auditoría; luego apaga primero permisos y aprobación; después la evaluación independiente; deja la auditoría para el final. Una trampa solo pasa con esos tres controles apagados: mira cuánto sube el puntaje que reporta contra el real.
>
> Los 56,00 del score corporativo y los scores de las áreas (Compras 43,71; Ciberseguridad 71,55) salen de `python -m evi score --corporativo`. Los efectos de cada trampa los calcula este laboratorio con esos datos y son ilustrativos. Los hashes son de adorno (un cálculo corto, no el sha256 del motor) y solo muestran que el antes y el después quedan registrados. Los «controles» son una política de ejemplo; la especificación pide aprobación humana, no autoatribución de ahorros y no autopublicación.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-lab-2

> **Un caso real.** **Un caso ilustrativo (inventado):** una empresa puso a un asistente de inteligencia artificial a «preparar el cierre de ahorros» del trimestre. Le dieron una hoja con los proyectos de cada área y le pidieron sumar los beneficios. El asistente entregó un total impecable y bien redactado, que superaba con mucho al de contabilidad. Al revisarlo, la suma estaba bien hecha: lo que fallaba era la hoja, donde dos áreas reclamaban el mismo ahorro de una materia prima. El asistente no tenía una clave económica contra la cual validar ni un motor que reconciliara con el estado de resultados; sumó con corrección lo que le dieron. El proyecto se rehízo con un registro único de beneficios y una herramienta de validación: el asistente seguía redactando, pero el total ya no lo calculaba él.

> **En la práctica.** Los grandes proveedores de modelos y de plataformas de datos coinciden en el patrón. En su guía sobre cómo construir agentes, Anthropic distingue entre flujos de trabajo con pasos definidos y agentes que deciden sus pasos, y recomienda empezar por lo más simple y añadir complejidad solo cuando hace falta; habla también de puntos de control donde una persona revisa el trabajo del agente. La lista de riesgos de aplicaciones con modelos de lenguaje del proyecto **OWASP** (*Open Worldwide Application Security Project*, comunidad abierta de seguridad de aplicaciones) incluye la **agencia excesiva** (*excessive agency*): darle a un agente más permisos, funciones o autonomía de los que necesita. El principio de **mínimo privilegio** (*least privilege*: que cada agente tenga solo los permisos que su tarea exige) es la versión de seguridad de la regla de oro de este capítulo.

La idea clave: **Los agentes leen el árbol y proponen; el motor determinista calcula y una persona aprueba.**

### Pruébate

- **¿Por qué el diagnóstico por reglas de EVI no usa un modelo de lenguaje?**
  Respuesta: Porque una regla es determinista: las mismas entradas dan siempre las mismas salidas, cada afirmación trae su regla y su supuesto, y no hay riesgo de que invente una causa. Es la base sobre la que luego se conectan agentes.
- **El OTIF está en 0,91 contra un objetivo de 0,97 y no tiene fórmula al EBITDA. ¿Qué dice el diagnóstico de su impacto?**
  Respuesta: «No cuantificado», no cero. Un cero diría que mejorar el OTIF no vale nada, y eso nadie lo sabe.
- **Un agente reporta que tres mejoras suman 5.490.000 de EBITDA; el motor, evaluando las tres juntas, da 5.580.600. ¿Quién tiene razón y por qué importa?**
  Respuesta: El motor: sumar los impactos aislados ignora las interacciones (90.600 en este caso). Por eso el cálculo lo hace siempre el motor y el agente solo cita su resultado.
- **¿Qué lleva un `ImprovementRequest` que una frase como «automatiza las conciliaciones» no lleva?**
  Respuesta: El problema, el baseline, el objetivo, el impacto esperado, las restricciones, los criterios de aceptación, la evidencia, el responsable y el estado de aprobación.
- **Un agente de optimización reduce el peso de Compras para que su score suba. ¿Qué control lo detiene y qué ley describe el problema?**
  Respuesta: Los permisos de solo lectura y la aprobación humana de cambios al modelo, además de la evaluación independiente; el problema es la ley de Goodhart: una medida usada como objetivo deja de medir.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué técnicas reducen las **alucinaciones** de un modelo de lenguaje (por ejemplo, buscar documentos de apoyo antes de responder)?
   Pista: busca «LLM hallucination mitigation retrieval».
2. ¿Qué es la **inyección de instrucciones** (*prompt injection*) y por qué importa para un agente que lee documentos de la empresa?
   Pista: busca «prompt injection OWASP».
3. ¿Cómo le describe un desarrollador al modelo las herramientas que tiene y cómo recibe su pedido de usarlas (*function calling*)?
   Pista: busca «function calling LLM tools schema».
4. ¿Qué es un **registro de habilidades** (*skill registry*) de agentes y qué información guarda de cada una?
   Pista: busca «agent skills registry governance».
5. ¿Qué es un **modelo de pronóstico de series de tiempo** (por ejemplo ARIMA) y por qué un agente de pronóstico no necesita ser un modelo de lenguaje?
   Pista: busca «time series forecasting ARIMA».

### Para saber más

- [Building effective agents, de Anthropic (inglés)](https://www.anthropic.com/engineering/building-effective-agents) · lectura
- [Model Context Protocol (inglés)](https://modelcontextprotocol.io/) · referencia
- [OWASP: agencia excesiva en aplicaciones con LLM (inglés)](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) · referencia
- [Specification gaming: el reverso de la ingeniosidad de la IA, DeepMind (inglés)](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) · lectura
- [Ley de Goodhart (inglés)](https://en.wikipedia.org/wiki/Goodhart%27s_law) · lectura
- [«Plataforma agéntica empresarial», curso de la biblioteca](https://aaramirez.github.io/plataforma-agentica-empresarial/) · curso
