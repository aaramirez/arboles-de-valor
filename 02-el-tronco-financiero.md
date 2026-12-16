---
titulo: "El tronco del árbol: estado de resultados, márgenes y EBITDA"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 02 de 23"
url: https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El tronco del árbol: estado de resultados, márgenes y EBITDA

*Antes de colgar indicadores del árbol hay que entender el tronco: lo que entra, lo que cuesta lo vendido y lo que cuesta mantener abierta la empresa. Valeria Saavedra explica el estado de resultados de Alimentos Ejemplo desde cero, separa el costo variable del fijo (que no es lo mismo que costo de ventas y gastos operativos) y comprueba que las ramas sumen exactamente el EBITDA.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html.

Al terminar la reunión de lunes, el director general le hace una pregunta a **Valeria Saavedra**: «Si la fábrica gana 40 millones sobre lo que vende, ¿por qué dicen que el EBITDA es 20?». Es una pregunta de tronco, y la respuesta ordena todo lo demás: antes de hablar de indicadores hay que saber de qué está hecho el resultado. Este capítulo explica el **estado de resultados** de Alimentos Ejemplo sin suponer que sabes contabilidad, separa los costos que suben con las ventas de los que no (una distinción que casi todos confunden) y termina con la prueba que el árbol tiene que pasar siempre: que las ramas sumen el tronco, al centavo.

## La cuenta del almacén de barrio: lo que entra, lo que cuesta lo vendido y lo que cuesta mantener abierto

Piensa en el almacén de barrio de la tendera. En un mes vende **US$10.000**. Para vender eso tuvo que comprar la mercadería que salió por la puerta: le costó **US$6.000**. Y para tener el local abierto (el alquiler, la luz, el sueldo de la persona que atiende) gastó otros **US$2.000**, haya vendido mucho o poco. Lo que le queda es **US$2.000**.

> **Imagínalo así.** El almacén de barrio. La tendera no necesita un título de contabilidad para entender su mes: entra el dinero de las ventas, sale lo que costó la mercadería que vendió, sale lo que cuesta tener la puerta abierta, y queda lo que de verdad ganó el negocio por operar. Un estado de resultados es esa misma cuenta con nombres técnicos. Cambian las cifras y el número de líneas, no la idea.

Tres cosas conviene notar de esa cuenta. La primera: hay **dos clases de costo**. El de la mercadería **depende de lo que vendas** (si vendes el doble, compras casi el doble). El del local **no depende** de eso (el alquiler es el mismo). La segunda: la cuenta tiene un orden. Primero se resta lo que cuesta *lo vendido*; lo que queda dice si el producto en sí deja dinero. Después se restan los costos de *operar*; lo que queda dice si el negocio deja dinero. La tercera: el resultado, US$2.000, es una **cuenta** y no un depósito. Que la tendera «gane» 2.000 en el papel no quiere decir que tenga 2.000 más en la caja: puede haber comprado mercadería que aún no vendió o haber fiado a un vecino. Volveremos a esto.

*Diagrama: **La cuenta del almacén de barrio.** Una barra de izquierda a derecha con cuatro tramos: ventas del mes, US$10.000 (la barra completa); lo que costó la mercadería vendida, US$6.000; lo que costó mantener abierto el local, US$2.000; y lo que queda, US$2.000. Debajo, las mismas cuatro cifras con sus nombres técnicos: ingresos, costo de ventas (COGS, *Cost of Goods Sold*), gastos operativos (OPEX, *Operating Expenses*) y EBITDA. Las proporciones (100, 60, 20 y 20) son las mismas de Alimentos Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html#02-diagrama-1))

## Ingresos, COGS (*Cost of Goods Sold*, costo de ventas) y OPEX (*Operating Expenses*, gastos operativos)

Alimentos Ejemplo es el almacén de la tendera con las mismas proporciones, a otra escala. Su cuenta, en dólares al año, es esta:

- Los **ingresos** (*revenue*): lo que cobra por lo que vende, **US$100,0 millones**. Se calculan como las unidades vendidas por el **precio neto** (*net price*), el precio ya sin descuentos: 2.000.000 de unidades a 50 USD cada una.
- El **COGS** (*Cost of Goods Sold*, costo de ventas): lo que costó fabricar y llevar al cliente lo que se vendió, **US$60,0 millones**. Tiene tres partidas: los **materiales** (harina, azúcar, empaques) por 27,0 millones, la **producción** (la planta: operarios, energía, mantenimiento) por 24,0 millones y la **logística directa** (llevar el producto al cliente) por 9,0 millones.
- El **OPEX** (*Operating Expenses*, gastos operativos): lo que cuesta mantener la empresa funcionando, **US$20,0 millones**, en siete partidas: comercial (6,0), personal administrativo (5,0), tecnología (3,0), instalaciones (2,0), investigación y desarrollo (1,6), legal y finanzas (1,4) y otros gastos (1,0).

La frontera entre COGS y OPEX es de **función**, no de tamaño: el COGS es lo que se gasta para *hacer y entregar* el producto; el OPEX, para *sostener la empresa*. Un operario de la planta está en el COGS; la contadora, en el OPEX. Existen zonas grises (¿el almacén de producto terminado es producción o logística?) y cada empresa fija su regla en el **plan de cuentas** (*chart of accounts*) y la aplica siempre igual. La cuenta del COGS también depende de cómo se valore el inventario (qué costo tiene la unidad que sale: la más antigua, la promedio…), un detalle contable que aquí no se desarrolla porque el modelo de referencia ya trae los costos por unidad.

| Cuenta | Qué es | Alimentos Ejemplo (USD al año) | % de ingresos |
|---|---|---|---|
| Ingresos | lo que se cobra por lo vendido | 100.000.000 | 100 % |
| COGS | lo que cuesta hacer y entregar lo vendido | 60.000.000 | 60 % |
| Margen bruto | ingresos − COGS | 40.000.000 | 40 % |
| OPEX | lo que cuesta sostener la empresa | 20.000.000 | 20 % |
| EBITDA | margen bruto − OPEX | 20.000.000 | 20 % |

*Diagrama: **El estado de resultados de Alimentos Ejemplo en cascada.** Una cascada de cinco barras: los ingresos de US$100 millones; el COGS que resta 60 millones y se abre en tres (materiales 27, producción 24, logística directa 9); el margen bruto de 40 millones; el OPEX que resta 20 millones y se abre en siete partidas; y el EBITDA de 20 millones al final. Cada barra baja desde donde terminó la anterior, de modo que se ve cuánto de cada dólar vendido se queda en cada escalón.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html#02-diagrama-2))

El estado de resultados no es el árbol entero: es su **tronco**. Cada una de esas líneas tendrá debajo hojas y ramas con indicadores. Por eso este es el mejor momento para fijarlo bien.

## EBITDA y margen EBITDA: qué deja fuera y por qué no es caja

El **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización) es lo que queda de los ingresos después de restar el COGS y el OPEX, **sin contar** cuatro cosas: los **intereses** (lo que cuesta el dinero prestado), los **impuestos**, la **depreciación** (*depreciation*: el desgaste contable de las máquinas y los edificios, repartido en los años de su vida útil) y la **amortización** (*amortization*: lo mismo para activos intangibles, como una licencia de software). En el modelo de referencia, el COGS y el OPEX ya vienen **sin** depreciación ni amortización, y se supone que no hay otros ingresos ni gastos operativos. Para Alimentos Ejemplo:

$$
\text{EBITDA} = \text{Ingresos} - \text{COGS} - \text{OPEX} = 100{,}0 - 60{,}0 - 20{,}0 = 20{,}0 \text{ millones}
$$

Esto se lee así: de cada dólar que Alimentos Ejemplo cobra, veinte centavos quedan después de hacer y entregar el producto y de sostener la empresa. Ese 20 % es el **margen EBITDA** (*EBITDA margin*): el EBITDA dividido entre los ingresos, 20,0 / 100,0.

¿Por qué se usa? Porque deja ver el negocio **operativo** sin las decisiones que no dependen de él: una empresa muy endeudada paga más intereses que otra igual de buena, y dos países cobran impuestos distintos; la depreciación depende de cuándo se compró cada máquina. Quitando esas cuatro partidas se comparan negocios (y áreas de un mismo negocio) en igualdad. Pero hay tres advertencias que Valeria repite cada vez:

1. **No es caja.** El EBITDA es una cuenta, no el dinero que hay en el banco. Si la empresa compra más materia prima de la que consume, o si sus clientes pagan a 60 días, la caja baja aunque el EBITDA suba.
2. **No incluye las inversiones.** Si la fábrica necesita reponer máquinas cada año, ese gasto no está en el EBITDA (la depreciación lo reparte, y el EBITDA la quita). Un EBITDA alto con un negocio que consume inversiones puede ser un mal negocio.
3. **No es una medida definida por las normas contables.** Las **NIIF** (*IFRS*, *International Financial Reporting Standards*, normas internacionales de información financiera) y los **US GAAP** (*Generally Accepted Accounting Principles*, los principios contables de Estados Unidos; los conjuntos de normas con que se llevan las cuentas) no definen el EBITDA; cada empresa lo calcula a su manera y debe decir cómo. Por eso este curso fija el suyo: ingresos − COGS − OPEX, con COGS y OPEX sin depreciación ni amortización.

*Diagrama: **Del EBITDA a la caja.** De izquierda a derecha, un puente con las partidas que separan el EBITDA del dinero que realmente queda: capital de trabajo (lo que se inmoviliza en inventario y cuentas por cobrar), inversiones en máquinas y equipos, intereses, impuestos. La primera barra es el EBITDA de US$20,0 M; las siguientes son flechas con signo, sin importes, porque el modelo de referencia no los calcula; la última es el flujo de caja libre. Una nota recuerda que el árbol de este curso se detiene en el EBITDA, y que esas ramas se tratan en una sección más abajo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html#02-diagrama-3))

## Variable no es lo mismo que COGS, ni fijo lo mismo que OPEX: la clasificación que evita errores

Hay otra manera de ordenar los costos, que cruza la anterior: según **cómo cambian cuando cambia el volumen**. Un **costo variable** (*variable cost*) sube y baja con las unidades que se producen o venden: los materiales, la energía que gasta cada hora de máquina. Un **costo fijo** (*fixed cost*) no cambia con el volumen, al menos dentro de un rango razonable: el alquiler de la planta, la nómina de administración. Es una clasificación **por comportamiento**; el COGS y el OPEX son una clasificación **por función**. Se cruzan, pero no son lo mismo:

- **No todo el COGS es variable.** La planta tiene un costo fijo de producción (6,0 millones: supervisión, mantenimiento, el edificio) y la logística directa tiene un fijo de 3,0 millones (vehículos y bodegas). El COGS de Alimentos Ejemplo tiene **51,0 millones variables** y **9,0 millones fijos**.
- **No todo el OPEX es fijo.** En una empresa real, las comisiones de ventas o el soporte por cliente suben con las ventas. El modelo de referencia, por simplicidad, trata el OPEX como **fijo ante el volumen** salvo que un indicador lo mueva explícitamente (como la rotación de personal, capítulo [10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html)). Es un supuesto declarado, no una verdad: si Comercial pagara comisión por unidad, esa partida habría que partirla.

*Diagrama: **Dos maneras de clasificar los costos.** Una matriz de dos filas por tres columnas. Las filas son el comportamiento: variable con el volumen y fijo. Las columnas son la función: COGS, OPEX y total. COGS variable: US$51,0 M (materiales 27,0, producción variable 18,0 y logística variable 6,0). COGS fijo: 9,0 M (producción fija 6,0 y logística fija 3,0). OPEX variable: 0 en el modelo de referencia. OPEX fijo: 20,0 M. Totales: variable 51,0 M, fijo 29,0 M. Una flecha marca que el volumen mueve solo la fila de arriba.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html#02-diagrama-4))

Este cruce tiene consecuencias en dólares. Muchas presentaciones de árboles de valor, para explicar la idea de sensibilidad, usan un ejemplo **simplificado**: ingresos de 100, costos variables de 60 (todo el COGS), costos fijos de 20 (todo el OPEX). Con esa simplificación, una mejora de 1 % da estos números, a la izquierda; a la derecha, los que da el modelo de referencia, que sí separa el costo fijo del COGS:

| Una mejora de 1 % en… | Ejemplo simplificado (todo el COGS variable) | Modelo de Alimentos Ejemplo | Por qué difieren |
|---|---|---|---|
| Precio neto | +1.000.000 | +1.000.000 | igual: el precio no toca los costos |
| Volumen | +400.000 | +490.000 | cada unidad aporta 50 − 25,50 = 24,50, no 50 − 30 = 20 |
| Costo variable unitario | +600.000 | +510.000 | el costo variable es de 51 M, no de 60 M |
| Costos fijos del OPEX | +200.000 | +200.000 | igual |
| Costos fijos del COGS | no existen | +90.000 | los 9 M fijos del COGS no se mueven con el volumen |

La lectura: si se trata todo el COGS como variable, el volumen parece valer **menos** de lo que vale (+400.000 contra +490.000) y el ahorro por unidad parece valer **más** de lo que vale (+600.000 contra +510.000), porque se está suponiendo que 9 millones de costo fijo suben y bajan con las ventas. No es un error de álgebra: es un error de clasificación, y la clasificación decide qué iniciativas parecen mejores. La segunda práctica de este capítulo reproduce con el motor las cifras de la columna del modelo. El segundo laboratorio te deja equivocarte a propósito.

> **Laboratorio interactivo: ¿Variable o fijo?**
>
> Diez partidas de Alimentos Ejemplo con su importe anual. Clasifica cada una como variable o fija con el volumen y sube el volumen un 10 %: verás cuánto cambia el EBITDA según tu clasificación y cuánto según la del modelo. Pulsa «Todo el COGS variable» para ver el ejemplo simplificado, y «Todo variable» para ver qué pasa si se clasifica sin cuidado.
>
> Los diez importes (USD al año, empresa inventada con datos sintéticos) suman los 80 millones de COGS y OPEX del modelo de referencia: materiales 27, producción variable 18, producción fija 6, logística variable 6, logística fija 3, comercial 6, personal administrativo 5, tecnología 3, instalaciones 2, y I+D, legal y otros 4 (1,6 + 1,4 + 1,0). «Según el modelo» deja variables los tres costos por unidad y fijo todo lo demás. Una partida de OPEX como Comercial podría ser en parte variable en una empresa real (comisiones); aquí es un supuesto declarado.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html#02-lab-2

## Margen bruto y contribución unitaria: los 24,50 dólares por unidad de Alimentos Ejemplo

El **margen bruto** (*gross margin*) es lo que queda después del COGS: ingresos menos COGS, **US$40,0 millones**, un **40 %** de los ingresos. Dice si el producto, antes de sostener la empresa, deja dinero y cuánto. Un margen bruto bajo es un problema de precio o de costo de producción; uno alto con un EBITDA bajo apunta a los gastos operativos.

Más útil para decidir es la **contribución unitaria** (*unit contribution*): lo que **cada unidad vendida aporta** para cubrir los costos fijos y dejar ganancia. Se calcula con lo que sí cambia con cada unidad:

$$
\text{contribución unitaria} = \text{precio neto} - \text{material} - \text{producción variable} - \text{logística variable} = 50{,}00 - 13{,}50 - 9{,}00 - 3{,}00 = 24{,}50 \text{ USD}
$$

Cada unidad que Alimentos Ejemplo vende de más, con la planta que ya tiene, deja **24,50 dólares** (casi la mitad del precio). Cada una que deja de vender se lleva esos 24,50. Por eso, +1 % de volumen (20.000 unidades) vale 20.000 × 24,50 = **US$490.000**. Y como los costos fijos suman 29,0 millones (9,0 del COGS y 20,0 del OPEX), la empresa necesita vender 29.000.000 / 24,50 ≈ **1.183.673 unidades** para llegar a EBITDA cero. Ese es su **punto de equilibrio** (*break-even*). Como vende 2.000.000, puede perder un 41 % de su volumen antes de llegar a EBITDA cero: ese colchón se llama **margen de seguridad** (*margin of safety*). Esta cuenta vale mientras los costos fijos sean de verdad fijos en ese rango, que no es cierto si el volumen se duplica y hace falta otra planta.

*Diagrama: **Adónde va cada dólar de precio.** Una barra horizontal que representa el precio neto de 50 USD por unidad, partida en cuatro tramos: material 13,50, producción variable 9,00, logística variable 3,00 y contribución 24,50. Debajo, una segunda barra muestra qué hace la contribución: de cada 24,50, una parte cubre los 29 millones de costos fijos (el 59 % del volumen, hasta 1.183.673 unidades) y el resto es el EBITDA de 20 millones sobre las 2.000.000 de unidades vendidas.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html#02-diagrama-5))

