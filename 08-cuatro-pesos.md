---
titulo: "Los cuatro pesos que no son lo mismo"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 08 de 23"
url: https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los cuatro pesos que no son lo mismo

*En el comité, Valeria Saavedra pregunta cuánto «pesa» cada palanca del negocio y recibe tres respuestas: 45 %, 6 % y 1.000.000 de dólares. Las tres son correctas y ninguna se puede sumar con otra. Este capítulo separa los cuatro pesos que un árbol de valor maneja (contable, estratégico, de sensibilidad y de oportunidad), cómo se propaga el estratégico y por qué los pesos se guardan en puntos básicos y nunca se reparten a escondidas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html.

Alimentos Ejemplo ya tiene su árbol en la hoja de cálculo de Valeria Saavedra, la directora financiera, y en el comité de resultados alguien hace la pregunta que parece inocente: «¿cuánto pesa cada cosa?». Valeria contesta **45 %**: los materiales son 27 de los 60 millones del costo de ventas (**COGS**, *cost of goods sold*). La directora de estrategia contesta **6 %**: es lo que el volumen de ventas pesa en el puntaje de la empresa. Un analista de planificación financiera contesta **1.000.000 de dólares**: es lo que sube el **EBITDA** (utilidad antes de intereses, impuestos, depreciación y amortización) si el precio neto sube un 1 %. Este capítulo responde la pregunta de la empresa: **¿qué quiere decir «peso» y cuál de los pesos sirve para cada decisión?**

*Este capítulo usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) y en su `README.md`). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

## Tres números de 45 %, 6 % y un millón: el ejemplo que muestra el problema

> **Imagínalo así.** Piensa en una familia que quiere saber «qué pesa más» en su vida. El **arriendo** es el 45 % del gasto del mes (cuánto del presupuesto ocupa). La **salud** es lo que la madre considera más importante y, si los reparte con una escala del 1 al 10, le da un 9 (una prioridad acordada). Y **un 1 % menos en la cuota del préstamo** ahorra cuarenta dólares al mes (cuánto vale mover esa palanca). Tres números, la misma palabra, y nadie piensa en sumarlos: el arriendo pesa mucho en el presupuesto, la salud pesa mucho en las decisiones y la cuota es donde más rinde un esfuerzo. Un árbol de valor tiene los mismos tres tipos de peso, y un cuarto.

Los tres números de la reunión salen de la misma empresa y del mismo árbol:

- **45 %** es la *participación contable* de los materiales: 27 de 60 millones.
- **6 %** es el peso del volumen de ventas en el puntaje de la empresa: Ventas pesa 15 % y el volumen pesa 40 % dentro de Ventas, y 15 % × 40 % = 6 %.
- **1.000.000** es el cambio del EBITDA si el precio neto sube un 1 % y nadie compra menos.

Los tres se llaman «peso» en las conversaciones y los tres son verdaderos. Pero responden preguntas distintas: cuánto ocupa una partida en una cuenta, cuánto importa un indicador para la gerencia y cuánto vale mover un inductor. Si el comité usa el primero para decidir dónde invertir, premia al área más grande y no a la que más rinde. Si usa el tercero para calcular el bono, le paga a la gente por la suerte de tener una palanca grande y no por su desempeño.

*Diagrama: **Tres números, tres preguntas.** Tres tarjetas lado a lado, con los números de Alimentos Ejemplo. La primera, 45 %, responde «¿cuánto de la cuenta ocupa esta partida?» y sale de dividir los 27 millones de materiales entre los 60 millones del costo de ventas. La segunda, 6 %, responde «¿cuánto importa este indicador para la gerencia?» y sale de 15 % de Ventas por 40 % de Volumen. La tercera, 1.000.000, responde «¿cuánto cambia el EBITDA si muevo este inductor?» y sale de subir 1 % el precio neto. Debajo, un cuarto peso con trazo discontinuo, la participación de oportunidad, que se verá al final.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html#08-diagrama-1))

