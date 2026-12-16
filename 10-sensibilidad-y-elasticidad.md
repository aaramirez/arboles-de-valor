---
titulo: "Sensibilidad, elasticidad y el gráfico de tornado"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 10 de 23"
url: https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sensibilidad, elasticidad y el gráfico de tornado

*Sebastián Prieto, de compras, pide inversión para bajar el costo de material; el gerente comercial pide inversión para subir el precio. Valeria Saavedra necesita saber, antes de decidir, cuánto mueve el EBITDA un cambio de 1 % en cada inductor. Este capítulo enseña a calcularlo sin derivadas a mano, a presentarlo como gráfico de tornado y a reconocer dónde la sensibilidad deja de ser cierta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html.

Alimentos Ejemplo tiene 19 entradas en su árbol y un presupuesto de esfuerzo limitado. El gerente de ventas dice que subir el precio es lo mejor; Sebastián Prieto, el gerente de compras, dice que bajar el costo de material; la directora de recursos humanos, que reducir la rotación. Valeria Saavedra, la directora financiera, no quiere opiniones: quiere un número comparable. Este capítulo responde la pregunta de la empresa: **¿dónde está la palanca, cuánto vale y hasta dónde se puede confiar en esa cifra?** (Los pesos del [capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html) dicen qué importa; aquí se mide cuánto vale.)

*Este capítulo usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) y en su `README.md`). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

## La palanca: por qué subir el precio un 1 % vale cinco veces más que bajar un 1 % los gastos fijos

> **Imagínalo así.** Piensa en una balanza de cocina con distintos brazos. Empujar 1 cm el brazo largo mueve la aguja cinco veces más que empujar 1 cm el brazo corto. La **sensibilidad** (*sensitivity*) de un inductor es la longitud de su brazo: cuánto se mueve el EBITDA por cada empujón del mismo tamaño. No dice que el brazo largo sea más fácil de empujar (subir el precio 1 % puede ser mucho más difícil que bajar 1 % el costo de la luz) ni que valga la pena. Dice cuánto rinde el empujón si se logra.

El resultado que se mueve en todo el capítulo es el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización): lo que queda de los ingresos después del costo de ventas y de los gastos operativos.

Con el modelo de Alimentos Ejemplo (ingresos de 100 millones, **COGS** (*Cost of Goods Sold*, costo de ventas) de 60, **OPEX** (*Operating Expenses*, gastos operativos) de 20, EBITDA de 20) y moviendo un solo inductor un 1 % mientras los demás se quedan quietos:

| Si mejora 1 % | Efecto en el EBITDA |
|---|---|
| Precio neto sube | +1.000.000 |
| Los tres costos variables unitarios bajan (material, producción, logística) | +510.000 |
| Clientes activos suben (o frecuencia, o unidades por pedido) | +490.000 cada uno |
| Todos los gastos operativos (OPEX) bajan | +200.000 |
| Las dos partidas fijas del costo de ventas bajan | +90.000 |
| Rotación de personal baja 1 punto porcentual (de 20 % a 19 %) | +100.000 |

El precio vale cinco veces lo que vale bajar un 1 % todo el OPEX (1.000.000 contra 200.000). Mirado de otro modo: un 1 % de precio es el 5 % del EBITDA y un 1 % de OPEX es el 1 %.

*Diagrama: **La palanca de cada inductor.** Barras horizontales con el cambio del EBITDA de Alimentos Ejemplo ante una mejora de 1 %, de mayor a menor: precio neto +1.000.000; los tres costos variables unitarios +510.000 (material 270.000, producción 180.000, logística 60.000); clientes, frecuencia y unidades por pedido +490.000 cada uno; todo el OPEX +200.000; rotación −1 pp +100.000; costos fijos del COGS +90.000. Una marca señala que el precio es cinco veces el OPEX. Una nota recuerda que son efectos aislados, con todo lo demás quieto.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-1))

¿Por qué el precio, con apenas un 1 %, vale tanto? Porque cada dólar que sube el precio llega **íntegro** al EBITDA: no tiene un costo variable pegado. Un cliente adicional trae su ingreso pero también lo que cuesta atenderlo (25,50 dólares de costo variable por unidad), y solo deja la contribución unitaria de 24,50. El 1 % del volumen son 20.000 unidades por 24,50, es decir 490.000, y no un millón.

