---
titulo: "Procesos y costos: APQC, la cadena de valor y el costeo ABC"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 06 de 23"
url: https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Procesos y costos: APQC, la cadena de valor y el costeo ABC

*Sebastián Prieto tiene un indicador (el costo unitario de material) y Valeria Saavedra una línea del estado de resultados (el costo de ventas). Entre los dos hay un proceso, el que negocia y compra, y un costo, el de hacerlo. Este capítulo baja del indicador al proceso que lo produce y al costo que consume, con los catálogos y los métodos que usan las empresas: la cadena de valor de Porter, el catálogo de procesos de APQC, el costeo basado en actividades y la minería de procesos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html.

**Alimentos Ejemplo** reporta 20,0 millones de EBITDA (utilidad antes de intereses, impuestos, depreciación y amortización). Cuando **Valeria Saavedra** pregunta «¿de dónde sale el costo de ventas?», el árbol contesta con inductores: unidades, costo de material, costo variable de producción. Pero cuando **Sebastián Prieto** pregunta «¿quién tiene que hacer qué para bajar el costo de material?», el árbol necesita otra pieza: el **proceso**. Un indicador no mejora solo: lo mejora un proceso (negociar, comprar, programar la planta), y cada proceso consume gente, máquinas y tiempo, que son costos. Este capítulo une las tres piezas: indicador, proceso y costo.

> **Imagínalo así.** Piensa en una receta de cocina. El **indicador** es el sabor del plato; el **proceso** es la receta con sus pasos; el **costo** es lo que gastan los ingredientes, el gas y las horas de cocinero. Si quieres mejorar el sabor, no regañas al plato: revisas un paso de la receta. Y si quieres saber cuánto cuesta cada plato, no reparte el gasto del restaurante en partes iguales: miras cuánto tiempo de cocina y cuántos ingredientes usó cada uno.

## La cadena de valor de Porter: actividades primarias y de apoyo

**Michael Porter**, de la Escuela de Negocios de Harvard, propuso la **cadena de valor** (*value chain*) en su libro *Competitive Advantage* (1985). La idea: una empresa no es una caja negra, sino una secuencia de **actividades** en las que se crea (o se pierde) valor, y la diferencia entre lo que el cliente paga y lo que cuestan las actividades es el **margen**. Porter distingue cinco actividades **primarias**, las que llevan el producto al cliente: logística de entrada, operaciones, logística de salida, marketing y ventas, y servicio. Y cuatro de **apoyo**, que las sostienen a todas: aprovisionamiento (compras), desarrollo de tecnología, gestión de recursos humanos e infraestructura de la empresa.

Para **Alimentos Ejemplo**, la cadena sirve de índice: cada una de las 20 áreas del catálogo cae en una de las nueve actividades. Compras es de apoyo y alimenta a las primarias; producción es «operaciones»; el almacén y el transporte son «logística de salida». Cuando decimos que el costo de material vale US$2.700.000 de EBITDA, la cadena nos recuerda **en qué actividad** se genera esa palanca.

*Diagrama: **La cadena de valor de Porter aplicada a Alimentos Ejemplo.** Arriba, las cuatro actividades de apoyo (compras, tecnología, recursos humanos e infraestructura); abajo, las cinco primarias (logística de entrada, operaciones, logística de salida, marketing y ventas, y servicio); a la derecha, el margen, que en la empresa es el EBITDA de 20,0 millones (20 % de los ingresos). Compras aparece resaltada porque es el ejemplo que sigue el capítulo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-1))

## El APQC PCF: un catálogo común de procesos

Un catálogo de procesos propio puede quedar muy bien o muy mal, pero siempre queda aislado: no se puede comparar con el de otra empresa. El **APQC PCF** (*Process Classification Framework*, marco de clasificación de procesos) es un catálogo **abierto y común** que mantiene APQC, una organización sin fines de lucro dedicada a la productividad y las prácticas de gestión, fundada en 1977. Según su documento introductorio, es una **taxonomía** (una lista ordenada), no un mapa de procesos: no dice cómo fluye el trabajo, solo cómo se llama cada pieza.

