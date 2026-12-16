---
titulo: "Calibrar el árbol con datos: históricos, relaciones estimadas y causalidad"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 12 de 23"
url: https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Calibrar el árbol con datos: históricos, relaciones estimadas y causalidad

*Hasta aquí las relaciones del árbol de Alimentos Ejemplo eran identidades o hipótesis. Valeria Saavedra quiere saber cuáles se pueden apoyar en la historia de la empresa. Este capítulo explica cómo se agregan los datos sin romperlos, cómo se estima una relación, por qué una correlación no autoriza a calcular y qué estado lleva cada relación del árbol según la evidencia que tenga.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html.

Valeria Saavedra, directora financiera de **Alimentos Ejemplo**, tiene en su árbol dos tipos de relaciones. Unas son **identidades**: ingresos = unidades × precio no se discute. Otras son **hipótesis** de las áreas: «si mejora el **NPS** (*Net Promoter Score*, puntaje de recomendación de los clientes) baja el **churn** (*customer churn*, la tasa de clientes que se van)», «si bajamos la rotación sube la productividad». Antes de dejar que una hipótesis mueva el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización), quiere saber qué dice la historia de la empresa. Este capítulo responde la pregunta que viene antes de cualquier simulación: **¿con qué evidencia entra una relación al cálculo?** Si necesitas repasar cómo se combina un escenario, mira el [capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html); el [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) aplica estas ideas al churn.

*Este capítulo usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

> **Imagínalo así.** Piensa en un médico que quiere saber si un medicamento baja la fiebre. Puede mirar la historia clínica de cien pacientes y notar que los que tomaron el medicamento tuvieron menos fiebre. Eso es una **relación estimada con historia**. Pero quizá los que lo tomaron eran los menos graves. Para saberlo de verdad, tendría que dar el medicamento a unos pacientes al azar y a otros no, y comparar. Eso es **evidencia causal**. Y cada hallazgo se anota en la historia con su nivel de certeza: «sospecha», «observado» o «comprobado». Un árbol de valor hace lo mismo con cada relación que no es una identidad.

## Flujos, saldos y razones: qué se suma, qué se toma al cierre y qué se recalcula

Antes de estimar nada hay que agregar bien los datos, porque la historia llega mensual y el árbol se pregunta por trimestres y años. Los indicadores no se agregan todos igual. Hay tres familias, y confundirlas es el error más común de un tablero.

Un **flujo** (*flow*) es lo que ocurre durante un periodo: ingresos, costos, unidades vendidas, bajas de personal. Se **suma**: los ingresos de un trimestre son los de sus tres meses. Un **saldo** (*stock*, también *balance*) es lo que hay en un instante: clientes activos, inventario, caja. Se **toma al cierre**: los clientes del trimestre son los de su último día. Sumar tres saldos mensuales no tiene sentido: si hay 200.000 clientes cada mes, no hay 600.000 en el trimestre. Una **razón** (*ratio*) es una división de dos cosas: margen EBITDA, conversión, rotación. Se **recalcula**: se agrega el numerador, se agrega el denominador y se vuelve a dividir. Promediar razones mensuales da un resultado distinto cuando los meses pesan distinto.

*Diagrama: **Tres reglas de agregación.** El trimestre de septiembre a noviembre de 2026 de Alimentos Ejemplo. Los ingresos (flujo) se suman: 24.320.865 dólares. Los clientes activos (saldo) toman el cierre: 200.000, y sumarlos daría 598.780, que no significa nada. El margen EBITDA (razón) se recalcula con numerador y denominador: 4.688.239 ÷ 24.320.865 = 19,28 %.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html#12-diagrama-1))

Con las cifras de la historia sintética de Alimentos Ejemplo, el trimestre de septiembre a noviembre de 2026 tiene estos meses:

| Mes | Ingresos (USD) | Clientes activos | Margen EBITDA |
|---|---|---|---|
| Septiembre | 7.896.302 | 198.785 | 18,10 % |
| Octubre | 8.091.223 | 199.995 | 19,68 % |
| Noviembre | 8.333.340 | 200.000 | 20,00 % |
| **Trimestre** | **24.320.865** (suma) | **200.000** (cierre) | **19,28 %** (recalculado) |

