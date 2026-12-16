---
titulo: "Satisfacción, OTIF, quiebres, calidad, mora y rotación: otros indicadores que se comparten como el churn"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 14 de 23"
url: https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Satisfacción, OTIF, quiebres, calidad, mora y rotación: otros indicadores que se comparten como el churn

*Valeria Saavedra ya sabe cómo repartir el churn entre las áreas, pero el comité le pregunta lo mismo del OTIF, del NPS, de los quiebres de stock, de las devoluciones, de la cartera vencida y de la rotación de personal. Este capítulo recorre ocho indicadores de Alimentos Ejemplo que nacen de una cadena: qué eslabones tienen, qué área influye en cada uno y qué técnica de reparto conviene con un ejemplo numérico.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html.

El comité de **Alimentos Ejemplo** aprobó el método con que Valeria Saavedra repartió el churn y ahora quiere lo mismo para todo lo demás: el lunes aparece en rojo el **OTIF** (*On Time In Full*, pedidos a tiempo y completos), el jueves baja el **NPS** (*Net Promoter Score*, índice de recomendación neta) y cada director llega a la sala convencido de que el problema es de otro. Este capítulo responde una pregunta que se repite: **¿qué otros indicadores se comparten como el churn y cómo se reparte cada uno entre las áreas que lo mueven?** Si no conoces los seis métodos de reparto del churn, repásalos en el [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html): aquí solo se nombran y se aplican.

*Este capítulo usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio. Todas las cifras son sintéticas: Alimentos Ejemplo es una empresa inventada.*

> **Imagínalo así.** Piensa en una carrera de relevos de cuatro corredores. El tiempo del equipo es un solo número, la suma de los cuatro tramos, y si el equipo gana un premio, el entrenador no puede darle el premio completo a cada corredor: pagaría cuatro veces. Lo justo es mirar el cronómetro de cada tramo, repartir la parte que se mide y acordar qué se hace con lo que no se puede separar, por ejemplo un mal cambio de testigo. Un indicador compartido es esa carrera.

## Cómo reconocer un indicador compartido: resultado de cadena, varios dueños de palancas y riesgo de doble crédito

Un **indicador compartido** (*shared indicator*) es un resultado que producen varias áreas a la vez. Se reconoce porque cumple tres señales:

1. **Es el resultado de una cadena de causas** (*causal chain*): cada eslabón le suma o le resta. El pedido que llega completo y a tiempo depende del pronóstico, de las compras, de la planta, del almacén y del transporte, en ese orden.
2. **Tiene varios dueños de palancas**: cada eslabón lo gobierna un área distinta, con su presupuesto y sus metas. Nadie tiene todas las palancas.
3. **Corre el riesgo del doble crédito** (*double credit*): si a cada área se le acredita el indicador completo en su score o en su bono, la empresa reconoce más mejora de la que existe.

*Diagrama: **Un indicador compartido es el final de una cadena.** Cuatro eslabones en fila, cada uno con un área dueña de sus palancas, desembocan en un indicador (por ejemplo OTIF o churn). Una flecha discontinua lleva al bono de cada área: la pregunta es si cada una se lleva el 100 %. Abajo, las tres señales: resultado de cadena, varios dueños de palancas y riesgo de doble crédito. Si el indicador solo tiene una de las tres, no necesita un método de reparto: necesita un dueño.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-diagrama-1))

El churn es el caso más difícil: tiene seis causas y mezcla efectos de cliente con efectos de mercado. Los demás son más amables, porque casi todos tienen una **identidad**: el total se escribe como una suma o un producto de partes que se miden. Donde hay identidad, el reparto se **calcula**; donde no, se **estima** con modelos y se valida con experimentos.

| Indicador | Cadena de causas | Áreas que influyen |
|---|---|---|
| Satisfacción (NPS) | entrega, producto, atención, precio, facturación | Logística, Calidad, Servicio, Pricing, Finanzas |
| OTIF | pronóstico, compras, planta, almacén, transporte | Demand Planning, Compras, Producción, Logística |
| Quiebres de stock | error del pronóstico, plazo del proveedor, política de inventario | Demand Planning, Compras, Inventarios |
| Costo de no calidad | diseño, proveedor, planta, transporte | Producto, Compras, Producción, Logística, Calidad |
| Días de cobro | venta, facturación, cobranza | Ventas, Finanzas, Servicio |
| Rotación de personal | jefe directo, compensación, carga, mercado | Recursos humanos y cada jefe |
| Margen por cliente | precio, mezcla, descuentos, costo de servir | Pricing, Ventas, Logística |
| Tiempo de instalación o lanzamiento | etapas en serie | Cada área dueña de una etapa |