## Las ramas que el EBITDA no ve: flujo de caja, capital de trabajo y ROIC (*Return on Invested Capital*, retorno sobre el capital invertido)

Algunos indicadores mueven la salud de la empresa sin mover el EBITDA. Tres ramas complementarias recogen lo que el tronco no ve:

- El **flujo de caja** (*cash flow*) es el dinero que entra y sale del banco. Parte del EBITDA, pero resta lo que se inmoviliza, se invierte, se paga de intereses y de impuestos (la figura de arriba).
- El **capital de trabajo** (*working capital*) es el dinero que la operación mantiene atado en el inventario y en las cuentas por cobrar, menos lo que se debe a proveedores. Un cliente que paga a 60 días en vez de 30 no cambia el EBITDA, pero sí la caja.
- El **ROIC** (*Return on Invested Capital*, retorno sobre el capital invertido) mide cuánta ganancia operativa genera cada dólar invertido en el negocio: la ganancia operativa después de impuestos dividida entre el capital invertido. Un negocio con mucho EBITDA y mucho capital atado puede rendir poco.

Una consecuencia práctica ordena todo el curso: **una reducción de inventario no es un ahorro de EBITDA**. Si Alimentos Ejemplo baja sus existencias, libera caja (el dinero atado se recupera una vez), pero el EBITDA solo cambia si ese inventario menor evita costos operativos reales (bodegas, mermas, seguros) y esos costos se ven bajar. Confundir las dos cosas es una forma de contar un beneficio que no está en el resultado. En este curso el árbol se detiene en el EBITDA; las ramas de caja y ROIC se mencionan como contexto, y el [curso de Finanzas](https://aaramirez.github.io/finanzas/temario.html) (en preparación) las desarrolla a fondo, junto con la partida doble y el cierre contable.

## Reconciliar: que las ramas sumen exactamente el tronco

**Reconciliar** (*reconcile*) es comprobar que las cuentas cuadran: que cada total sea la suma de sus partidas, y que el resultado sea ingresos menos costos, hasta el centavo. En un árbol de valor es la prueba mínima de honestidad, y se hace en cada nivel:

- Ingresos − COGS − OPEX = EBITDA.
- COGS = materiales + producción + logística directa.
- OPEX = la suma de sus siete partidas, y el personal administrativo = nómina + gasto de reemplazo.
- El COGS variable + el fijo = el COGS, y el margen bruto = ingresos − COGS.

Si una de esas igualdades falla, el árbol está diciendo algo que no es cierto, y cualquier simulación posterior hereda el error. La causa más frecuente no es un error de cálculo sino un dato: una partida que alguien cambió en un lado y no en otro, como pasa cuando «otros gastos» sube a 1,2 millones en una hoja pero el total del OPEX sigue en 20,0.

*Diagrama: **Las ramas que suman el tronco.** El EBITDA arriba como resultado de una resta (ingresos − COGS − OPEX) y, debajo, tres columnas con sus sumas: ingresos (volumen × precio), COGS (tres partidas) y OPEX (siete partidas, con la de personal administrativo abierta en nómina y reemplazo). Al lado de cada total hay una marca de verificación «suma de las partes = total declarado, tolerancia 0,01 USD». Una segunda versión, con «otros gastos» en 1,2 millones, muestra el OPEX calculado en 20,2 M contra 20,0 declarado, con la marca «NO CUADRA» en el OPEX y en el EBITDA.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html#02-diagrama-6))

El primer laboratorio trabaja precisamente eso: una barra apilada que siempre reconcilia, porque el EBITDA se **calcula** como lo que queda.

> **Laboratorio interactivo: Estado de resultados vivo**
>
> Mueve el precio, el volumen, el costo variable por unidad, los fijos del COGS y el OPEX. La barra apilada reparte los ingresos entre COGS variable, COGS fijo, OPEX y EBITDA, y siempre suma lo mismo. Lleva los costos por encima de los ingresos y mira cómo el EBITDA se vuelve negativo sin que la barra deje de reconciliar.
>
> Valores base de Alimentos Ejemplo (empresa inventada, datos sintéticos): precio neto 50 USD, 2.000.000 de unidades, costo variable de 25,50 USD por unidad (material 13,50, producción 9,00, logística 3,00), fijos del COGS de 9 millones y OPEX de 20 millones. Con esos valores, el EBITDA es de 20 millones y todas las filas coinciden con el motor de `evi-ejemplo` (`python -m evi resumen`). El EBITDA nunca se teclea: se calcula como lo que queda.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html#02-lab-1

*Esta sección tiene código; si no programas, lee el primer párrafo de cada práctica y salta al laboratorio.* El proyecto `evi-ejemplo` se instala como explica el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) (descarga y preparación); el `README.md` del proyecto manda si algo difiere. Corre estas prácticas desde la carpeta `evi-ejemplo`. En macOS y Linux escribe `python3` donde aquí dice `python`.