La tabla de abajo es el resumen de todo el capítulo. Vuelve a ella cada vez que una conversación use la palabra «peso»:

| Concepto | Qué dice | Quién lo fija | ¿Tiene que sumar 100 %? | Pregunta que responde |
|---|---|---|---|---|
| **Participación contable** | Cuánto ocupa una partida dentro de su cuenta | La contabilidad | Sí, si las partidas cubren toda la cuenta | ¿En qué se va el dinero? |
| **Peso estratégico** | Prioridad de gestión de un área o de un indicador | La dirección, por acuerdo | Sí, en cada grupo | ¿Qué importa más para evaluar el desempeño? |
| **Sensibilidad económica** | Cuánto cambia el EBITDA cuando se mueve un inductor | El modelo (se calcula) | No | ¿Dónde está la palanca? |
| **Participación de oportunidad** | El impacto de una mejora sobre la suma de las mejoras comparables | Un conjunto de escenarios | Sí, solo dentro de ese conjunto | ¿Qué mejora planeada vale más? |

## Participación contable: materiales sobre COGS

La **participación contable** (*accounting share*) es la fracción que una partida representa dentro del total de su cuenta. Se calcula con una división y no hay que opinar nada. En palabras: **lo que cuesta la partida, dividido entre lo que cuesta toda la categoría.**

Con los números de Alimentos Ejemplo, el COGS es de 60 millones de dólares al año y tiene tres partidas:

| Partida del COGS | Importe | Participación |
|---|---|---|
| Materiales | US$27,0 millones | 45 % |
| Producción (variable y fija) | US$24,0 millones | 40 % |
| Logística directa (variable y fija) | US$9,0 millones | 15 % |
| **COGS** | **US$60,0 millones** | **100 %** |

En general, para una partida $x_i$ de una cuenta con partidas $x_1, \dots, x_n$:

$$
\text{participación}_i = \frac{x_i}{x_1 + x_2 + \dots + x_n}
$$

Si las partidas cubren toda la cuenta, las participaciones suman 100 % y la cuenta **reconcilia**, como se vio en el [capítulo 2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html). El **OPEX** (*Operating Expenses*, gastos operativos) de 20 millones se reparte igual: comercial 30 %, personal administrativo 25 %, tecnología 15 %, instalaciones 10 %, investigación y desarrollo 8 %, legal y finanzas 7 % y otros 5 %.

*Diagrama: **La participación contable en dos barras.** Arriba, el COGS de 60 millones partido en materiales 27 (45 %), producción 24 (40 %) y logística directa 9 (15 %). Abajo, el OPEX de 20 millones partido en comercial 6 (30 %), personal administrativo 5 (25 %), tecnología 3 (15 %), instalaciones 2 (10 %), investigación y desarrollo 1,6 (8 %), legal y finanzas 1,4 (7 %) y otros 1,0 (5 %). Cada barra suma 100 % de su cuenta. Una nota recuerda que las dos barras no se pueden comparar entre sí: 45 % es de COGS y 30 % es de OPEX.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html#08-diagrama-2))

Hay tres cuidados con este peso:

1. **Solo vale para sumas.** El EBITDA es ingresos menos costos, y los ingresos son *unidades × precio*. Preguntar «¿qué porcentaje de los ingresos es el precio?» no tiene sentido: el precio no es una parte de los ingresos, es un **factor**. Un factor no tiene participación; tiene sensibilidad.
2. **Mide tamaño, no control.** Materiales es el 45 % del COGS, pero su costo unitario depende de la harina, del azúcar y de los contratos: Sebastián Prieto, el gerente de compras, solo mueve una parte.
3. **Mezcla lo fijo con lo variable.** La producción es 40 % del COGS, pero 6 de sus 24 millones son costo fijo que no cambia si se vende más o menos. Para saber qué parte reacciona al volumen hay que mirar la sensibilidad.

