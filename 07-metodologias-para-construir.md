---
titulo: "Metodologías para construir el árbol: de arriba abajo, de abajo arriba y en talleres"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 07 de 23"
url: https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Metodologías para construir el árbol: de arriba abajo, de abajo arriba y en talleres

*Valeria Saavedra ya sabe qué quiere: un árbol de valor para Alimentos Ejemplo. Lo que no sabe es por dónde empezar. Este capítulo muestra los caminos para levantarlo en una empresa real (de arriba abajo, de abajo arriba o híbrido), el catálogo de indicadores con su ficha técnica, el diccionario que evita que dos áreas llamen igual a cosas distintas y los errores que arruinan un árbol, empezando por la ley de Goodhart.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html.

Hasta aquí el curso mostró árboles terminados. Construir uno en una empresa es otro oficio: hay que decidir por dónde empezar, quién participa, qué se anota de cada indicador y cómo se evita que la medición misma estropee lo medido. En **Alimentos Ejemplo**, **Valeria Saavedra** tiene 200 **KPI** (*key performance indicators*, indicadores clave de desempeño) repartidos en 20 áreas y quiere un árbol que llegue al **EBITDA** (utilidad antes de intereses, impuestos, depreciación y amortización) de 20,0 millones. El camino que elija decide si en seis meses tiene un modelo que usan las áreas o una lámina bonita que nadie abre.

> **Imagínalo así.** Construir un árbol de valor se parece a levantar el plano de una casa que ya está habitada. Puedes **medir desde el techo** hacia abajo (el plano general, y luego cada cuarto), o **desde las habitaciones** hacia arriba (lo que cada habitante ya tiene y sabe), o las dos cosas a la vez. Pero al final los vecinos tienen que reconocer su cuarto en el plano: si el plano no se discute con ellos, nadie lo usa.

## De arriba abajo: partir del estado de resultados y bajar hasta la operación

El camino **de arriba abajo** (*top-down*) empieza por el **estado de resultados**: EBITDA = ingresos − **COGS** (*cost of goods sold*, costo de ventas) − **OPEX** (*operating expenses*, gastos operativos), con 20,0 M = 100,0 M − 60,0 M − 20,0 M. Cada rama se divide con fórmulas que cierran (ingresos = unidades × precio; unidades = clientes × frecuencia × unidades por pedido) hasta llegar a los **inductores** (*drivers*), los números que un equipo puede mover. Los capítulos [2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html) y [3](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html) son este camino.

Sus ventajas: es **rápido** (en pocos días hay un tronco), es **coherente con finanzas** (las cuentas son las que son) y garantiza que todo cierra. Su riesgo: nace en finanzas y puede **ignorar lo que la operación ya mide**. Un tronco perfecto cuyos inductores nadie reconoce se convierte en un ejercicio de escritorio.

## De abajo arriba: partir de los procesos y los indicadores que ya existen

El camino **de abajo arriba** (*bottom-up*) parte de lo que la empresa ya tiene: los procesos y sus KPI. En Alimentos Ejemplo, los 200 KPI funcionales (80 estratégicos y 120 diagnósticos) y los 60 procesos del catálogo. Se sube desde cada indicador hasta preguntar: «¿qué cuenta mueve?». Aprovecha el trabajo hecho y cada dueño reconoce sus números desde el primer día.

Su riesgo es el **bosque**: 200 indicadores sin conexión a una cuenta, donde casi todo parece importante. Cuando preguntas «¿cuánto vale mejorar este?», la respuesta es «no cuantificado», y eso, como se vio en el capítulo [6](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html), le pasa a más de uno aun en un buen árbol.