Hay un detalle que conviene saber, porque circula una versión simplificada de este ejemplo en la que **todo** el costo de ventas es variable. En esa versión el volumen +1 % vale 400.000 (el 1 % de 40 millones de margen) y bajar 1 % los costos variables, 600.000. En Alimentos Ejemplo, 9 de los 60 millones del costo de ventas son fijos, así que el volumen vale **490.000** y los costos variables unitarios **510.000**. La cuenta cambia porque cambia la clasificación entre variable y fija, la misma que se explicó en el [capítulo 2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html). Con otra clasificación, otro tornado.

## Derivada parcial y elasticidad, con números de Alimentos Ejemplo

La **derivada parcial** (*partial derivative*) de una función de varias variables dice cuánto cambia la función cuando una sola variable se mueve y las otras se quedan fijas. Para el EBITDA es una pendiente: **dólares de EBITDA por cada unidad de la entrada**. Si el precio sube un dólar (de 50 a 51) y se venden 2.000.000 de unidades, el EBITDA sube 2.000.000 dólares:

$$
\frac{\partial\,\text{EBITDA}}{\partial\,\text{precio}} = \text{unidades} = 2.000.000 \ \text{USD por cada USD de precio}
$$

Para el costo de material la derivada es −2.000.000 (por cada dólar que sube el costo por unidad, el EBITDA baja dos millones), y para los clientes activos es 245 dólares por cliente (cada cliente trae 5 pedidos × 2 unidades × 24,50 de contribución).

El problema de la derivada es que **tiene unidades**: dólares por dólar, dólares por cliente. Comparar la de un precio con la de un cliente no tiene sentido. La **elasticidad** (*elasticity*) arregla eso con una receta: se multiplica la derivada por el valor de la entrada y se divide entre el EBITDA, de modo que todo queda en porcentajes:

$$
E_i = \frac{\partial\,\text{EBITDA}}{\partial x_i} \cdot \frac{x_i}{\text{EBITDA}}
$$

En palabras: **cuántos por ciento cambia el EBITDA cuando la entrada cambia un 1 %**. Con los números de Alimentos Ejemplo:

| Entrada | Derivada | Valor base | Elasticidad |
|---|---|---|---|
| Precio neto | 2.000.000 | 50 | 2.000.000 × 50 / 20.000.000 = **5,00** |
| Clientes activos | 245 | 200.000 | 245 × 200.000 / 20.000.000 = **2,45** |
| Costo de material | −2.000.000 | 13,50 | −2.000.000 × 13,50 / 20.000.000 = **−1,35** |

Una elasticidad de 5,00 se lee «un 1 % más de precio mueve el EBITDA un 5 %», que son los 1.000.000 de la tabla anterior sobre 20 millones. La de los clientes (2,45) dice que un 1 % de clientes mueve el EBITDA un 2,45 %, y la del costo de material (−1,35), que un 1 % más de costo lo baja un 1,35 %. La elasticidad del precio es 5 porque equivale a ingresos / EBITDA (100 / 20):.

*Diagrama: **De la pendiente a la elasticidad.** Una gráfica del EBITDA (eje vertical, de 19 a 21 millones) contra el precio neto (eje horizontal, de 49,50 a 50,50 dólares) con una recta que pasa por el punto base (50; 20 millones). Se marca un segundo punto: precio 50,50 con EBITDA 21 millones. La pendiente, 2.000.000 por dólar, se dibuja como un triángulo: avanzar 50 centavos y subir un millón. Debajo, la receta de la elasticidad en tres pasos: pendiente × precio / EBITDA = 2.000.000 × 50 / 20.000.000 = 5,00. Una nota aclara que la elasticidad es un cambio porcentual del EBITDA por cada 1 % de la entrada.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-2))

Un cuidado de vocabulario: la «elasticidad» de este capítulo es la del **EBITDA respecto de un inductor**. La **elasticidad de la demanda** (*price elasticity of demand*), que mide cómo cambia lo que compran los clientes cuando cambia el precio, es otra cosa, y el economista Alfred Marshall la definió en sus *Principles of Economics* de 1890. La última sección vuelve sobre ella, porque es lo que el modelo no ve.

