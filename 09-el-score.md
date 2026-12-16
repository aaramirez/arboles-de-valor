---
titulo: "El score: normalizar, ponderar y lidiar con datos faltantes"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 09 de 23"
url: https://aaramirez.github.io/arboles-de-valor/09-el-score.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El score: normalizar, ponderar y lidiar con datos faltantes

*Valeria Saavedra quiere una sola nota para el desempeño de Alimentos Ejemplo, pero sus indicadores se miden en unidades, dólares, razones y días. Este capítulo muestra cómo cada indicador se lleva a una escala de 0 a 100 con un umbral malo y un objetivo, cómo se promedian las notas por área y por empresa, qué se hace cuando falta un dato y por qué un score es una convención acordada y no una medida del valor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/09-el-score.html.

El comité de Alimentos Ejemplo ya sabe qué pesa cada área ([capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html)). Ahora Valeria Saavedra, la directora financiera, necesita la nota: ¿cómo va la empresa, de 0 a 100? El problema es que Ventas mide **unidades** (2.000.000), conversión como **razón** (0,24), ticket en **dólares por pedido** (100) y Compras mide **dólares por unidad** (13,50). No se pueden promediar. Este capítulo responde la pregunta de la empresa: **¿cómo se convierte cada indicador en una nota comparable, cómo se agregan las notas y qué se publica cuando falta un dato?**

*Este capítulo usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) y en su `README.md`). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

## La nota del colegio: llevar indicadores con unidades distintas a una misma escala

> **Imagínalo así.** Una estudiante saca 14 sobre 20 en matemáticas y 8,5 sobre 10 en historia. ¿En cuál le fue mejor? Para compararlas se lleva cada nota a una escala común: 14/20 es 70 sobre 100 y 8,5/10 es 85 sobre 100. Ahora sí se pueden promediar. Un indicador de la empresa necesita lo mismo, con una diferencia: nadie dice «sobre cuánto» está el volumen de ventas. Hay que acordar dos puntos de la regla: cuánto es una nota cero (**el umbral malo**) y cuánto es una nota cien (**el objetivo**). Entre los dos, la nota crece en línea recta.

El **score** (*scorecard score*, puntaje o nota) de un indicador es su posición, de 0 a 100, entre un umbral malo y un objetivo. Los cuatro indicadores de Ventas de Alimentos Ejemplo muestran el efecto: cada uno tiene su unidad y todos terminan en la misma escala.

*Diagrama: **Cuatro unidades, una escala.** Cuatro filas, una por indicador de Ventas, con su valor, su umbral malo (*bad*) y su objetivo (*target*) a la izquierda, y una barra de 0 a 100 a la derecha. Volumen vendido: 2.000.000 unidades, malo 1.600.000, objetivo 2.200.000, nota 66,67. Conversión comercial: 0,24, malo 0,18, objetivo 0,30, nota 50,00. Ticket neto: 100 dólares por pedido, malo 80, objetivo 110, nota 66,67. Ventas por empleado comercial: 480.000 dólares, malo 400.000, objetivo 560.000, nota 50,00. Debajo, la nota sirve para ordenar y promediar, pero ya no dice «unidades» ni «dólares».* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-1))

Una nota de 66,67 no es una probabilidad ni un porcentaje de cumplimiento del objetivo: es la **posición en la regla** que alguien acordó. Por eso un score es una convención y no una medida del valor, algo que conviene repetir al final del capítulo.

## La fórmula con umbral malo (`bad`) y objetivo (`target`), y el recorte entre 0 y 100

La nota de un indicador con valor actual $x$ es:

$$
\text{score} = \operatorname{clamp}\!\left(100 \times \frac{x - \text{bad}}{\text{target} - \text{bad}},\ 0,\ 100\right)
$$

En palabras: **qué fracción del camino entre el umbral malo y el objetivo ya se recorrió, por cien, y si se pasó de los extremos se deja en 0 o en 100.** La función `clamp` (recortar) devuelve el valor si está entre 0 y 100, 0 si es menor y 100 si es mayor.

