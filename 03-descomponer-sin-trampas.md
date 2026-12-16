---
titulo: "Descomponer un resultado: identidades, MECE y el grafo que hay debajo"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 03 de 23"
url: https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Descomponer un resultado: identidades, MECE y el grafo que hay debajo

*Valeria Saavedra tiene el tronco; ahora hay que partir cada rama en sus inductores sin que dos ramas cuenten lo mismo ni quede un hueco. Este capítulo enseña a descomponer ingresos con fórmulas exactas, a distinguir una identidad, una fórmula de negocio y una hipótesis, a no forzar seis niveles y a ver que, debajo del árbol, la empresa real es un grafo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html.

Valeria ya sabe de qué está hecho el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización) de Alimentos Ejemplo. Ahora le pide a cada área que cuelgue sus indicadores del árbol, y a la primera reunión llegan tres propuestas para partir los ingresos: una por producto, otra por canal y otra por «clientes nuevos y antiguos». Las tres suenan razonables, pero si se ponen en la misma lista suman 300 millones en una empresa que vende 100. Este capítulo enseña a partir un resultado sin esa trampa, a decir qué clase de relación hay entre dos cifras y a aceptar que la empresa, mirada de cerca, no es un árbol puro.

## La receta y sus ingredientes: ingresos = unidades × precio neto, y unidades = clientes × frecuencia × unidades por pedido

Una receta de cocina descompone un plato en ingredientes y cantidades, y si multiplicas la receta por dos obtienes el doble de plato. Descomponer un resultado funciona igual: se parte en **factores** que, al combinarse, **reproducen exactamente** la cifra de arriba. En Alimentos Ejemplo, los ingresos de US$100,0 millones son:

$$
\text{ingresos} = \text{unidades vendidas} \times \text{precio neto} = 2.000.000 \times 50 = 100.000.000
$$

y las unidades, a su vez:

$$
\text{unidades} = \text{clientes activos} \times \text{frecuencia} \times \text{unidades por pedido} = 200.000 \times 5 \times 2 = 2.000.000
$$

Se lee así: 200.000 clientes compran 5 veces al año y cada vez se llevan 2 unidades; cada unidad se cobra a 50 dólares. Cada factor tiene un **dueño distinto**: los clientes activos son de Ventas y Marketing, la frecuencia depende de Ventas y del servicio, las unidades por pedido de Ventas y de los incentivos, el precio de Pricing. Por eso se parte así y no en «volumen» a secas: para que cada área vea su palanca.

Dos reglas de oficio. Primera: **las unidades tienen que cuadrar**. Clientes por (pedidos por cliente) por (unidades por pedido) da unidades porque «cliente» y «por cliente» se cancelan, igual que «pedido» y «por pedido». Si una descomposición no cuadra en unidades, está mal armada (el motor de `evi-ejemplo` lo comprueba: sumar dólares con unidades da el error `UNIT_MISMATCH`). Segunda: **se parte con operaciones que se pueden auditar**. Un total que es suma de partidas se parte en sumas (el **COGS**, *Cost of Goods Sold*, costo de ventas, es materiales + producción + logística). Un total que es un producto de factores se parte en productos. Mezclar «más o menos» no sirve.

*Diagrama: **La receta de los ingresos.** Un árbol de tres niveles con sus cifras. Arriba, ingresos de US$100,0 M. Debajo, unidades vendidas (2.000.000) y precio neto (50 USD por unidad), unidas por un signo ×. Debajo de las unidades, tres factores unidos por signos ×: clientes activos (200.000), frecuencia de compra (5 pedidos por cliente al año) y unidades por pedido (2). Al lado de cada factor, el área que lo mueve: Ventas, Ventas y Marketing, Ventas y Pricing. Una nota al pie recuerda que 200.000 × 5 × 2 = 2.000.000 y que 2.000.000 × 50 = 100.000.000.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-1))

## MECE (*Mutually Exclusive, Collectively Exhaustive*): ramas que no se pisan y no dejan huecos

Cuando un resultado se parte en **sumandos** (partes que se suman) hay una condición que se conoce como **MECE** (*Mutually Exclusive, Collectively Exhaustive*, mutuamente excluyentes y colectivamente exhaustivas): las ramas no se pisan (cada dólar está en una sola) y no dejan huecos (entre todas suman el total). El nombre se asocia con Barbara Minto, de McKinsey, y su «principio de la pirámide». Las dos mitades son independientes, y cada una falla de una manera:

- **Se pisan** (no son excluyentes): una rama contiene dólares que también están en otra. Partir los ingresos por **producto** (galletas, pastas, salsas, bebidas en polvo) y por **canal** (tiendas de barrio, minimercados, cadenas, tienda en línea) *a la vez, en el mismo nivel*, cuenta cada venta dos veces. Cada una de esas particiones es correcta por separado.
- **Dejan huecos** (no son exhaustivas): faltan dólares. Si solo cuentas tres de los cuatro productos, la suma queda corta, y el hueco aparece justo en la reconciliación del capítulo anterior.

La regla práctica: **cada nivel se parte con un solo criterio** (una «lente»). Si quieres ver producto y canal, haces dos ramas del árbol (o una tabla cruzada), no una lista mezclada. Atención con los **cajones de sastre**: una rama «Otros» que se calcula como «lo que falta» siempre cuadra, y por eso esconde el hueco en lugar de mostrarlo. Es útil solo si lo que cae allí es pequeño y se revisa.

*Diagrama: **MECE: bien partido, pisado y con hueco.** Tres barras que representan los ingresos de US$100 M. La primera, bien partida por producto: galletas 36, pastas 28, salsas 22 y bebidas en polvo 14 suman exactamente 100 (ilustrativo). La segunda mezcla producto y canal en el mismo nivel: dos de sus tramos cubren los mismos dólares y la suma llega a 200, con la zona pisada marcada. La tercera deja fuera un producto: suma 86 y queda un hueco de 14 señalado con borde discontinuo. Debajo de cada una, el veredicto: «MECE», «se pisan» y «falta».* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-2))

La condición MECE vale para las **sumas**. Las descomposiciones en **producto** de factores (las de la sección anterior) cumplen otra: que los factores sean independientes en su definición (que «unidades por pedido» no incluya ya la frecuencia) y que la multiplicación reproduzca el total. Y nada de esto garantiza que el árbol sea útil: una partición MECE por el color del empaque es perfecta y no sirve de nada. La partición buena es la que **sigue una palanca de gestión**.

> **Laboratorio interactivo: Constructor de árboles**
>
> Parte los ingresos de Alimentos Ejemplo (US$100 millones) en ramas: elige entre las ramas de dos criterios, producto y canal, y de otros dos que se pisan, como «clientes nuevos» o «ventas de noviembre». El laboratorio suma tus ramas, te avisa cuánto se pisan y cuánto falta, y te deja probar el cajón de sastre «Otros». Las cifras por producto y por canal son ilustrativas (inventadas para el laboratorio), no del modelo de referencia.
>
> Las cifras por producto y por canal (US$ millones) son **ilustrativas**, inventadas para el laboratorio, de una empresa de datos sintéticos; solo los 100 millones de ingresos son los del modelo de referencia. «Clientes nuevos» y «Ventas de noviembre» son lentes distintas (antigüedad y tiempo): cada una cubre una parte de los mismos dólares que ya están en producto y en canal.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-lab-1

## Identidad contable, fórmula de negocio y relación estimada: tres tipos de arista que no valen lo mismo

En un árbol de valor, cada línea (**arista**, *edge*) entre dos cifras afirma algo. No todas afirman lo mismo, y confundirlas es la principal fuente de errores:

1. **Identidad contable** (*accounting identity*): una igualdad que es cierta por definición, porque las partidas **son** el total. El COGS es materiales + producción + logística directa; el EBITDA es ingresos − COGS − OPEX (**OPEX**, *Operating Expenses*, gastos operativos). No se discuten, se reconcilian. En el modelo se llaman `ACCOUNT_COMPONENT`.
2. **Fórmula de negocio** (*business formula*): una relación exacta, pero que describe **cómo funciona el negocio**, no una definición de cuentas: los materiales son unidades × costo de material; la producción es unidades × costo variable + fijo. Es exacta dentro del modelo, aunque depende de una decisión («el costo de material por unidad es el mismo para cualquier volumen»). En el modelo, `FORMULA_INPUT`.
3. **Relación estimada** (*estimated driver*): una hipótesis sobre cómo se mueven dos cifras, sin fórmula exacta: «más **OTIF** (*On Time In Full*, entregas completas y a tiempo), menos **churn** (*customer churn*, pérdida de clientes)», «más calidad, menos devoluciones». Hace falta una función, unos supuestos y evidencia. Mientras no se valida, **no entra al cálculo**: se dibuja discontinua y se rotula como hipótesis. En el modelo, `ESTIMATED_DRIVER`.