## Peso estratégico: una prioridad acordada que suma 100 % por grupo

El **peso estratégico** (*strategic weight*) es la importancia que la dirección decide darle a un área o a un indicador cuando evalúa el desempeño. No sale de una cuenta ni de un cálculo: se **acuerda**. Es el peso de la nota final en el colegio: el examen vale 40 %, las tareas 30 %, la participación 30 %. Nadie lo calculó con una fórmula; el profesor lo decidió y lo anunció.

Alimentos Ejemplo reparte el 100 % de su puntaje entre sus 20 áreas. Son prioridades ilustrativas, no mediciones de cuánto aporta cada área al EBITDA:

*Diagrama: **Los pesos estratégicos de las 20 áreas.** Barras horizontales de las áreas de Alimentos Ejemplo, de mayor a menor: Ventas 15 %; Producción y Compras 10 % cada una; Servicio al cliente 8 %; Marketing y Producto e innovación 7 % cada una; Pricing, Logística y distribución, Recursos humanos y Finanzas 5 % cada una; Calidad 4 %; Demand Planning e inventarios, Tecnología y Estrategia y PMO (oficina de gestión de proyectos, *project management office*) 3 % cada una; Datos e IA (inteligencia artificial), Legal y cumplimiento, Ciberseguridad y Sostenibilidad 2 % cada una; Infraestructura y Administración 1 % cada una. Suman 100 %. Una nota recuerda que son prioridades acordadas, no medidas de impacto financiero.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html#08-diagrama-3))

Cada área tiene a su vez cuatro indicadores estratégicos con su peso local, que suma 100 % dentro del área. En Ventas: volumen vendido 40 %, conversión comercial 25 %, ticket neto 20 % y ventas por empleado comercial 15 %. En Compras: ahorro realizado 40 %, costo unitario de material 30 %, entrega del proveedor 15 % y defectos del proveedor 15 %.

Lo importante es la regla de la suma: **un grupo ponderado suma exactamente 100 %**. Eso es lo que hace al peso estratégico un reparto: si sube uno, baja otro. También por eso es una decisión humana y no un cálculo: nada en las cuentas dice que Legal deba pesar 2 % y Producción 10 %. Hay riesgo y cumplimiento que no se compensan con un puntaje alto en otra área, y por eso la especificación los trata como **restricciones** del modelo y no solo como pesos pequeños.

Cuando la decisión se vuelve difícil (¿pesa más Calidad o Logística?), existen métodos para acordarla con orden, como el proceso analítico jerárquico (**AHP**, *Analytic Hierarchy Process*) de Thomas Saaty, que el [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) usa para repartir el churn. Aquí basta saber que su resultado es un acuerdo y no una medición.

## Propagar el peso: peso global = peso del área × peso local

Un indicador vive dentro de un área y el área dentro de la empresa. ¿Cuánto pesa el volumen **en el puntaje de la empresa entera**? Se multiplican los pesos de la ruta:

$$
W_{\text{global}} = W_{\text{área}} \times W_{\text{local}}
$$

En palabras: **el peso de una hoja es la fracción de la fracción**. Ventas tiene el 15 % de la empresa y el volumen tiene el 40 % de Ventas, así que el volumen tiene el 40 % del 15 %:

$$
15\,\% \times 40\,\% = 6{,}00\,\%
$$

Hacemos lo mismo con los otros tres indicadores de Ventas y comprobamos que no se pierde nada:

| Indicador de Ventas | Peso local | Peso global |
|---|---|---|
| Volumen vendido | 40 % | 6,00 % |
| Conversión comercial | 25 % | 3,75 % |
| Ticket neto | 20 % | 3,00 % |
| Ventas por empleado comercial | 15 % | 2,25 % |
| **Total del área** | **100 %** | **15,00 %** |