Con el volumen de Alimentos Ejemplo, el umbral malo es 1.600.000 unidades y el objetivo, 2.200.000. El valor actual es 2.000.000:

1. Lo recorrido: 2.000.000 − 1.600.000 = 400.000.
2. El camino total: 2.200.000 − 1.600.000 = 600.000.
3. La fracción: 400.000 / 600.000 = 0,6667, que por cien da **66,67**.

La conversión (0,24, malo 0,18, objetivo 0,30) da (0,24 − 0,18) / (0,30 − 0,18) = 0,06 / 0,12 = 0,5, o sea **50,00**.

*Diagrama: **La regla entre el umbral malo y el objetivo.** Una recta horizontal con tres marcas: el umbral malo a la izquierda (1.600.000 unidades, nota 0), el valor actual en el medio (2.000.000, nota 66,67) y el objetivo a la derecha (2.200.000, nota 100). A la izquierda del umbral malo, un tramo achurado indica que la nota se queda en 0 (por ejemplo, 1.500.000 daría −16,67 y se recorta a 0). A la derecha del objetivo, otro tramo indica que se queda en 100 (2.300.000 daría 116,67 y se recorta a 100, con 16,67 de **sobrecumplimiento** (*overachievement*, lo que se pasa del objetivo) que se muestra aparte). Debajo, la cuenta paso a paso.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-2))

El recorte tiene una razón de fondo. Sin él, una caída muy fuerte del volumen daría una nota de −300 y arrastraría el promedio del área mucho más allá de lo que la gerencia quiso decir con «malo». Y un resultado excelente en un indicador no puede tapar más de lo que su peso permite: con el tope de 100, cada indicador aporta como máximo su peso.

Dos condiciones deben cumplirse al definir un indicador: el umbral malo y el objetivo **tienen que ser distintos** (si no, la fórmula divide por cero) y **coherentes con la dirección** del indicador. Los dos son decisiones de gestión, igual que los pesos: el umbral malo no es «lo peor que ha pasado» sino el punto a partir del cual la dirección considera que el indicador no aporta nada.

*Esta sección tiene código; si no programas, lee el párrafo anterior y salta al laboratorio.* La fórmula completa cabe en cuatro líneas de `score.py`, y devuelve también el sobrecumplimiento:

```
def puntaje(actual, bad, target):
    bruto = 100 * (actual - bad) / (target - bad)
    score = max(Decimal(0), min(bruto, Decimal(100)))
    return score, max(Decimal(0), bruto - 100)
```

> **Laboratorio interactivo: Normalizador**
>
> Elige un indicador de Alimentos Ejemplo (volumen, conversión, costo de material o rotación) y mueve el valor actual, el umbral malo y el objetivo. Mira dónde cae la aguja sobre la regla, la cuenta paso a paso, el recorte y el sobrecumplimiento. Con el botón «Invertir dirección» intercambias umbral malo y objetivo y ves qué pasa cuando un indicador de costo se configura al revés.
>
> Alimentos Ejemplo (datos sintéticos): volumen 2.000.000 con malo 1.600.000 y objetivo 2.200.000; conversión 0,24 (0,18 y 0,30); costo de material 13,50 USD/unidad (malo 14,40, objetivo 12,15); rotación 0,20 (malo 0,24, objetivo 0,15). Es la misma fórmula de `score.py`: nota = recortar(100 × (actual − malo) / (objetivo − malo), 0, 100).
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-lab-1

## Indicadores que se quieren bajar: la misma fórmula al revés

Hay indicadores donde menos es mejor: el costo de material, la rotación del personal, los defectos. La fórmula no cambia; lo que cambia es que **el umbral malo es mayor que el objetivo**. Con el costo unitario de material de Alimentos Ejemplo, el umbral malo es 14,40 dólares por unidad, el objetivo es 12,15 y el valor actual es 13,50:

