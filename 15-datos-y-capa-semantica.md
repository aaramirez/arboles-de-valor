---
titulo: "De dónde salen los números: plataforma de datos y capa semántica"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 15 de 23"
url: https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De dónde salen los números: plataforma de datos y capa semántica

*El árbol de Alimentos Ejemplo no calcula nada que no haya llegado de un sistema, y el día que el tablero de Ventas y el de Finanzas muestran márgenes distintos, Valeria Saavedra descubre que el problema no era el árbol sino que cada gráfico guardaba su propia definición. Este capítulo sigue el camino de un número desde el sistema que lo origina hasta el nodo donde se usa, y explica la capa semántica que evita que cada tablero calcule su propio EBITDA.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html.

Alimentos Ejemplo ya tiene un árbol que va de las unidades vendidas al **EBITDA** (*earnings before interest, taxes, depreciation and amortization*, utilidad antes de intereses, impuestos, depreciación y amortización) de 20,0 millones de dólares. Falta saber de dónde sale cada hoja: el precio neto, los 200.000 clientes activos, el costo de material de 13,50 por unidad, la rotación de 20 %. Este capítulo responde una pregunta: **¿de qué sistema nace cada número del árbol, cómo llega hasta él y quién garantiza que todos lo calculen igual?**

*Este capítulo es sobre arquitectura de datos y no instala nada nuevo; la práctica usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Las cifras son sintéticas y los nombres de tablas, modelos y métricas son inventados.*

> **Imagínalo así.** Piensa en la receta de una salsa que se prepara en cinco sucursales de un restaurante. Si cada cocina anota la receta a su manera, una sucursal le pone una cucharada de azúcar y otra media, y el cliente nunca sabe qué sabor va a recibir. La receta tiene que estar en un solo cuaderno, con un nombre y un dueño, y cada cocina la consulta en lugar de recordarla. La **capa semántica** es ese cuaderno: la definición de cada indicador escrita una vez, que todos los tableros leen.

## Las fuentes: ERP, CRM, HRIS, MES, SCM e ITSM, cada sigla con lo que aporta al árbol

Un número del árbol nace en el sistema donde ocurre el hecho: la factura se emite en un sistema, la baja de un empleado se registra en otro. Estos son los seis que alimentan a Alimentos Ejemplo:

- **ERP** (*enterprise resource planning*, el sistema que lleva la contabilidad, las compras, el inventario y la nómina): aporta el precio neto, el costo de compra y de inventario de los materiales, las unidades facturadas y el **libro mayor** (*general ledger*, el registro de todas las cuentas contables de la empresa). Si quieres ver cómo se construyen sus reportes, el curso [Sistemas ERP](https://aaramirez.github.io/sistemas-erp/index.html) lo explica.
- **CRM** (*customer relationship management*, el sistema de clientes): aporta los clientes activos, los pedidos web y los reclamos. Está en el curso [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/index.html).
- **HRIS** (*human resources information system*, el sistema de personas): aporta las bajas, los empleados cubiertos y el costo de reemplazo.
- **MES** (*manufacturing execution system*, el sistema que sigue las órdenes de producción en planta): aporta el consumo real de materiales (que, valorado con el costo del ERP, da el costo de material por unidad) y el costo variable de producir.
- **SCM** (*supply chain management*, la planificación y ejecución de la cadena de suministro): aporta el pronóstico, el almacén y el transporte, es decir, el **OTIF** (*On Time In Full*, pedidos a tiempo y completos) y los quiebres del [capítulo 14](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html).
- **ITSM** (*IT service management*, la gestión de servicios de tecnología): aporta incidentes y disponibilidad de los sistemas. No alimenta un nodo del modelo de referencia: es un diagnóstico.

*Diagrama: **Cada número nace donde ocurre el hecho.** A la izquierda, los seis sistemas fuente, cada uno con lo que registra. A la derecha, las entradas del árbol y sus identificadores en el proyecto `evi-ejemplo`. Las flechas muestran de qué sistema sale cada entrada: precio, frecuencia y unidades por pedido salen del ERP; los clientes activos salen del CRM y del ERP; la rotación, de HRIS; el costo variable de producción, del MES y del ERP; el costo de material, del ERP y del MES; el OTIF, el **WAPE** (*Weighted Absolute Percentage Error*, el error porcentual ponderado del pronóstico, [capítulo 14](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html)) y los quiebres, de SCM.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-1))