La especificación de EVI (*Enterprise Value Intelligence*), la plataforma de referencia que estudiamos desde el [capítulo 17](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html), toma una decisión conservadora: en su primera versión **prohíbe** que un indicador compartido entre al score de dos áreas, para evitar la doble ponderación. El peso de gestión lo acuerdan las áreas ([capítulo 9](https://aaramirez.github.io/arboles-de-valor/09-el-score.html)); la causa se mide con el método que toque; y el beneficio en dinero se cuenta una sola vez ([capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html)).

## Satisfacción y recomendación: NPS y CSAT, con el análisis de comentarios por tema

El **NPS** (*Net Promoter Score*, índice de recomendación neta) sale de una pregunta: «¿qué tan probable es que nos recomiende a un amigo o colega?», de 0 a 10. Quien responde 9 o 10 es **promotor** (*promoter*), de 0 a 6 es **detractor** (*detractor*) y 7 u 8 es pasivo. El NPS es el porcentaje de promotores menos el de detractores; los pasivos no entran en la resta. Lo introdujo Fred Reichheld, de Bain & Company, en 2003 (la fuente oficial está en «Para saber más»). El **CSAT** (*Customer Satisfaction Score*, índice de satisfacción del cliente) es más simple y más local: el porcentaje de clientes que califican con 4 o 5, en una escala de 1 a 5, una entrega o un contacto concreto.

*Diagrama: **NPS, CSAT y los temas de los detractores.** Arriba, la escala de 0 a 10 con sus tres zonas. Al centro, 1.000 encuestas inventadas de tiendas de Alimentos Ejemplo: 520 promotores (52 %), 300 pasivos y 180 detractores (18 %), de donde NPS = 52 − 18 = 34; debajo, un CSAT de 84 % (840 de 1.000 califican con 4 o 5). A la derecha, los 180 detractores por el tema de su comentario: entregas 63, calidad 36, precio 31, atención 29 y facturación 21, cada uno con el área que responde.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-diagrama-2))

Por sí solo, el NPS no dice de quién es el problema. Lo que lo reparte es el **análisis de comentarios por tema**: cada detractor deja un texto libre («llegó tarde», «la bolsa vino rota», «me cobraron dos veces») y alguien, a mano o con un modelo de clasificación de texto, le asigna un tema. Esa clasificación es una **identidad**: los 180 detractores quedan en cinco temas y suman 180. Como cada detractor equivale a 0,1 puntos de NPS (1 de 1.000 encuestas es el 0,1 %), los 18 puntos que restan los detractores se reparten así:

| Tema | Detractores | Puntos de NPS que resta | Área |
|---|---|---|---|
| Entregas | 63 | 6,3 | Logística y distribución |
| Calidad del producto | 36 | 3,6 | Calidad |
| Precio | 31 | 3,1 | Pricing |
| Atención | 29 | 2,9 | Servicio al cliente |
| Facturación | 21 | 2,1 | Finanzas |
| **Total** | **180** | **18,0** |  |

Dos cuidados. Un comentario puede tocar dos temas («llegó tarde y nadie contestó»): hay que declarar la regla, como en el OTIF de la sección siguiente. Y lo que el cliente dice no siempre es lo que pasó: el tema declarado se **cruza con los registros**, igual que en el churn. Un detractor que habla de «precio» pero tuvo tres pedidos fallidos probablemente está molesto por la entrega.

Para ir más allá del texto se arma una **regresión de inductores de satisfacción** (*satisfaction driver regression*): la nota de cada cliente contra sus pedidos fallidos, reclamos y contactos repetidos, con la técnica del [capítulo 12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html). Sirve para estimar, no para probar causa. En el árbol, el NPS es de **diagnóstico**: no tiene fórmula hacia el **EBITDA** (*earnings before interest, taxes, depreciation and amortization*, el resultado operativo antes de intereses, impuestos, depreciación y amortización); su efecto económico pasa por el churn.

**Técnica que conviene:** descomposición por tema (identidad) cruzada con registros, más modelo de inductores para contrastar. No hace falta Shapley: cada área mejora su tema por separado.

## OTIF y nivel de servicio: pronóstico, compras, producción, almacén y transporte en una cadena

El **OTIF** (*On Time In Full*, a tiempo y completo) cuenta el porcentaje de pedidos que llegan **completos y a tiempo**, las dos cosas a la vez. Es más duro que el **fill rate** (*tasa de llenado*), que mide unidades entregadas sobre unidades pedidas: un pedido de diez líneas con nueve completas tiene un fill rate por línea de 90 % y cuenta como fallido en el OTIF. El **nivel de servicio** (*service level*) es el nombre general de la familia.

En noviembre de 2026, de una muestra de 5.000 pedidos, 4.550 llegaron completos y a tiempo: **OTIF = 91,00 %**. Los 450 fallidos tienen cada uno su causa registrada, y los eslabones son los de la cadena física de la empresa:

*Diagrama: **La cadena del OTIF.** De izquierda a derecha: pronóstico de demanda, compras, planta, almacén y transporte. Debajo de cada eslabón, una barra con los fallos que le tocan (74, 62, 92,5, 130,5 y 91), que suman los 450 pedidos fallidos de los 5.000 de noviembre de 2026. A la derecha, el resultado: 4.550 de 5.000, un OTIF de 91,00 %. Un pedido que falla por dos causas reparte medio fallo a cada una.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-diagrama-3))