Hay además vínculos **descriptivos** que no calculan nada: que dos indicadores se mueven juntos (`CORRELATED_WITH`, una correlación, no una causa), que uno apoya al otro (`SUPPORTS`), quién es el dueño de cada uno (`OWNED_BY`) o que hay un control que no se puede violar (`CONSTRAINS`, como la disponibilidad mínima de servicios críticos, `KPI.IT.SERVICE_AVAILABILITY`). El modelo de Alimentos Ejemplo tiene 72 relaciones: 47 de fórmula, 12 de componente de cuenta, 8 de dueño, 2 estimadas (hipótesis) y 3 descriptivas o de control.

*Diagrama: **Tres tipos de arista.** Tres filas, cada una con su trazo y un ejemplo de Alimentos Ejemplo. Línea continua, identidad contable: materiales + producción + logística = COGS (US$60 M); «se reconcilia, no se discute». Línea continua más fina, fórmula de negocio: unidades × costo de material = materiales; «se calcula, se audita». Línea discontinua, relación estimada: OTIF → churn, «hipótesis: no calcula hasta que alguien la valide». Una cuarta fila, línea punteada: descriptiva (el precio y el churn se mueven juntos, correlación observada). A la derecha, una columna dice si entra al cálculo del EBITDA: sí, sí, no, no.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-3))

¿Por qué importa? Porque la pregunta «¿cuánto vale esto?» tiene un valor de verdad distinto según la arista. Si el camino de un indicador al EBITDA es todo fórmulas, el número es exacto (dentro del modelo). Si pasa por una hipótesis, el número es una **estimación con supuestos**, y hay que decirlo. Por eso el diagnóstico del motor marca algunos indicadores como «No cuantificado»: no tienen una ruta de fórmula al EBITDA.

## No forzar seis niveles: la profundidad la decide la ruta, no la plantilla

En el capítulo [1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) vimos los niveles L0 a L5. La tentación es llenarlos todos para cada rama, y la plantilla gana sobre la realidad: se inventa un «indicador de proceso» que no calcula nada solo para que haya L4. Es un error, porque cada nivel que se agrega tiene que cumplir la regla de la sección anterior: una arista **real**.

En Alimentos Ejemplo, las rutas tienen alturas distintas:

- **Precio neto**: EBITDA (L0) → ingresos (L1) → precio neto (L2). Tres niveles, y está bien.
- **Costo de material**: EBITDA → COGS (L1) → materiales (L2) → costo de material por unidad (L3). Cuatro.
- **Rotación de personal**: EBITDA → OPEX (L1) → personal administrativo (L2) → gasto de reemplazo (L3) → rotación (L4). Cinco.

Ninguna ruta del modelo llega a L5: no hay todavía una fórmula que una una variable de ejecución con el resto, y la especificación de referencia prefiere dejar el nivel vacío antes que inventar una relación matemática artificial. L5 aparecerá cuando una plataforma conecte las órdenes y los registros de operación (capítulos 15 en adelante). Un árbol honesto es **irregular**: unas ramas son cortas y otras largas, y eso informa.

*Diagrama: **La profundidad la decide la ruta.** Cuatro columnas, una por indicador, cada una con la altura de su camino al EBITDA: precio neto, tres niveles (L0, L1, L2); costo de material, cuatro (hasta L3); rotación de personal, cinco (hasta L4); comercial, tres (OPEX, comercial). Al lado, una columna punteada «L5: vacío» con la nota «no se rellena con relaciones inventadas». Cada peldaño lleva el nombre del nodo y su cifra.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-4))

## Un KPI con dos padres: el inventario que afecta a ventas y a costos