El margen del trimestre se calcula con la suma de los EBITDA (4.688.239) dividida entre la suma de los ingresos. Promediar los tres márgenes da 19,26 %: casi igual, pero con una diferencia que crece cuando los meses son muy distintos. En el año fiscal 2026 completo (**FY2026**, de *fiscal year*, que en este proyecto va de diciembre de 2025 a noviembre de 2026), el promedio simple de los doce márgenes es 17,46 % y el recalculado, 17,62 %: dieciséis centésimas de punto que alguien terminará notando en una reunión.

Hay dos reglas más que el motor aplica. Los **precios** se promedian **ponderados por las unidades**: un mes con más ventas pesa más. Y los indicadores sin base de ponderación (por ejemplo, el NPS) llevan un promedio simple, y se rotulan así. En **EVI** (*Enterprise Value Intelligence*, la plataforma de referencia cuya especificación estudia el curso) cada indicador declara su regla de agregación en su ficha, y una prueba de la especificación (**QA-14**, de *quality assurance*, aseguramiento de la calidad: la prueba número 14) exige que los flujos sumen, las razones se recalculen, los saldos tomen el cierre y los indicadores únicos no se sumen indebidamente. En el [capítulo 15](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html) verás dónde vive esa regla; aquí basta con saber que existe.

> **Laboratorio interactivo: Agregador**
>
> Elige un indicador de Alimentos Ejemplo (ingresos, clientes activos, margen EBITDA, precio neto) y un periodo (trimestre o año fiscal). Mira qué da sumar, qué da promediar y qué da la regla correcta, y cuánto se equivoca cada atajo.
>
> Datos de la historia sintética de Alimentos Ejemplo (semilla 42; de diciembre de 2023 a noviembre de 2026, año fiscal de diciembre a noviembre). Las cifras de «la regla correcta» son las que imprime `python -m evi historico --agregar trimestre` y `--agregar anio`. El margen mensual es el EBITDA dividido entre los ingresos del mes.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html#12-lab-1

### Práctica (en la terminal): Agregar la historia por trimestre

Vas a pedirle a `evi-ejemplo` los volúmenes de ventas por trimestre y a mirar cómo se agregan indicadores de naturaleza distinta. Corre estos comandos desde la raíz del proyecto. La historia que consulta es la sintética de 36 meses que se describe en la sección siguiente.

```
# Windows
python -m evi historico --kpi KPI.SALES.VOLUME --agregar trimestre
python -m evi historico --kpi FIN.EBITDA --agregar trimestre
python -m evi historico --kpi FIN.REVENUE --agregar trimestre
python -m evi historico --kpi KPI.FIN.EBITDA_MARGIN --agregar trimestre
python -m evi historico --kpi KPI.SALES.ACTIVE_CUSTOMERS --agregar anio
python -m evi historico --kpi KPI.PRICING.NET_PRICE --agregar anio

# macOS y Linux
python3 -m evi historico --kpi KPI.SALES.VOLUME --agregar trimestre
python3 -m evi historico --kpi FIN.EBITDA --agregar trimestre
python3 -m evi historico --kpi FIN.REVENUE --agregar trimestre
python3 -m evi historico --kpi KPI.FIN.EBITDA_MARGIN --agregar trimestre
python3 -m evi historico --kpi KPI.SALES.ACTIVE_CUSTOMERS --agregar anio
python3 -m evi historico --kpi KPI.PRICING.NET_PRICE --agregar anio
```

1. Mira la línea que el comando imprime debajo del título para cada indicador: dice su regla de agregación («se suma», «toma el cierre», «se recalcula», «promedio ponderado»).
2. Toma un trimestre y comprueba a mano que `KPI.FIN.EBITDA_MARGIN` (comando 4) es `FIN.EBITDA` (2) dividido entre `FIN.REVENUE` (3).
3. En el comando 5, compara los clientes activos de cada año con el cierre de noviembre (200.000 en FY2026).

**Qué observar:** los ingresos y el volumen se suman; los clientes activos toman el valor del último mes (nunca se suman); el margen EBITDA se recalcula y no se promedia; el precio neto es un promedio ponderado por las unidades. Cada indicador trae su regla, y esa regla es parte de su definición.