$$
\frac{13{,}50 - 14{,}40}{12{,}15 - 14{,}40} = \frac{-0{,}90}{-2{,}25} = 0{,}40 \quad\Rightarrow\quad 40{,}00
$$

Los dos signos negativos se cancelan y el resultado queda entre 0 y 1, como debe ser. Con la rotación de personal (actual 0,20; malo 0,24; objetivo 0,15) pasa lo mismo: (0,20 − 0,24) / (0,15 − 0,24) = 0,04 / 0,09 = 0,4444, o sea **44,44**. Una sola fórmula sirve para subir y para bajar, y la dirección queda guardada en el propio par `bad` y `target`.

*Diagrama: **La misma fórmula, dos direcciones.** Dos rectas con su escala de 0 a 100. Arriba, un indicador que se quiere subir (volumen): el umbral malo a la izquierda con 0 y el objetivo a la derecha con 100, y la aguja en 66,67. Abajo, un indicador que se quiere bajar (costo unitario de material, en dólares por unidad): el umbral malo a la izquierda con 14,40 y nota 0, y el objetivo, 12,15 con nota 100, a la derecha: en esta recta los valores decrecen de izquierda a derecha; la aguja en 13,50 da 40,00. Una nota recuerda que, al invertir bad y target, un costo que baja sube la nota.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-3))

El peligro de esta elegancia es el error silencioso: si alguien configura un costo con el umbral malo **menor** que el objetivo, la fórmula sigue funcionando y premia los costos altos. Por eso la especificación pide que el umbral malo y el objetivo sean coherentes con la dirección, y por eso el catálogo de `evi-ejemplo` guarda la dirección (`maximize` o `minimize`) y se valida contra ella. En el laboratorio anterior puedes provocarlo con el botón «Invertir dirección».

Hay un dato de gestión escondido en estas notas: el costo de material saca 40,00 y la rotación 44,44, los dos por debajo de 45. Esa es exactamente la regla que usará el diagnóstico del [capítulo 22](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html) para decidir qué indicadores merecen atención.

### Práctica (en la terminal): Una nota de un indicador

Vas a calcular el score de un indicador de costo, el de material, con distintos valores actuales, con un programa pequeño que usa la misma función `puntaje` del motor. Está en `cap09/normalizador.py`.

```
# Windows
python -m cap09.normalizador

# macOS y Linux
python3 -m cap09.normalizador
```

La salida es una tabla con siete filas, tres del volumen y cuatro del costo de material. Para probar un valor tuyo, escribe el KPI y el valor actual:

```
# Windows
python -m cap09.normalizador KPI.PROCUREMENT.MATERIAL_UNIT_COST 12.80

# macOS y Linux
python3 -m cap09.normalizador KPI.PROCUREMENT.MATERIAL_UNIT_COST 12.80
```

1. En la fila de 13,50 el score debe ser 40,00: compáralo con la cuenta de la sección «Indicadores que se quieren bajar».
2. Mira las filas de 12,15 y de 11,80: ¿qué score tienen y cuánto es el sobrecumplimiento de cada una?
3. Mira la fila de 15,00 (peor que el umbral malo): ¿qué score tiene y por qué no es negativo?

**Qué observar:** 12,15 es justo el objetivo y da 100,00; 11,80 es mejor que el objetivo y también da 100,00, con 15,56 puntos de sobrecumplimiento que se informan aparte. El valor de 15,00, peor que el umbral malo, se recorta a 0,00. Con el valor de 12,80 la nota sale en 71,11: la regla funciona igual para indicadores que se quieren subir y que se quieren bajar.

## Agregar: del indicador al área y del área a la empresa

Con las notas de los indicadores, el área es una **media ponderada** (*weighted average*): cada nota multiplicada por su peso local y todo sumado. Y la empresa es lo mismo un nivel más arriba:

$$
\text{score}_{\text{área}} = \sum_i w_i \cdot \text{score}_i \qquad\qquad \text{score}_{\text{empresa}} = \sum_j W_j \cdot \text{score}_{\text{área } j}
$$

En Ventas, con los pesos del [capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html):

$$
0{,}40 \times 66{,}67 + 0{,}25 \times 50{,}00 + 0{,}20 \times 66{,}67 + 0{,}15 \times 50{,}00 = 26{,}67 + 12{,}50 + 13{,}33 + 7{,}50 = 60{,}00
$$

El área de Ventas obtiene **60,00**. Compras, con sus cuatro indicadores (ahorro realizado 33,33, costo de material 40,00, entrega del proveedor 62,50 y defectos 60,00), obtiene 0,40 × 33,33 + 0,30 × 40,00 + 0,15 × 62,50 + 0,15 × 60,00 = **43,71**. La empresa completa, con las veinte áreas y sus pesos, obtiene **56,00**.

*Diagrama: **Del indicador al área y del área a la empresa.** Tres niveles. Abajo, los cuatro indicadores de Ventas con su nota (66,67; 50,00; 66,67; 50,00) y su peso local (40, 25, 20 y 15 %). En el medio, el área Ventas con nota 60,00 y peso 15 % en la empresa. A la derecha de Ventas, otras tres áreas como ejemplo: Producción 48,20 con 10 %, Compras 43,71 con 10 % y Ciberseguridad 71,55 con 2 %, y una barra que dice «las demás áreas». Arriba, la empresa con 56,00. Una nota recuerda que el peso de cada área en el promedio es el peso estratégico del capítulo 8.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-4))

La contribución de cada área al puntaje de la empresa es su peso por su nota: Ventas aporta 0,15 × 60,00 = 9,00 puntos; Compras, 0,10 × 43,71 = 4,37; Producción, 0,10 × 48,20 = 4,82. Eso ordena la conversación, porque mira los puntos que cada área deja sobre la mesa (100 menos su nota, por su peso): Ventas pierde 0,15 × 40,00 = 6,00; Compras, 0,10 × 56,29 = 5,63; Producción, 0,10 × 51,80 = 5,18. Compras y Producción tienen las notas más bajas, pero Ventas, por su peso de 15 %, es la que más puntos deja sobre la mesa. Entre las 20 áreas, las notas más bajas son Compras (43,71), Producción (48,20) y Recursos humanos (49,49), y la más alta es Ciberseguridad (71,55).

Un promedio **compensa**: una nota excelente en un área sube el puntaje de la empresa aunque otra esté mal. Para lo que no se debe compensar, como el cumplimiento legal o la seguridad, la especificación usa restricciones y no pesos ([capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html)).

## Datos faltantes: cobertura, score provisional y por qué un faltante no es un cero

Es noviembre de 2026 y el sistema no recibió el volumen de ventas del mes: falló una carga de datos. ¿Qué nota tiene Ventas? Hay tres respuestas posibles, y solo una es honesta:

1. **Tratar el faltante como cero.** Se calcula 0,25 × 50 + 0,20 × 66,67 + 0,15 × 50 = **33,33**. Es el error más común. Un dato que no llegó se vuelve un volumen «malo», y se castiga al área por un problema de los datos.
2. **Ignorar el indicador y dividir entre lo que hay.** Se renormaliza: la suma de pesos con dato es 60 % y la nota es 33,33 / 0,60 = **55,56**. Es una estimación razonable, pero no es la nota de Ventas.
3. **Decir las dos cosas.** El score **oficial** queda **incompleto**, se muestra el **provisional** (55,56) y se informa la **cobertura ponderada** (*weighted coverage*, 60 %), que es la parte del peso que tiene dato.

La regla de la especificación es la tercera: **el grupo solo se publica como completo cuando su cobertura es 100 %**; antes de eso, se muestra el provisional rotulado como provisional y su cobertura. Un faltante no es un cero: «no sé» y «es malo» son dos afirmaciones distintas.