El método para esta cadena es el **árbol de causas de cada pedido fallido**: por cada pedido que falla se pregunta qué eslabón lo rompió, con evidencia (el ticket del almacén, el lote de la planta, el reporte del transportista), y se pone una etiqueta de causa. Con todas las etiquetas se arma un **Pareto** (*Pareto chart*, gráfico de barras ordenadas de mayor a menor con su porcentaje acumulado). Lo que el proyecto imprime con `python -m evi otif --causas` es esto:

| Causa | Pedidos que la mencionan | Fallos repartidos | % | % acumulado |
|---|---|---|---|---|
| Almacén (*picking*, preparación de pedidos, y despacho) | 141 | 130,5 | 29,00 % | 29,00 % |
| Planta (producción) | 100 | 92,5 | 20,56 % | 49,56 % |
| Transporte (ruta y entrega) | 97 | 91,0 | 20,22 % | 69,78 % |
| Pronóstico de demanda | 78 | 74,0 | 16,44 % | 86,22 % |
| Compras (falta de material) | 69 | 62,0 | 13,78 % | 100,00 % |

Las **menciones** suman 485 y los **fallos repartidos** suman 450. La diferencia son los **35 pedidos con más de una causa**: contarlos enteros para cada causa sería contar 35 fallos de más. La regla del Pareto del curso es repartir un pedido con dos causas por partes iguales: una **convención declarada**, no la verdad, y otras reglas razonables cambian el orden de la tabla.

> **Laboratorio interactivo: Árbol de causas de un pedido fallido**
>
> Marca qué eslabón falló en 50 pedidos fuera de OTIF y mira cómo se reparte la culpa entre pronóstico, compras, planta, almacén y transporte. Cambia la regla de reparto (menciones, partes iguales, aguas arriba, aguas abajo) y observa qué área sube o baja y cuánto suman las barras.
>
> Muestra sintética de 50 pedidos fallidos de Alimentos Ejemplo, con casi la misma proporción de causas que los 450 de noviembre de 2026 (el Pareto exacto de los 450 lo imprime `python -m evi otif --causas`). Cada tarjeta trae la evidencia registrada; los botones **P** (pronóstico), **C** (compras), **Pl** (planta), **A** (almacén) y **T** (transporte) son tu diagnóstico. Un pedido con dos causas se resalta.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-lab-1

Si el almacén eliminara la mitad de sus fallos (65,25 de los 5.000 pedidos), el OTIF subiría de 91,00 % a casi 92,3 %, unos 1,3 puntos porcentuales (pp). Pero **cuánto vale eso en EBITDA** no tiene fórmula en el modelo de referencia: el precio neto y las unidades vendidas ya incluyen el efecto de la disponibilidad, y multiplicarlos otra vez por el OTIF sería contar dos veces. Por eso el diagnóstico del proyecto marca el OTIF como «No cuantificado»; para ponerle dinero habría que sustituir la fórmula agregada por una descomposición coherente y publicar una nueva versión del modelo.

*Esta sección tiene código; si no programas, lee el primer párrafo de cada práctica.*

### Práctica (en la terminal): El Pareto de causas del OTIF

Vas a imprimir el OTIF de noviembre de 2026 y su Pareto con el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Corre el comando desde la raíz del proyecto.

```
# Windows
python -m evi otif --causas

# macOS y Linux
python3 -m evi otif --causas
```

1. Lee la primera línea: 4.550 de 5.000 pedidos, OTIF de 91,00 %.
2. Suma la columna «Pedidos que la mencionan» y la de «Fallos repartidos».
3. Busca el porcentaje acumulado: ¿con cuántas causas llegas al 70 % de los fallos?

**Qué observar:** las menciones suman 485 y los fallos repartidos suman 450, que son los pedidos fallidos reales; los 35 pedidos con más de una causa son la diferencia. Tres causas (almacén, planta y transporte) explican casi el 70 % de los fallos, y esa concentración es la razón de ser de un Pareto.

### Práctica (en la terminal): Cuatro reglas para repartir los pedidos con dos causas

Vas a repartir los mismos 450 pedidos fallidos con cuatro reglas distintas con un programa corto del capítulo, `cap14/reglas_otif.py`, que usa `evi.otif` sin modificarlo.

```
# Windows
python -m cap14.reglas_otif

# macOS y Linux
python3 -m cap14.reglas_otif
```

1. Compara las cuatro columnas: menciones, partes iguales, aguas arriba (la primera causa de la cadena se lleva todo) y aguas abajo (la última).
2. Mira la fila «Suma» de cada columna.
3. Busca la causa que más cambia entre «aguas arriba» y «aguas abajo».

**Qué observar:** solo «menciones» suma de más (485). Con «aguas arriba», el pronóstico sube de 74 a 78 y el transporte baja de 91 a 85; con «aguas abajo», el transporte sube a 97. Ninguna regla es la verdadera: la que se elige decide quién queda arriba en la tabla, y por eso se declara y se escribe junto al número.

