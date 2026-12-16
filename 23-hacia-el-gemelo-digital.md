---
titulo: "Hacia el gemelo digital del desempeño: implantar, gobernar y crecer"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 23 de 23"
url: https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Hacia el gemelo digital del desempeño: implantar, gobernar y crecer

*Alimentos Ejemplo tiene un árbol que funciona en su prototipo. La pregunta de Valeria Saavedra para 2027 ya no es técnica: ¿cómo se lleva esto a la empresa real, quién manda sobre las fórmulas y qué le falta para ser algo más que una simulación? Este capítulo conecta los cinco árboles en un solo grafo, prueba el mismo método en un operador de fibra y en un banco, y cierra con la implantación, el gobierno, la ruta a producción y la promesa del gemelo digital.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html.

Después de veintidós capítulos, Alimentos Ejemplo puede cambiar el costo de material de 13,50 a 12,15 dólares, ver el EBITDA pasar de 20 a 22,7 millones y defender cuánto de un plan de ahorros es real. Valeria Saavedra, su directora financiera, tiene ahora tres preguntas para 2027: **¿cómo se conecta todo esto con las personas, los procesos y los agentes?, ¿sirve el mismo método en otras empresas?, ¿y qué falta para que sea un sistema de gestión y no un prototipo?**

*Este capítulo usa `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Los datos de Alimentos Ejemplo son sintéticos. Fibra Ejemplo y Banco Ejemplo también son empresas inventadas: del operador solo se usan unos pocos datos fijados para el curso y del banco, solo su estructura.*

> **Imagínalo así.** Una ciudad tiene muchos mapas: el de calles, el de metro, el de redes eléctricas, el de barrios y el de rutas de reparto. Cada uno sirve a alguien distinto, pero nadie duda de que describen **la misma ciudad**: la plaza central aparece en todos y es el mismo lugar. Un buen sistema de información de la ciudad no mantiene cinco copias de la plaza; mantiene una y la proyecta en cada mapa. El grafo de valor de una empresa funciona igual: el costo de material es **un solo nodo**, y se lo ve desde las cuentas, desde los indicadores, desde la organización, desde los procesos y desde las mejoras.

## El grafo de valor de la empresa: árbol financiero, organizacional, de procesos, de KPI y de automatización

La especificación de EVI propone modelar la empresa con **cinco perspectivas conectadas** (el documento original del árbol las llama los cinco árboles):

1. **Árbol financiero** (*Financial Tree*): resultados, cuentas, inductores y fórmulas, del EBITDA hacia abajo.
2. **Árbol organizacional** (*Organization Tree*): empresa, unidades, áreas, equipos y el rol responsable de cada cosa.
3. **Árbol de procesos** (*Process Tree*): macroproceso, proceso, actividad, con sus entradas y salidas.
4. **Grafo de indicadores** (*KPI Graph*): métricas, fórmulas, dependencias, objetivos y marcadores de desempeño (*scorecards*).
5. **Grafo de mejora y automatización** (*Improvement & Automation Graph*): oportunidad, iniciativa, beneficio, evidencia y, en el futuro, el agente o la automatización que ejecuta.

Ya recorriste partes de cada uno: el financiero (capítulos 1 a 3), el de indicadores y pesos (capítulos 8 y 9), el de organización y procesos (capítulos 5 y 6, y el catálogo del [capítulo 18](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html)) y el de mejora ([capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html)). Lo nuevo es verlos **a la vez**.

*Diagrama: **Los cinco árboles son un solo grafo.** Cinco columnas: financiero, indicadores, organizacional, procesos y mejora con automatización. En cada una, la ruta del costo de material. Financiero: EBITDA (20.000.000), COGS (60.000.000) y Materiales (27.000.000). Indicadores: el costo de material por unidad, de 13,50 a 12,15, score 40,00. Organizacional: Compras, que pesa 10 % del score, y su gerente, Sebastián Prieto. Procesos: «Negociación» (`PROC.PROCUREMENT.NEGOTIATION`, del catálogo) y, como actividad ilustrativa, negociar los contratos de harinas. Mejora: la oportunidad OP-01, la iniciativa INI-01 que mejora el indicador, el beneficio B-01 y un agente futuro (`not_connected`). Las flechas de colores son relaciones de tipos distintos: la fórmula (`FORMULA_INPUT`), la propiedad (`OWNED_BY`), la medición (`MEASURED_BY`) y la mejora (`IMPROVES`).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-1))

La regla que lo hace posible es la que enunciamos en el capítulo 18: **un KPI tiene un identificador canónico**, aunque aparezca en varias vistas. Su valor no se duplica por departamento. El árbol financiero es una **proyección** del grafo de dependencias, no su almacenamiento físico, y las relaciones descriptivas (quién es dueño, qué proceso mide, qué mejora qué) **no participan automáticamente en el cálculo**: solo las de fórmula lo hacen. Por eso el grafo completo puede tener ciclos descriptivos sin romper nada, y el subgrafo de cálculo sigue siendo un DAG (*directed acyclic graph*, grafo acíclico dirigido: flechas en un solo sentido y sin vueltas).

Lo que se gana es una propiedad que ningún tablero tiene: se puede **navegar desde el EBITDA hasta una actividad concreta**, hecha por un empleado o, en el futuro, por un agente de IA, y **volver por el camino inverso** para estimar cuánto aporta esa actividad en dinero. La prueba de aceptación número 15 de la especificación (`QA-15`) es justamente ese recorrido: EBITDA, material, Compras, proceso, escenario, iniciativa y vuelta.

> **Laboratorio interactivo: Cinco árboles, un grafo**
>
> Elige una ruta (material, rotación o logística) y recórrela paso a paso del EBITDA a la actividad, o al revés. Apaga una perspectiva y mira qué parte del camino se pierde, y qué relación une cada nodo con el anterior.
>
> Los nodos y cifras salen de `evi-ejemplo` (modelo, catálogo e iniciativas; datos sintéticos). Los procesos son los del catálogo de `evi-ejemplo`; las actividades (L5) son ilustrativas, inventadas para este laboratorio. Unos y otras son descriptivos: no participan en el cálculo. El agente de la última casilla es una capacidad futura (`not_connected`). Apaga una perspectiva y mira qué parte del camino se pierde.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-lab-1

## El mismo método en otra industria: un operador de telecomunicaciones (suscriptores, ARPU y churn) y un banco (cartera, margen y riesgo)

El método no depende de las galletas. Lo que se llevó de Alimentos Ejemplo es una **forma de pensar**: un resultado, una identidad que lo descompone, inductores con unidades, identificadores estables, un motor puro y beneficios con clave económica. Cambian los nodos y el tronco.

*Diagrama: **El mismo método en tres empresas.** A la izquierda, Alimentos Ejemplo: el EBITDA es ingresos menos COGS menos OPEX; los ingresos son unidades por precio neto. En el centro, Fibra Ejemplo, un operador de fibra con unos 100.000 clientes, **ARPU** (*average revenue per user*, ingreso promedio por cliente) de US$40, que es facturación con impuesto (no es ingreso contable), y **churn** (*customer churn*, tasa de bajas de clientes) mensual de 1,5 %: la facturación del mes es suscriptores por ARPU; los suscriptores al cierre son los del inicio menos las bajas más las altas, y las bajas son los suscriptores del inicio por el churn. A la derecha, Banco Ejemplo, con unos 800 mil clientes: el resultado operativo es el margen financiero más las comisiones menos las provisiones menos los gastos; el margen es la cartera por la diferencia entre la tasa activa y el costo de fondeo, y las provisiones son la cartera por el costo del riesgo. Abajo, lo que no cambia y lo que sí. La estructura del banco es ilustrativa, sin cifras.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-2))

**Un operador de telecomunicaciones.** En el curso [«Cómo funciona un telco»](https://aaramirez.github.io/telco/) conoces a Fibra Ejemplo, el operador de fibra al hogar (FTTH, *fiber to the home*). Para este curso le fijamos dos datos inventados: un **churn mensual de 1,5 %** y un **ARPU** de **US$40**, que es facturación con impuesto incluido (no es ingreso contable), sobre unos 100.000 clientes. El árbol de ingresos de un operador tiene la forma de un **stock y flujo**: el número de suscriptores no es una cantidad que se suma, es un saldo que se mueve.

$$
\text{suscriptores}_{t+1} = \text{suscriptores}_t \times (1 - \text{churn}) + \text{altas}
$$

En palabras: los clientes del próximo mes son los de este mes menos los que se van (el churn por la base) más los que llegan. Con 100.000 clientes y un churn de 1,5 %, **se van 1.500 al mes**; para mantener la base hay que conseguir 1.500 altas. La facturación del mes es suscriptores por ARPU: unos US$4.000.000 con impuesto (facturación, no ingreso contable). Observa lo que se parece y lo que no: la sensibilidad, la elasticidad y el puente del [capítulo 10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) y el [11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html) se aplican igual, y el churn se reparte entre áreas con el método del [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html). Lo distinto es la **dinámica**: una mejora en el churn no se agota en el mes, se acumula (el laboratorio siguiente lo muestra).

**Un banco.** En Banco Ejemplo, un banco mediano con unos 800 mil clientes, el tronco es otro: no hay «unidades por precio», hay una **cartera** (los préstamos vigentes) que genera un **margen financiero** (la diferencia entre lo que cobra el banco por prestar y lo que le cuesta fondearse), y hay un costo que en una fábrica no existe: las **provisiones** (*loan loss provisions*), lo que se reserva para los préstamos que no se recuperarán. Una estructura típica sería: resultado operativo = margen financiero + comisiones − provisiones − gastos; margen financiero = cartera × (tasa activa − costo de fondeo); provisiones = cartera × costo del riesgo. Aquí aparece algo que Alimentos Ejemplo apenas insinuaba: **el riesgo es una restricción, no solo un costo**. Un banco que mejora su margen prestando a clientes más riesgosos sube hoy su resultado y paga mañana con provisiones; por eso las restricciones de capital, liquidez y riesgo viven en el árbol como límites duros (lo vemos en la sección 5). Un banco además usa estándares contables propios, como la norma **NIIF 9** (*IFRS 9*, norma internacional sobre instrumentos financieros), que exige reservar las **pérdidas crediticias esperadas** (*expected credit loss*); el curso no entra en ellos.

Entre las tres empresas, **no cambia** el motor: los identificadores, las relaciones tipadas, las fórmulas en **AST** (*abstract syntax tree*, árbol de sintaxis abstracta: la fórmula guardada como un árbol de operaciones) con unidades y decimal, el orden topológico, los escenarios, la sensibilidad, el puente, Shapley y la clave económica. **Sí cambia** el contenido: los nodos y sus unidades, el tronco (el EBITDA no es el resultado de todos), las restricciones, las fuentes de datos y los dueños.

> **Laboratorio interactivo: El árbol de un operador**
>
> Arma el árbol de ingresos de Fibra Ejemplo con suscriptores, ARPU, churn y altas. Mira cuál es el inductor que más pesa, cambia entre una perturbación igual para todos y mejoras realistas, y alarga el horizonte de 12 a 36 meses para ver cómo el churn se acumula.
>
> Fibra Ejemplo es un operador inventado: unos 100.000 clientes FTTH, un ARPU (ingreso promedio por cliente) de US$40 y un churn mensual (tasa de bajas de clientes) de 1,5 % (los dos últimos, supuestos de este curso). El ARPU de US$40 es facturación con impuesto incluido (no es ingreso contable), así que los «ingresos» del laboratorio son facturación. Las altas de 1.500 al mes son el valor que mantiene estable la base con ese churn (1,5 % de 100.000); es un supuesto del laboratorio. Es un árbol de ingresos de servicio: no hay datos de costos del operador, así que no llega al EBITDA.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-lab-2

## Implantar en una empresa real: plan de cuentas, dueños, fuentes, permisos y reglas de atribución

Una especificación no es una empresa. Los datos de la demostración son sintéticos, los pesos son ilustrativos y la estructura de 20 áreas es una suposición. La especificación lo dice así: la **empresa real deberá definir** su plan de cuentas, su estructura, sus procesos, sus objetivos, sus fuentes, sus permisos y responsables, sus reglas de atribución y sus restricciones. Y la validación se reparte entre personas: **finanzas** valida la reconciliación, los **dueños funcionales** validan los indicadores, el **dueño del producto** decide el alcance, **ingeniería** valida la arquitectura y **calidad** verifica los criterios.

*Diagrama: **Qué pone la empresa, quién lo valida y en qué orden.** Arriba, seis decisiones de la empresa real: plan de cuentas, estructura y dueños, fuentes de datos, permisos, reglas de atribución y restricciones. En el medio, quién las valida: finanzas, los dueños funcionales, el dueño del producto, ingeniería y calidad. Abajo, el orden de implantación rama por rama: 1, el estado de resultados reconciliado; 2, una rama de costo, como Compras; 3, los gastos de personal; 4, los ingresos; 5, el resto del catálogo. Cada paso termina cuando su reconciliación cuadra al centavo y su dueño firma las definiciones.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-3))

Cada decisión es un trabajo con nombre:

- **Plan de cuentas.** Qué cuentas del sistema contable se mapean a cada nodo financiero y con qué signo. De acá viene la entidad de cuentas (`FinancialAccount`) del capítulo 18. Los sistemas de origen (el **ERP**, *enterprise resource planning*, que registra ventas, compras y contabilidad) son los de [«Sistemas ERP»](https://aaramirez.github.io/sistemas-erp/); el vínculo con los datos, el de la [capa semántica](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html).
- **Dueños y fuentes.** Cada indicador necesita un responsable por rol y una fuente trazable: del ERP, del **CRM** (*customer relationship management*, el sistema de clientes y ventas, en [«Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/)), de nómina, de planta. Los pipelines están en [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/).
- **Permisos.** Quién ve y quién cambia qué. En el prototipo son perspectivas de navegación; en producción son permisos por entidad.
- **Reglas de atribución.** Cómo se reparte un beneficio compartido entre áreas: Shapley (capítulo 13), un reparto con tope (capítulo 21) o una regla propia que alguien firme.
- **Restricciones.** Qué límites no se pueden cruzar al simular.

El camino recomendado es **rama por rama, no todo a la vez**. La razón es la de la rebanada vertical del [capítulo 20](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html): primero se reconcilia el estado de resultados, después se agrega una rama de costo con dueño, y recién luego el resto. **Si una rama no cuadra, no se avanza a la siguiente.**

## Gobierno del modelo: quién aprueba fórmulas, pesos y restricciones, y cada cuánto se recalibra

Un modelo de valor es un **sistema contable de gestión**: lo que dice se usa para repartir presupuesto, evaluar áreas y pagar bonos. Por eso sus cambios se gobiernan como se gobierna un plan de cuentas. La especificación exige las piezas, no los nombres de los cargos: los cambios de estructura **crean una revisión**, no un escenario; los pesos **no se renormalizan en silencio**; ninguna revisión inválida queda activa; y un escenario viejo **conserva la revisión** con la que se creó, aunque después se publique otra.

*Diagrama: **El ciclo del gobierno del modelo.** Seis pasos: un cambio nace como **borrador**; una **validación** automática revisa esquema, unidades, ciclos y suma de pesos; se **comparan** las diferencias contra la revisión vigente; lo **aprueba** quien corresponde según el tipo de cambio; se **publica** una revisión nueva e inmutable; y se **recalibra** cada cierto tiempo, lo que reinicia el ciclo. Las tres cajas inferiores son ejemplos de gobierno, no parte de la especificación: quién aprueba cada cosa, qué garantiza una revisión y cuándo se recalibra.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-4))

Quién aprueba qué es una decisión de cada empresa. Una propuesta razonable: las **fórmulas** las aprueba finanzas porque deben reconciliar con la contabilidad; los **pesos** (que son prioridades de gestión) los aprueba un comité con los dueños de área, porque son una decisión de la dirección y no un cálculo; las **restricciones** de riesgo las aprueban riesgo y cumplimiento. **Cada cuánto se recalibra** tampoco lo fija la especificación; una regla sensata es al cierre de cada trimestre y cada vez que cambie el plan de cuentas, la estructura o un proceso, y también cuando una relación **estimada** (la que se apoya en una hipótesis) deje de cumplirse al compararla con los datos nuevos, como estudiaste en el [capítulo 12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html).

## Riesgo y cumplimiento como restricciones, no como descuentos del score

En la especificación hay un principio que parece técnico y es una decisión de ética de gestión: **el riesgo y el cumplimiento son restricciones, no meros descuentos al score**. ¿Por qué importa? Imagina que el cumplimiento fuera un indicador más, con un peso del 2 %. Un área podría «comprar» más ventas rompiendo una norma, perder dos puntos de cumplimiento y ganar diez de ventas: el score sube. Con una **restricción dura**, la jugada ni siquiera es posible.

Las restricciones del modelo de Alimentos Ejemplo lo muestran. `RC.01` (dura) exige un precio neto mínimo de 40 dólares: el comando `python -m evi escenario --set KPI.PRICING.NET_PRICE=30` se **rechaza** con `CONSTRAINT_VIOLATION`. `RC.02` (blanda) pide un margen EBITDA de al menos 15 %: si se viola, el escenario se muestra con una advertencia. Y `RC.03`, una disponibilidad mínima de servicio de 99 %, **no se puede evaluar con los datos actuales**, y el sistema la marca como `desconocida`, no como aprobada: un riesgo que no se puede medir no se da por bueno.

Esa es la diferencia con un banco que parte de capital, liquidez y límites de riesgo, o con un operador con una disponibilidad de servicio comprometida: en ambos casos el árbol optimiza **dentro de un espacio de lo permitido**, no a costa de él. Las iniciativas obligatorias por seguridad o cumplimiento, aunque tengan impacto negativo en EBITDA, se hacen: el ranking de oportunidades (capítulo 21) no las excluye.

## Del prototipo a producción: identidad, permisos, auditoría inmutable y backend

La especificación ordena la madurez en tres niveles, y conviene leer cada uno con honestidad:

*Diagrama: **Tres niveles de madurez.** **P0**, la versión 0.1: navegador sin servidor, datos sintéticos con etiqueta DEMO, guardado local y exportación de JSON (*JavaScript Object Notation*, un formato de texto para guardar datos), una auditoría que se puede modificar, un selector de perspectiva que es navegación y no permiso, y un diagnóstico por reglas sin IA conectada. **P1**: calibración con datos reales, atribución de Shapley, análisis de incertidumbre, ingesta en tiempo real, recalcular solo los descendientes afectados, flujos de aprobación y optimización. **P2**: identidad e inicio de sesión único, permisos por entidad con separación de funciones, servidor y base de datos, cifrado y copias de seguridad, separación por cliente, observabilidad central, prevención de fuga de datos, auditoría protegida y agentes conectados. Debajo, la regla: el modelo se exporta y se migra, no se rehace.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-5))

Fíjate en una frase de la especificación sobre la **auditoría**: la local puede ser modificada por quien tenga acceso al navegador y **no se considera un control de cumplimiento real**. La auditoría inmutable, los permisos por entidad, la **separación de funciones** (que quien propone un cambio no sea quien lo aprueba) y el **servidor** son lo que convierte un prototipo en un sistema. Para ese paso, el modelo ya viene preparado: es **exportable** a JSON, está pensado para migrar a una base relacional como PostgreSQL, la capa de aplicación del capítulo 20 es la futura frontera de un servicio y un grafo en memoria alcanza mientras el volumen lo permita (una base de datos de grafos se evalúa después, con consultas reales). El curso [«Backend y APIs»](https://aaramirez.github.io/backend/) y [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/) cubren lo que viene después.

El paquete de evidencia que exporta `evi-ejemplo` ya anticipa esa disciplina. Pruébalo.

### Práctica (en la terminal): Exporta el paquete de evidencia

Vas a generar el archivo JSON con el que EVI documenta un resultado: versión del esquema, revisión, versión del motor, periodo, entradas, fórmulas, resultados y *hash* (huella digital de los datos: si cambia uno solo, cambia la huella). Necesitas `evi-ejemplo` preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html). Corre los comandos desde la carpeta `evi-ejemplo`; el archivo queda en `salida/`.

```
# Windows
python -m evi exportar --revision rev-demo-001
python -m evi exportar --revision rev-demo-001 --caso T-FIN-07
python -m evi exportar --revision rev-otra