El marco organiza los procesos en cinco **niveles** de detalle: categoría, grupo de procesos, proceso, actividad y tarea. Cada elemento lleva un número jerárquico (por ejemplo, 4.2.2) y un identificador único. En la versión 6.0 de 2012 del marco «entre industrias» hay 12 categorías; en una de ellas, la 4.0 «Entregar productos y servicios», aparece el grupo 4.2 «Comprar materiales y servicios» y, dentro de él, el 4.2.2 «Seleccionar proveedores y desarrollar y mantener contratos». La categoría 6.0 es «Desarrollar y gestionar el capital humano». La introducción de 2018 habla de 13 categorías: la numeración **cambia entre versiones**, y por eso lo estable es el identificador del elemento.

*Diagrama: **Los cinco niveles del PCF y cómo se modela Alimentos Ejemplo.** A la izquierda, los niveles con un ejemplo de compras: categoría 4.0, grupo 4.2, proceso 4.2.2, actividad y tarea. A la derecha, la equivalencia: las 20 áreas de la empresa equivalen a categorías y grupos; los 60 procesos del catálogo son tres por área; las actividades y las tareas quedan fuera del catálogo, las ve el equipo. Una nota advierte que la numeración cambia entre versiones.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-2))

### Práctica (en el navegador): Dónde caen la compra de materiales y la rotación de personal en el PCF

Vas a buscar en el documento público de APQC dos procesos de Alimentos Ejemplo: la compra de materiales y la gestión de la rotación de personal.