Los cuatro pesos globales suman el peso del área. Y los 80 pesos globales de todos los indicadores estratégicos de la empresa suman 100 %: **la propagación reparte, no crea.** Cuando hay más niveles (empresa, área, grupo, indicador), se multiplican todos los pesos de la ruta.

*Diagrama: **El peso baja multiplicándose.** Un árbol de tres niveles. Arriba, la empresa con 100 %. Debajo, el área Ventas con 15 %. Debajo de Ventas, sus cuatro indicadores con su peso local y su peso global: Volumen 40 % local, 6,00 % global; Conversión 25 %, 3,75 %; Ticket neto 20 %, 3,00 %; Ventas por empleado 15 %, 2,25 %. Cada arista lleva el factor que multiplica. Una franja avisa: 6 % es el peso del volumen en el puntaje, no el 6 % del EBITDA.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html#08-diagrama-4))

Una advertencia que el diseño del árbol no debe permitir olvidar: **el 6 % es un peso de puntaje, no un porcentaje del EBITDA.** El volumen no produce «el 6 % del resultado»; para saber cuánto vale el volumen en dinero hace falta otro peso, el de sensibilidad.

*Esta sección tiene código; si no programas, lee el párrafo anterior y salta al laboratorio.* En `evi-ejemplo`, el módulo `score.py` guarda los pesos como enteros en puntos básicos (se explica en la última sección) y calcula el peso global con una línea:

```
peso_global = Decimal(area["pesoBps"]) * peso / BPS      # 1500 × 4000 / 10000 = 600 pb = 6,00 %
```

> **Laboratorio interactivo: Cuatro lentes, un árbol**
>
> Elige una lente (contable, estratégica, de sensibilidad o de oportunidad) y mira cómo se ordenan las mismas seis ramas de Alimentos Ejemplo: precio neto, material, producción, logística, rotación y cierre contable. Cada lente da otro orden y otras cifras, y algunas ramas no tienen valor en ciertas lentes. Pulsa una rama para ver su camino hasta el EBITDA.
>
> Datos **sintéticos** de Alimentos Ejemplo (modelo de referencia de `evi-ejemplo`, base anual en USD). Contable: partida entre el total de su cuenta. Estratégica: peso del área por peso local del indicador en el puntaje. Sensibilidad: cambio del EBITDA con una mejora de 1 % (1 pp en la rotación). Oportunidad: impacto aislado entre la suma de las cinco oportunidades del portafolio. Son los mismos números de `python -m cap08.cuatro_pesos`, más el cierre contable.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html#08-lab-1

> **Laboratorio interactivo: Propagador de pesos**
>
> Ajusta con deslizadores los pesos de cinco grupos de áreas y de los cuatro indicadores de Ventas, y mira el peso global de cada indicador. Cuando un grupo no suma 100 % aparece la alarma y el cálculo se detiene: el motor no reparte lo que falta por su cuenta. Un botón te deja renormalizar de forma explícita, como una decisión tuya.
>
> Pesos en puntos básicos (pb; 10.000 pb = 100 %), como los guarda `evi-ejemplo`. Los controles se mueven de 25 en 25 pb. El peso global es el peso del área por el peso local: 1.500 × 4.000 / 10.000 = 600 pb = 6,00 %. Los datos de partida son los de Alimentos Ejemplo (sintéticos); «otras 16 áreas» agrupa las demás.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html#08-lab-2

## Sensibilidad económica: cuánto cambia el EBITDA, sin obligación de sumar 100 %

La **sensibilidad económica** (*economic sensitivity*) mide cuánto cambia el EBITDA cuando un inductor se mueve una cantidad definida y todo lo demás queda quieto. Es el único de los cuatro pesos que **se calcula con el modelo** y no se acuerda ni se lee de una cuenta. Con las fórmulas del [capítulo 2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html) y un cambio de 1 %:

| Si cambia 1 % | Efecto en el EBITDA |
|---|---|
| Precio neto sube | +1.000.000 |
| Clientes activos suben (o frecuencia, o unidades por pedido) | +490.000 cada uno |
| Costo de material baja | +270.000 |
| Costo variable de producción baja | +180.000 |
| Costo variable de logística baja | +60.000 |

No hay motivo para que esos números sumen 100 % de nada, ni suman: un 1 % de precio vale un millón y un 1 % de costo de logística vale sesenta mil porque el precio se aplica a 100 millones de ingresos y la logística variable, a 6 millones. El capítulo 10 explica cómo se calcula y por qué el precio vale casi cuatro veces el costo de material (1.000.000 contra 270.000); aquí solo importa que **no es una participación**. Una sensibilidad dice «dónde está la palanca», no «qué parte del resultado es de este inductor». Si alguien divide cada sensibilidad entre su suma para que den 100 %, acaba de inventar el cuarto peso, y lo hizo sin decirlo.

Dos precauciones: los impactos de varios cambios a la vez **no se suman** (el capítulo [11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html) lo explica), y la sensibilidad solo vale mientras el modelo valga: no sabe nada de cómo reaccionan los clientes a un cambio de precio.

## Participación de oportunidad: normalizar impactos de un conjunto de escenarios

El cuarto peso nace de una necesidad práctica: Valeria tiene cinco mejoras en la mesa y quiere saber cuánto pesa cada una **entre ellas**. La **participación de oportunidad** (*opportunity share*) toma el impacto aislado de cada mejora sobre el EBITDA, lo pasa a valor absoluto y lo divide entre la suma de los impactos de todo el conjunto:

$$
W_i = \frac{|\Delta \text{EBITDA}_i|}{\sum_j |\Delta \text{EBITDA}_j|}
$$

En palabras: **de todo lo que se podría ganar con este paquete de mejoras, qué fracción viene de esta.** Las cinco oportunidades de Alimentos Ejemplo, valoradas una por una con el motor del proyecto, son:

| Oportunidad | Impacto aislado en el EBITDA | Participación |
|---|---|---|
| Costo de material −10 % | US$2.700.000 | 54,44 % |
| Mejor realización de precio (+0,9 % de precio neto) | US$900.000 | 18,15 % |
| Automatizar el cierre contable | US$500.000 | 10,08 % |
| Rotación de 20 % a 15 % (−5 pp, puntos porcentuales) | US$500.000 | 10,08 % |
| Logística variable −6 % | US$360.000 | 7,26 % |
| **Conjunto** | **US$4.960.000** | **100 %** (por redondeo) |

Aquí sí suma 100 %, pero **solo dentro del conjunto**. Si mañana aparece una sexta oportunidad de dos millones, todas las participaciones cambian aunque ninguna de las cinco haya cambiado. Por eso la especificación advierte que no es una atribución real: depende del horizonte, de qué oportunidades se incluyeron y de que las mejoras sean realistas. Y no sirve para repartir un resultado ya ocurrido; para eso están el puente y el valor de Shapley del capítulo 11.

Hay un cuidado más: si dos mejoras reclaman el mismo ahorro (compras y producción, por ejemplo, pueden reclamar la misma rebaja de harina), la participación cuenta dos veces. Evitarlo es el trabajo del [capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html).

*Diagrama: **Cuatro pesos para el mismo inductor.** Cuatro columnas de colores distintos, con el costo de material de Alimentos Ejemplo como ejemplo de lo que cada peso dice. Contable: 45 % del COGS (27 de 60 millones), suma 100 % si la cuenta es exhaustiva. Estratégico: 3 % del puntaje de la empresa (Compras 10 % por costo unitario 30 %), suma 100 % por grupo. Sensibilidad: +270.000 de EBITDA por cada 1 % de baja, no suma nada. Oportunidad: 54,44 % de un conjunto de cinco mejoras, suma 100 % solo dentro de ese conjunto. Debajo de cada una, la pregunta que responde y un uso equivocado típico.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html#08-diagrama-5))