*Diagrama: **Tres caminos para levantar un árbol.** De arriba abajo: parte del estado de resultados (EBITDA = ingresos − COGS − OPEX) y baja hasta los inductores; es rápido y coherente con finanzas, pero puede ignorar lo que la operación ya mide. De abajo arriba: parte de los 200 KPI y los procesos que ya existen y sube hasta una cuenta; aprovecha lo que hay, pero tiende a un bosque sin conexión con las cuentas. Híbrido: tronco financiero de arriba abajo y ramas de los dueños de abajo arriba, con talleres para encontrarse.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-1))

## El camino híbrido y los talleres con los dueños de cada área

Lo que recomienda este curso es el camino **híbrido**: finanzas construye el **tronco** de arriba abajo (EBITDA y sus ramas principales) y cada área aporta su **rama** de abajo arriba, con los indicadores que sus dueños realmente usan. Los dos extremos se encuentran en los **talleres**: sesiones de trabajo de una o dos horas con el dueño de cada área, en las que se contesta, en este orden:

1. ¿Cuáles son los **cuatro indicadores** que mejor cuentan cómo va su área? (El catálogo de ejemplo exige cuatro estratégicos y seis diagnósticos por área.)
2. ¿Qué **proceso** produce cada uno y quién es su **dueño**?
3. ¿Con qué **cuenta** o inductor del tronco se conecta cada uno: por fórmula, por relación estimada o solo por descripción?
4. ¿Qué **cuesta** y cuánto tarda conseguir el dato?

Los talleres cumplen dos funciones que ningún software cumple. La primera es técnica: salen las fichas. La segunda es **política**: el dueño que participó defiende su rama, y el que la recibió ya hecha, no. Un árbol se construye **con** los dueños de cada rama, no **para** ellos.

*Diagrama: **El ciclo de construcción con talleres.** Seis pasos: (1) alcance y tronco financiero con finanzas, (2) taller con cada área para elegir sus cuatro indicadores estratégicos, (3) fichas técnicas con dueño y fórmula, (4) validación del catálogo, que rechaza lo incompleto, (5) calibración de pesos y relaciones con datos y (6) publicar y mantener con revisión periódica. Del paso 6 se vuelve al 2: cambia la estrategia, cambia una rama.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-2))

## La ficha técnica de un indicador

Un indicador que solo tiene nombre no sirve: «rotación» puede significar mensual o anual, de toda la empresa o solo de planta, con o sin practicantes. La **ficha técnica** (*metric card*) es el contrato de cada indicador. En el catálogo de ejemplo, la ficha incluye: **identificador** (único y estable), **nombre**, **fórmula**, **unidad**, **dueño** (un rol, no una persona), **fuente** (de dónde sale el dato), **periodicidad** (con qué frecuencia se mide), **agregación** (cómo se resume en el tiempo: suma, promedio, último valor), **dirección** (maximizar o minimizar) y **umbrales** (cuánto se considera malo, *bad*, y cuánto la meta, *target*).

La ficha del **WAPE** (*Weighted Absolute Percentage Error*, error porcentual absoluto ponderado) de demanda es un ejemplo. Su fórmula es Σ|real − pronóstico| ÷ Σ real: si la suma de los errores absolutos es 31 y la venta real total es 100, el WAPE es 31 %. Es del área de demanda, su dueño es el rol `ROL.DEMAND`, se mide cada mes, se promedia, **menos es mejor** y los umbrales son: malo 0,40, meta 0,20 y línea base 0,31.

*Diagrama: **Ficha técnica de `KPI.DEMAND.WAPE`.** Identificador, nombre (WAPE, error porcentual absoluto ponderado), fórmula Σ|real − pronóstico| ÷ Σ real, unidad (razón), dueño (`ROL.DEMAND`), fuente (`SRC.SEED`, datos sintéticos del ejemplo), frecuencia mensual, agregación promedio, dirección minimizar, umbrales (malo 0,40, meta 0,20, base 0,31) y proceso (`PROC.DEMAND.REPLENISHMENT`). Una nota: sin dueño, unidad o dirección, el catálogo la rechaza.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-3))