Dos reglas valen más que cualquier herramienta. **Cada entrada tiene una fuente de verdad**: si los clientes activos se pueden contar en el CRM y en el ERP y dan dos cifras, hay que decidir cuál manda y por qué. Y **cada número guarda de dónde vino**: en el modelo de referencia, cada observación lleva su identificador de indicador (`kpiId`), el periodo, el valor, la unidad, el sistema de origen (`sourceId`), un estado de calidad (`qualityStatus`) y la foto a la que pertenece (`snapshotId`). Ese pasaporte es lo que hará posible el linaje, más adelante.

## Integrar: ETL, ELT y el almacén o *lakehouse* (a fondo en «Ingeniería de datos»)

Los sistemas fuente no se consultan directamente desde el árbol: sus bases están hechas para registrar operaciones, no para responder preguntas, y cada una tiene su propio formato. Por eso se **copian** a una plataforma central donde se unifican.

- Para consultar y mostrar esos datos se usa **inteligencia de negocios** (*business intelligence*, BI), y para pedirlos, **SQL** (*structured query language*, el lenguaje de consulta de bases de datos). Un **almacén de datos** (*data warehouse*) es una base preparada para consultas analíticas, con tablas limpias y organizadas por tema ([capítulo 5 de Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html)).
- Un **lago de datos** (*data lake*) guarda los datos tal como llegan, de cualquier forma, y un **lakehouse** combina ambos: el almacenamiento barato del lago con las tablas y los controles del almacén ([capítulo 6](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html)).
- **ETL** (*extract, transform, load*, extraer, transformar y cargar) transforma el dato antes de guardarlo; **ELT** (*extract, load, transform*) lo guarda crudo y lo transforma dentro del almacén. Hoy lo habitual es ELT, porque el cómputo del almacén escala y el dato crudo se conserva para rehacer cualquier cálculo ([capítulo 4](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html)).

- Dentro del almacén los datos se ordenan en zonas. **Raw** (*crudo*) es la copia de la fuente sin cambios. **Staging** (*preparación*) limpia esa copia: nombres, tipos y duplicados. Los **marts** (*data marts*, tablas de negocio) son las tablas ya armadas por tema, como «costo de materiales por mes», que la capa semántica consulta.

*Diagrama: **El camino de un dato hasta el árbol.** Cinco etapas en fila: sistemas fuente, ingesta (copia sin cambios, zona cruda), almacén o lakehouse (limpieza y tablas de negocio), capa semántica (una definición por indicador) y consumidores (el árbol, los tableros de BI, las hojas de cálculo y los agentes). Debajo, la diferencia entre ETL, que transforma fuera antes de cargar, y ELT, que carga crudo y transforma dentro.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-2))

Este curso no enseña a construir esa plataforma, que es otro curso completo. Lo que importa aquí es una consecuencia de diseño: entre el sistema fuente y el árbol hay **capas**, y cada capa es un lugar donde una definición puede cambiar sin que nadie se entere. Por eso lo siguiente es la capa que fija las definiciones.

## La capa semántica y de métricas: una sola definición por indicador, como en dbt MetricFlow, Cube o LookML

Sin capa semántica, la fórmula de cada indicador vive dentro de cada gráfico, en la hoja de cálculo de quien lo armó. Con ella, la fórmula vive en un archivo versionado y los gráficos solo piden la métrica por su nombre. En Alimentos Ejemplo la palabra «margen» tiene al menos cuatro significados con el mismo punto de partida: el margen de **contribución** (ingresos menos costo variable, 49,0 millones, 49,0 %), el margen **bruto** (ingresos menos **COGS**, *cost of goods sold*, el costo de lo vendido, 40,0 millones, 40,0 %), el **markup** sobre el costo (40,0 sobre 60,0, es decir 66,7 %) y el margen **EBITDA** (20,0 %, con los gastos operativos u **OPEX**, *operating expenses*, ya restados). Los cuatro son correctos; el error es llamarlos igual.