1. Abre la [introducción al PCF (PDF de APQC, en inglés)](https://www.apqc.org/sites/default/files/files/PCF%20Collateral/Intro%20to%20PCF%20-%20FINAL.pdf) y lee cómo se explican los niveles y los números.
2. Abre la [versión 6.0 entre industrias (PDF, copia de un repositorio universitario)](https://dspace.uevora.pt/rdpc/bitstream/10174/20829/1/APQC_K03785_PCF_Cross_Industry_v6_July2012.pdf) y busca «Procure materials and services» (compra de materiales) en la categoría 4.0, y «Reward and retain employees» (retener a los empleados) en la 6.0.
3. Anota en qué nivel cae cada uno (categoría, grupo, proceso) y cuál es su número.
4. Compara con los nombres de los procesos de Alimentos Ejemplo (por ejemplo, `PROC.PROCUREMENT.NEGOTIATION` y `PROC.HR.DEVELOPMENT`, el proceso del catálogo cuyo KPI (*key performance indicator*, indicador clave de desempeño) es la rotación, `KPI.HR.TURNOVER`).

**Qué observar:** la compra de materiales es un **grupo de procesos** (nivel 2) con varios procesos debajo; la rotación de personal aparece en la parte de retención de empleados, dentro del capital humano. Fíjate en que el catálogo de Alimentos Ejemplo la asigna a `PROC.HR.DEVELOPMENT` («Desarrollo»), mientras que el PCF la ubica bajo «retener»: **el nombre del proceso del catálogo no coincide con el del PCF**, y eso es parte de la lección, porque lo que une a los dos es el identificador y no el nombre. Los 60 procesos de Alimentos Ejemplo son más gruesos que el PCF (nivel 3 aproximado) y tienen un solo KPI cada uno. Si abres una versión más nueva, los números serán distintos: es normal.

## Macroproceso, proceso y actividad: los 60 procesos de Alimentos Ejemplo

El catálogo del curso no copia el PCF completo, que tiene cientos de elementos. Tiene **20 áreas** y **tres procesos por área**, es decir, **60 procesos**. Cada proceso tiene un **dueño** (un rol, no una persona), un KPI principal y un área. Compras, por ejemplo, tiene tres:

| Proceso | KPI principal | ¿El árbol lo valora? |
|---|---|---|
| `PROC.PROCUREMENT.SOURCING` (abastecimiento) | Ahorro realizado de compras | No cuantificado: es un indicador observado |
| `PROC.PROCUREMENT.NEGOTIATION` (negociación) | Costo unitario de material | Sí: 13,50 a 12,15 USD = +US$2.700.000 |
| `PROC.PROCUREMENT.PURCHASING` (compra) | Entrega del proveedor a tiempo | No cuantificado: es un indicador observado |

La jerarquía de tres niveles que usamos es **macroproceso** (el área, como Compras), **proceso** (los tres de arriba) y **actividad** (lo que hace el equipo: pedir cotizaciones, comparar, firmar). El árbol llega hasta el proceso; las actividades las ve el equipo y, si hace falta costearlas, entra el método de la siguiente sección.

## ABC y su versión por tiempo (TDABC)

El **costeo basado en actividades** (*Activity-Based Costing*, ABC) lo propusieron **Robin Cooper** y **Robert Kaplan** en el artículo «Measure Costs Right: Make the Right Decisions» (*Harvard Business Review*, septiembre-octubre de 1988). El problema que atacaba: la contabilidad tradicional reparte los **costos indirectos** (los que no se pueden asignar a un producto directamente, como los de la planta) en proporción al volumen, y eso hace que los productos pequeños y complejos parezcan más rentables de lo que son.

El método tiene tres pasos: (1) agrupar los costos indirectos en **actividades** (cambios de línea, horas de máquina, preparación de pedidos en bodega o *picking*, inspección); (2) calcular una **tasa** por unidad de consumo de cada actividad (costo de la actividad ÷ cantidad total que se consume); (3) cargar a cada producto lo que **consume**.

Con **Alimentos Ejemplo**, los cuatro productos son los de la tabla (supuestos solo de este capítulo, armados para que las sumas coincidan con el modelo de referencia): Galletas, Pastas, Salsas y Bebidas en polvo. El costo fijo del modelo es 9,0 millones (producción fija 6,0 más logística fija 3,0). **Por volumen**, cada producto carga con su parte de las unidades: Galletas y Pastas 3,15 M cada una, Salsas 1,80 M y Bebidas 0,90 M. **Por actividad**, el costo se reparte por cambios de línea, horas de máquina, líneas de preparación de pedidos (*picking*) y lotes inspeccionados, y Bebidas en polvo (que vende pocas unidades pero exige 300 de los 600 cambios de línea y 80.000 de las 180.000 líneas de preparación de pedidos) carga con 2,85 M.

| Producto | Unidades | Contribución | Margen por volumen | Margen por ABC |
|---|---|---|---|---|
| Galletas | 700.000 | US$20.650.000 | US$17.500.000 | US$18.400.000 |
| Pastas | 700.000 | US$13.650.000 | US$10.500.000 | US$11.480.000 |
| Salsas | 400.000 | US$12.100.000 | US$10.300.000 | US$10.370.000 |
| Bebidas en polvo | 200.000 | US$2.600.000 | US$1.700.000 | −US$250.000 |
| **Total** | 2.000.000 | US$49.000.000 | US$40.000.000 | US$40.000.000 |

El total no cambia: **el ABC no crea ni destruye dinero, solo cambia quién carga con él**. Y cambia la conclusión: con el volumen, Bebidas en polvo «gana» 1,7 M; con ABC, pierde 0,25 M.

*Diagrama: **El costo fijo de 9,0 millones, repartido por actividad.** A la izquierda, las cuatro actividades con su costo y su cantidad (cambios de línea 2,4 M y 600 cambios; horas de máquina 3,6 M y 36.000 horas; picking 1,8 M y 180.000 líneas; inspección de lotes 1,2 M y 2.400 lotes). Cada una se reparte entre los cuatro productos según lo que consumen. A la derecha, el costo asignado: Galletas 2,25 M, Pastas 2,17 M, Salsas 1,73 M y Bebidas en polvo 2,85 M, que por volumen serían 0,90 M.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-3))