> **Laboratorio interactivo: Ficha técnica en vivo**
>
> Completa la ficha del WAPE campo por campo y el validador marca qué falta para que entre al catálogo. También puedes llenarla con un ejemplo completo o vaciarla para ver cada rechazo.
>
> Reglas del validador del catálogo de ejemplo: dueño, unidad y dirección obligatorios; el identificador no puede repetirse (ya existen, por ejemplo, `KPI.DEMAND.WAPE` y `KPI.SALES.VOLUME`); y en un estratégico, *bad* y *target* deben ser distintos y apuntar en el sentido de la dirección.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-lab-1

El catálogo de Alimentos Ejemplo **rechaza** un indicador propuesto si no tiene dueño, unidad o dirección, o si su identificador ya existe. Es la práctica del capítulo, y el validador lo hace de verdad.

### Práctica (en la terminal): Validar el catálogo y mirar una ficha

Desde la carpeta `evi-ejemplo` (el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) explica cómo obtenerla), corre el validador y después imprime la ficha del WAPE con el programa nuevo del capítulo:

```
# Windows
python -m evi catalogo --validar
python -m cap07.ver_ficha KPI.DEMAND.WAPE

# macOS y Linux
python3 -m evi catalogo --validar
python3 -m cap07.ver_ficha KPI.DEMAND.WAPE
```

1. Lee la primera parte de la salida: 20 áreas, 200 KPI funcionales únicos (80 estratégicos y 120 diagnósticos) y 60 procesos, validación del catálogo: OK.
2. Lee la segunda: cinco KPI propuestos y cinco **rechazados**. Anota el motivo de cada uno.
3. Corre el segundo comando y compara la ficha impresa con la del diagrama. La fórmula del diagrama es **explicativa**: la ficha impresa no la trae, y en cambio agrega el tipo (observado o de entrada), si el indicador es estratégico y su peso en puntos base.
4. Prueba un identificador que no existe (por ejemplo `KPI.DEMAND.NO_EXISTE`) y lee el mensaje.

**Qué observar:** el validador rechaza `KPI.SALES.CHURN_RISK_INDEX` (sin dueño), `KPI.MARKETING.SOCIAL_ENGAGEMENT` (sin unidad), `KPI.PRICING.PRICE_PERCEPTION` (sin dirección), `KPI.OPS.GENERAL_EFFICIENCY` (sin dueño y sin unidad) y `KPI.SALES.VOLUME` (identificador duplicado). Ninguno de los cinco es un mal indicador por su nombre; es que **a ninguno se le puede pedir cuentas**: sin dueño nadie responde, sin unidad no se puede comparar, sin dirección no se sabe si subir es bueno.

## El diccionario de indicadores: nombres calificados

Cuando la empresa crece, dos áreas usan la misma palabra para cosas distintas. «Productividad» es **unidades por hora** en la planta y **dólares por empleado** en recursos humanos. Si ambas aparecen como «Productividad» en un reporte, alguien suma o compara lo que no se puede. El **diccionario de indicadores** da a cada uno un **nombre calificado**: `KPI.ÁREA.NOMBRE`, con una sola definición por identificador. El catálogo de ejemplo usa `KPI.HR.FTE_PRODUCTIVITY` (dólares por empleado equivalente de tiempo completo, FTE) y, para planta, `KPI.PRODUCTION.UNITS_PER_HOUR` («Unidades por hora», `unit/hour`).

El diccionario es también la **traducción entre marcos**: el KPI del cuadro de mando, el resultado clave del OKR (*Objectives and Key Results*) y la línea del presupuesto (capítulo [5](https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html)) apuntan al mismo identificador.