### Práctica (en la terminal): Reconcilia el modelo de ejemplo y luego uno con un error a propósito

Primero el modelo correcto: `reconciliar` comprueba que ingresos − COGS − OPEX = EBITDA y que cada partida cuadra con su total declarado, con tolerancia de 0,01 dólares.

```
python -m evi reconciliar
```

Ahora el modelo `roto-reconciliacion.json`, que trae «otros gastos» en 1,2 millones sin haber corregido el total declarado del OPEX:

```
python -m evi reconciliar --modelo modelos/roto-reconciliacion.json
```

Mira el código de salida de la última ejecución:

```
# Windows (PowerShell)
$LASTEXITCODE

# macOS y Linux
echo $?
```

1. Con el modelo correcto, cuenta las comprobaciones y anota cuántas cuadran.
2. Con el modelo roto, busca las filas que dicen «NO CUADRA». Anota el calculado, el esperado y la diferencia de cada una.
3. Pregúntate: ¿por qué fallan **dos** filas si solo se tocó **una** partida?

**Qué observar:** con el modelo correcto, 16 de 16 comprobaciones cuadran y el código de salida es 0. Con el roto, fallan 2: el OPEX da 20.200.000,00 contra 20.000.000,00 declarado (+200.000,00) y el EBITDA da 19.800.000,00 contra 20.000.000,00 (−200.000,00); el código de salida es 1. Una sola partida cambiada rompe dos igualdades porque el error se propaga hacia arriba por el camino de fórmulas, igual que una mejora: del OPEX al EBITDA. Ese es el comportamiento del tronco que el resto del curso aprovecha.

### Práctica (en la terminal): Compara una mejora de 1 % con el ejemplo simplificado

Vas a reproducir con el motor las cifras de la columna «Modelo de Alimentos Ejemplo» de la tabla del capítulo. Primero el volumen +1 % (clientes activos +1 %, que sube las unidades vendidas en el mismo 1 %), después el precio +1 %, y por último el caso T-FIN-04 (los tres costos variables unitarios −1 %).

```
python -m evi escenario --rel KPI.SALES.ACTIVE_CUSTOMERS=0.01
python -m evi escenario --rel KPI.PRICING.NET_PRICE=0.01
python -m evi escenario --caso T-FIN-04
```

1. En cada salida, anota «Delta» y el camino de propagación (los nodos que cambiaron).
2. Compara con la tabla: ¿se parece a +490.000, +1.000.000 y +510.000?
3. Con una calculadora, haz la cuenta del ejemplo simplificado: volumen +1 % da (100 − 60) × 1 % = 0,4 millones; costo variable −1 % da 60 × 1 % = 0,6 millones.

**Qué observar:** el volumen +1 % da +490.000,00 y no +400.000,00; el precio +1 %, +1.000.000,00; y los tres costos variables −1 % juntos, +510.000,00 (que son 270.000 de materiales, 180.000 de producción y 60.000 de logística). Mira el camino del volumen: pasa por **ingresos, materiales, producción y logística**, no solo por los ingresos, porque cada unidad mueve el COGS variable (51 M) pero no el fijo (9 M). Esa es la diferencia con el ejemplo simplificado en una salida.