## Diferencias centrales: calcular la elasticidad perturbando el modelo hacia arriba y hacia abajo

Derivar a mano cada fórmula no escala: el árbol de Alimentos Ejemplo tiene 16 fórmulas y la empresa real, miles. El motor hace algo más simple: **perturba el modelo y mira**. Toma la entrada, la sube una fracción pequeña $h$ (por ejemplo 1 %), evalúa el modelo completo y anota el EBITDA. Después la baja $h$ y repite. La elasticidad se estima con las dos evaluaciones, a la manera de una **diferencia central** (*central difference*):

$$
E_i \approx \frac{\text{EBITDA}\big(x_i(1+h)\big) - \text{EBITDA}\big(x_i(1-h)\big)}{2h \cdot \text{EBITDA}_{\text{base}}}
$$

En palabras: **la diferencia entre lo que pasa hacia arriba y hacia abajo, dividida entre el tamaño total del salto.** Con el precio y $h = 1\ \%$: EBITDA sube a 21.000.000 con +1 % y baja a 19.000.000 con −1 %; la diferencia es 2.000.000 y se divide entre 2 × 0,01 × 20.000.000 = 400.000: da **5,00**.

Cuando la entrada es una razón y el cambio se hace en **puntos porcentuales** (modo `pp`, que se explica en la sección siguiente), el salto $h$ no es una fracción del valor sino un número de puntos, y el denominador cambia: en lugar de $2h$ se usa **2h dividido entre el valor base** de la entrada, $2h / x_0$. Con la rotación (base 0,20) y $h = 1$ pp = 0,01, queda $2 \times 0{,}01 / 0{,}20 = 0{,}10$: el EBITDA cambia −200.000 entre los dos escenarios, eso es −1 % del EBITDA, y −1 % / 0,10 da la elasticidad de **−0,10**.

*Diagrama: **Perturbar el modelo hacia arriba y hacia abajo.** Cinco pasos de izquierda a derecha con el precio neto de Alimentos Ejemplo. Uno: el modelo base con precio 50 y EBITDA de 20.000.000. Dos: escenario hacia arriba, precio 50,50 (+1 %), el motor evalúa todo el árbol y da 21.000.000. Tres: escenario hacia abajo, precio 49,50 (−1 %), da 19.000.000. Cuatro: se restan, 21.000.000 − 19.000.000 = 2.000.000. Cinco: se divide entre 2 × h × EBITDA base = 400.000 y da la elasticidad, 5,00. Debajo, una nota: las demás entradas no se tocan, y la base nunca se modifica. Una segunda nota recuerda que en modo pp (una razón como la rotación) el denominador es 2h dividido entre el valor base: 2 × 0,01 / 0,20 = 0,10.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-3))

Hacia delante (solo +h) o hacia el centro (±h) dan lo mismo mientras el resultado sea una línea recta de la entrada, y en el EBITDA de Alimentos Ejemplo lo es: cada entrada, sola, entra de forma lineal. Pero hay resultados que **no** son rectas. El **margen EBITDA** (EBITDA sobre ingresos) es un cociente: con el precio +1 % es 21 / 101 = 20,79 % (+0,79 pp), y con −1 % es 19 / 99 = 19,19 % (−0,81 pp). Los dos lados no son simétricos, y la diferencia central, que los promedia, estima la pendiente mejor que mirar solo hacia un lado. El laboratorio de abajo te deja comprobarlo.

La especificación pone tres condiciones para publicar una elasticidad: la entrada y el EBITDA base **no pueden ser cero** (no hay un cambio porcentual sobre cero), **los dos escenarios tienen que ser válidos** (si bajar la rotación 5 puntos la deja negativa, no hay elasticidad), y hay que **decir el h y el sentido** que se usó.

*Esta sección tiene código; si no programas, lee el párrafo anterior y salta al laboratorio.* En `evi-ejemplo`, `sensibilidad.py` hace exactamente eso con una división:

```
arriba = motor.ebitda_de(modelo, [Override(nodo.id, modo, h)])
abajo = motor.ebitda_de(modelo, [Override(nodo.id, modo, -h)])
elasticidad = ((arriba - abajo) / ebitda0) / (delta_x / x0)
```