Un **KPI** (*Key Performance Indicator*, indicador clave de desempeño) puede colgar de dos ramas, y un árbol puro tiene una regla: cada nodo tiene **un solo padre**. La empresa real no la cumple. El **volumen vendido** alimenta a los ingresos, pero también al costo de materiales, al de producción y al de logística: sin él no se calcula ninguno. El proyecto lo muestra: corre `python cap03/padres.py` y verás que el volumen tiene cinco consumidores directos. Lo mismo el precio neto (ingresos y contribución unitaria) o el costo de material por unidad (materiales, COGS variable y contribución).

Un caso más delicado es el **inventario**. Si es muy bajo, se pierden ventas por falta de producto (efecto en ingresos); si es muy alto, se pagan almacenaje, mermas y productos vencidos (efecto en costos). Un solo indicador afecta a dos ramas, por caminos que probablemente son hipótesis y no fórmulas. Hay dos maneras equivocadas de dibujarlo: **duplicarlo** (un «inventario de ventas» y un «inventario de costos» con valores que pueden diferir) o **repartirlo a ojo**. La buena práctica es la de la especificación de referencia: un KPI tiene **un solo ID y un solo valor**, aunque aparezca en varias vistas; sus efectos en cada rama se escriben como aristas distintas, cada una con su tipo, y **cada beneficio se cuenta una sola vez** (el capítulo [21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html) vuelve sobre esto con iniciativas).

*Diagrama: **Árbol contra grafo.** A la izquierda, un árbol que duplica el volumen vendido: cuatro copias, una bajo cada rama que lo usa (ingresos, materiales, producción, logística), con una nota «¿cuál es el verdadero?». A la derecha, el mismo volumen como un solo nodo con cuatro flechas de fórmula hacia arriba, y debajo el inventario como un nodo con dos flechas estimadas (discontinuas), una hacia ingresos (ventas perdidas) y otra hacia costos (almacenaje y mermas). Una leyenda aclara que las flechas continuas calculan y las discontinuas son hipótesis.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-5))

## El árbol como vista, el grafo dirigido como modelo

Un **grafo** (*graph*) es un conjunto de **nodos** (cifras) unidos por **aristas** (relaciones). Es **dirigido** (*directed*) si cada arista tiene sentido: «el precio alimenta a los ingresos», no al revés. El grafo de **cálculo** de una empresa tiene que ser además **acíclico**: no puede haber un camino que vuelva a su punto de partida, porque entonces una cifra dependería de sí misma y no habría orden posible de cálculo. Un grafo dirigido sin ciclos se llama **DAG** (*Directed Acyclic Graph*, grafo dirigido acíclico). Cómo lo ordena el motor, paso a paso, es el tema del capítulo [19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html).

La idea importante: **el árbol es una vista del grafo**, no el almacenamiento. El árbol es lo que se le enseña a un director, que quiere seguir un camino de arriba abajo; el grafo es lo que el motor guarda y calcula, con cada nodo una sola vez. Un mismo grafo admite varias vistas en árbol (por área, por proceso, por cuenta), y todas muestran los mismos números porque salen del mismo nodo.

Solo el grafo de **cálculo** tiene que ser acíclico. El grafo **descriptivo** puede tener ciclos, y el modelo de referencia tiene uno a propósito: «más OTIF, menos churn» (estimada) y «el churn apoya al OTIF» (descriptiva). Como esas aristas no calculan, el ciclo es inocuo. Un ciclo **de fórmulas** sí es un error, y el validador lo atrapa con su ruta: en el modelo `roto.json`, `X.A → X.B → X.A`. El segundo laboratorio te deja ver cómo el árbol limpio se convierte en grafo.

> **Laboratorio interactivo: Árbol o grafo**
>
> Activa, uno por uno, los vínculos transversales (calidad, inventario, rotación) sobre el árbol de Alimentos Ejemplo y mira cómo cambian el número de aristas, los nodos con más de un padre y los caminos que llegan al EBITDA desde el indicador que elijas. Los vínculos son hipótesis de ejemplo: ninguno cambia el cálculo.
>
> Línea continua: fórmula del modelo de referencia (calcula). Línea discontinua naranja: vínculo transversal de ejemplo, **hipótesis que no calcula**. Un borde verde marca un nodo con más de un padre. «Caminos» cuenta rutas distintas del indicador al EBITDA, de cualquier tipo; «caminos de fórmula» solo las que usan aristas continuas. Datos sintéticos de una empresa inventada. Pista: el árbol de partida está simplificado; en el modelo real ya hay nodos con varios padres.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-lab-2