## Treinta y seis meses de historia sintética de Alimentos Ejemplo y su fecha de corte

Para estimar relaciones hace falta historia. Alimentos Ejemplo tiene **36 meses cerrados**, de diciembre de 2023 a noviembre de 2026, con **fecha de corte** el 30 de noviembre de 2026. Todo es **sintético**: lo genera el proyecto `evi-ejemplo` con una semilla fija (42), y la misma semilla da exactamente los mismos datos.

Cómo se genera importa, porque define qué se puede aprender de ella:

- Las **entradas** (clientes, precio, costo del material, rotación) llevan una **tendencia** suave, una **estacionalidad** (diciembre vende más y enero menos) y un **ruido** aleatorio.
- Los **resultados** (ingresos, **COGS** o *Cost of Goods Sold*, costo de ventas, EBITDA, margen) **se calculan con las fórmulas del modelo**, mes a mes. Nunca se les agrega ruido después de calcular: si lo hicieran, la historia violaría la identidad EBITDA = ingresos − COGS − **OPEX** (*Operating Expenses*, gastos operativos).
- Cada observación es una fila con `kpiId`, `periodStart`, `periodEnd`, `value`, `unit`, `sourceId`, `qualityStatus` y `snapshotId`: la entidad *Observation* de la especificación. En total son 8.064 observaciones: 224 indicadores por 36 meses.

*Diagrama: **Treinta y seis meses de volumen.** Las unidades vendidas por mes de diciembre de 2023 a noviembre de 2026: cada diciembre es un pico y cada enero una caída; la serie sube con la tendencia. Tres años fiscales, de diciembre a noviembre. A la derecha, la fecha de corte.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html#12-diagrama-2))

Tres detalles que conviene tener presentes. **El año fiscal** de este proyecto va de diciembre a noviembre: FY2026 es de diciembre de 2025 a noviembre de 2026, y sus ingresos son 91.663.812 dólares (FY2024: 81.395.418; FY2025: 87.160.438). **La línea base** (*baseline*) **anual del modelo (100.000.000 de ingresos) es independiente de la historia**: no es el último año móvil. Corresponde a la tasa de noviembre de 2026 anualizada (8.333.340 × 12 = 100.000.080), y presentarlo como si fuera el último año es un error que la especificación prohíbe. Y los **clientes activos** son un saldo: pasan de 179.117 en diciembre de 2023 a 200.000 en noviembre de 2026.

## Estimar una relación: de la regresión simple a la elasticidad estimada

Con historia se puede **estimar** una relación. La herramienta más simple es la **regresión lineal simple** (*simple linear regression*): ajustar una recta $y = a + b\,x$ a una nube de puntos de modo que la suma de los **cuadrados de los errores** sea la menor posible (*mínimos cuadrados*, *least squares*). La pendiente $b$ dice cuánto cambia $y$, en promedio, por cada unidad que cambia $x$:

$$
b=\frac{\operatorname{cov}(x,y)}{\operatorname{var}(x)}
$$

Para saber qué tan bien se ajusta la recta se usa el $R^2$ (*coefficient of determination*, coeficiente de determinación):

$$
R^2=1-\frac{\text{errores}^2}{\text{desvíos}^2}
$$

En palabras (los desvíos son los de $y$ respecto de su media): la pendiente es qué tanto se mueven juntos $x$ e $y$, dividido por qué tanto se mueve $x$ solo. El $R^2$ dice qué parte de la variación de $y$ explica la recta: 1 es todo; 0 es nada. El estadístico $t$ de la pendiente compara $b$ con su incertidumbre: un $|t|$ mayor que 2 indica que la pendiente se distingue de cero con la muestra que hay.

*Esta sección tiene código; si no programas, lee este párrafo y salta al laboratorio.* El programa `cap12/estimar_relacion.py` ajusta tres rectas a la historia sintética con la biblioteca estándar (`statistics.linear_regression` y `statistics.correlation`). Estos son sus resultados (el programa los imprime con más texto; aquí van abreviados):