*Diagrama: **Sin capa semántica, tres tableros dan tres márgenes distintos con la misma palabra.** Ventas muestra 49,0 %, Finanzas 40,0 % y la Dirección 66,7 %. Con la capa semántica, una definición registrada, `margen_bruto`, alimenta a los tres tableros con 40,0 %, y los otros márgenes siguen existiendo pero con otro nombre: `margen_contribucion`, `markup_sobre_costo` y `margen_ebitda`. La capa no cambia ninguna cuenta: obliga a que cada palabra tenga una sola definición y un dueño.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-3))

> **Laboratorio interactivo: Cuatro tableros, cuatro «márgenes»**
>
> Mueve el precio neto y el costo de material y mira cuatro tableros que calculan «margen» cada uno a su manera. Después activa la capa semántica: cada tablero pide la métrica por su nombre registrado y ya no se puede llamar igual a cosas distintas.
>
> Alimentos Ejemplo vende 2,0 millones de unidades; el costo variable por unidad es el material más 12,00 de otros costos variables; el COGS fijo es 9,0 millones y el OPEX 20,0 millones (datos sintéticos). Con precio 50,00 y material 13,50 salen los números del curso: contribución 49,0 M, margen bruto 40,0 M y EBITDA 20,0 M.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-lab-2

Tres herramientas del mercado ofrecen esta capa. Sus archivos son distintos, pero hacen lo mismo: declarar una vez qué se mide, sobre qué tabla y con qué cálculo, y generar el SQL cuando alguien lo pide. Los tres fragmentos siguientes son **ilustrativos**: están inspirados en la sintaxis de la documentación oficial, con nombres inventados de Alimentos Ejemplo, y no se han ejecutado contra una base de datos.

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

**dbt MetricFlow.** **dbt** (*data build tool*) transforma datos dentro del almacén con SQL versionado. Su motor de métricas, **MetricFlow**, define un **modelo semántico** (*semantic model*, una tabla con sus entidades, dimensiones y medidas) y sobre él **métricas** de varios tipos: simples, de razón (*ratio*), derivadas, acumuladas y de conversión, según su [documentación de MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow). La sintaxis siguiente es la del formato más reciente (dbt 1.12 o posterior), en el que la granularidad del tiempo se declara en la columna, junto a `dimension`; las versiones anteriores declaran `semantic_models:` y `measures:` en su lugar.

```
# Ilustrativo: sintaxis de dbt 1.12 o posterior
models:
  - name: fct_ventas_mes
    semantic_model:
      enabled: true
    agg_time_dimension: mes
    columns:
      - name: mes
        granularity: month
        dimension: { type: time }
      - name: producto_id
        entity: { type: foreign, name: producto }
    metrics:
      - name: ingresos_netos
        type: simple
        agg: sum
        expr: ingresos_netos_usd
      - name: utilidad_bruta
        type: simple
        agg: sum
        expr: utilidad_bruta_usd

metrics:
  - name: margen_bruto
    type: ratio
    numerator: utilidad_bruta
    denominator: ingresos_netos
```