El ABC tradicional exige **entrevistar** a los equipos para saber cuánto tiempo dedica cada uno a cada actividad, y se vuelve caro de mantener. **Robert Kaplan** y **Steven Anderson** propusieron una versión más simple en «Time-Driven Activity-Based Costing» (*Harvard Business Review*, noviembre de 2004): el **TDABC** (*Time-Driven ABC*, ABC por tiempo). En lugar de preguntar cuánto tiempo toma todo, se calcula la **tasa de capacidad** (costo del recurso ÷ minutos prácticos disponibles) y se escribe una **ecuación de tiempo** para cada actividad, con los factores que la alargan o acortan. Con la preparación de pedidos: 1,8 M ÷ 900.000 minutos = **2,00 USD por minuto**, y la ecuación «4 minutos por línea + 2 minutos si hay unidades sueltas» da 440.000 minutos para Bebidas en polvo, que cuestan 880.000 USD.

*Diagrama: **TDABC con el picking de Alimentos Ejemplo.** Tres pasos: la tasa de capacidad (1,8 M ÷ 900.000 minutos prácticos = 2,00 USD por minuto), la ecuación de tiempo (4 minutos por línea más 2 minutos si hay unidades sueltas) y el costo (minutos × tasa). Ejemplo de Bebidas en polvo: 80.000 líneas × 4 + 60.000 líneas con unidades sueltas × 2 = 440.000 minutos × 2,00 = 880.000 USD.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-4))

> **Laboratorio interactivo: Costeo tradicional contra ABC**
>
> Reparte los 9,0 millones de costo fijo de Alimentos Ejemplo por volumen o por actividad y mira qué producto deja de ser rentable. Mueve los cambios de línea de Bebidas en polvo y ve cómo cambia su margen.
>
> Productos y consumos: supuestos de este capítulo, armados para que la suma cuadre con el modelo de referencia (contribución 49,0 M, costo fijo 9,0 M, margen 40,0 M). Con 300 cambios de Bebidas, el total de cambios es 600; al mover el deslizador, el total cambia con él.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-lab-1

### Práctica (en la terminal): Repartir el costo fijo por volumen, por ABC y por TDABC

El programa `cap06/abc.py` reproduce las tablas de este capítulo con aritmética decimal. Desde la carpeta `evi-ejemplo` (el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) explica cómo obtenerla):

```
# Windows
python -m cap06.abc
python -m cap06.abc 600

# macOS y Linux
python3 -m cap06.abc
python3 -m cap06.abc 600
```

1. Mira la primera tabla: la contribución por producto suma 49.000.000,00.
2. Compara las tres columnas de margen: por volumen, por ABC y por TDABC. La fila de Bebidas en polvo pasa de 1.700.000,00 a −250.000,00 (ABC) y −330.000,00 (TDABC).
3. Corre el segundo comando: 600 cambios de línea para Bebidas. Su margen por ABC baja a −650.000,00, y el de los demás productos sube.

**Qué observar:** el total de 40.000.000,00 no cambia en ninguna columna. Eso es la señal de que el método **reparte** y no inventa. Y mira cuánto se mueve el margen de un producto solo con cambiar un consumo (los cambios de línea): la decisión de «retirar el producto» depende de cómo se reparte.

**Una advertencia:** que Bebidas en polvo tenga margen negativo por ABC no significa que retirarla suba el EBITDA. Su **contribución** es 2,6 M positiva. Si se retira, se pierden esos 2,6 M y los 9,0 M de costo fijo siguen ahí (salvo que de verdad desaparezcan cambios de línea, picking y lotes). El ABC dice dónde **reparar el proceso**: bajar los 300 cambios de línea, por ejemplo con lotes más largos, antes que dónde cerrar.

## Del proceso al KPI y del KPI a la cuenta: el triángulo que conecta operación y finanzas