Valeria ya puede contestarle al director general. El margen bruto de 40 millones es lo que deja el producto; de ahí se restan 20 millones de gastos para operar, y quedan 20 millones de EBITDA. Cada unidad aporta 24,50 dólares, y por eso un 1 % más de volumen vale 490.000. Con el tronco claro, el capítulo [3](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html) empieza a partir cada rama en sus inductores sin que se pisen ni queden huecos.

La idea clave: **El EBITDA es una identidad: ingresos menos COGS menos OPEX. Todo lo que el árbol diga después tiene que reconciliar con ella.**

### Pruébate

- **Una empresa cobra US$10.000 por ventas, paga US$6.000 por la mercadería vendida y US$2.000 por tener el local abierto. ¿Cuánto es el margen bruto y cuánto el EBITDA?**
  Respuesta: Margen bruto US$4.000 (10.000 − 6.000, el 40 %); EBITDA US$2.000 (4.000 − 2.000, el 20 %). Las mismas proporciones de Alimentos Ejemplo.
- **El COGS de Alimentos Ejemplo es de 60 millones. ¿Es todo costo variable?**
  Respuesta: No. Tiene 51 millones variables (materiales, producción variable, logística variable) y 9 millones fijos (producción fija y logística fija). Variable y COGS son dos clasificaciones distintas: una por comportamiento y otra por función.
- **¿Por qué un 1 % más de volumen vale 490.000 y no 400.000 dólares?**
  Respuesta: Porque cada unidad aporta la contribución unitaria, 24,50 USD (50 − 13,50 − 9 − 3), no 20. 20.000 unidades × 24,50 = 490.000. El cálculo de 400.000 supone que todo el COGS (60 M) varía con el volumen.
- **El EBITDA sube, pero la caja baja. ¿Cómo es posible?**
  Respuesta: El EBITDA es una cuenta, no caja. La caja puede bajar si la empresa invierte en máquinas, compra más inventario del que vende, cobra más tarde a sus clientes o paga intereses e impuestos, y nada de eso está en el EBITDA.
- **Bajar el inventario libera 2 millones de dólares de caja. ¿Sube el EBITDA en 2 millones?**
  Respuesta: No. Es caja liberada una vez, no un ahorro operativo. El EBITDA solo sube si el menor inventario evita costos operativos reales (almacenaje, mermas, seguros) y se ven bajar.
- **Al reconciliar, el OPEX calculado da 20,2 millones y el declarado, 20,0. ¿Qué otra comprobación falla y por qué?**
  Respuesta: El EBITDA: 19,8 millones calculado contra 20,0 declarado, porque el error del OPEX se propaga hacia arriba por la fórmula ingresos − COGS − OPEX.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona la **depreciación en línea recta** (*straight-line depreciation*)?
   Pista: busca «depreciación línea recta ejemplo».
2. ¿Qué es un **costo escalonado** o **semivariable** (*step cost*) y por qué el costo fijo solo lo es «dentro de un rango»?
   Pista: busca «costo escalonado semivariable».
3. ¿Qué es el **capex** (*capital expenditures*, inversiones en activos fijos) y cómo se relaciona con la depreciación?
   Pista: busca «capex vs depreciation».
4. ¿Qué métodos de valoración de inventarios (**PEPS**, promedio ponderado) cambian el COGS sin cambiar lo que se compró?
   Pista: busca «FIFO weighted average COGS».
5. ¿Qué es el **ciclo de conversión de efectivo** (*cash conversion cycle*) y qué tiene que ver con el capital de trabajo?
   Pista: busca «cash conversion cycle».

### Para saber más

- [EBITDA (inglés)](https://en.wikipedia.org/wiki/Earnings_before_interest,_taxes,_depreciation,_and_amortization) · lectura
- [Margen de contribución (contribution margin, inglés)](https://en.wikipedia.org/wiki/Contribution_margin) · lectura
- [Punto de equilibrio (break-even, inglés)](https://en.wikipedia.org/wiki/Break-even_%28economics%29) · lectura
- [Capital de trabajo (working capital, inglés)](https://en.wikipedia.org/wiki/Working_capital) · lectura
- [Retorno sobre el capital invertido (ROIC, inglés)](https://en.wikipedia.org/wiki/Return_on_invested_capital) · lectura
- [«Finanzas», curso de la biblioteca (en preparación)](https://aaramirez.github.io/finanzas/temario.html) · lectura