La métrica `margen_bruto` es una **razón**: dbt documenta el tipo `ratio` con un `numerator` y un `denominator` ([métricas de razón](https://docs.getdbt.com/docs/build/ratio)), y el tipo `derived` para fórmulas entre métricas, por ejemplo `ingresos - costo` ([métricas derivadas](https://docs.getdbt.com/docs/build/derived)). Verifica siempre la versión de dbt de tu proyecto: la forma de declarar el modelo semántico cambió.

**Cube.** **Cube** define **cubos** (*cubes*, una tabla con su lógica de negocio) con medidas y dimensiones, y su documentación dice que el modelo de datos «convierte las tablas de una fuente en métricas y atributos que todos consultan de la misma manera» ([modelado de datos en Cube](https://docs.cube.dev/docs/data-modeling/overview)). Una medida de tipo `number` puede dividir otras dos, como en su documentación de [conceptos](https://docs.cube.dev/docs/data-modeling/concepts):

```
# Ilustrativo: inspirado en la documentación de Cube
cubes:
  - name: ventas
    sql_table: marts.fct_ventas_mes
    measures:
      - name: ingresos_netos
        sql: ingresos_netos_usd
        type: sum
      - name: utilidad_bruta
        sql: utilidad_bruta_usd
        type: sum
      - name: margen_bruto
        sql: "{utilidad_bruta} / NULLIF({ingresos_netos}, 0)"
        type: number
        format: percent
    dimensions:
      - name: mes
        sql: mes
        type: time
```

**LookML.** **Looker** usa **LookML**, un lenguaje para modelos semánticos: según su [documentación](https://docs.cloud.google.com/looker/docs/what-is-lookml), el SQL de cada expresión se escribe una vez y Looker genera las consultas. Una medida de tipo `number` puede referirse a otras con `${medida}`, y la documentación de [tipos de medida](https://docs.cloud.google.com/looker/docs/reference/param-measure-types) muestra justo el ejemplo de un margen como cociente de dos medidas:

```
# Ilustrativo: inspirado en la documentación de LookML
view: ventas {
  sql_table_name: marts.fct_ventas_mes ;;

  measure: ingresos_netos {
    type: sum
    sql: ${TABLE}.ingresos_netos_usd ;;
  }
  measure: utilidad_bruta {
    type: sum
    sql: ${TABLE}.utilidad_bruta_usd ;;
  }
  measure: margen_bruto {
    type: number
    sql: ${utilidad_bruta} / NULLIF(${ingresos_netos}, 0) ;;
  }
}
```

Los tres comparten la misma idea: una medida base (`sum`), una razón entre dos medidas con protección contra división por cero, y un nombre que es el único camino para pedir ese número. Ninguna es una recomendación: son tres ejemplos del mercado, y el [capítulo 16](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html) las coloca en el panorama de herramientas.

Para un árbol de valor, la capa semántica trae además una ventaja que no es evidente: los nodos del árbol son métricas, y las ramas son métricas **derivadas** de otras. El EBITDA es `ingresos - cogs - opex`. Si el árbol pide el EBITDA a la capa en lugar de recalcularlo, los tableros y el árbol no pueden discrepar.

## Linaje, frescura y calidad: de qué tabla sale cada número y cuándo dejó de ser confiable

Con las definiciones fijas, quedan tres preguntas sobre cada número.

1. **Linaje** (*lineage*): ¿de qué tablas sale? Es el recorrido hacia atrás, del nodo del árbol a la métrica, al modelo del almacén, a la tabla cruda y al sistema fuente. Un estándar abierto, **OpenLineage**, describe este recorrido con un modelo genérico de conjuntos de datos (*datasets*), trabajos (*jobs*) y ejecuciones (*runs*) ([documentación de OpenLineage](https://openlineage.io/docs/)); el curso de [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html) lo trata a fondo.
2. **Frescura** (*freshness*): ¿qué tan reciente es la última carga? dbt permite declararla por fuente con dos umbrales, `warn_after` (aviso) y `error_after` (error), cada uno con una cantidad y una unidad de tiempo, y la comprueba con el comando `dbt source freshness` ([frescura en dbt](https://docs.getdbt.com/reference/resource-properties/freshness)).
3. **Calidad** (*quality*): ¿el dato cumple lo que se espera? Que no haya nulos en una clave, que los totales por cuenta sumen el total del libro. En el modelo de referencia, cada observación lleva un `qualityStatus`, y el comando de reconciliación del proyecto compara los totales declarados con los calculados.

*Diagrama: **El linaje de un número.** De izquierda a derecha: el ERP, la tabla cruda de movimientos de inventario, el modelo de limpieza, la tabla de negocio de costo de materiales por mes, la métrica semántica `costo_material_unitario` y la entrada del árbol. Debajo de cada eslabón, un semáforo de frescura: si la carga de la tabla de negocio pasó su límite, todo lo que está a su derecha se marca como no confiable y arrastra a `FIN.MATERIALS`, a `FIN.COGS` y al EBITDA.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-4))

La frescura importa por su efecto en cascada: un costo de material desactualizado no solo daña esa hoja, vuelve dudoso el COGS y, con él, el EBITDA entero, aunque la fórmula del árbol cuadre. Por eso se vigila en la fuente.

> **Laboratorio interactivo: El viaje de un número**
>
> Haz clic en un nodo del árbol de Alimentos Ejemplo, por ejemplo el costo de materiales, y retrocede paso a paso por su linaje: métrica de la capa semántica, tabla del almacén, tabla cruda y sistema fuente. Después marca un sistema como atrasado y mira qué nodos dejan de ser confiables.
>
> Los nombres de tablas, modelos y métricas son inventados para ilustrar un almacén típico; las cifras son las del modelo de referencia de Alimentos Ejemplo (datos sintéticos). El árbol es una versión reducida: faltan la logística directa y seis partidas de gasto. Elige un nodo del árbol, retrocede paso a paso hasta el sistema fuente y después marca un sistema como atrasado para ver todo lo que deja de ser confiable.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-lab-1

## Planes de cuentas y mapeo contable: del libro mayor a los nodos del árbol

Los nodos financieros del árbol (ingresos, materiales, producción, logística, OPEX) no existen como tales en la contabilidad. El libro mayor tiene **cuentas** (*accounts*) agrupadas en un **plan de cuentas** (*chart of accounts*): ventas por línea de producto, devoluciones y descuentos, materias primas, mano de obra, fletes, gastos. Para llevarlas al árbol hace falta un **mapeo contable**: una tabla de reglas que dice qué cuenta alimenta qué nodo y con qué signo (los ingresos son créditos; los costos y gastos, débitos).

*Diagrama: **Del libro mayor al árbol.** A la izquierda, cuentas contables inventadas con su saldo en millones de dólares: ventas por línea 103,0, devoluciones y descuentos −3,0, materias primas 27,0, planta e indirectos 24,0, fletes 9,0 y gastos operativos 20,0. A la derecha, los nodos del árbol: ingresos 100,0, materiales 27,0, producción 24,0, logística 9,0 y OPEX 20,0. Cada flecha es una regla de mapeo. Abajo, la comprobación: la suma de las cuentas mapeadas debe igualar el total del libro mayor; una cuenta sin mapear hace que no cuadre.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-5))

Dos errores se repiten. El primero es la **cuenta sin mapear**: se abre una cuenta nueva en el ERP, nadie la agrega al mapeo y el árbol queda con menos costo del real, sin aviso. El segundo es el **cambio de plan de cuentas**: si la empresa reorganiza sus cuentas, el mapeo debe versionarse, o el árbol de 2026 no se podrá comparar con el de 2025. La defensa de ambos es la reconciliación: una regla que compara, en cada carga, la suma de las cuentas mapeadas con el total contable. El proyecto `evi-ejemplo` incluye un comando que hace esa comprobación sobre el modelo de referencia (`python -m evi reconciliar`) y marca «NO CUADRA» en cada total que no coincide.

## Datos sintéticos para prototipar sin exponer la empresa

Antes de conectar el árbol a los datos reales conviene probarlo con datos inventados: no se arriesga ninguna cifra y cualquiera puede reproducir el resultado. El proyecto genera un historial de **224 indicadores durante 36 meses**, es decir 8.064 observaciones, con una **semilla** (*seed*): un número que fija la secuencia de valores «aleatorios». Con la misma semilla sale exactamente el mismo archivo; con otra, sale uno distinto.

La prueba de que dos archivos son idénticos es un **hash** (*hash*, una huella de largo fijo que cambia por completo si cambia un solo byte del archivo). Con la semilla 42, la huella **SHA-256** (un algoritmo estándar de huella) empieza con `7bb64c0fa816`.

*Esta sección tiene código; si no programas, lee el primer párrafo y salta a «La idea clave».*

### Práctica (en la terminal): La misma semilla, el mismo archivo

Vas a generar el historial sintético dos veces con la misma semilla, una vez con otra, y comparar sus huellas. Corre los comandos desde la raíz del proyecto `evi-ejemplo`.

```
# Windows
python -m evi semilla --meses 36 --semilla 42
python -m evi semilla --meses 36 --semilla 42
python -m evi semilla --meses 36 --semilla 43
certutil -hashfile salida\historico-42.csv SHA256

# macOS y Linux
python3 -m evi semilla --meses 36 --semilla 42
python3 -m evi semilla --meses 36 --semilla 42
python3 -m evi semilla --meses 36 --semilla 43
shasum -a 256 salida/historico-42.csv
# en Linux, si no tienes shasum:
sha256sum salida/historico-42.csv
```

1. Mira la línea «hash corto» de cada ejecución con la semilla 42: son iguales.
2. Mira la de la semilla 43: es otra.
3. Con el comando de huella, comprueba que el archivo `historico-42.csv` tiene el SHA-256 que empieza con `7bb64c0fa816`.

**Qué observar:** una semilla fija vuelve reproducible el conjunto: cualquier persona de la empresa, en cualquier máquina, obtiene el mismo archivo y puede discutir las mismas cifras. Si tu hash difiere, algo cambió en el generador o en el archivo, y esa alerta es lo que se busca.

> **Un caso real.** Una empresa de consumo de la región descubrió que su informe mensual al directorio tenía dos «ventas netas» distintas, una del tablero comercial y otra del tablero financiero, con tres meses de diferencia entre ellas. La causa no era un error: una excluía las devoluciones del mes siguiente y la otra las incluía. Resolverlo les tomó una semana de reuniones; evitarlo habría tomado una línea de código con un nombre. Registraron `ventas_netas` en una capa de métricas, con la regla de las devoluciones escrita, y retiraron la fórmula de los gráficos.

> **En la práctica.** Una capa semántica no se compra en un día ni se escribe entera: se empieza por los diez indicadores que más se discuten en el comité, uno por uno, con un dueño y una fecha de revisión por cada definición. Mientras tanto, la señal de que hace falta es sencilla: cada vez que dos personas llegan a una reunión con números distintos del «mismo» indicador, hay una definición que no está escrita en ningún sitio.

La idea clave: **Si dos tableros calculan distinto el mismo indicador, el árbol se cae: la definición vive en una capa semántica, no en cada gráfico.**

### Pruébate

- **¿Por qué el margen de contribución de Alimentos Ejemplo es 49,0 % y el bruto 40,0 %?**
  Respuesta: El de contribución resta solo el costo variable (51 M) de los ingresos (100 M); el bruto resta todo el COGS (60 M), que incluye 9 M de costo fijo.
- **¿Qué cambia entre ETL y ELT?**
  Respuesta: En ETL se transforma antes de cargar; en ELT se carga el dato crudo y se transforma dentro del almacén.
- **¿Qué hace una capa semántica que un tablero no hace?**
  Respuesta: Guarda la definición de cada métrica en un solo lugar, con nombre y dueño, para que todos los tableros la consulten en lugar de recalcularla.
- **¿Por qué un retraso en la carga de costos de material afecta al EBITDA?**
  Respuesta: Porque el costo de materiales alimenta el COGS y el COGS alimenta el EBITDA: el linaje propaga la duda hacia arriba.
- **¿Qué pasa si una cuenta del libro mayor no está en el mapeo contable?**
  Respuesta: Queda fuera del árbol: la suma de las cuentas mapeadas no iguala el total del libro y la reconciliación falla.
- **¿Qué garantiza una semilla fija?**
  Respuesta: Que el generador produzca exactamente el mismo archivo, con el mismo hash, en cualquier máquina.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el promedio de promedios es un error clásico en una capa de métricas y qué es la paradoja de Simpson?
   Pista: busca «promedio de promedios paradoja de Simpson» y «ratio metric semantic layer».
2. ¿Qué es un esquema en estrella (*star schema*) y por qué los modelos semánticos lo suponen?
   Pista: busca «star schema dimensional modeling Kimball».
3. ¿Qué es la captura de cambios en los datos (*change data capture*, CDC) y cuándo es mejor que copiar tablas enteras cada noche?
   Pista: busca «change data capture CDC ELT».
4. ¿Cómo se versiona un plan de cuentas cuando la empresa se reorganiza sin perder las comparaciones históricas?
   Pista: busca «slowly changing dimensions tipo 2».
5. ¿Qué es un contrato de datos (*data contract*) entre el equipo que genera un dato y el que lo consume?
   Pista: busca «data contracts producer consumer schema».

### Para saber más

- [dbt: acerca de MetricFlow (inglés)](https://docs.getdbt.com/docs/build/about-metricflow) · referencia
- [dbt: modelos semánticos (inglés)](https://docs.getdbt.com/docs/build/semantic-models) · referencia
- [dbt: frescura (inglés)](https://docs.getdbt.com/reference/resource-properties/freshness) · referencia
- [Cube: modelado de datos (inglés)](https://docs.cube.dev/docs/data-modeling/overview) · referencia
- [Looker: qué es LookML (inglés)](https://docs.cloud.google.com/looker/docs/what-is-lookml) · referencia
- [OpenLineage: documentación (inglés)](https://openlineage.io/docs/) · referencia
- [Ingeniería de datos: calidad, linaje y gobierno](https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html) · lectura
- [Ingeniería de datos: transformación con dbt](https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html) · lectura