## Porcentaje relativo contra puntos porcentuales: de 20 % a 15 % son −5 pp, no −5 %

Hay entradas que son montos o precios (50 dólares, 6 millones) y entradas que son **razones** (la rotación es 0,20). A una razón se le puede aplicar un cambio de dos maneras que parecen iguales y no lo son:

- **Relativo:** −5 % de 20 % es 20 % × 0,95 = **19 %**. Se baja una veintena de lo que había.
- **Puntos porcentuales** (*percentage points*, pp): −5 pp de 20 % es 20 % − 5 % = **15 %**. Se resta cinco unidades de la razón.

Pasar de 20 % a 15 % es una baja de **5 pp**, que como cambio relativo es −25 %. Decir «bajó 5 %» sin aclarar puede querer decir cualquiera de las dos, y en dinero la diferencia es grande. En el motor de Alimentos Ejemplo, con 1.000 empleados cubiertos y 10.000 dólares de costo de reemplazo por persona que se va:

| Cambio de la rotación | Rotación final | Empleados que se van | Gasto de reemplazo | Cambio del EBITDA |
|---|---|---|---|---|
| Relativo, −5 % | 19 % | 190 | 1.900.000 | +100.000 |
| Puntos porcentuales, −5 pp | 15 % | 150 | 1.500.000 | **+500.000** |

Cinco veces de diferencia por una sola palabra. Por eso el modelo guarda el cambio en puntos porcentuales como −0,05 y por eso, para una razón, el motor exige decir el modo: `--pp` o `--rel`. En el tornado hay una consecuencia: **el precio se perturba en porcentaje relativo y la rotación en puntos porcentuales**, así que las dos barras no están en la misma unidad. Un punto porcentual de rotación (de 20 % a 19 %) es un cambio relativo del 5 % de la razón, y eso es lo que explica que valga 100.000 y no 20.000.

*Diagrama: **Dos maneras de bajar la rotación.** Una escala horizontal de rotación de 25 % a 10 %. En la parte de arriba, la base en 20 %. Una flecha corta hacia 19 % lleva la etiqueta «−5 % relativo: 20 % × 0,95», con el cambio del EBITDA +100.000. Una flecha larga hacia 15 % lleva «−5 pp: 20 % − 5 pp», con +500.000. Abajo, la regla: de 20 % a 15 % son −5 pp, que son −25 % relativos; el motor guarda −0,05 y el modo (`percentagePoints`) decide qué se hace con ese número.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-4))

### Práctica (en la terminal): Cinco puntos contra cinco por ciento

Vas a bajar la rotación de Alimentos Ejemplo de las dos maneras y a comparar el EBITDA. Necesitas el proyecto `evi-ejemplo` con una terminal abierta en su carpeta.

```
# Windows
python -m evi escenario --pp KPI.HR.TURNOVER=-0.05
python -m evi escenario --rel KPI.HR.TURNOVER=-0.05

# macOS y Linux
python3 -m evi escenario --pp KPI.HR.TURNOVER=-0.05
python3 -m evi escenario --rel KPI.HR.TURNOVER=-0.05
```

1. En cada salida, mira la tabla de entrada: la columna «Escenario» debe decir 0.1500 con `--pp` y 0.1900 con `--rel`.
2. Mira el delta del EBITDA: +500.000 con `--pp` y +100.000 con `--rel`.
3. Mira el camino de propagación hasta el EBITDA: ¿por qué nodos pasa el cambio?

**Qué observar:** el mismo número, −0,05, produce dos escenarios distintos según el modo. Con `--pp` la rotación pasa de 20 % a 15 % y el EBITDA sube 500.000 (2,5 % del EBITDA base); con `--rel` pasa de 20 % a 19 % y sube 100.000. El camino es el mismo: rotación, gasto de reemplazo, personal administrativo, OPEX y EBITDA.

## El gráfico de tornado y el ranking de inductores

Con todas las sensibilidades calculadas hace falta mostrarlas para decidir. El **gráfico de tornado** (*tornado chart*) es un gráfico de barras horizontales, una por entrada, con dos lados: a la izquierda el efecto de empeorar la entrada y a la derecha el efecto de mejorarla. Se ordenan de la barra más larga (arriba) a la más corta (abajo), y la figura queda con forma de embudo o de tornado. Se lee de un vistazo qué entradas dominan el resultado.