Con los tres elementos se forma un **triángulo**. El **proceso** (negociar contratos) **produce** un **KPI** (el costo unitario de material). El KPI se conecta con una **cuenta** del estado de resultados por una **fórmula**: materiales = unidades × costo unitario. Y la cuenta, a su vez, es el **costo** que consume el proceso. En el modelo de referencia, bajar el costo de 13,50 a 12,15 USD mueve el costo de ventas de 60,0 M a 57,3 M y el EBITDA de 20,0 M a 22,7 M (+US$2.700.000).

Pero no todos los procesos cierran el triángulo. Los otros dos de Compras (abastecimiento y compra) tienen KPI observados (ahorro realizado, entrega del proveedor) y, en el modelo de referencia, **no tienen fórmula** que los una a una cuenta: el árbol los muestra como **«No cuantificado»**. Es la misma lógica de RR.HH.: la rotación del personal sí tiene fórmula (1.000 empleados × rotación × costo de reemplazo de 10.000 USD): bajar la rotación de 20 % a 15 % vale +US$500.000, mientras la productividad por empleado equivalente de tiempo completo (FTE, *full-time equivalent*) queda sin cifra. **Un proceso sin triángulo cerrado puede ser importante; solo que el árbol aún no sabe cuánto.**

*Diagrama: **El triángulo de Compras.** En la cima, el proceso (negociación, `PROC.PROCUREMENT.NEGOTIATION`); abajo a la izquierda, el KPI (`KPI.PROCUREMENT.MATERIAL_UNIT_COST`, de 13,50 a 12,15 USD); abajo a la derecha, la cuenta (materiales en el costo de ventas, −2,7 M). El proceso produce el KPI, el KPI se une a la cuenta con una fórmula y la cuenta es el costo que consume el proceso. Una nota recuerda que los otros dos procesos de Compras quedan «No cuantificado».* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-5))

> **Laboratorio interactivo: Del proceso a la cuenta**
>
> Elige un proceso de Compras o de RR.HH. y sigue sus KPI hasta la línea del estado de resultados que mueven. Verás cuáles cierran el triángulo, con su valor en dólares, y cuáles quedan «No cuantificado».
>
> Los procesos y KPI vienen del catálogo de ejemplo. El deslizador va de la base (0) a la meta del catálogo (100). Los valores en dólares coinciden con el modelo de referencia (capítulos 2 y 3).
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-lab-2

## Minería de procesos: medir el proceso real con los registros de los sistemas

Hasta aquí el proceso es **el que se diseñó**. La **minería de procesos** (*process mining*) mide **el que ocurre**: toma los registros de los sistemas (el ERP, o *Enterprise Resource Planning*, sistema de planificación de recursos empresariales; compras; atención) y reconstruye el flujo real. Cada fila del registro dice tres cosas: de qué caso se trata (un pedido), qué actividad ocurrió y cuándo. Al unir las filas se obtiene un **mapa** con los caminos reales, cuántos casos siguen cada uno y cuánto tardan. La comunidad académica que lo desarrolló mantiene un portal público (processmining.org) con definiciones y herramientas libres.

En **Alimentos Ejemplo**, el proceso diseñado de compras es una línea recta (solicitar, aprobar, emitir la orden, recibir, facturar, pagar). El registro puede mostrar que una parte de los pedidos se factura antes de recibir la mercancía o que algunos se emiten antes de aprobarse. Cada desvío se mide: tiempo de ciclo, repeticiones, esperas. Es la fuente de un KPI como «tiempo de compra», y de los **datos** que el capítulo [15](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html) estudia en la capa semántica.

*Diagrama: **De los registros al mapa del proceso real.** A la izquierda, un registro de eventos de compras con tres pedidos (cada fila: pedido, actividad, hora), cifras ilustrativas. A la derecha, el mapa que sale de unirlas: crear solicitud, aprobar, emitir orden, recibir mercancía, registrar factura y pagar, con un desvío frecuente (facturar antes de recibir). Una nota dice qué agrega el mapa al diseño: desvíos, esperas y repeticiones que se pueden medir.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-6))