## Descuentos y disponibilidad: cómo se cuenta dos veces un mismo efecto sin darse cuenta

La trampa más silenciosa de una descomposición es el **doble conteo** (*double counting*): que un mismo efecto entre dos veces al resultado por dos caminos. Dos casos de Alimentos Ejemplo, ambos con cifras de ejemplo.

**Los descuentos.** El **precio neto** (50 USD) ya es el precio de lista menos los descuentos. Suponte que la lista es de 55 y el descuento promedio es de 5 (cifras inventadas). Si el árbol dice «ingresos = unidades × precio neto» y además resta una rama aparte de «descuentos comerciales» de 10 millones (2.000.000 × 5), restó los descuentos **dos veces**: 100 − 10 = 90 millones, y el EBITDA parece de 10 en vez de 20. La corrección es una sola: o precio neto (que ya los incluye), o precio de lista menos descuentos, nunca ambos.

**La disponibilidad.** Las 2.000.000 de unidades son ventas **realizadas**: ya reflejan los pedidos que se perdieron por falta de producto. Si alguien construye «ingresos = demanda × tasa de cumplimiento (*fill rate*) × precio» y usa esas 2.000.000 como demanda, aplica la falta de producto de nuevo. Para modelar de verdad el efecto de la disponibilidad hay que cambiar la fórmula, no sumarle un factor: partir de la **demanda potencial** y multiplicar por la disponibilidad, o sumar por producto y canal, y publicar el modelo como una versión nueva. Mientras no se haga, el modelo de referencia trata el descuento y el OTIF como **indicadores de diagnóstico**: se miran, no multiplican.

*Diagrama: **El mismo descuento, contado una y dos veces.** Dos columnas. A la izquierda, «Correcto»: precio de lista 55, descuento promedio 5, precio neto 50; ingresos = 2.000.000 × 50 = US$100 M; EBITDA = 100 − 60 − 20 = US$20 M. A la derecha, «Doble conteo»: el mismo precio neto 50 y además una rama de descuentos de −10 M; ingresos = 100 − 10 = US$90 M; EBITDA = 90 − 60 − 20 = US$10 M, marcado en rojo. Una flecha entre las dos señala el descuento repetido. Todas las cifras de lista y de descuento son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-6))

Para cazar estos errores sirve una regla: **un efecto, un camino**. El capítulo [21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html) la desarrolla.

### Práctica (en la terminal): Valida un modelo con errores, mira los tipos de relación y los nodos con varios padres

Corre estos comandos desde la carpeta `evi-ejemplo` (instalación en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html); en macOS y Linux escribe `python3`). Los dos primeros validan el modelo correcto y el que trae errores a propósito; el tercero busca el ciclo; el cuarto es un programa corto, `cap03/padres.py`, que cuenta las relaciones por tipo y lista los nodos con más de un padre; el quinto valida el catálogo de KPI.

```
python -m evi validar modelos/alimentos-ejemplo.json
python -m evi validar modelos/roto.json
python -m evi orden --modelo modelos/roto.json
python cap03/padres.py
python -m evi catalogo --validar
```

1. En `validar modelos/roto.json`, anota los cinco códigos de error y en qué nodo ocurre cada uno.
2. En `orden`, mira la ruta del ciclo.
3. En `padres.py`, cuenta cuántos padres tiene el volumen vendido y cuántas relaciones no calculan.
4. En `catalogo --validar`, mira cuál de los 5 KPI propuestos se rechaza por «ID duplicado» y por qué eso es el equivalente del problema de duplicar un KPI.