*Diagrama: **Tres maneras de tratar un dato que falta.** Tres columnas para el área Ventas sin el volumen. Izquierda, «faltante como cero»: 33,33, el error, marcado con un aviso. Centro, «provisional renormalizado»: 55,56 con cobertura 60 %, marcado como provisional. Derecha, «oficial»: INCOMPLETO hasta que llegue el dato. Debajo, la nota con el dato completo (60,00) como referencia, y una barra con la cobertura ponderada: 60 % con dato, 40 % sin dato. Un renglón aparte explica que, en la empresa, la cobertura es 94 % y el provisional 55,34.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-5))

El faltante en un área viaja hacia arriba: sin el volumen, la empresa tiene un score corporativo **provisional de 55,34** y una cobertura de **94 %** (Ventas pesa 15 % y su volumen, el 40 % de eso: 6 % de la empresa queda sin dato). La empresa también se rotula como incompleta.

Conviene no confundir un dato **faltante** con un indicador **sin peso**. Los indicadores diagnósticos, de los que se habla en la siguiente sección, no tienen peso a propósito (en el modelo su peso es «nulo»); un indicador con peso al que no llegó su valor es un faltante.

> **Laboratorio interactivo: Scorecard de Alimentos Ejemplo**
>
> Quita el dato de un indicador de Ventas o de Compras y mira, en vivo, el score del área, la cobertura ponderada, el score provisional renormalizado y el score oficial, que queda incompleto. Activa la casilla «tratar el faltante como cero» para ver cuánto se equivoca ese atajo, y mira cómo el faltante llega hasta el score de la empresa.
>
> Datos **sintéticos** de Alimentos Ejemplo: las notas de los indicadores de Ventas y Compras salen de su valor, umbral malo y objetivo con la fórmula de `score.py`; las otras 18 áreas entran con su nota completa. Cobertura = parte del peso que sí tiene dato. Provisional = pesos renormalizados sobre lo que hay. Oficial solo con cobertura de 100 %. Con todo completo: Ventas 60,00 y empresa 56,00.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-lab-2

### Práctica (en la terminal): Un dato faltante en el score de Ventas

Vas a mirar el score del área Ventas con todos sus datos y después sin el volumen. Necesitas el proyecto `evi-ejemplo` con una terminal abierta en su carpeta.

```
# Windows
python -m evi score --area ventas
python -m evi score --area ventas --sin KPI.SALES.VOLUME
python -m evi score --corporativo

# macOS y Linux
python3 -m evi score --area ventas
python3 -m evi score --area ventas --sin KPI.SALES.VOLUME
python3 -m evi score --corporativo
```

La segunda salida debe terminar así:

```
Cobertura ponderada: 60.00 %
Score oficial: INCOMPLETO (falta dato de: KPI.SALES.VOLUME)
Score provisional (pesos renormalizados sobre lo que sí hay): 55.56
```

1. En la primera salida, comprueba a mano el 60,00 con los pesos locales y las notas de cada fila.
2. En la segunda, ¿qué cifra queda en la fila del volumen y qué score oficial muestra el sistema?
3. Repite con otro indicador, por ejemplo `--sin KPI.SALES.CONVERSION`. ¿Cómo cambian la cobertura y el provisional? (Debe dar cobertura de 75 % y provisional de 63,33.)
4. En la tercera salida, mira la columna «Estado» y el score corporativo.

**Qué observar:** el sistema nunca inventa un cero. Con el volumen ausente, el score oficial es INCOMPLETO y la cobertura es 60 %: el 40 % del peso del área no tiene dato. El provisional (55,56) se calcula con los pesos renormalizados sobre lo que sí hay. La regla: cuanto menos pesa el indicador que falta, más se acerca el provisional al oficial (60,00), porque queda menos peso sin medir. Sin ventas por FTE (15 %), el provisional es 61,76; sin la conversión (25 %), 63,33.

## Sobrecumplimiento, indicadores diagnósticos sin peso y el peligro de un KPI en dos scores