**Técnica que conviene:** árbol de causas por pedido y Pareto con regla de reparto declarada (identidad). Si dos áreas pueden mejorar a la vez y el efecto conjunto importa, se agrega Shapley (capítulo 13); si no hay etiquetas de causa, primero hay que empezar a registrarlas.

## Quiebres de stock y disponibilidad: el error del pronóstico, el plazo del proveedor y la política de inventario

Un **quiebre de stock** (*stockout*) ocurre cuando un producto se agota y hay demanda que no se puede atender. Lo mueven tres cosas. El **error del pronóstico** (*forecast error*): si se vendió más de lo previsto, el stock no alcanza; la medida habitual es el **WAPE** (*Weighted Absolute Percentage Error*, error porcentual absoluto ponderado: la suma de los errores absolutos dividida por la suma de la demanda real). El **plazo del proveedor** (*lead time*): si el material llega tarde, la planta para. Y la **política de inventario** (*inventory policy*): cuánto colchón se decide guardar, el **stock de seguridad** (*safety stock*).

La herramienta para repartir la variabilidad entre factores es la **descomposición de la varianza** (*variance decomposition*). La **varianza** mide cuánto se dispersa un número alrededor de su promedio; si el faltante semanal de una familia de galletas es la suma de efectos que no se mueven juntos, su varianza es la suma de las varianzas de cada efecto. Con datos inventados de Alimentos Ejemplo:

| Factor | Desviación (unidades por semana) | Varianza | Parte de la varianza |
|---|---|---|---|
| Error del pronóstico | 300 | 90.000 | 64,3 % |
| Variación del plazo del proveedor | 200 | 40.000 | 28,6 % |
| Otros (exactitud del inventario, mermas) | 100 | 10.000 | 7,1 % |
| **Total** | 374 | 140.000 | 100 % |

*Diagrama: **La varianza de los quiebres, repartida.** Dos barras apiladas: hoy, el pronóstico explica 64,3 %, el plazo 28,6 % y lo demás 7,1 %, con una desviación total de 374 unidades y un stock de seguridad de unas 617; con un pronóstico mejor (la desviación baja de 300 a 240), el total baja a 328 y el stock de seguridad a unas 541, 76 unidades menos. Abajo, la regla para leerlo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-diagrama-4))

La política de inventario no aporta varianza: es lo que **cubre** la varianza de los otros dos. El stock de seguridad se calcula como $z \times \sigma_{total}$, donde $\sigma_{total}$ es la desviación total y $z$ es un factor que fija cuánto servicio se quiere (1,65 corresponde a un servicio de unos 95 %). Hoy: 1,65 × 374 ≈ 617 unidades. Si Demand Planning baja su desviación de 300 a 240, la varianza total pasa a 107.600, la desviación a 328 y el colchón a unas 541 unidades: **76 menos** que guardar y financiar. El ahorro nace en el pronóstico y lo recibe quien define el colchón: conviene acordar la meta entre las dos áreas, no que cada una la reclame completa.

Un límite: la suma de varianzas es exacta solo si los factores no se mueven juntos. Si un pronóstico malo y un proveedor tardío coinciden en las mismas semanas (temporada alta), hay covarianzas y el reparto se estima con un modelo y se declara.

**Técnica que conviene:** descomposición de la varianza para repartir la incertidumbre, y reparto del colchón por la reducción que logra cada factor. Como los quiebres pasan por el volumen vendido, su efecto en el EBITDA se modela como disponibilidad dentro de las unidades, nunca como un multiplicador aparte.

## Costo de no calidad y devoluciones: diseño, proveedor, planta y transporte; Ishikawa, Pareto y PAF

El **costo de no calidad** (*cost of poor quality*, COPQ) es lo que le cuesta a la empresa hacer mal las cosas: producto desechado, lotes reprocesados, devoluciones, reclamos. La idea de contarlo como dinero la popularizó H. James Harrington (1987) sobre el término «costos de calidad» de Feigenbaum. Una de las formas clásicas de ordenarlo es el modelo **PAF** (*Prevention, Appraisal, Failure*: prevención, evaluación y falla): lo que se **invierte** para que no haya defectos (prevención: capacitación, diseño robusto; evaluación: inspección y pruebas) y lo que se **paga** por los defectos (falla interna: *scrap* (merma de producción) y retrabajo antes de salir; falla externa: devoluciones y reclamos después de salir).

Con datos inventados de Alimentos Ejemplo, el costo de no calidad es de US$2.400.000 al año: US$300.000 de prevención, US$500.000 de evaluación, US$900.000 de falla interna y US$700.000 de falla externa. Las devoluciones (US$700.000) son la falla externa, y la pregunta es de qué eslabón vienen. Para encontrarlo se usan dos herramientas de calidad. El **diagrama de Ishikawa** (*fishbone diagram*, de espina de pescado, que popularizó Kaoru Ishikawa en la década de 1960) pone el problema en la cabeza del pescado y las familias de causas en las espinas. El **Pareto** ordena esas causas por su monto.