### Práctica (en la terminal): Los cuatro pesos de cinco inductores

Vas a correr un programa que calcula, con el motor de `evi-ejemplo`, los cuatro pesos de cinco inductores de Alimentos Ejemplo y los pone en una tabla. Necesitas el proyecto descargado como explica el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html), con una terminal abierta en su carpeta. El programa está en `cap08/cuatro_pesos.py`.

```
# Windows
python -m cap08.cuatro_pesos

# macOS y Linux
python3 -m cap08.cuatro_pesos
```

La salida debe ser esta:

```
Los cuatro pesos de cada inductor (Alimentos Ejemplo, base anual, datos sintéticos)

Inductor                                Contable  Estratégico  Sensibilidad (1 %)  Oportunidad
----------------------------------------------------------------------------------------------
Costo de material por unidad     45.00 % de COGS       3.00 %            +270,000      54.44 %
Costo variable de producción     40.00 % de COGS       3.50 %            +180,000        fuera
Costo variable de logística      15.00 % de COGS       1.50 %             +60,000       7.26 %
Rotación del personal (1 pp)     10.00 % de OPEX       1.25 %            +100,000      10.08 %
Precio neto                            no aplica       1.75 %          +1,000,000      18.15 %
```

1. Ordena mentalmente las filas de mayor a menor por cada columna. ¿Coincide el orden en dos columnas?
2. Mira la fila de **Precio neto**: ¿por qué la columna «Contable» dice «no aplica»?
3. Mira la fila de **producción**: dice «fuera» en oportunidad. ¿Qué significa que un inductor no tenga oportunidad registrada, y qué pasa con su peso en las otras columnas?

**Qué observar:** el costo de material tiene el mayor peso contable y de oportunidad, pero su peso estratégico (3,00 %) es menor que el de la producción (3,50 %), y su sensibilidad es poco más de la cuarta parte de la del precio. La rotación del personal es la más pequeña en lo estratégico (1,25 %) y, sin embargo, vale 100.000 por punto; su 10 % contable es del OPEX, y un porcentaje de OPEX no es comparable con los de COGS de las otras filas. Cuatro columnas, cuatro órdenes: ninguna sustituye a otra. La participación de oportunidad usa las cinco oportunidades del proyecto (las cinco suman 4.960.000 de EBITDA aislado), no solo las cuatro filas.

## Guardar los pesos en puntos básicos enteros y no renormalizar a escondidas

Dos reglas de ingeniería protegen los pesos estratégicos, y las dos nacen de errores que ocurren de verdad.

**Primera regla: enteros, en puntos básicos.** Un **punto básico** (*basis point*, pb o bps) es la centésima parte de un punto porcentual: 1 % son 100 pb y **10.000 pb son 100 %**. Ventas es 1.500 pb, el volumen es 4.000 pb dentro de Ventas, y el peso global es 1.500 × 4.000 / 10.000 = 600 pb. ¿Por qué no decimales? Porque los decimales binarios no son exactos y las sumas se desvían. En Python, `0.7 + 0.2 + 0.1` da `0.9999999999999999` y `0.1 + 0.2 + 0.7` da `1.0`: el mismo reparto «suma 100 %» o no según el orden de los sumandos. Con enteros, `7000 + 2000 + 1000` da `10000` siempre, y comprobar que un grupo suma 100 % es una igualdad exacta. Es la misma razón por la que el motor calcula el dinero con `Decimal` (el [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html) lo explica).

**Segunda regla: no renormalizar a escondidas.** Supón que alguien sube Ventas de 15 % a 20 % y no toca el resto: el total pasa a 105 %. Un sistema «amable» divide todo entre 1,05 y presenta 100 %. Parece inocente, pero Marketing bajó de 7 % a 6,67 % sin que nadie lo decidiera, y el comité evalúa con pesos que nadie aprobó. La regla de EVI es la contraria: **si un grupo no suma 10.000 pb, el sistema lo rechaza con el error `WEIGHT_SUM` y dice cuánto suma.** Quien edita decide qué otro peso baja, y el resultado se guarda como una **nueva revisión** con su autor y su fecha, no como un cambio silencioso.