```
1. Margen contra volumen (n = 36)
  margen = -0.1405 + 0.00208029 × miles
  r = +0.971  R² = 0.943  t = +23.8

2. Churn contra NPS (n = 36)
  churn = 0.0115 + 0.000283026 × NPS
  r = +0.456  R² = 0.208  t = +3.0

3. Δ% volumen contra Δ% precio (n = 35)
  Δ% volumen = 0.0113 - 4.87118 × Δ% precio
  r = -0.202  R² = 0.041  t = -1.2
```

*Diagrama: **Una regresión simple.** Treinta y seis puntos, cada uno un mes, con el volumen en el eje horizontal y el margen EBITDA en el vertical, y la recta de mínimos cuadrados. El $R^2$ de 0,943 dice que la recta describe casi toda la variación. A la derecha, la lectura: cada 1.000 unidades más al mes suben el margen 0,21 puntos porcentuales, pero eso es apalancamiento operativo, no un hallazgo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html#12-diagrama-3))

Los tres resultados cuentan tres historias distintas.

**El primero** es una relación fuerte (R² = 0,94, t = 23,8) que **no necesitaba la regresión**: el margen sube con el volumen porque los costos fijos se reparten entre más unidades. Es el apalancamiento operativo del [capítulo 10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html), que el árbol ya calcula con una identidad. Conviene saberlo: cuando una regresión «descubre» algo que la contabilidad explica, la regresión no aporta evidencia nueva.

**El segundo** da un R² de 0,21 y una pendiente **positiva**: en la historia, los meses con más NPS tienen más churn, lo contrario de lo que cualquiera espera. La sección siguiente explica por qué.

**El tercero** es el que más interesa a quien quiere decidir un precio. Su pendiente, −4,87, se lee como una **elasticidad de la demanda al precio estimada** (*estimated price elasticity of demand*): por cada 1 % que sube el precio, el volumen cae 4,87 %. Pero el R² es 0,04 y $t$ es −1,2: la pendiente **no se distingue de cero**. Con 35 puntos, una elasticidad de −4,87 ± algo muy grande no sirve para fijar un precio. Fíjate en que no se debe confundir esta elasticidad con la del [capítulo 10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html): aquella mide cuánto cambia el EBITDA cuando cambia una entrada, con las fórmulas del árbol; esta mide cuánto cambia la demanda cuando cambia el precio, y solo se obtiene de datos.

La **elasticidad estimada** se obtiene de una regresión en logaritmos (el logaritmo del volumen contra el del precio) o, como aquí, de cambios porcentuales. Sus condiciones: que haya **variación del precio** (si el precio casi no cambió, no hay con qué estimar), que **otras cosas** que mueven el volumen (estacionalidad, promociones, competencia) estén controladas, y que los datos sean suficientes. La regresión a fondo, con varias variables, intervalos y diagnósticos, está en [«Aprendizaje estadístico»](https://aaramirez.github.io/aprendizaje-estadistico/) y en [«Matemática de econometría»](https://aaramirez.github.io/mate-econometria/temario.html); la serie de tiempo y su estacionalidad, en [«Series de tiempo»](https://aaramirez.github.io/mate-series-de-tiempo/temario.html).

### Práctica (en la terminal): Ajustar tres rectas a la historia

Vas a correr el programa que ajusta las tres relaciones y a mirar cuáles merecen entrar al árbol. Necesitas `evi-ejemplo` (el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) lo explica). Corre el comando desde la raíz del proyecto; el programa solo usa la biblioteca estándar.

```
# Windows
python -m cap12.estimar_relacion

# macOS y Linux
python3 -m cap12.estimar_relacion
```

1. Anota para cada relación el $R^2$ y el estadístico $t$.
2. Abre `cap12/estimar_relacion.py` y cambia `KPI.PRICING.NET_PRICE` por otro indicador de la historia (por ejemplo `KPI.PROCUREMENT.MATERIAL_UNIT_COST`) para ajustar otra relación.
3. Pregúntate, para cada recta: si mañana el volumen cambia por una decisión, ¿cambiaría el margen igual?

**Qué observar:** la primera relación es fuerte pero ya estaba en la contabilidad; la segunda tiene una pendiente de signo absurdo; la tercera tiene una «elasticidad» de −4,87 que no se distingue de cero. Una recta siempre se puede ajustar. Que exista no dice que la relación sirva para decidir.

## Correlación no es causalidad: el helado y los ahogados, y el churn y el NPS