*Diagrama: **Devoluciones de Alimentos Ejemplo, de la espina al Pareto.** Arriba, un diagrama de Ishikawa: en la cabeza, devoluciones de US$700.000 al año; en las espinas, material del proveedor (US$245.000, 35 %), planta (US$210.000, 30 %), transporte y almacén (US$140.000, 20 %) y diseño del empaque (US$105.000, 15 %). Abajo, el costo de no calidad total (US$2.400.000) partido en el modelo PAF: prevención, evaluación, falla interna y falla externa.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-diagrama-5))

La clave es que **cada devolución lleve un código de causa raíz** en el sistema de calidad. Con él, el reparto es una identidad: 245.000 + 210.000 + 140.000 + 105.000 = 700.000. El proveedor (Compras) se lleva 35 %, la planta (Producción) 30 %, el transporte (Logística) 20 % y el empaque (Producto) 15 %. Calidad, dueña del indicador, no es dueña de ninguna causa: mide y coordina.

Hay una trampa contable. Una devolución reduce los ingresos (el cliente recibe una nota de crédito), mientras que el *scrap* de la planta es un costo. Son cuentas distintas, y el mismo defecto puede aparecer en las dos. En el modelo de referencia no hay un nodo de devoluciones: su efecto vive dentro del precio neto y del **COGS** (*cost of goods sold*, costo de ventas), y el indicador es de diagnóstico. Antes de prometer un beneficio hay que fijar a qué cuenta pertenece.

**Técnica que conviene:** Pareto con código de causa raíz (identidad) y Ishikawa para descubrir las familias de causas cuando todavía no hay códigos.

## Mora y días de cobro (DSO): la venta a quien no debía, la factura con errores y la cobranza tardía

La **mora** (*delinquency*) es la parte de la cartera que ya pasó de su vencimiento. Los **días de cobro** o **DSO** (*Days Sales Outstanding*, días de ventas pendientes de cobro) dicen cuántos días de ventas están todavía sin cobrar: cuentas por cobrar dividido entre las ventas a crédito, por los días del periodo. Supón, para simplificar, que todas las ventas de Alimentos Ejemplo son a crédito: US$100.000.000 al año son 273.973 al día. Con un DSO de **45 días**, las cuentas por cobrar son 45 × 273.973 ≈ US$12.328.767.

El plazo acordado con los clientes es de 30 días, de modo que **15 días son atraso**. Esos 15 días son la cadena de la mora:

| Causa del atraso | Área | Días de DSO | Caja inmovilizada (US$) |
|---|---|---|---|
| Factura con errores (disputas, datos mal puestos) | Facturación (Finanzas) | 5 | 1.369.863 |
| Cobranza tardía (el recordatorio sale tarde) | Cobranza (Finanzas) | 6 | 1.643.836 |
| Venta a quien no debía pagar a tiempo (crédito mal otorgado) | Ventas y crédito | 4 | 1.095.890 |
| **Total** |  | **15** | **4.109.589** |

Se calcula con una **identidad por factura**: cada factura vencida tiene un código de motivo, y el atraso de cada motivo es la suma de monto × días de atraso de sus facturas, dividida entre las ventas diarias. Los códigos salen de los sistemas de facturación y de cobranza.

Hay un punto fino que se pierde seguido: **cada día de DSO es caja, no EBITDA**. Bajar el DSO en 5 días libera 5 × 273.973 ≈ US$1.369.863 de caja una sola vez, pero no mueve los ingresos ni los costos: una reducción de inventario no se registra como ahorro de EBITDA por su valor en balance, y el mismo razonamiento vale para el DSO. Lo que sí toca el estado de resultados es la **cartera incobrable** (lo que nunca se cobra), que en el modelo de referencia no tiene un nodo propio, de modo que el indicador queda en el diagnóstico como «No cuantificado». Y como la venta a quien no debía mezcla decisiones de Ventas y de Finanzas, el reparto del crédito mal otorgado conviene acordarlo: 50 y 50 es una regla válida si se declara.

**Técnica que conviene:** partición del atraso por motivo de cada factura (identidad), con el peso de gestión acordado entre Ventas y Finanzas.

## Rotación de personal: el jefe directo, la compensación, la carga de trabajo y el mercado

La rotación sí está en el árbol, con fórmula: el gasto de reemplazo es empleados cubiertos × rotación × costo incremental de reemplazo = 1.000 × 20 % × US$10.000 = US$2.000.000, y bajarla de 20 % a 15 % vale +US$500.000 (el caso T-FIN-06). Cada punto porcentual de rotación vale US$100.000. Lo que el árbol no dice es **por qué se van**.

Las **encuestas de salida** (*exit surveys*) preguntan el motivo. Con 200 bajas en el año y datos inventados, las respuestas declaradas son: compensación 70, jefe directo 50, carga de trabajo 40, mercado (una oferta externa) 30 y otros 10. Como en el churn y en el NPS, lo declarado se **cruza con los datos**: 15 de las 70 personas que dijeron «compensación» ganaban más que la mediana de su banda y salieron de equipos con rotación alta, así que probablemente se fueron por su jefe. Con esa corrección:

| Motivo | Declarado | Corregido | Costo de reemplazo (US$) |
|---|---|---|---|
| Compensación | 70 | 55 | 550.000 |
| Jefe directo | 50 | 65 | 650.000 |
| Carga de trabajo | 40 | 40 | 400.000 |
| Mercado | 30 | 30 | 300.000 |
| Otros | 10 | 10 | 100.000 |
| **Total** | **200** | **200** | **2.000.000** |

Cada baja cuesta US$10.000, de modo que el reparto en dinero es el reparto en personas por 10.000, y suma exactamente el gasto de reemplazo del árbol. Quién influye: Recursos humanos controla la compensación y el proceso de salida; el **jefe directo** controla el clima y la carga de su equipo, y el área de cada jefe responde por él; el mercado no es controlable. Para saber *dónde* está el problema de jefe se usa una **curva de supervivencia por equipo** (Kaplan-Meier, capítulo 13): si un equipo pierde a la mitad de su gente en un año y los demás no, el motivo «jefe directo» deja de ser una opinión.

Un cuidado: no se le acredita el mismo ahorro a Recursos humanos y a cada jefe. Con una meta de rotación compartida, el beneficio se cuenta una sola vez en la cuenta de gasto de reemplazo.

**Técnica que conviene:** partición por motivo con cruce de datos (identidad) y curva de supervivencia por jefe; la retención que haga falta (por ejemplo, US$100.000 de programas) se resta del beneficio ([capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html)).

## Margen por cliente y ARPU: precio, mezcla, descuentos de ventas y costo de servir

El **ARPU** (*Average Revenue Per User*, ingreso medio por usuario) es el nombre que usan los operadores de telecomunicaciones para el ingreso por cliente; en Alimentos Ejemplo sería el **ingreso medio por cliente activo**: US$100.000.000 entre 200.000 clientes son US$500 al año (5 pedidos × 2 unidades × US$50). Lo que importa es el **margen por cliente**: lo que queda tras los costos que ese cliente provoca. Los clientes no cuestan lo mismo. El **costo de servir** (*cost to serve*) es lo que cuesta atender a un tipo de cliente: visitas, entregas pequeñas, atención. Se calcula con costeo por actividades, que el [capítulo 6](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html) explica.

Con cuatro segmentos inventados, y la contribución unitaria de US$24,50 por unidad (50 − 13,50 − 9 − 3) del modelo de referencia:

| Segmento | Clientes | Ingresos | Contribución | Costo de servir | Margen tras servir | Por cliente |
|---|---|---|---|---|---|---|
| Tienda de barrio | 90.000 | 36,0 M | 17,64 M | 2,70 M | 14,94 M | US$166 |
| Minimercado | 50.000 | 30,0 M | 14,70 M | 1,50 M | 13,20 M | US$264 |
| Cadena | 20.000 | 20,0 M | 9,80 M | 0,60 M | 9,20 M | US$460 |
| En línea | 40.000 | 14,0 M | 6,86 M | 1,20 M | 5,66 M | US$142 |
| **Total** | 200.000 | 100,0 M | 49,00 M | 6,00 M | 43,00 M | US$215 |

El costo de servir suma los US$6.000.000 de gasto comercial del árbol, y el margen tras servir (43 M) menos los costos fijos de producción y logística (9 M) y el resto del **OPEX** (*operating expenses*, gastos operativos; 14 M) deja los 20 M de EBITDA. Lo que sorprende: el cliente «en línea» deja menos por cliente (US$142) que una tienda de barrio (US$166).

Cuando el ARPU cambia, se pregunta qué lo movió, y la herramienta es el puente **precio, volumen y mezcla** (*price-volume-mix*, PVM). La **mezcla** (*mix*) es cuánto pesa cada segmento. Si el año pasado el ingreso medio por cliente fue US$482,30 y este año US$500, la diferencia de US$17,70 se parte con una identidad: la **mezcla** (los clientes se movieron hacia segmentos que valen más: 4,70) y **dentro de cada segmento** (precio, descuentos y unidades por cliente: 13,00). Con las participaciones de clientes de antes (48, 25, 9 y 18 %) y de ahora (45, 25, 10 y 20 %), y el ingreso por segmento (390, 590, 980 y 330 antes; 400, 600, 1.000 y 350 ahora), sale exacto: 4,70 + 13,00 = 17,70. Pricing responde por el segundo término y Ventas y Marketing por el primero.

**Técnica que conviene:** puente PVM (identidad) más costeo del costo de servir; el efecto de un descuento o una promoción sobre el precio y la demanda se prueba con un experimento, porque no es una identidad.

## Tiempo de instalación y de lanzamiento: procesos en serie, el cuello de botella y el reparto por etapa