*Diagrama: **Editar pesos sin renormalizar a escondidas.** Cuatro pasos de izquierda a derecha. Uno: alguien propone un cambio (Ventas de 1.500 a 2.000 pb). Dos: el sistema suma el grupo y encuentra 10.500 pb. Tres: como no suma 10.000, rechaza con el error WEIGHT_SUM y muestra la diferencia: sobran 500 pb. Cuatro: la persona decide de dónde sale (por ejemplo, 250 pb de Marketing y 250 de Pricing), la suma da 10.000, y el cambio se guarda como una nueva revisión con autor y fecha. Debajo, el camino prohibido: dividir todo entre 1,05 sin avisar.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html#08-diagrama-6))

*Esta sección tiene código; si no programas, lee el párrafo anterior y salta a la práctica.* El validador de `contrato.py` aplica la regla con una comparación exacta:

```
if sum(pesos) != 10000:
    errores.append(ErrorEVI("WEIGHT_SUM", f"los pesos suman {sum(pesos)} bps y deben sumar 10000 (100 %)", gid))
```

### Práctica (en la terminal): Un grupo de pesos que no suma 100 %

Vas a validar un modelo que trae errores a propósito y mirar el que corresponde a los pesos. Necesitas el proyecto `evi-ejemplo` con una terminal abierta en su carpeta.

```
# Windows
python -m evi validar modelos/roto.json

# macOS y Linux
python3 -m evi validar modelos/roto.json
```

La salida debe incluir una fila como esta (hay cinco errores, de cinco tipos):

```
WEIGHT_SUM         SG.PRUEBA  los pesos suman 9500 bps y deben sumar 10000 (100 %)
```

Después mira el puntaje de Ventas y comprueba el 6 % con tus manos:

```
# Windows
python -m evi score --area ventas

# macOS y Linux
python3 -m evi score --area ventas
```

1. En la primera salida, busca la fila `WEIGHT_SUM`. ¿Cuántos puntos básicos le faltan al grupo y cuántos puntos porcentuales son?
2. Abre `modelos/roto.json` y busca el grupo `SG.PRUEBA`. ¿Qué pesos suman 9.500?
3. En la segunda salida, mira la columna «Peso global»: el volumen debe dar 6,00 %. Suma las cuatro filas.

**Qué observar:** el validador devuelve **todos** los errores juntos y dice exactamente cuánto suma el grupo (9.500 pb, faltan 500 pb, 5 pp). No corrige nada solo: ni reparte lo que falta ni descarta el grupo. Los pesos globales de Ventas (6,00 %, 3,75 %, 3,00 % y 2,25 %) suman 15,00 %, el peso del área.

> **Un caso real.** En una empresa de consumo masivo de la región, el comité acordó que el bono de cada gerente dependería de un «peso de impacto» calculado a partir de cuánto representaba su área en los costos. Compras, que gestionaba casi la mitad del costo de ventas, quedó con el peso más alto; Precios, que casi no aparecía en los costos, con el más bajo. Un año después, la gerencia de precios había mejorado el precio neto en un punto porcentual, lo que valía mucho más que cualquier ahorro de compras, y su bono resultó el menor. Revisaron la regla y separaron dos preguntas: el **tamaño** de una partida (participación contable) y el **valor** de su palanca (sensibilidad), y dejaron el peso del bono como una decisión de la dirección. Lo aprendido: el peso que se usa para evaluar a las personas se acuerda, y el que se usa para decidir dónde invertir se calcula.