# macOS y Linux
python3 -m evi exportar --revision rev-demo-001
python3 -m evi exportar --revision rev-demo-001 --caso T-FIN-07
python3 -m evi exportar --revision rev-otra
```

1. Con el primer comando, lee el resumen: 21 entradas, 16 fórmulas y 38 resultados, el hash de las entradas (`70121531a04a`) y el hash del paquete.
2. Abre `salida/evidencia-rev-demo-001.json` con un editor y localiza `schemaVersion`, `revisionId`, `engineVersion`, `label`, `period`, `inputs`, `formulas`, `results`, `benefits` y `hash`.
3. Corre el segundo comando y compara: el hash de las entradas es el mismo (la base no cambió) pero el hash del paquete es otro, porque ahora incluye el escenario T-FIN-07.
4. Corre el tercero, con una revisión que no existe.

**Qué observar:** que el paquete trae todo lo necesario para **repetir el cálculo** (entradas, fórmulas, versión del motor, periodo) y para **detectar un cambio** (el hash); que la etiqueta dice `DATOS SINTÉTICOS (DEMO): no es contabilidad`; que los beneficios van con su total validado (1.070.000) y no con la suma bruta; y que pedir otra revisión da un error de conflicto (`REVISION_CONFLICT`): una evidencia siempre pertenece a una revisión concreta.

## El gemelo digital del desempeño (*Enterprise Performance Digital Twin*): qué falta para que lo sea de verdad

El documento original del árbol termina con una ambición: un **gemelo digital del desempeño empresarial** donde no solo se observe qué pasa en la empresa, sino que se pueda **simular qué ocurriría al modificar cualquiera de sus componentes** y determinar qué acciones generarían más valor.

Un **gemelo digital** (*digital twin*) es un modelo computacional de un objeto, un sistema o un proceso real que sirve de contraparte digital para simular, probar y monitorear. La definición estricta lo distingue de una simulación corriente por **una cosa**: el gemelo usa datos reales de su contraparte para **sincronizarse continuamente** con ella. Un modelo que opera sin esos datos puede llamarse gemelo en un sentido amplio, pero hay quienes exigen la definición estricta y consideran la lectura amplia más de mercadotecnia que de ingeniería. El concepto se usó desde temprano en la industria aeroespacial, para simular naves, y la lectura enlazada abajo cuenta su historia.

*Diagrama: **El gemelo digital del desempeño y lo que falta.** A la izquierda, un ciclo: la **empresa real** (ERP, CRM, nómina, planta, tickets) produce datos que **sincronizan** al **gemelo** (los cinco árboles calibrados); sobre el gemelo se **simula** («¿qué pasa si...?»); se **recomienda** qué acción vale más; una persona **decide y actúa**; y la acción cambia a la empresa real, que produce nuevos datos. A la derecha, ocho filas: lo que ya hay en la v0.1 (un modelo explícito y reconciliado, una simulación determinista y reproducible, beneficios con doble conteo controlado) y lo que falta (sincronización continua, calibración de las relaciones estimadas, causalidad validada, gobierno de producción y acciones que retroalimentan al modelo).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-6))

Por eso la especificación es cuidadosa con las palabras. Su resultado esperado es **«un modelo empresarial explorable y calculable, con base reproducible para un futuro» gemelo digital**, y agrega que **no constituye aún un gemelo digital calibrado de una empresa real**. Lo que EVI v0.1 tiene (un modelo explícito, una simulación determinista, un registro de beneficios con doble conteo controlado) es la parte más difícil de reemplazar después. Lo que falta, honestamente:

- **Datos vivos.** Sin conexión continua a los sistemas de origen, el modelo es una fotografía. Es trabajo de ingeniería de datos, con calidad y linaje.
- **Calibración.** Las relaciones **estimadas** (ESTIMATED_DRIVER) deben salir de datos reales con métodos estadísticos y validarse. Una elasticidad inventada produce simulaciones convincentes y falsas.
- **Causalidad.** Que dos indicadores se muevan juntos no significa que uno cause el otro; el gemelo debe distinguirlas, y Shapley no es una prueba de causalidad.
- **Gobierno y permisos de producción**, tal como vimos.
- **Retroalimentación.** Que lo ejecutado (las iniciativas, las acciones de agentes) vuelva al modelo con evidencia y lo corrija.

La conclusión práctica es una paciencia con método: el gemelo digital **no se instala; se calibra con la empresa real, se gobierna como un sistema contable y crece rama por rama**. Empieza por la rama que ya cuadra al centavo: la que dice cuánto vale bajar un 10 % el costo de las harinas.

> **Un caso real.** **Un caso ilustrativo (inventado):** una empresa de consumo masivo quiso «tener un gemelo digital» y compró una plataforma de modelado con un grafo muy bonito de todas sus áreas. A los seis meses, el grafo tenía miles de nodos, pero los números de las ramas no reconciliaban con la contabilidad, no había dueños por indicador y nadie sabía quién había cambiado una relación el mes anterior. Rehicieron el trabajo por el otro lado: eligieron la rama de costo de materiales, la reconciliaron con el ERP, asignaron dueños y reglas de atribución y solo entonces agregaron la siguiente. El grafo creció mucho más despacio, pero cada rama nueva nacía con dueño, fuente y reconciliación, y la dirección empezó a usarlo en las reuniones de presupuesto.

> **En la práctica.** Las plataformas de planeación y de gestión del desempeño del mercado (SAP Analytics Cloud, Anaplan, Oracle y otras) ofrecen árboles de inductores para simular y planificar, y los productos de inteligencia de negocios (Power BI) ofrecen modelos semánticos y paneles. El [capítulo 16](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html) las compara. Lo que ninguna trae lista es lo que este curso insiste en llamar la parte difícil: el **gobierno del modelo** (quién aprueba una fórmula), la **clave económica** contra el doble conteo y la **calibración con datos propios**. Una herramienta nueva, o una propia como EVI, no elimina ese trabajo: lo hace visible.

La idea clave: **Un gemelo digital no se instala: se calibra con la empresa real, se gobierna como un sistema contable y crece rama por rama.**

### Pruébate

- **¿Por qué el costo de material es «un solo nodo» aunque aparezca en cinco árboles?**
  Respuesta: Porque un KPI tiene un identificador canónico y su valor no se duplica por vista; cada árbol es una proyección del mismo grafo. Así se puede ir del EBITDA a la actividad y volver sin discrepancias.
- **Una relación `OWNED_BY` entre un KPI y un área, ¿entra en el cálculo del EBITDA?**
  Respuesta: No. Solo las relaciones de fórmula (`FORMULA_INPUT`) participan en el cálculo; las descriptivas dicen quién es dueño, qué proceso mide o qué mejora qué.
- **En Fibra Ejemplo, con 100.000 clientes y un churn mensual de 1,5 %, ¿cuántas altas hacen falta al mes para mantener la base?**
  Respuesta: 1.500, porque se van el 1,5 % de 100.000.
- **¿Qué diferencia hay entre tratar el cumplimiento como un indicador con peso del 2 % y como una restricción?**
  Respuesta: Con peso, se puede «comprar» ventas rompiendo la norma y el score sube; con una restricción dura, el escenario que la viola se rechaza.
- **`RC.03` (disponibilidad mínima de 99 %) no se puede medir con los datos actuales. ¿La aprueba el sistema?**
  Respuesta: No: la marca como `desconocida`; un riesgo que no se puede evaluar no se da por aprobado.
- **¿Por qué EVI v0.1 no es todavía un gemelo digital?**
  Respuesta: Porque no se sincroniza con datos reales de la empresa, sus relaciones estimadas no están calibradas ni validadas causalmente, y no tiene gobierno de producción; es la base para llegar a serlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula una **pérdida crediticia esperada** con probabilidad de incumplimiento, pérdida dado el incumplimiento y exposición, con un préstamo de ejemplo?
   Pista: busca «expected credit loss probability of default example».
2. ¿Cómo se calcula el **margen neto de intereses** (*net interest margin*) con cifras de ejemplo: intereses cobrados, intereses pagados y activos que generan intereses?
   Pista: busca «net interest margin formula example».
3. ¿Qué controles se aplican a una **cuenta de servicio** (la identidad de un programa, no de una persona) y quién debe revisarla?
   Pista: busca «service account security best practices».
4. ¿En qué se diferencia una **simulación de eventos discretos** de un gemelo digital sincronizado con datos?
   Pista: busca «discrete event simulation vs digital twin».
5. ¿Qué es el **linaje de datos** (*data lineage*) y por qué hace falta para confiar en un indicador?
   Pista: busca «data lineage explained».

### Para saber más

- [Gemelo digital: definición e historia (inglés)](https://en.wikipedia.org/wiki/Digital_twin) · lectura
- [Grieves y Vickers: gemelo digital y sistemas complejos, Springer 2017 (inglés)](https://doi.org/10.1007/978-3-319-38756-7_4) · referencia
- [Margen financiero neto: definición (inglés)](https://en.wikipedia.org/wiki/Net_interest_margin) · lectura
- [ARPU: ingreso promedio por usuario (inglés)](https://en.wikipedia.org/wiki/Average_revenue_per_user) · lectura
- [«Cómo funciona un telco», curso de la biblioteca](https://aaramirez.github.io/telco/) · curso
- [«BSS»: facturación, planes y clientes de un operador](https://aaramirez.github.io/bss/) · curso