Dos cosas que se mueven juntas no necesariamente se causan. El ejemplo clásico es el helado: en los meses en que se vende más helado se ahogan más personas. Nadie concluye que el helado ahoga; las dos cosas dependen de una **causa común** (*common cause* o *confounder*, variable de confusión): el calor. Con calor se vende más helado y hay más gente en el agua.

*Diagrama: **Dos correlaciones sin causalidad.** A la izquierda, el calor produce las dos series y la correlación observada (flecha punteada) no es una causa. A la derecha, el caso de Alimentos Ejemplo: el churn y el NPS sintéticos comparten la estacionalidad de diciembre, y su correlación mensual, +0,456, tiene el signo contrario al que dice el sentido común.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html#12-diagrama-4))

En la historia sintética de Alimentos Ejemplo pasa algo parecido. Cada indicador del catálogo se genera con la **misma estacionalidad** (los meses de fin de año suben todos); en el churn y el NPS esa estacionalidad común produce una correlación de +0,456 a pesar de que, por la lógica de negocio, deberían moverse en sentidos opuestos. Con datos reales los efectos suelen ser menos limpios, pero la lección es la misma: **una correlación estimada sobre una serie con estación o tendencia puede ser puro artefacto**. Las precauciones habituales son comparar cambios y no niveles, quitar la estación antes de correlacionar (desestacionalizar), separar periodos y, sobre todo, preguntar por el mecanismo.

Hay cuatro explicaciones para una correlación entre $X$ e $Y$: que $X$ cause $Y$; que $Y$ cause $X$ (la **causalidad inversa**, como cuando se gasta más en publicidad porque las ventas suben); que una tercera cosa $Z$ cause las dos; y que sea **casualidad** (con suficientes series, alguna correlación fuerte aparece sola). Una regresión no distingue entre las cuatro. Solo la distingue una **intervención**: mover $X$ por una decisión ajena a $Z$ y ver si $Y$ responde.

> **Laboratorio interactivo: Correlación engañosa**
>
> Genera dos series que comparten una causa común (calor) y mira cómo la regresión encuentra una relación entre ellas. Luego interviene: fuerza una de las dos por decisión propia y mira si la otra responde. Cambia la fuerza de la causa común y el ruido.
>
> Es un juego inventado y sin relación con Alimentos Ejemplo: 60 días en que el calor (la causa común) mueve los helados vendidos y los ahogados, y ninguno de los dos mueve al otro. «Intervenir» elige al azar 30 días y regala helados adicionales (+30): los helados suben por decisión propia, no por el calor; si los helados causaran ahogados, los ahogados subirían en esos días.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html#12-lab-2

El árbol de valor tiene una regla: **una relación estimada no se vuelve fórmula por tener un R² alto**. En la especificación de EVI, los vínculos cuantitativos de tipo `ESTIMATED_DRIVER` solo pueden calcular si están activados y validados estructuralmente, y en la demostración se etiquetan como hipótesis. Los indicadores de churn, NPS, descuentos, **OEE** (*Overall Equipment Effectiveness*, efectividad global de los equipos) o **WAPE** (*Weighted Absolute Percentage Error*, error porcentual absoluto ponderado) se vinculan como **diagnóstico**, no como fórmula causal, mientras no tengan una descomposición coherente. La razón de fondo: si el árbol calcula con una correlación espuria, el EBITDA que simula es una ficción con aspecto de precisión.

## Evidencia causal: experimentos, grupos de control y diferencias en diferencias

Si la regresión sobre datos pasados no alcanza, hay que **crear** la comparación. Tres caminos, de más a menos fiable.