Tres decisiones de diseño completan el score, y las tres existen para que el número no se deje manipular ni se confunda con otra cosa.

**El sobrecumplimiento va aparte.** Un volumen de 2.300.000 queda en 100 y se informa un sobrecumplimiento de 16,67 puntos. No se le deja «sumar» sobre 100 porque entonces una sola estrella compensaría a un indicador que está mal. Mostrarlo aparte le permite a la gerencia ver el exceso sin que mueva el promedio.

**Los diagnósticos no tienen peso.** Cada área de Alimentos Ejemplo tiene 4 indicadores estratégicos con peso y 6 **diagnósticos** (*diagnostic indicators*) sin peso. En total, 80 estratégicos y 120 diagnósticos. Los diagnósticos explican por qué se mueve un estratégico (por ejemplo, el tiempo de respuesta explica la retención), pero no entran al puntaje. Así el score no se infla con decenas de indicadores y cada **KPI** (*Key Performance Indicator*, indicador clave) con peso tiene una razón explícita. Un diagnóstico puede pasar a estratégico, pero eso es un cambio de **estructura**: crea una nueva revisión y obliga a repartir de nuevo los pesos del grupo.

**Un KPI no pertenece a dos scores.** Si el OTIF (*On Time In Full*, el porcentaje de pedidos entregados completos y a tiempo) entrara al puntaje de Logística y también al de Servicio al cliente, la entrega pesaría dos veces en el puntaje de la empresa: su desempeño se contaría dos veces y subiría su peso real sin que nadie lo hubiera acordado. La versión inicial de la especificación (P0, *priority zero*, la prioridad más alta: lo que la primera versión debe cumplir) lo **prohíbe** para evitar la doble ponderación. Si un indicador es compartido de verdad, como el **churn** (*customer churn*, la tasa de clientes que dejan de comprar), se exigen asignaciones explícitas y revisión (el [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) estudia cómo repartirlo y el [capítulo 14](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html) trata el OTIF y otros indicadores compartidos).

*Diagrama: **Un KPI en dos scores cuenta doble.** A la izquierda, el caso correcto: el OTIF vive solo en el área de Logística y distribución (peso del área 5 %, peso local 30 %, peso global 1,50 %). A la derecha, el caso que se prohíbe: el mismo OTIF aparece también en Servicio al cliente (peso del área 8 %, peso local supuesto de 15 %, peso global 1,20 %), y su peso real en la empresa pasa a 2,70 %, casi el doble de lo acordado, sin que ningún comité lo haya decidido. Una nota aclara que el segundo peso es hipotético y está para ilustrar el problema.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-6))