*Diagrama: **El diccionario de nombres calificados.** Producción dice «productividad» y quiere decir unidades por hora; RR.HH. dice «productividad» y quiere decir dólares por empleado equivalente. Cada una se convierte en un nombre calificado: `KPI.PRODUCTION.UNITS_PER_HOUR` (`unit/hour`) y `KPI.HR.FTE_PRODUCTIVITY` (`USD/FTE`), los dos del catálogo. Regla: ÁREA.NOMBRE con una definición por identificador.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-4))

## La ley de Goodhart y las métricas de vanidad

Una vez que un indicador es una meta con premio, la gente se adapta a él. El economista británico **Charles Goodhart** escribió en 1975, sobre política monetaria, que las regularidades estadísticas tienden a fallar cuando se presionan para controlar. La frase popular, «cuando una medida se convierte en objetivo, deja de ser una buena medida», la formuló la antropóloga **Marilyn Strathern** en 1997, y el nombre «ley de Goodhart» se difundió en los años noventa. Más allá de quién la dijo primero, el hecho es sencillo: **un indicador usado para controlar deja de medir lo que medía**.

Las **métricas de vanidad** (*vanity metrics*) son la versión barata: cifras que suben fácil y se muestran bien (seguidores, descargas, visitas) pero no se conectan con el estado de resultados. Un buen antídoto es el propio árbol: si un indicador no llega a una cuenta ni a un inductor, hay que preguntar para qué sirve.

Un ejemplo con un **call center** (modelo ilustrativo de este capítulo, no datos de una empresa; el curso de [call center](https://aaramirez.github.io/call-center/) estudia estas medidas a fondo). Se premia al equipo por reducir el **tiempo medio de atención** (AHT, *average handling time*): de 10,0 minutos a 6,5, un 35 % menos. La **resolución en el primer contacto** (FCR, *first contact resolution*) cae de 80 % a 50 %, porque los agentes cortan llamadas, y el cliente vuelve a llamar. El costo por caso **resuelto** sube de US$7,50 a US$7,80. La medida premiada mejoró y el resultado empeoró.

*Diagrama: **Goodhart en un call center (modelo ilustrativo).** Sin premio por tiempo: tiempo medio de 10,0 minutos, resolución en el primer contacto 80 % y costo por caso resuelto US$7,50. Con premio total por tiempo: 6,5 minutos, 50 % y US$7,80. La medida premiada mejora 35 %; la resolución cae 30 pp y el costo por caso sube.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-5))

> **Laboratorio interactivo: Goodhart en acción**
>
> Premia al call center por tiempo de atención y mira qué pasa con la resolución en el primer contacto, el costo por caso y la retención de clientes. Después agrega una segunda medida al premio y compara.
>
> Modelo ilustrativo de este capítulo, no datos de una empresa: sin premio, el tiempo es 10,0 minutos, la resolución 80 %, la retención 88 % y cada minuto cuesta US$0,60. Los efectos son supuestos, hechos para ver el mecanismo.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-lab-2

La defensa no es dejar de medir, sino **medir en pares**: el indicador de eficiencia (tiempo) junto con el de resultado (resolución). El árbol ayuda porque obliga a ligar cada indicador con la cuenta que debería mover.

## El primer árbol en una hoja de cálculo, y el momento en que la hoja deja de alcanzar

El primer árbol casi siempre vive en una **hoja de cálculo**, y está bien: es la forma más barata de aprender. Una hoja sirve mientras el árbol es pequeño, hay un solo autor y pocos escenarios. Deja de alcanzar cuando aparecen cinco señales: **varias versiones** circulando, **más de un autor** editando a la vez, **fórmulas que nadie se atreve a tocar**, necesidad de **historial y aprobaciones** y escenarios que hay que **comparar** muchos a la vez. Entonces conviene una plataforma que dé versión única, permisos, validación del catálogo y cálculo reproducible. En el curso, esa plataforma de referencia es **EVI**, cuya especificación estudiamos en la cuarta parte (capítulo [17](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html)); el [curso de finanzas](https://aaramirez.github.io/finanzas/temario.html) (en preparación) trata los modelos financieros.

*Diagrama: **Cuándo deja de alcanzar la hoja.** La hoja sirve con un árbol pequeño, un autor y pocos escenarios. Las cinco señales de cambio: varias versiones circulando, más de un autor editando, fórmulas que nadie se atreve a tocar, historial y aprobaciones, y muchos escenarios por comparar. Una plataforma agrega versión única, permisos, validación del catálogo, trazabilidad y cálculo reproducible. Regla: empieza en la hoja y cambia cuando las señales aparezcan, no antes.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-6))