Con un cambio de ±1 %, el tornado de Alimentos Ejemplo queda así, por impacto sobre el EBITDA (en dólares) y elasticidad:

| Entrada | Impacto de +1 % o +1 pp | Elasticidad |
|---|---|---|
| Precio neto | +1.000.000 | 5,00 |
| Clientes activos | +490.000 | 2,45 |
| Frecuencia de compra | +490.000 | 2,45 |
| Unidades por pedido | +490.000 | 2,45 |
| Costo de material | −270.000 | −1,35 |
| Costo variable de producción | −180.000 | −0,90 |
| Rotación (+1 pp) | −100.000 | −0,10 |
| Gasto comercial, fijo de producción, costo variable logístico | −60.000 cada uno | −0,30 |

Las tres entradas del volumen empatan en el segundo lugar porque el volumen es el producto de clientes por frecuencia por unidades por pedido: subir cualquiera de las tres un 1 % sube el volumen un 1 %. El tornado también muestra que de las 19 entradas, siete tienen un impacto de 100.000 o más y doce quedan por debajo.

*Diagrama: **El tornado de Alimentos Ejemplo.** Barras a ambos lados de una línea central, una fila por entrada y con una perturbación de 1 %: a la derecha, el cambio que mejora el EBITDA y a la izquierda el que lo empeora, del mismo largo porque cada entrada, sola, mueve el EBITDA en línea recta. De arriba abajo: precio neto 1.000.000; clientes, frecuencia y unidades por pedido 490.000 cada uno; costo de material 270.000; costo variable de producción 180.000; rotación 100.000 por punto porcentual; gasto comercial, fijo de producción y costo variable de logística 60.000 cada uno; nómina administrativa y tecnología 30.000 cada una. Una nota recuerda que el precio y la rotación no están en la misma unidad: 1 % relativo contra 1 pp.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-5))

Un ranking con el mismo 1 % para todos es un buen primer filtro y tiene tres límites. Primero, mueve cada entrada la **misma cantidad relativa**, aunque en la vida real unas se mueven mucho y otras apenas: el precio puede moverse 2 % con dificultad y el costo de material 10 % con una buena negociación. Por eso el análisis de decisión usa rangos **realistas** para cada entrada (lo que se podría lograr), y eso ya es la participación de oportunidad del [capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html). Segundo, el tornado suma nada: los impactos de varios cambios a la vez tienen interacciones ([capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html)). Tercero, no distingue lo fácil de lo difícil ni lo que cuesta.

> **Laboratorio interactivo: Tornado en vivo**
>
> Elige el tamaño de la perturbación (de 0,5 % a 10 %) y mira cómo el motor mueve las 19 entradas de Alimentos Ejemplo, una por una, hacia arriba y hacia abajo. El gráfico se reordena y muestra el impacto en dólares; cambia el resultado entre EBITDA y margen EBITDA para ver cuándo los dos lados dejan de ser simétricos, y pulsa una barra para ver su camino hasta el EBITDA.
>
> Alimentos Ejemplo, base anual en USD (datos sintéticos). Cada entrada se mueve sola, hacia arriba y hacia abajo, y las demás quedan quietas. Con h = 1 % y EBITDA obtienes los números de `python -m evi sensibilidad --h 0.01`. El EBITDA es una línea recta de cada entrada, así que sus dos lados son iguales; el margen EBITDA es un cociente y no.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-lab-1

### Práctica (en la terminal): El tornado del motor

Vas a correr la sensibilidad de `evi-ejemplo` con dos tamaños de perturbación y a comparar. Necesitas el proyecto con una terminal abierta en su carpeta.

```
# Windows
python -m evi sensibilidad --h 0.01
python -m evi sensibilidad --h 0.05

# macOS y Linux
python3 -m evi sensibilidad --h 0.01
python3 -m evi sensibilidad --h 0.05
```

La primera salida empieza así (abreviada):

```
Entrada                             Unidad                  Base  Modo  Impacto en EBITDA (+h)  Elasticidad  Tornado
KPI.PRICING.NET_PRICE               USD/unit               50.00  rel            +1,000,000.00         5.00  +##############################
KPI.SALES.ACTIVE_CUSTOMERS          customer          200,000.00  rel              +490,000.00         2.45  +##############
```