El último tipo es el tiempo. Cuánto tarda en darse de alta un cliente nuevo, de la firma a la primera entrega, o en lanzarse un producto, de la idea a la distribución, es la **suma de las etapas**, y cada etapa es de un área. En un proceso **en serie** (*serial process*), cada etapa espera a la anterior: el tiempo total es la suma de los tiempos y la parte de cada etapa es su tiempo dividido entre el total. Cuando algunas etapas pueden correr **en paralelo**, solo cuentan las del **camino crítico** (*critical path*): la cadena más larga fija la fecha final. Una etapa fuera del camino tiene **holgura** (*slack*): puede demorarse sin cambiar el total, hasta agotarla.

*Diagrama: **Un lanzamiento de 80 días.** Siete etapas sobre una línea de días: idea (10), formulación y pruebas (30), diseño de empaque (20, en paralelo con la formulación), aprobación sanitaria (25), compra de ingredientes nuevos (15, en paralelo con la aprobación), corrida piloto (8) y distribución inicial (7). El camino crítico (en el color de acento) suma 80 días; el diseño y las compras tienen 10 días de holgura cada uno. En serie serían 115.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-diagrama-6))

Con datos inventados, el lanzamiento tarda 80 días: la formulación pesa 37,5 % (30 de 80), la aprobación sanitaria 31,25 % (25 de 80), la idea 12,5 %, el piloto 10 % y la distribución 8,75 %. El **cuello de botella** (*bottleneck*) del tiempo es la formulación. No es el cuello de botella de capacidad (la etapa más lenta de una línea limita cuántas unidades salen); aquí importa cuánto tarda una unidad en recorrerlo todo, y manda la suma del camino crítico. Marketing y Compras no responden por los 80 días hasta que agoten su holgura.

> **Laboratorio interactivo: Tiempos en serie**
>
> Alarga o acorta una etapa del alta de un cliente o del lanzamiento de un producto y mira cuánto cambia el tiempo total, qué etapa es el cuello de botella y cuáles tienen holgura. Apaga el paralelo para ver el proceso en serie y cuántos días ahorraba.
>
> Duraciones inventadas para Alimentos Ejemplo, en días. El **camino crítico** es la cadena de etapas que fija la fecha final; una etapa fuera de él tiene **holgura**. El reparto por etapa se calcula solo sobre el camino crítico: las etapas con holgura no pesan en el tiempo total mientras no la agoten.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-lab-2

**Técnica que conviene:** reparto por etapa del camino crítico (identidad). La ruta crítica cambia cuando una etapa con holgura se alarga más allá de ella: la lista de responsables cambia con ella.

## Tabla de decisión: para cada tipo de indicador compartido, el método de reparto que conviene y la evidencia que pide

Repasando los ocho indicadores aparecen cuatro preguntas que deciden el método:

1. **¿Hay una identidad?** Si el total se parte en partes que se miden, se **calcula** (método 1 del capítulo 13, el Pareto, el PVM, la ruta crítica).
2. **¿Hay datos?** Sin identidad pero con historia y dueño por variable, se **estima** con un modelo (método 3) y se rotula como hipótesis.
3. **¿Se puede experimentar?** Con un grupo de control, se **valida** con evidencia causal (método 4).
4. **¿Hay mejoras conjuntas?** Si dos áreas mejoran a la vez y el efecto no es la suma, se reparte con **Shapley** (método 5).

Y siempre, el **peso de gestión** (método 2 del capítulo 13) se acuerda al final, informado por lo anterior.

| Tipo de indicador | Ejemplo | Método que conviene | Evidencia que pide |
|---|---|---|---|
| Cadena con causa registrada | OTIF, devoluciones, mora | Partición por causa y Pareto | Código de causa por caso y regla para casos con dos causas |
| Opinión con comentarios | NPS, CSAT | Partición por tema, cruzada con registros | Clasificación de comentarios y datos operativos del cliente |
| Variabilidad de factores independientes | Quiebres de stock | Descomposición de la varianza | Historia por factor y una prueba de que no se mueven juntos |
| Motivo declarado | Rotación | Partición por motivo y supervivencia por equipo | Encuesta de salida y registros de personal |
| Promedio por segmentos | Margen por cliente, ARPU | Puente PVM y costo de servir | Ingreso y costo por segmento |
| Tiempo en etapas | Instalación, lanzamiento | Camino crítico y reparto por etapa | Tiempos por etapa y dependencias |
| Efecto conjunto de áreas | Churn con interacción | Shapley (capítulo 13) | Función de mejoras por subconjunto de áreas |
| Indicador nuevo sin datos | cualquiera | Consenso entre áreas y empezar a medir | Dueños acordados y registro de causas |