> **En la práctica.** Las herramientas de análisis ayudan a ver una cuenta por dimensiones y no deben confundirse con un árbol de valor. El **árbol de descomposición** (*decomposition tree*) de **Power BI**, por ejemplo, agrega una medida y la reparte por las dimensiones que el lector elige, en el orden que prefiera: es una participación contable interactiva. No propaga fórmulas, no guarda pesos estratégicos ni calcula sensibilidades. Los **árboles de inductores de valor** (*Value Driver Trees*) de las plataformas de planificación, como **SAP Analytics Cloud**, son una función distinta: conectan inductores con resultados por fórmulas. Qué peso usa cada pantalla es una pregunta que hay que hacerle a la herramienta, y no suponer.

La idea clave: **Un peso estratégico dice qué importa; una sensibilidad dice cuánto vale. Mezclarlos es el error más caro del árbol de valor.**

### Pruébate

- **Compras mueve el 45 % del COGS y su peso en el puntaje es 10 %. ¿Son el mismo peso?**
  Respuesta: No. El 45 % es la participación contable de los materiales dentro del COGS; el 10 % es el peso estratégico de Compras en el puntaje. Uno sale de una cuenta y el otro de un acuerdo.
- **¿Por qué no se puede calcular la participación contable del precio neto dentro de los ingresos?**
  Respuesta: Porque los ingresos son unidades por precio: el precio es un factor, no una partida que se sume. Los factores tienen sensibilidad, no participación.
- **Ventas pesa 15 % y Conversión comercial 25 % dentro de Ventas. ¿Cuánto pesa Conversión en el puntaje de la empresa y qué significa?**
  Respuesta: 3,75 %. Es su peso en el puntaje, no un porcentaje del EBITDA.
- **Un analista divide las sensibilidades de precio, clientes y costos entre su suma y presenta «pesos» que suman 100 %. ¿Qué peso acaba de calcular?**
  Respuesta: Una participación de oportunidad, y solo vale para ese conjunto de impactos. Dejó de ser una sensibilidad.
- **Alguien sube Ventas a 20 % sin tocar el resto y el sistema lo acepta dividiendo todo entre 1,05. ¿Qué regla se rompió?**
  Respuesta: No renormalizar a escondidas: el grupo suma 10.500 pb y debió rechazarse con `WEIGHT_SUM`; quien edita decide qué baja.
- **¿Por qué se guardan los pesos como enteros en puntos básicos?**
  Respuesta: Para que comprobar que suman 100 % (10.000 pb) sea una igualdad exacta, sin errores de redondeo de los decimales binarios.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **media ponderada** (*weighted average*) y en qué se diferencia de la media simple?
   Pista: busca «weighted arithmetic mean».
2. ¿Qué es la **razón de consistencia** del proceso analítico jerárquico (AHP) y cómo avisa que las comparaciones por pares de una persona se contradicen?
   Pista: busca «AHP consistency ratio».
3. ¿Qué es la **media geométrica** y cuándo se usa en lugar de la ponderada?
   Pista: busca «weighted geometric mean composite index».
4. ¿Qué son los métodos de **entropía** o **CRITIC** para obtener pesos a partir de los datos y no de un acuerdo?
   Pista: busca «entropy weight method CRITIC».

### Para saber más

- [Media aritmética ponderada (inglés)](https://en.wikipedia.org/wiki/Weighted_arithmetic_mean) · lectura
- [Punto básico (inglés)](https://en.wikipedia.org/wiki/Basis_point) · lectura
- [Proceso analítico jerárquico (inglés)](https://en.wikipedia.org/wiki/Analytic_hierarchy_process) · lectura
- [Árbol de descomposición de Power BI (inglés)](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree) · referencia
- [Árboles de inductores de valor en SAP Analytics Cloud (inglés)](https://help.sap.com/docs/SAP_ANALYTICS_CLOUD/00f68c2e08b941f081002fd3691d86a7/f6189755175940f3a4e007c3d6b83ee5.html) · referencia
- [El módulo decimal de Python (inglés)](https://docs.python.org/3/library/decimal.html) · referencia