1. Con `--h 0.01`, busca la fila de rotación: ¿qué modo (`rel` o `pp`) usa y qué impacto tiene?
2. Con `--h 0.05`, ¿por cuánto se multiplican los impactos? ¿Cambia la elasticidad?
3. ¿Qué filas tienen la misma cifra en la primera salida? ¿Qué tienen en común?

**Qué observar:** el precio y la rotación no se perturban en la misma unidad: el precio, en porcentaje relativo, y la rotación, en puntos porcentuales (modo `pp`). Con `--h 0.05` los impactos se multiplican por cinco (el precio pasa a +5.000.000 y la rotación a −500.000 por 5 pp) y la elasticidad no cambia, porque en este modelo cada entrada, sola, mueve el EBITDA en línea recta. La rotación, con un impacto de −100.000 por punto, tiene una elasticidad de −0,10 porque ese punto es el 5 % de una rotación de 20 %. Las tres entradas del volumen empatan en +490.000.

## Apalancamiento operativo y lo que el modelo no ve: la elasticidad de la demanda y la capacidad

El **apalancamiento operativo** (*operating leverage*) mide cuánto se amplifica un cambio de las ventas al llegar a la ganancia operativa cuando hay costos fijos. El **grado de apalancamiento operativo** es la contribución total dividida entre la ganancia operativa. En Alimentos Ejemplo la contribución total (ingresos menos costos variables) es 100 − 51 = 49 millones y el EBITDA es 20, así que:

$$
\text{grado de apalancamiento} = \frac{49}{20} = 2{,}45
$$

Es exactamente la elasticidad del volumen: un 1 % más de unidades vendidas mueve el EBITDA un 2,45 %. Los costos fijos son la razón: 29 de los 49 millones de contribución se van en costos fijos (9 de producción y logística y 20 de OPEX), y solo lo que sobra, 20, llega al EBITDA. Cuanto más cerca del **punto de equilibrio operativo** (*break-even point*: el nivel de ventas en que el EBITDA sería cero) está la empresa, más se amplifica el cambio.

Todo lo anterior supone que **lo demás se queda quieto**. Tres cosas del mundo real rompen ese supuesto:

1. **La demanda reacciona.** Si el precio sube un 1 % y los clientes compran menos, los 1.000.000 se encogen. Se puede medir con una **elasticidad de la demanda** $\varepsilon$: la caída del volumen en porcentaje por cada 1 % de aumento del precio. Con un +1 % de precio, la contribución unitaria pasa de 24,50 a 25,00, así que el volumen puede caer hasta un 2 % (1 − 24,50 / 25,00) antes de perder EBITDA: el punto de equilibrio de la demanda es $\varepsilon = 2{,}0$. Con una elasticidad de 1,0 el aumento de precio aún deja +500.000; con 3,0, **destruye** 500.000. Con un aumento de 5 % el equilibrio baja a 1,85, porque el volumen se pierde sobre un margen mayor.
2. **La capacidad limita.** Si el precio baja para ganar volumen, el modelo cree que la fábrica puede producir lo que haga falta. La planta tiene un tope, y por encima de él no hay más ventas, hay pedidos sin atender.
3. **Las entradas interactúan.** Cambios simultáneos se afectan entre sí (más clientes con más precio), y el impacto conjunto no es la suma de los aislados. El capítulo [11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html) lo trata, y el [12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html) enseña a estimar una elasticidad de la demanda con datos en lugar de suponerla.

*Diagrama: **Cuándo subir el precio deja de convenir.** Una gráfica del cambio del EBITDA (eje vertical, de +1.000.000 a −500.000) contra la elasticidad de la demanda ε (eje horizontal, de 0 a 3), para un aumento de precio de 1 %. Una recta baja desde +1.000.000 con ε = 0, pasa por +500.000 con ε = 1, cruza el cero en ε = 2,0 (punto de equilibrio, marcado) y llega a −500.000 con ε = 3. La zona de la izquierda, «subir el precio convendría», y la de la derecha, «subir el precio destruye EBITDA». Debajo, una nota: con +5 % de precio, el punto de equilibrio es ε = 1,85.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-6))