> **Laboratorio interactivo: ¿Qué método uso?**
>
> Elige un indicador compartido, responde las cuatro preguntas (¿hay identidad?, ¿hay datos?, ¿se puede experimentar?, ¿hay mejoras conjuntas?) y mira el método recomendado y la evidencia que pide. Cambia una respuesta y mira cómo se reordena.
>
> Las respuestas que trae cada indicador son las del texto del capítulo (de Alimentos Ejemplo); cámbialas y mira cómo se reordena la recomendación. Es una regla de decisión del curso, no una fórmula: sirve para empezar la conversación con las áreas, no para cerrarla. Los métodos 1 a 5 son los del capítulo «Repartir el churn». En los quiebres de stock la partición es la descomposición de la varianza y no hace falta Shapley.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html#14-lab-3

> **Un caso real.** Una empresa de alimentos de la región tenía el OTIF como meta de tres directores: logística, producción y compras, y cada uno cobraba un bono completo cuando el indicador subía. El día que empezaron a registrar una causa por cada pedido fallido, el debate cambió: una parte venía de pedidos con dos causas que ninguno quería. Acordaron una regla de reparto escrita (medio fallo por causa), una meta compartida contada una vez y un bono compuesto, en vez de tres bonos completos. Las reuniones dejaron de ser sobre quién tenía la culpa.

> **En la práctica.** Los datos de estos indicadores ya viven en sistemas que casi toda empresa tiene: las encuestas de satisfacción las recogen el **CRM** (*customer relationship management*, el sistema de clientes) y las plataformas de experiencia de cliente; los códigos de falla y de devolución, el sistema de calidad del **ERP** (*enterprise resource planning*, el sistema que lleva la empresa); los pedidos fallidos, el sistema de gestión de almacenes y de transporte; los motivos de salida, el sistema de recursos humanos. El trabajo no es comprar una herramienta: es acordar el código de causa, obligar a llenarlo y que el reparto salga de una definición única ([capítulo 15](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html)). Un Pareto y un diagrama de Ishikawa se pueden armar en una hoja de cálculo; lo caro es tener las etiquetas.

La idea clave: **Todo indicador que nace de una cadena se comparte: se reparte por eslabón cuando la cadena es una identidad y con modelos y experimentos cuando no lo es.**

### Pruébate

- **Un pedido de diez líneas llega con nueve completas y a tiempo. ¿Cuenta como OTIF?**
  Respuesta: No: el OTIF exige el pedido completo; el fill rate por línea sería 90 %, pero el pedido falla.
- **¿Por qué el Pareto de OTIF suma 450 y no 485?**
  Respuesta: Porque 35 pedidos tienen dos causas y se reparte medio fallo a cada una; las 485 son menciones.
- **Con 520 promotores, 300 pasivos y 180 detractores de 1.000 encuestas, ¿cuánto es el NPS?**
  Respuesta: 52 − 18 = 34; los pasivos no entran en la resta.
- **Bajar el DSO en 5 días libera cerca de 1,37 millones de dólares. ¿Es EBITDA?**
  Respuesta: No: es caja una sola vez; el EBITDA no cambia por una reducción de capital de trabajo.
- **Una etapa con 10 días de holgura se retrasa 4 días. ¿Cambia el tiempo total?**
  Respuesta: No: sigue dentro de su holgura; cambiaría si se retrasara más de 10 días.
- **¿Por qué la suma de varianzas reparte exactamente los quiebres solo a veces?**
  Respuesta: Porque es exacta si los factores no se mueven juntos; con covarianzas hay que estimar el reparto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué un factor de 1,65 corresponde a un servicio de cerca de 95 % y cuál correspondería al 99 %?
   Pista: busca «z-score distribución normal estándar nivel de servicio».
2. ¿Qué es el método de la ruta crítica y en qué se diferencia de la técnica de evaluación de programas?
   Pista: busca «critical path method vs program evaluation review technique».
3. ¿Por qué el CSAT usa una escala de 1 a 5 y qué es una escala de Likert?
   Pista: busca «escala de Likert 5 puntos».
4. ¿Cómo clasifica un modelo de temas (*topic modeling*) los comentarios de los clientes sin que alguien los lea uno por uno?
   Pista: busca «topic modeling comentarios de clientes».
5. ¿Qué es el ciclo de conversión de efectivo (*cash conversion cycle*) y cómo se relaciona con el DSO?
   Pista: busca «cash conversion cycle days sales outstanding».

### Para saber más

- [Net Promoter System: cómo se mide el NPS (inglés)](https://www.netpromotersystem.com/about/measuring-your-net-promoter-score/) · referencia
- [Reichheld, «The One Number You Need to Grow», Harvard Business Review, 2003 (inglés)](https://hbr.org/2003/12/the-one-number-you-need-to-grow) · lectura
- [Diagrama de Ishikawa (inglés)](https://en.wikipedia.org/wiki/Ishikawa_diagram) · lectura
- [Costo de mala calidad, COPQ (inglés)](https://en.wikipedia.org/wiki/Cost_of_poor_quality) · lectura
- [Gráfico de Pareto (inglés)](https://en.wikipedia.org/wiki/Pareto_chart) · lectura
- [Días de ventas pendientes de cobro, DSO (inglés)](https://en.wikipedia.org/wiki/Days_sales_outstanding) · lectura