> **En la práctica.** Lo que una hoja de cálculo no puede hacer bien es **rechazar** un indicador incompleto: cualquiera puede escribir una fila sin dueño. Por eso las plataformas de planificación y de gestión del desempeño del mercado (SAP Analytics Cloud, Anaplan y otras) incluyen validaciones y flujos de aprobación; y por eso, en el catálogo de ejemplo, el validador es una parte del contrato. Son ejemplos del mercado, no una recomendación.

La idea clave: **Un árbol se construye con los dueños de cada rama, no para ellos: el catálogo con fichas técnicas es el contrato entre las áreas y finanzas.**

### Pruébate

- **¿Cuál es el riesgo del camino de arriba abajo y cuál el del camino de abajo arriba?**
  Respuesta: De arriba abajo: ignorar los indicadores que la operación ya usa. De abajo arriba: un bosque de indicadores sin conexión con las cuentas.
- **¿Qué campos de la ficha técnica hacen que el validador rechace un indicador propuesto?**
  Respuesta: Falta de dueño (responsable), de unidad o de dirección, y un identificador repetido.
- **¿Por qué «productividad de planta» y «productividad administrativa» necesitan nombres calificados?**
  Respuesta: Porque miden cosas distintas (unidades por hora y dólares por empleado) y sumarlas o compararlas sin calificar produce reportes confusos.
- **Un call center baja su tiempo medio de atención de 10,0 a 6,5 minutos y su resolución cae de 80 % a 50 %. ¿Qué ley describe esto?**
  Respuesta: La ley de Goodhart: el indicador se convirtió en meta y dejó de medir lo que medía; el costo por caso resuelto subió de US$7,50 a US$7,80.
- **¿Cuál de estas es señal de que la hoja de cálculo dejó de alcanzar: tres personas editan a la vez, un solo autor, un árbol de 20 nodos?**
  Respuesta: Que tres personas editen a la vez. Un autor y 20 nodos son casos donde la hoja aún sirve.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un indicador **adelantado** (*leading*) frente a uno **rezagado** (*lagging*), y cuál conviene vigilar en cada nivel del árbol?
   Pista: busca «leading vs lagging indicators».
2. ¿Qué es el **gobierno de datos** (*data governance*) y quién debería ser el dueño de un indicador compartido por dos áreas?
   Pista: busca «data governance owner steward».
3. ¿Qué es la **ley de Campbell** y en qué se parece a la de Goodhart?
   Pista: busca «Campbell's law».
4. ¿Qué es un **comité de cambios** de un modelo (*model change board*) y por qué ayuda cuando muchos autores editan un árbol?
   Pista: busca «model governance change control».

### Para saber más

- [Wikipedia: ley de Goodhart (inglés)](https://en.wikipedia.org/wiki/Goodhart%27s_law) · referencia
- [Wikipedia: indicador clave de desempeño (inglés)](https://en.wikipedia.org/wiki/Key_performance_indicator) · referencia
- [IBM: qué es la gestión del desempeño empresarial (inglés)](https://www.ibm.com/think/topics/enterprise-performance-management) · referencia
- [Microsoft Learn: el visual de árbol de descomposición de Power BI (inglés)](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree) · referencia
- [Amplitude: cómo elegir una buena métrica estrella (inglés)](https://amplitude.com/blog/good-bad-north-star-metric) · lectura