Por eso la sensibilidad es un **mapa de palancas** y no un pronóstico. Dice dónde mirar primero y cuánto vale cada empujón con el modelo tal como está, pero no sabe que los clientes se van si el precio sube, ni que la fábrica no da para más. La sensibilidad vale mientras el modelo valga.

*Esta sección tiene código; si no programas, lee el párrafo anterior y salta a la práctica.* El programa de la práctica usa el motor tal cual: sube el precio y, a la vez, mueve los clientes activos con una elasticidad supuesta, y busca por **bisección** (*bisection*: se prueba el punto medio de un intervalo, se descarta la mitad donde no está la solución y se repite hasta acercarse) la elasticidad de equilibrio.

> **Laboratorio interactivo: Precio contra volumen**
>
> Cambia el precio y activa una demanda elástica: arrastra la elasticidad de la demanda y mira el EBITDA en la curva. Verás desde qué elasticidad una subida de precio destruye EBITDA (el punto de equilibrio) y, si activas el tope de capacidad, por qué bajar el precio para ganar volumen también tiene un límite.
>
> Modelo de Alimentos Ejemplo (datos sintéticos): 2.000.000 de unidades, precio 50, costos variables 25,50 por unidad y costos fijos de 29 millones (9 de producción y logística y 20 de OPEX). Si el precio cambia p, el volumen cambia −ε × p. Es una demanda de juguete a propósito: el motor solo mueve el precio y los clientes, como en `python -m cap10.precio_y_demanda`.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-lab-2

### Práctica (en la terminal): El punto de equilibrio de una subida de precio

Vas a correr un programa que sube el precio un 1 % y hace que los clientes activos reaccionen con una elasticidad de la demanda, y a ver desde qué elasticidad el EBITDA baja. Está en `cap10/precio_y_demanda.py`. Necesitas el proyecto con una terminal abierta en su carpeta.

```
# Windows
python -m cap10.precio_y_demanda
python -m cap10.precio_y_demanda 0.05

# macOS y Linux
python3 -m cap10.precio_y_demanda
python3 -m cap10.precio_y_demanda 0.05
```

La primera salida incluye esta tabla (abreviada: la real tiene siete filas, con pasos de 0,5):

```
ε (elasticidad de la demanda)       Clientes      Δ EBITDA (USD)
0                                    200,000       +1,000,000.00
1                                    198,000         +500,000.00
2                                    196,000               +0.00
3                                    194,000         -500,000.00
```

1. Con +1 % de precio, ¿en qué elasticidad el EBITDA queda igual? ¿Coincide con el 2,0 del texto?
2. Corre el programa con `0.05` (+5 % de precio): ¿cuál es ahora el punto de equilibrio?
3. Con ε = 0 el cambio es +1.000.000: ¿de dónde sale ese valor en la tabla de sensibilidades?

**Qué observar:** con ε = 0 (nadie compra menos) se recupera el +1.000.000 del tornado, y con ε = 2,0 el aumento de precio se come exactamente su propio beneficio. Con +5 % el punto de equilibrio baja a 1,8519. Por eso los resultados de la sensibilidad se leen como «si nadie reacciona»: el programa muestra lo que cuesta suponerlo cuando la demanda sí reacciona. Aquí la reacción se modela moviendo solo los clientes activos, un modelo simple y a propósito.

> **Un caso real.** **Caso ilustrativo (inventado, sin cifras de una empresa real).** Un fabricante de alimentos de la región decidió subir sus precios porque su análisis de sensibilidad mostraba que el precio era la palanca más grande. La sensibilidad estaba bien calculada, pero suponía que el volumen no cambiaba. Los clientes de menor tamaño, las tiendas de barrio, redujeron sus pedidos más de lo previsto y las cadenas negociaron descuentos de compensación. El EBITDA mejoró mucho menos de lo previsto. Cuando repitieron el análisis, calcularon un punto de equilibrio de la elasticidad de la demanda para cada segmento y lo compararon con la elasticidad que habían medido en subidas anteriores: en las tiendas de barrio quedaba por encima. Aprendieron que el tornado dice dónde mirar y que la decisión pide además la reacción del mercado.