Queda el mayor peligro, que no es técnico. En 1975 el economista británico Charles Goodhart (a quien el [capítulo 7](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html) ya presentó) escribió, a propósito de la política monetaria del Reino Unido, que cualquier regularidad estadística observada tiende a romperse cuando se la presiona con fines de control. La frase que se hizo famosa, *cuando una medida se convierte en un objetivo, deja de ser una buena medida*, es una paráfrasis posterior (la antropóloga Marilyn Strathern la citó en 1997). Es la **ley de Goodhart** (*Goodhart's law*). Si el bono de la gerencia de compras depende de que el score de Compras suba, Compras puede subirlo con un cambio de proveedores que mejora el costo de material y empeora la calidad. Tres medidas ayudan: mantener los **diagnósticos** visibles para ver los efectos laterales, tratar los riesgos como **restricciones** y recordar que **un score es una convención acordada, no una medida del valor**. El valor, en dinero, lo da la sensibilidad del capítulo siguiente.

> **Un caso real.** Una empresa de consumo masivo de la región publicó durante un año un score trimestral por área con una escala de 0 a 100. En el segundo trimestre, tres áreas tenían indicadores sin dato por un cambio de sistema, y el tablero los mostraba como cero: el score de la empresa cayó diez puntos y la dirección convocó a una reunión de crisis. Cuando se revisó el cálculo, el desempeño real no había cambiado: lo que había cambiado era la cobertura. Desde entonces el tablero muestra siempre dos números juntos, el score y la cobertura, y publica como oficial solo lo que tiene el 100 % de sus datos.

> **En la práctica.** En una **hoja de cálculo**, el score de un área suele armarse con una fórmula de suma ponderada, y una celda vacía dentro de una multiplicación se comporta como un cero: el dato que no llegó baja la nota sin avisar. Los tableros de **Power BI** y de otras herramientas muestran el score que reciben; si el cálculo no distingue «sin dato» de «cero», el tablero tampoco lo hará. Un motor como el de `evi-ejemplo` hace explícitas esas reglas (dirección, umbral malo, objetivo, recorte, cobertura) y deja que los tableros solo las muestren.

La idea clave: **Un score es una convención acordada, no una medida del valor: se publica completo o se rotula como provisional.**

### Pruébate

- **El volumen actual es 2.000.000 con umbral malo de 1.600.000 y objetivo de 2.200.000. ¿Qué nota tiene y qué significa?**
  Respuesta: 66,67. Es la posición en la regla entre el umbral malo y el objetivo, no un porcentaje de cumplimiento.
- **¿Por qué el costo de material, 13,50 con umbral malo 14,40 y objetivo 12,15, no necesita otra fórmula?**
  Respuesta: Porque en un indicador que se quiere bajar el umbral malo es mayor que el objetivo, y los dos signos negativos se cancelan: (13,50 − 14,40) / (12,15 − 14,40) = 0,40, o sea 40,00.
- **Un indicador llega a 2.300.000 de volumen. ¿Qué nota recibe y qué pasa con el exceso?**
  Respuesta: 100: el recorte lo deja en el tope. El exceso (16,67 puntos) se informa aparte como sobrecumplimiento.
- **A Ventas le falta el volumen. ¿Por qué tratarlo como cero es un error?**
  Respuesta: Porque convierte un dato que no llegó en un valor «malo»: la nota sería 33,33 y castigaría al área por un problema de los datos. Se publica el provisional (55,56), la cobertura (60 %) y el oficial queda incompleto.
- **¿Qué diferencia hay entre un indicador diagnóstico y uno con dato faltante?**
  Respuesta: El diagnóstico no tiene peso a propósito y no entra al score; el faltante sí tiene peso, pero no llegó su valor.
- **¿Por qué un KPI no debe pertenecer a dos scores?**
  Respuesta: Porque su desempeño se contaría dos veces y su peso real en la empresa sería mayor que el acordado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **normalización mínimo-máximo** (*min-max scaling*) y en qué se parece a la fórmula del score?
   Pista: busca «feature scaling min-max normalization».
2. ¿Qué es la **escala de Likert** y por qué promediar sus respuestas es discutible?
   Pista: busca «Likert scale ordinal interval».
3. ¿Qué es un **semáforo** (verde, amarillo, rojo) en un tablero y cómo se eligen sus umbrales?
   Pista: busca «RAG status thresholds KPI».
4. ¿Qué distingue una **media aritmética** de una **media geométrica**, y por qué un índice compuesto a veces usa la segunda?
   Pista: busca «composite indicators geometric aggregation».

### Para saber más

- [Ley de Goodhart (inglés)](https://en.wikipedia.org/wiki/Goodhart%27s_law) · lectura
- [Normalización de características: escalado mínimo-máximo (inglés)](https://en.wikipedia.org/wiki/Feature_scaling) · lectura
- [Datos faltantes (inglés)](https://en.wikipedia.org/wiki/Missing_data) · lectura
- [Cuadro de mando integral (inglés)](https://en.wikipedia.org/wiki/Balanced_scorecard) · lectura
- [Media aritmética ponderada (inglés)](https://en.wikipedia.org/wiki/Weighted_arithmetic_mean) · lectura