**Qué observar:** el modelo correcto sale «válido (0 errores)»; el roto muestra **los cinco errores juntos**, no el primero: `DUPLICATE_ID` (`X.COSTO`), `MISSING_REFERENCE` (`F.MARGEN`), `UNIT_MISMATCH` (`F.MEZCLA`, dólares con unidades), `CYCLE` (`X.A → X.B → X.A`) y `WEIGHT_SUM` (pesos que suman 9500 puntos básicos, no 10000). El ciclo impide ordenar el cálculo. `padres.py` cuenta 47 relaciones de fórmula, 12 de componente de cuenta y 13 que no calculan (8 de dueño, 2 estimadas, 1 de correlación, 1 de apoyo y 1 de control), y muestra que el volumen vendido alimenta a ingresos, materiales, producción, logística y COGS variable: es un grafo, no un árbol. Y `KPI.SALES.VOLUME` aparece rechazado en el catálogo por ID duplicado: un KPI, un ID, un valor.

Valeria recoge las tres propuestas del principio: la de producto y la de canal son buenas, pero en ramas distintas del árbol; la de «clientes nuevos y antiguos» es una lente más, no un nivel. Y deja un letrero en la sala: cada línea del árbol dice si es una identidad, una fórmula o una hipótesis. Con el árbol bien armado, el capítulo [4](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html) cuenta de dónde viene la idea y qué marcos la rodean.

La idea clave: **Una descomposición útil se puede auditar: cada arista dice si es una identidad, una fórmula de negocio o una hipótesis.**

### Pruébate

- **Alguien parte los ingresos por producto y por canal en el mismo nivel y la suma da 200 millones. ¿Qué falla y cómo se arregla?**
  Respuesta: Las ramas se pisan: cada venta está en un producto y en un canal. Se arregla con un solo criterio por nivel (o dos ramas separadas, o una tabla cruzada).
- **¿Por qué un «Otros» calculado como «lo que falta» es peligroso?**
  Respuesta: Porque siempre cuadra: esconde el hueco en lugar de mostrarlo. Solo es aceptable si lo que cae ahí es pequeño y se revisa.
- **¿En qué se diferencia una identidad contable de una fórmula de negocio?**
  Respuesta: La identidad es cierta por definición (COGS = suma de sus partidas). La fórmula describe cómo funciona el negocio (materiales = unidades × costo) y depende de un supuesto de modelado. Las dos calculan.
- **«Más OTIF, menos churn»: ¿entra al cálculo del EBITDA?**
  Respuesta: No. Es una relación estimada, una hipótesis; no calcula hasta que alguien la valide con una función, supuestos y evidencia. Se dibuja discontinua.
- **¿Por qué el modelo no tiene ningún nodo en L5?**
  Respuesta: Porque ninguna ruta tiene todavía una fórmula que llegue hasta una variable de ejecución, y no se inventan relaciones matemáticas para llenar los seis niveles.
- **El volumen vendido alimenta a cinco nodos. ¿Es un error del árbol?**
  Respuesta: No: es la señal de que la empresa es un grafo. Se guarda una sola vez (un ID, un valor) y el árbol es una vista que lo muestra donde haga falta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **ordenación topológica** (*topological sorting*) de un grafo dirigido acíclico?
   Pista: busca «topological sort DAG».
2. ¿Qué es la **independencia** entre factores de una multiplicación y por qué «unidades por pedido» no debe incluir ya la frecuencia?
   Pista: busca «driver tree independent drivers».
3. ¿Qué es el **principio de la pirámide** de Barbara Minto?
   Pista: busca «Minto pyramid principle».
4. ¿Qué es la **tasa de cumplimiento** (*fill rate*) y en qué se diferencia del OTIF?
   Pista: busca «fill rate vs OTIF».
5. ¿Qué es una **dimensión** en un cubo de datos y cómo se parece a una «lente» de partición?
   Pista: busca «dimensiones medidas cubo OLAP».

### Para saber más

- [Principio MECE (inglés)](https://en.wikipedia.org/wiki/MECE_principle) · lectura
- [Grafo dirigido acíclico (inglés)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) · lectura
- [Árbol en teoría de grafos (inglés)](https://en.wikipedia.org/wiki/Tree_%28graph_theory%29) · lectura
- [Doble conteo (inglés)](https://en.wikipedia.org/wiki/Double_counting_%28fallacy%29) · lectura
- [SAP Analytics Cloud: Value Driver Trees for Planning (inglés)](https://help.sap.com/docs/SAP_ANALYTICS_CLOUD/00f68c2e08b941f081002fd3691d86a7/f6189755175940f3a4e007c3d6b83ee5.html) · referencia