> **En la práctica.** El análisis de sensibilidad se hace hoy con herramientas corrientes. En **Excel**, una *tabla de datos* (*data table*) sustituye distintos valores de una o dos entradas en una fórmula y muestra cómo cambia cada resultado; es el tornado hecho a mano. En **Power BI Desktop**, un *parámetro* (*what-if parameter*) guarda una variable que el lector mueve con un control deslizante y ve cómo cambia un gráfico, que es el mismo gesto del laboratorio de este capítulo. En los dos casos el cálculo es el del motor del curso (cambiar una entrada, recalcular y comparar) y el cuidado también: se calcula con el modelo tal cual, y el modelo no sabe cómo reacciona el mercado.

La idea clave: **La sensibilidad dice dónde está la palanca, pero solo dentro del rango en que el modelo es cierto.**

### Pruébate

- **¿Por qué un 1 % más de clientes vale 490.000 y no 1.000.000 como un 1 % más de precio?**
  Respuesta: Porque cada cliente adicional trae su ingreso pero también sus costos variables: solo aporta la contribución unitaria de 24,50 dólares por unidad. El precio no trae costo pegado.
- **La elasticidad del precio es 5,00. ¿Qué quiere decir?**
  Respuesta: Que un 1 % más de precio mueve el EBITDA un 5 %, es decir, 1.000.000 sobre 20 millones, si todo lo demás queda quieto.
- **¿Qué se hace en una diferencia central?**
  Respuesta: Se evalúa el modelo con la entrada subida y bajada una fracción h, se restan los resultados y se divide entre 2·h·EBITDA base.
- **La rotación pasa de 20 % a 15 %. ¿Cuántos puntos porcentuales y cuánto en cambio relativo?**
  Respuesta: Son −5 pp, que equivalen a −25 % relativo. Decir «5 %» sin aclarar es ambiguo, y en dinero la diferencia es 500.000 contra 100.000.
- **¿Por qué el precio y la rotación no están en la misma unidad en el tornado?**
  Respuesta: El precio se perturba en porcentaje relativo y la rotación, que es una razón, en puntos porcentuales.
- **¿Desde qué elasticidad de la demanda subir el precio un 1 % destruye EBITDA en Alimentos Ejemplo?**
  Respuesta: Desde 2,0: es la caída de volumen (2 %) que se come exactamente el aumento de la contribución unitaria, de 24,50 a 25,00.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **regla de la cadena** y cómo ayuda a derivar el EBITDA respecto de una entrada profunda del árbol?
   Pista: busca «chain rule partial derivative».
2. ¿Qué diferencia hay entre una **sensibilidad local** (una entrada a la vez) y una **global** (todas a la vez, con muestreo)?
   Pista: busca «global sensitivity analysis Sobol indices».
3. ¿Qué es la **elasticidad arco** frente a la elasticidad puntual?
   Pista: busca «arc elasticity midpoint method».
4. ¿En qué se distingue el **punto de equilibrio contable** (utilidad cero) del **punto de equilibrio de caja** (flujo de caja cero), y por qué un EBITDA positivo no garantiza el segundo?
   Pista: busca «accounting break-even versus cash break-even point».

### Para saber más

- [Análisis de sensibilidad (inglés)](https://en.wikipedia.org/wiki/Sensitivity_analysis) · lectura
- [Diagrama de tornado (inglés)](https://en.wikipedia.org/wiki/Tornado_diagram) · lectura
- [Elasticidad precio de la demanda (inglés)](https://en.wikipedia.org/wiki/Price_elasticity_of_demand) · lectura
- [Apalancamiento operativo (inglés)](https://en.wikipedia.org/wiki/Operating_leverage) · lectura
- [Derivada parcial (inglés)](https://en.wikipedia.org/wiki/Partial_derivative) · lectura
- [Diferencias finitas (inglés)](https://en.wikipedia.org/wiki/Finite_difference) · lectura
- [Margen de contribución (inglés)](https://en.wikipedia.org/wiki/Contribution_margin) · lectura
- [Tablas de datos de Excel (inglés)](https://support.microsoft.com/en-us/office/calculate-multiple-results-by-using-a-data-table-e95e2487-6ca6-4413-ad12-77542a5ea50b) · referencia
- [Parámetros de hipótesis de Power BI (inglés)](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-what-if) · referencia