> **En la práctica.** Los registros de eventos se obtienen de los mismos sistemas que ya existen (compras, almacén, atención). Existen herramientas comerciales y de código abierto de minería de procesos; el curso de [sistemas ERP](https://aaramirez.github.io/sistemas-erp/) explica de dónde salen esos datos. Una advertencia: el mapa solo ve lo que el sistema registra; lo que pasa por teléfono o en una hoja de cálculo es invisible.

La idea clave: **Un indicador se mejora en un proceso, y un proceso consume costos: el árbol de valor necesita los tres para ser accionable.**

### Pruébate

- **¿Cuáles son las actividades primarias y de apoyo de Porter?**
  Respuesta: Primarias: logística de entrada, operaciones, logística de salida, marketing y ventas, y servicio. De apoyo: aprovisionamiento, desarrollo de tecnología, gestión de recursos humanos e infraestructura de la empresa.
- **Si el PCF cambia la numeración entre versiones, ¿qué dato usarías para enlazar tu proceso con él?**
  Respuesta: El identificador único del elemento, no el número jerárquico.
- **¿Por qué el ABC no cambia el total de 40.000.000 de margen?**
  Respuesta: Porque solo reparte los mismos 9,0 M de costo fijo de otra manera; no crea ni destruye costo.
- **Bebidas en polvo tiene margen ABC de −250.000 pero contribución de +2.600.000. ¿Retirarla sube el EBITDA?**
  Respuesta: No, mientras los costos fijos asignados sigan existiendo: se perderían los 2,6 M. El ABC señala dónde arreglar el proceso.
- **¿Por qué `PROC.PROCUREMENT.SOURCING` queda «No cuantificado»?**
  Respuesta: Porque su KPI (ahorro realizado) es observado y no tiene fórmula que lo una a una cuenta del modelo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **costeo directo** (*direct costing*) y en qué se distingue del costeo por absorción?
   Pista: busca «variable costing vs absorption costing».
2. ¿Qué es la **teoría de restricciones** (*Theory of Constraints*) y cómo cambia el análisis de qué producto retirar?
   Pista: busca «throughput accounting Goldratt».
3. ¿Qué es un **gemelo digital de la organización** (*digital twin of an organization*) y cómo usa la minería de procesos?
   Pista: busca «digital twin of an organization».
4. ¿Qué formato estándar se usa para intercambiar registros de eventos entre herramientas de minería de procesos?
   Pista: busca «XES event log standard».

### Para saber más

- [Wikipedia: cadena de valor (inglés)](https://en.wikipedia.org/wiki/Value_chain) · referencia
- [Harvard Institute for Strategy and Competitiveness: la cadena de valor de Porter (inglés)](https://www.isc.hbs.edu/strategy/business-strategy/Pages/the-value-chain.aspx) · referencia
- [APQC: introducción al Process Classification Framework, PDF (inglés)](https://www.apqc.org/sites/default/files/files/PCF%20Collateral/Intro%20to%20PCF%20-%20FINAL.pdf) · referencia
- [APQC PCF versión 6.0 entre industrias, PDF de 2012 (inglés)](https://dspace.uevora.pt/rdpc/bitstream/10174/20829/1/APQC_K03785_PCF_Cross_Industry_v6_July2012.pdf) · referencia
- [HBR: «Measure Costs Right: Make the Right Decisions», Cooper y Kaplan, 1988 (inglés)](https://store.hbr.org/product/measure-costs-right-make-the-right-decisions/88503) · artículo
- [HBR: «Time-Driven Activity-Based Costing», Kaplan y Anderson, 2004 (inglés)](https://hbr.org/2004/11/time-driven-activity-based-costing) · artículo
- [Harvard Business School Working Knowledge: añadir el tiempo al ABC (inglés)](https://www.library.hbs.edu/working-knowledge/adding-time-to-activity-based-costing) · lectura
- [Wikipedia: costeo basado en actividades (inglés)](https://en.wikipedia.org/wiki/Activity-based_costing) · referencia
- [Process Mining: portal de la comunidad académica (inglés)](https://www.processmining.org/) · referencia