El **experimento aleatorizado** (*randomized experiment*, *A/B test*): se elige al azar quiénes reciben el cambio (el **grupo tratado**) y quiénes no (el **grupo de control**). Como el azar reparte, en promedio, por igual todo lo demás, la diferencia entre los dos grupos se debe al cambio. Es el estándar de oro, y a menudo se puede hacer: un descuento a la mitad de los clientes de una región, una nueva ruta de entrega en la mitad de las zonas. Se estudia a fondo en [«Matemática de diseño de experimentos»](https://aaramirez.github.io/mate-diseno-de-experimentos/temario.html).

Cuando no se puede aleatorizar, se buscan **experimentos naturales** y **comparaciones ajustadas**. Un método habitual en la empresa es el de **diferencias en diferencias** (*difference-in-differences*, DiD): se compara el **cambio** de un grupo que recibió el tratamiento con el **cambio** de un grupo parecido que no. La idea es restar a lo que subió el tratado lo que **habría subido de todos modos**, medido con el control.

*Diagrama: **Diferencias en diferencias.** Ejemplo didáctico: pedidos por tienda al mes antes y después de una promoción de reposición. Las tiendas con promoción pasan de 10,0 a 11,5 (+1,5); las de control, de 9,0 a 9,6 (+0,6). Sin la promoción, las tratadas habrían subido como el control (línea punteada, 10,6). El efecto es 1,5 − 0,6 = 0,9 pedidos por tienda al mes.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html#12-diagrama-5))

Con números (datos inventados para la explicación, no de `evi-ejemplo`): Alimentos Ejemplo hace una promoción de reposición en 40 tiendas y no en otras 40 parecidas. Las 40 con promoción pasan de 10,0 a 11,5 pedidos por tienda al mes. Si solo mirara ese cambio, diría «+1,5». Pero las tiendas de control, sin promoción, pasaron de 9,0 a 9,6: todo el mercado subió. La promoción vale $(11{,}5-10{,}0)-(9{,}6-9{,}0)=0{,}9$ pedidos por tienda al mes. El método se apoya en un **supuesto de tendencias paralelas** (*parallel trends*): sin la promoción, las tratadas habrían evolucionado igual que las de control. Si ese supuesto es falso, el resultado también lo es. El método tiene una historia célebre: David Card y Alan Krueger lo usaron en 1994 para medir el efecto de una subida del salario mínimo en Nueva Jersey comparando sus restaurantes de comida rápida con los de Pensilvania; Card recibió por su obra empírica el Premio Nobel de Economía de 2021. El [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) da el procedimiento paso a paso aplicado al churn.

Un resultado experimental no es automáticamente general. Un experimento en la zona norte mide el efecto en la zona norte, en esa temporada; la regla de oro es **escribir dónde, cuándo y con quién** se midió. Y un efecto promedio puede esconder que a unos clientes les sirve y a otros les perjudica (el *uplift*, el aumento que el cambio produce en cada cliente o grupo, medido contra lo que habría pasado sin él, que se verá en el [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html)).

## El estado de una relación: hipótesis, estimada, validada; con su nivel de confianza

Con todo lo anterior, cada relación que **no es una identidad** debe llevar tres cosas: su **estado**, su **evidencia** y su **nivel de confianza**. La ficha técnica de un indicador de EVI ya prevé el *método de validación* (histórico, simulación o experimento) y el *nivel de confianza* (alto, medio o bajo), y cada arista tiene su estado, su versión, su evidencia y, cuando procede, su signo esperado y su retardo.

*Diagrama: **La escalera del estado.** Hipótesis, estimada y validada: cada escalón pide más evidencia y permite más. Una hipótesis puede entrar a un escenario solo si va rotulada; una estimada entra con su rango y la advertencia de causalidad; una validada entra con su fecha de recalibración. La identidad contable no sube la escalera: calcula siempre.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html#12-diagrama-6))

| Estado | Qué tiene | Qué puede hacer en el árbol | Cómo sube |
|---|---|---|---|
| **Hipótesis** | Una idea de un área, sin datos propios | Aparecer como vínculo descriptivo; en un escenario, solo rotulada como hipótesis | Con historia que la sustente |
| **Estimada** | Un ajuste con historia: coeficiente, intervalo, periodo y método | Entrar al cálculo con su rango y con el aviso «estimada, no causal» | Con un grupo de control o un experimento |
| **Validada** | Un experimento o una comparación ajustada, revisada por su dueño, con sus límites | Entrar al cálculo con su rango, su fecha y su dueño | Se recalibra con periodicidad; baja de estado si deja de cumplirse |

Dos reglas prácticas. Primera: **baja, no solo sube**. Si cambia el régimen (una nueva competencia, otro canal), una relación validada vuelve a estimada hasta volver a medirla. Segunda: **el estado se muestra con el número**. Una cifra que viene de una relación estimada y una que viene de una identidad no se presentan con la misma firmeza, y la ficha del indicador muestra de cuál es.

> **Un caso real.** **Caso ilustrativo (inventado, sin cifras de una empresa real).** Un operador de fibra de la región creía que cada punto más de satisfacción reducía el churn de forma segura, y lo puso como regla en su plan: «si sube el NPS, el churn baja en esta proporción». La relación salía de una regresión sobre dos años de datos con un buen ajuste. Cuando el equipo de datos la miró con más cuidado, vio que las dos series se movían con la estación y que, quitada la estación, la relación se debilitaba. Hicieron un piloto con una zona de control: la mejora de atención en unos barrios, sin ella en otros parecidos. El efecto real fue bastante menor que el que decía la regla. Pasaron la relación de «validada» a «estimada» mientras duraba el piloto, y la regla del plan se reescribió con un rango.

> **En la práctica.** Las plataformas de planificación y de analítica permiten calibrar relaciones con datos, pero se diferencian en cuánto avisan de la fragilidad. Las herramientas de planificación por inductores permiten escribir una relación estimada como una fórmula más, a menudo sin rotularla. Las de ciencia de datos entregan el modelo con sus intervalos, pero no ligan su resultado a un estado. EVI propone etiquetar cada relación con su estado y su nivel de confianza, y no mostrar nunca un impacto no modelado como cero: usa «No cuantificado».

La idea clave: **Una relación entra al cálculo solo con su evidencia y su estado: lo que es hipótesis se rotula como hipótesis.**

### Pruébate

- **¿Cómo se agrega el NPS trimestral y por qué no se suma?**
  Respuesta: Con un promedio simple, porque es una puntuación y no un flujo; sumar tres puntuaciones no tiene sentido.
- **Un tablero suma los márgenes de los doce meses del año. ¿Qué error comete y cómo se corrige?**
  Respuesta: Suma razones. Se corrige agregando por separado el EBITDA y los ingresos del año y dividiendo.
- **La regresión del churn contra el NPS da R² de 0,21 y pendiente positiva. ¿La usarías para calcular el EBITDA?**
  Respuesta: No: el signo contradice la lógica de negocio y las dos series comparten la estación; es una correlación sin evidencia causal.
- **¿Qué supuesto hay que defender en una diferencia en diferencias?**
  Respuesta: Las tendencias paralelas: sin el tratamiento, el grupo tratado habría evolucionado igual que el de control.
- **¿Qué pasa con una relación validada cuando cambia el régimen del negocio?**
  Respuesta: Baja de estado, a estimada, hasta volver a medirla.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **colisionador** (*collider*) en un diagrama causal y por qué controlar por él crea correlaciones falsas?
   Pista: busca «collider bias DAG».
2. ¿Qué es una **regresión discontinua** (*regression discontinuity*) y cuándo permite estimar un efecto sin aleatorizar?
   Pista: busca «regression discontinuity design».
3. ¿Qué es una **variable instrumental**?
   Pista: busca «instrumental variables explained».
4. ¿Qué es un **intervalo de confianza** para una pendiente y por qué importa más que el R²?
   Pista: busca «confidence interval regression slope».
5. ¿Qué es la **autocorrelación** de una serie de tiempo y por qué una regresión sobre datos mensuales la ignora a su riesgo?
   Pista: busca «autocorrelation time series regression».

### Para saber más

- [Biblioteca estándar de Python: módulo statistics (inglés)](https://docs.python.org/3/library/statistics.html) · referencia
- [Nobel de Economía 2021: David Card, Joshua Angrist y Guido Imbens (inglés)](https://www.nobelprize.org/prizes/economic-sciences/2021/summary/) · lectura
- [Matheus Facure, «Causal Inference for the Brave and True»: diferencias en diferencias (inglés)](https://matheusfacure.github.io/python-causality-handbook/13-Difference-in-Differences.html) · lectura
- [«Aprendizaje estadístico»: regresión y modelos (curso)](https://aaramirez.github.io/aprendizaje-estadistico/) · lectura
- [«Ingeniería de datos»: de dónde salen los históricos (curso)](https://aaramirez.github.io/ingenieria-de-datos/) · lectura
