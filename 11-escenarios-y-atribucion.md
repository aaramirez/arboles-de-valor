---
titulo: "Escenarios combinados: interacciones, puente secuencial y Shapley"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 11 de 23"
url: https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Escenarios combinados: interacciones, puente secuencial y Shapley

*Valeria Saavedra junta cuatro mejoras en un solo escenario y el árbol le dice que el EBITDA sube 5.580.600 dólares. Cuando suma lo que vale cada mejora por separado le salen 5.490.000. Este capítulo explica de dónde salen esos 90.600 dólares, cómo se reparte el total con un puente reproducible, por qué el reparto cambia con el orden y qué aporta el valor de Shapley para decidirlo con una regla justa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html.

Valeria Saavedra, directora financiera de **Alimentos Ejemplo**, tiene que presentar un plan al comité: subir el precio un 2 %, ganar un 3 % más de clientes, bajar los tres costos variables por unidad un 2 % y recortar el gasto operativo un 5 %. El árbol de valor le da un número, +5.580.600 dólares de **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización), y enseguida llegan las dos preguntas de siempre: «¿por qué no es la suma de lo que vale cada cosa?» y «¿cuánto de esto le toca a cada área?». Este capítulo responde las dos. Si necesitas repasar cómo se mueve una entrada del árbol y llega al EBITDA, mira el [capítulo 10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html); aquí se combinan esos movimientos.

*Este capítulo usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

> **Imagínalo así.** Piensa en una cocina con dos cocineros. Uno corta las verduras y el otro prepara la salsa. Cada uno solo, en una hora, termina diez platos. Juntos terminan veintitrés, porque mientras uno corta el otro ya tiene la salsa lista y nadie espera. Esos tres platos de más no los hizo ninguno de los dos solo: salieron de **trabajar juntos**. Si quieres pagarle a cada uno «lo que produjo», tienes que decidir qué haces con esos tres platos. Un escenario combinado del árbol de valor es esa cocina, y el reparto de los platos de más es el tema del capítulo.

## Dos cambios a la vez: precio y volumen y el término cruzado que nadie pidió

Alimentos Ejemplo vende 2.000.000 de unidades a 50 dólares: ingresos de 100.000.000. Esa cuenta es una multiplicación, y una multiplicación se puede dibujar como un rectángulo: un lado es el precio, el otro son las unidades, y el área son los ingresos. Si el precio sube un 2 %, el rectángulo crece una franja. Si las unidades suben un 3 %, crece otra franja. Pero si suben **las dos**, el rectángulo también crece en la esquina donde las franjas se encuentran.

*Diagrama: **El cruce.** A la izquierda, los ingresos como rectángulo: arriba la franja del precio (+2 %, o sea 2.000.000), a la derecha la de los clientes (+3 %, o sea 3.000.000 de ingresos) y en la esquina el **cruce**, 2 % × 3 % × 100.000.000 = 60.000. No está a escala: el cruce real es mucho más chico que las franjas. A la derecha, los cruces de T-FIN-07 (dos no nulos), sumados: 90.600.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html#11-diagrama-1))

Con números: los ingresos base son 100.000.000. Con precio +2 % solo son 102.000.000 (+2.000.000). Con clientes +3 % solo son 103.000.000 (+3.000.000). Con los dos, son 102.000.000 × 1,03 = 105.060.000, es decir, **+5.060.000**, y no los 5.000.000 que da la suma. Los 60.000 de diferencia son 0,02 × 0,03 × 100.000.000: el **término cruzado** (*cross term*, también *interacción*, *interaction*). Nadie lo pidió: aparece solo, porque los ingresos son un **producto**.

En general, si un resultado es $R = P \times Q$ y los dos factores cambian en proporciones $a$ y $b$, el cambio total es

$$
\Delta R = R\,(a + b + a\,b)
$$

En palabras: lo que aporta cada uno por separado, más el producto de los dos. Mientras $a$ y $b$ sean pequeños, el producto $ab$ es minúsculo (con 2 % y 3 % es 0,06 %); crece rápido cuando los cambios son grandes. Un árbol de valor está lleno de productos (ingresos = unidades × precio; unidades = clientes × frecuencia × unidades por pedido; materiales = unidades × costo de material), de modo que **las interacciones son la regla, no la excepción**. La especificación de **EVI** (*Enterprise Value Intelligence*, la plataforma de referencia cuya especificación estudia el curso) lo dice así: en escenarios combinados hay que informar las interacciones y no sumar impactos aislados como si fueran independientes.

Una consecuencia que se olvida: dos mejoras pueden valer mucho juntas y poco por separado, o al revés. Un cambio de precio sobre clientes que se van no vale lo mismo que sobre clientes que se quedan.

## El escenario T-FIN-07: +5,58 millones de EBITDA y por qué no es la suma de sus partes

El **caso dorado** (*golden case*, un caso de prueba cuyo resultado correcto ya se conoce) T-FIN-07 de la especificación junta cuatro **grupos de cambios**: precio +2 %; clientes activos +3 %; los tres costos variables unitarios (material, producción y logística) −2 %; y todas las partidas de **OPEX** (*Operating Expenses*, gastos operativos) −5 %. El motor evalúa el resultado, con el **COGS** (*Cost of Goods Sold*, costo de ventas) partido en variable y fijo, así:

| Concepto | Base | Escenario T-FIN-07 |
|---|---|---|
| Unidades | 2.000.000 | 2.060.000 |
| Precio neto | 50,00 | 51,00 |
| Ingresos | 100.000.000 | 105.060.000 |
| COGS variable | 51.000.000 | 51.479.400 |
| COGS fijo | 9.000.000 | 9.000.000 |
| OPEX | 20.000.000 | 19.000.000 |
| **EBITDA** | **20.000.000** | **25.580.600** |

El cambio es +5.580.600 (un 27,9 % del EBITDA base y un margen que pasa de 20,00 % a 24,35 %). Ahora mide cada grupo **solo**, con los otros tres en su valor base:

| Grupo de cambios | Impacto aislado (USD) |
|---|---|
| Precio +2 % | 2.000.000 |
| Clientes +3 % | 1.470.000 |
| Tres costos variables −2 % | 1.020.000 |
| OPEX −5 % | 1.000.000 |
| **Suma de los aislados** | **5.490.000** |
| **Cambio real del escenario** | **5.580.600** |
| **Interacción** | **+90.600** |

Fíjate en que el cliente +3 % aislado vale 1.470.000 y no los 3.000.000 de ingresos que parecen: cada unidad adicional trae su propio costo variable, y lo que queda es la contribución unitaria, 24,50 dólares por 60.000 unidades. La interacción de 90.600 tiene dos fuentes exactas. La primera es el cruce de precio con clientes: 60.000, el que ya conoces. La segunda es el cruce de costos con clientes: al vender 3 % más unidades, el ahorro de 2 % en el costo por unidad se aplica a más unidades, y eso son 3 % × 1.020.000 = 30.600. Precio y costos no se cruzan (cambiar el precio no cambia el costo de una unidad) y el OPEX no se cruza con nada, porque en este modelo es un monto que no depende del volumen. Sesenta mil más treinta mil seiscientos son los 90.600.

## El puente secuencial (*bridge*): un orden explícito y una suma que reconcilia

El comité no quiere oír «hay una interacción de 90.600». Quiere una tabla donde cada área vea cuánto aportó su cambio y donde la suma dé 5.580.600. Esa tabla es el **puente** (*bridge*, también *waterfall*, «cascada»), y se arma con un procedimiento muy simple:

1. Fija un **orden** de los cambios: por ejemplo, precio, clientes, costos, opex.
2. Calcula el EBITDA base.
3. Aplica el primer cambio y calcula el EBITDA. La diferencia con el paso anterior es su **contribución**.
4. Aplica el segundo cambio **encima del primero** y repite. Y así hasta el último.

El motor lo hace por ti. En el orden por defecto, los pasos son:

| Paso | Cambio | EBITDA antes | EBITDA después | Contribución | % del total |
|---|---|---|---|---|---|
| 1 | Precio | 20.000.000 | 22.000.000 | +2.000.000 | 35,84 % |
| 2 | Clientes | 22.000.000 | 23.530.000 | +1.530.000 | 27,42 % |
| 3 | Costos | 23.530.000 | 24.580.600 | +1.050.600 | 18,83 % |
| 4 | Opex | 24.580.600 | 25.580.600 | +1.000.000 | 17,92 % |

*Diagrama: **El puente de T-FIN-07.** Cada barra verde es la contribución de un cambio, apoyada sobre el EBITDA que dejó el cambio anterior; la primera barra parte de 20 millones y la última llega a 25,58. Debajo de cada barra, su porcentaje del total. Lo importante: las cuatro contribuciones suman exactamente el cambio total, sin residuo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html#11-diagrama-2))

La propiedad que hace útil al puente es que **reconcilia**: la suma de las contribuciones es, por construcción, el cambio total, porque cada paso empieza donde terminó el anterior. En EVI es el requisito **FR-21** (*functional requirement 21*, el requisito funcional número 21 de la especificación): el puente se acepta solo si su total coincide con el cambio del EBITDA dentro de la tolerancia (un centavo). Mira lo que pasó con la interacción: el cambio de clientes aislado valía 1.470.000, pero en el puente aparece con 1.530.000. Los 60.000 de diferencia son el cruce con el precio, que ya estaba aplicado, y el puente se los dio a quien llegó **después**.

*Esta sección tiene código; si no programas, lee este párrafo y salta al laboratorio.* En `evi/puente.py`, la función `puente` recibe los grupos en el orden de aplicación y acumula sus ajustes: para cada grupo vuelve a evaluar el modelo con todos los ajustes acumulados hasta ese punto y guarda la diferencia con el EBITDA anterior. Es corto a propósito, para que veas que un puente no es magia: son evaluaciones del mismo motor, una tras otra. El comando `python -m evi puente T-FIN-07` imprime la tabla de arriba.

## El problema del orden: el mismo total repartido de otra manera

Si el orden fuera irrelevante, el puente sería un reparto perfecto. No lo es. Invierte el orden (opex, costos, clientes, precio) y los pasos cambian:

| Paso | Cambio | Contribución |
|---|---|---|
| 1 | Opex | +1.000.000 |
| 2 | Costos | +1.020.000 |
| 3 | Clientes | +1.500.600 |
| 4 | Precio | +2.060.000 |
|  | **Total** | **+5.580.600** |

El total es el mismo, pero ahora el precio recibe 2.060.000 (antes 2.000.000) y los clientes 1.500.600 (antes 1.530.000). Nadie hizo nada distinto: lo único que cambió es quién «llegó primero» a la interacción. El que llega primero se lleva solo su efecto aislado; el que llega después se lleva su efecto más los cruces con todo lo que ya estaba.

*Diagrama: **Cuatro repartos del mismo total.** Para cada cambio, cuatro barras: su efecto aislado, su contribución en el puente de orden por defecto, en el puente de orden inverso y su valor de Shapley (la sección siguiente). Los aislados suman 5.490.000 y no reconcilian; los otros tres suman 5.580.600. El opex vale lo mismo en todos los métodos porque no tiene interacciones.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html#11-diagrama-3))

Esto no es un defecto del puente, es una propiedad de cualquier reparto secuencial, y tiene una consecuencia práctica: **un puente sin su orden escrito es un número sin definición**, igual que «ventas» sin decir qué documento cuenta. Por eso la especificación de EVI exige un puente con orden explícito y reproducible. En este caso la diferencia entre órdenes es pequeña (el precio pasa de 35,84 % a 36,91 % del total) porque la interacción es solo el 1,6 % del cambio. Con mejoras más grandes, el orden pesaría mucho más. Y en la vida real el orden puede volverse una discusión política: el área que va primera se lleva su efecto «limpio»; la última carga con los cruces, que pueden ser a su favor.

Hay dos órdenes que se usan por costumbre. El **orden del estado de resultados** va de arriba hacia abajo: ingresos (precio y volumen), costos, gastos. Tiene la ventaja de que se lee como el estado de resultados y todos lo reconocen. El **orden por tamaño** pone primero el cambio mayor. Ninguno es «el correcto»; lo correcto es escribirlo.

### Práctica (en la terminal): Dos órdenes, dos puentes

Vas a correr el puente de T-FIN-07 con el orden por defecto y con el inverso y a comparar. Necesitas `evi-ejemplo` descargado (el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) y el `README.md` del proyecto lo explican). Los comandos se corren desde la raíz del proyecto.

```
# Windows
python -m evi puente T-FIN-07
python -m evi puente T-FIN-07 --orden opex,costos,clientes,precio

# macOS y Linux
python3 -m evi puente T-FIN-07
python3 -m evi puente T-FIN-07 --orden opex,costos,clientes,precio
```

1. Anota la contribución de cada cambio en el primer orden y en el segundo.
2. Suma cada columna y compárala con el cambio total (+5.580.600).
3. Mira la última parte de la salida («Impacto de cada cambio SOLO»): ¿cambia al invertir el orden?
4. Prueba un tercer orden, por ejemplo `--orden clientes,precio,costos,opex`, y mira cómo se mueve la contribución del precio.

**Qué observar:** la suma es siempre +5.580.600 y la línea «reconcilia con el cambio total: sí» no falla con ningún orden. Lo que cambia es el reparto: el precio recibe 2.000.000 o 2.060.000 según llegue antes o después de los clientes. Los impactos aislados no cambian con el orden, y su suma (5.490.000) queda 90.600 por debajo: esa es la interacción.

> **Laboratorio interactivo: Puente de EBITDA**
>
> Reordena los cuatro cambios del escenario combinado con los botones de subir y bajar, o elige uno de los órdenes de ejemplo, y mira la cascada, la tabla de contribuciones y cuánto recibe cada cambio frente a su efecto aislado. El total no se mueve; el reparto sí. Escribe el orden junto al número, como pide la regla del capítulo.
>
> Los cuatro cambios son los de T-FIN-07: precio +2 %, clientes +3 %, los tres costos variables unitarios −2 % y todo el OPEX −5 %. El modelo es el de referencia de Alimentos Ejemplo (base anual, USD); el cálculo reproduce al dólar lo que imprime `python -m evi puente T-FIN-07`.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html#11-lab-1

## El valor de Shapley: repartir las interacciones promediando todos los órdenes, y por qué no prueba causalidad

Si el reparto depende del orden y no hay un orden natural, una salida razonable es no escoger: **promediar sobre todos los órdenes posibles**. Con cuatro cambios hay 4! = 24 órdenes. Para cada uno se arma el puente; para cada cambio se promedian sus 24 contribuciones. Ese promedio se llama **valor de Shapley** (*Shapley value*), por Lloyd Shapley, que lo propuso en 1953 en «A Value for n-Person Games» para repartir lo que gana una **coalición** (*coalition*, un subconjunto de los jugadores) entre sus miembros; en 2012 recibió el Premio Nobel de Economía, compartido con Alvin Roth, por sus trabajos sobre asignaciones estables.

*Diagrama: **Shapley en una imagen.** Cada fila es un cambio y cada cuadro uno de los 24 órdenes. El color dice cuánto aportó el cambio en ese orden. El precio aporta 2.000.000 cuando entra antes que los clientes (12 órdenes) y 2.060.000 cuando entra después (otras 12): su valor de Shapley es el promedio, 2.030.000. Los clientes tienen cuatro valores distintos, porque dependen de qué entró antes. El opex siempre aporta lo mismo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html#11-diagrama-4))

La definición formal, con $N$ el conjunto de los $n$ cambios (o «jugadores»), $v(S)$ lo que vale la coalición $S$ (aquí, el cambio del EBITDA cuando solo se aplican los cambios de $S$) y $\varphi_i$ el valor del jugador $i$:

$$
\varphi_i=\sum_{S\subseteq N\setminus\{i\}}\frac{|S|!\,(n-|S|-1)!}{n!}\,\Big[v(S\cup\{i\})-v(S)\Big]
$$

La lectura en palabras: la contribución marginal de $i$ (cuánto sube el valor cuando $i$ se suma a lo que ya había) promediada sobre todas las formas de que $i$ llegue. La fracción es la cantidad de órdenes en que a $i$ lo precede exactamente el conjunto $S$, dividida entre el total de órdenes.

Con los números de T-FIN-07 el reparto sale así:

| Cambio | Aislado | Shapley | % del total |
|---|---|---|---|
| Precio | 2.000.000 | 2.030.000 | 36,38 % |
| Clientes | 1.470.000 | 1.515.300 | 27,15 % |
| Costos | 1.020.000 | 1.035.300 | 18,55 % |
| Opex | 1.000.000 | 1.000.000 | 17,92 % |
| **Suma** | **5.490.000** | **5.580.600** | **100 %** |

Hay un truco que ayuda a entenderlo. Cuando las interacciones son solo de **a pares**, como aquí, Shapley reparte cada una **por mitades** entre los dos que la forman. El cruce precio-clientes (60.000) da 30.000 al precio y 30.000 a los clientes; el cruce costos-clientes (30.600) da 15.300 a cada uno. Entonces: precio = 2.000.000 + 30.000 = 2.030.000; clientes = 1.470.000 + 30.000 + 15.300 = 1.515.300; costos = 1.020.000 + 15.300 = 1.035.300. Coincide con la salida del motor, y el opex, sin cruces, conserva su 1.000.000.

Shapley tiene cuatro propiedades que lo hacen difícil de objetar:

- **Eficiencia**: lo repartido suma el total, sin residuo.
- **Simetría**: dos cambios que aportan lo mismo en toda coalición reciben lo mismo.
- **Jugador nulo**: un cambio que no suma nada en ninguna coalición recibe cero.
- **Aditividad**: el reparto de dos juegos sumados es la suma de los repartos.

Son los axiomas con que Shapley lo caracterizó: es el **único** reparto que cumple las cuatro. Pero tiene dos límites que hay que decir en voz alta.

**Costo.** Con $n$ jugadores hay $n!$ órdenes y $2^n$ coaliciones. Con 4 jugadores son 24 y 16; con 8, 40.320 y 256; con 20, más de 2×10¹⁸ órdenes y un millón de coaliciones. El proyecto limita el cálculo exacto a ocho jugadores. Con más, se usa una **aproximación por muestreo** de órdenes o se agrupan los cambios (como hace T-FIN-07: cuatro grupos, no trece ajustes).

**Lo que no dice.** Shapley reparte una **cuenta**, no explica un mecanismo. Tiene el mismo problema que cualquier número de este capítulo: dice cuánto vale el cambio combinado según el **modelo**, y asigna crédito de forma justa **dado ese modelo**. Si el modelo es una identidad contable, el crédito es sólido. Si el modelo incluye relaciones estimadas, el crédito hereda su fragilidad. Y no responde «¿qué habría pasado sin el cambio?»: eso es causalidad, y se contesta con experimentos (el [capítulo 12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html) y el [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html)). Por eso la especificación de EVI lo dice en una frase: «No usar Shapley como prueba de causalidad».

> **Laboratorio interactivo: Shapley paso a paso**
>
> Activa o desactiva cada uno de los cuatro cambios y mira lo que vale cada coalición, la tabla de los 24 órdenes con la contribución marginal de cada cambio y su promedio. Cambia el tamaño de los cambios y mira cuándo crece la interacción y cuánto se separa Shapley del efecto aislado.
>
> Cada fila es un orden en que los cuatro cambios «entran»; cada celda, cuánto sube el EBITDA con ese cambio dado lo que ya había entrado. La última fila promedia lo recorrido hasta ahora. Con los tamaños iniciales (2 %, 3 %, 2 %, 5 %) el promedio final es el de `python -m evi shapley T-FIN-07 --ordenes`.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html#11-lab-2

### Práctica (en la terminal): El Shapley de T-FIN-07 y sus 24 órdenes

Vas a pedirle al motor el reparto de Shapley y la tabla de todos los órdenes, y a comprobar que el promedio de cada columna es su valor de Shapley. Corre estos comandos desde la raíz de `evi-ejemplo`.

```
# Windows
python -m evi shapley T-FIN-07
python -m evi shapley T-FIN-07 --ordenes

# macOS y Linux
python3 -m evi shapley T-FIN-07
python3 -m evi shapley T-FIN-07 --ordenes
```

1. En la tabla de 24 filas, cuenta cuántas veces el precio aporta 2.000.000 y cuántas 2.060.000.
2. Haz lo mismo con el opex: ¿cuántos valores distintos tiene?
3. Calcula a mano el promedio de la columna de precio (12 × 2.000.000 + 12 × 2.060.000, entre 24) y compáralo con la salida.

**Qué observar:** el precio vale 2.000.000 en 12 órdenes y 2.060.000 en otros 12, y su promedio es el 2.030.000 que imprime el motor. El opex vale 1.000.000 en los 24 órdenes. La última línea dice «reparto exacto: sí» y «Shapley reparte la cuenta; no prueba causalidad».

## Incertidumbre: rangos, escenarios y simulación de Monte Carlo

Un escenario como T-FIN-07 es una **apuesta de todo o nada**: supone que cada cambio se logra al 100 %. Pero nadie sabe de antemano cuánto del +2 % de precio va a sostenerse ni cuántos de los clientes nuevos van a llegar. Tres herramientas, de la más simple a la más completa:

- **Rangos.** En vez de un número, dos: «entre 2,3 y 4,2 millones». Honestos pero incompletos: no dicen cuál es más probable.
- **Escenarios** con nombre: pesimista, base y optimista, cada uno un conjunto de ajustes. Son tres puntos, no un mapa. Se usan para comunicar, con la regla de que cada escenario escribe sus supuestos.
- **Simulación de Monte Carlo** (*Monte Carlo simulation*): se sortea muchas veces el valor de cada incertidumbre con una distribución supuesta, se evalúa el modelo en cada sorteo y se mira cómo se reparte el resultado. El nombre y la técnica vienen de los trabajos de Stanislaw Ulam, John von Neumann y Nicholas Metropolis en Los Álamos, en los años cuarenta; el nombre alude al casino de Mónaco, por el azar.

El procedimiento, paso a paso:

1. Elige las **entradas inciertas** (aquí, la fracción lograda de cada uno de los cuatro cambios).
2. Asigna a cada una una **distribución** (un mínimo, un valor más probable y un máximo, por ejemplo una triangular) y **escribe por qué**.
3. Sortea un valor para cada una, evalúa el modelo con el motor y guarda el resultado.
4. Repite miles de veces.
5. Resume con **percentiles** (*percentiles*: el valor bajo el cual queda ese porcentaje de los sorteos; P5, mediana, P95) y probabilidades («¿cuántas veces gano al menos tres millones?»).

*Diagrama: **Una simulación de Monte Carlo en cinco pasos.** Cuatro participantes arriba: el analista, el generador de azar (con semilla fija), el motor `evi` y el resumen. El tiempo corre hacia abajo. ① El analista entrega las distribuciones y la semilla. ② El generador sortea una fracción lograda para cada cambio y se la pasa al motor. ③ El motor evalúa el árbol y entrega el cambio del EBITDA de ese sorteo. ④ Se repite, 5.000 veces (el recuadro punteado). ⑤ El resumen devuelve P5, mediana, P95 y probabilidades. A la derecha, las tres fases: preparar, repetir y resumir.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html#11-diagrama-6))

El motor ya es una función pura que evalúa el modelo en una fracción de milisegundo en una computadora corriente, así que mil sorteos son, como mucho, un segundo. Con el supuesto didáctico de la práctica (el precio se logra a la mitad en lo más probable, los clientes al 70 %, los costos al 80 % y el opex al 90 %), 5.000 sorteos dan una mediana de unos 3,3 millones, con un rango del 90 % de 2,3 a 4,2 millones, y ningún sorteo llega al plan completo de 5,58 millones.

*Diagrama: **Cinco mil futuros de T-FIN-07.** El histograma muestra cómo se reparte el cambio del EBITDA cuando cada cambio se cumple solo en parte. Las líneas punteadas marcan P5, la mediana y P95; la línea sólida de la derecha es el plan completo, que queda fuera de todos los sorteos: el escenario del comité es el techo, no el centro.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html#11-diagrama-5))

Tres advertencias. Primera: la salida de Monte Carlo es tan buena como las distribuciones de entrada, y esas son **supuestos**: se escriben, se discuten y se guardan junto al resultado. Segunda: si las entradas no son independientes (si cuando el precio sube los clientes bajan), hay que sortearlas juntas, con una relación; si no son independientes, la dispersión del total sale mal (más grande o más chica según el signo de la relación). Tercera: el mismo escenario con las mismas distribuciones y la **misma semilla** (*seed*, el número inicial del generador de azar) da el mismo resultado; sin semilla fija nadie puede reproducirlo. La simulación, a fondo, está en el curso de [Matemática de simulación](https://aaramirez.github.io/mate-simulacion/temario.html).

### Práctica (en la terminal): T-FIN-07 con incertidumbre

Vas a correr una simulación de Monte Carlo sobre el motor de `evi-ejemplo`. El programa es `cap11/monte_carlo.py`: sortea cuánto de cada cambio se logra, evalúa el modelo 5.000 veces con semilla fija y resume. Tarda unos segundos.

```
# Windows
python -m cap11.monte_carlo
python -m cap11.monte_carlo --sorteos 500

# macOS y Linux
python3 -m cap11.monte_carlo
python3 -m cap11.monte_carlo --sorteos 500
```

La salida debe ser parecida a esta (con la misma semilla, igual):

```
Plan (todo se cumple al 100 %): +5,580,600
Cambio del EBITDA (USD):
  mínimo           1,227,467
  P5               2,330,932
  P25              2,887,190
  mediana          3,310,584
  P75              3,689,879
  P95              4,205,462
  máximo           4,958,508
  media            3,288,813

Probabilidad de ganar al menos 3,000,000: 68.3%
Probabilidad de llegar al plan completo (+5,580,600): 0.0%
```

1. Compara la corrida de 5.000 sorteos con la de `--sorteos 500`: ¿cuánto se mueve la mediana?
2. Abre `cap11/monte_carlo.py` y cambia el valor más probable del precio de 0,5 a 0,9 en `SUPUESTOS`: mira cuánto sube la mediana.
3. Cambia la semilla (`SEMILLA`) y comprueba que la forma general se mantiene, aunque los números cambien un poco.

**Qué observar:** el plan de 5,58 millones queda fuera de la distribución, porque exige que los cuatro cambios se cumplan al 100 % a la vez. La mediana es mucho menor (unos 3,3 millones) y el resultado depende de los supuestos que escribiste: cuando cambias un supuesto, cambia la respuesta.

> **Un caso real.** Un fabricante de bienes de consumo de la región presentaba cada año un plan de EBITDA con tres «palancas» (precio, volumen y compras) y un puente en el orden en que las tenía el presupuesto: primero volumen, después precio, después compras. El responsable de compras nunca llegaba a su meta en la discusión, aunque en las cuentas siempre cumplía. Cuando el equipo de finanzas escribió el orden en el encabezado del puente y mostró también el efecto aislado de cada palanca, vio que compras ocupaba el último lugar y, como el último en el orden absorbe los cruces con las otras dos palancas, su cifra en el puente no era la de su meta aislada, mientras que volumen, primero, se llevaba su efecto limpio. Pasaron a reportar el puente en el orden del estado de resultados, con el efecto aislado al lado y la interacción en una línea propia («efecto combinado»), y la discusión se terminó.

> **En la práctica.** Las herramientas de planificación llaman **puente** o **cascada** a esta figura y la dibujan por defecto: los gráficos de cascada de Power BI, los informes de puente de EPM (*Enterprise Performance Management*, gestión del desempeño empresarial) y las hojas de cálculo con gráfico de cascada. Casi todas aplican **un orden fijo** (el de las filas) sin decirlo en el título. En el aprendizaje automático, Shapley se usa mucho para explicar modelos con SHAP (*SHapley Additive exPlanations*, en Python la biblioteca `shap`; [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html)). EVI exige en su especificación un puente con orden explícito en P0 (*priority 0*, la prioridad más alta: lo que la primera versión debe cumplir) y deja la atribución Shapley y el análisis de incertidumbre para P1 (*priority 1*, la etapa siguiente).

La idea clave: **Los impactos aislados no se suman: el total se reparte con un método declarado, y el método se escribe junto al número.**

### Pruébate

- **¿Cuánto sube el EBITDA si solo suben los clientes un 3 %, y por qué no son 3.000.000?**
  Respuesta: 1.470.000: cada unidad adicional trae sus costos variables y aporta la contribución unitaria de 24,50 dólares (60.000 unidades × 24,50).
- **¿Por qué el OPEX no tiene cruces en T-FIN-07?**
  Respuesta: Porque sus partidas son montos que no dependen del volumen ni del precio en este modelo: su efecto es el mismo en cualquier combinación.
- **Precio +2 % y clientes +3 % valen 2.000.000 y 1.470.000 por separado. ¿Cuánto valen juntos, ignorando los costos y el opex?**
  Respuesta: 3.530.000: los 3.470.000 de la suma más 60.000 de interacción (0,02 × 0,03 × 100.000.000).
- **¿Por qué un puente reconcilia siempre pero su reparto cambia con el orden?**
  Respuesta: Reconcilia porque cada paso empieza donde acabó el anterior; cambia porque el que llega después recibe su efecto más los cruces con lo que ya estaba.
- **¿Qué propiedad de Shapley garantiza que no sobre ni falte dinero?**
  Respuesta: La eficiencia: la suma de los valores de Shapley es exactamente el valor de la coalición completa.
- **¿Cuántos órdenes hay con 6 cambios?**
  Respuesta: 6! = 720; el valor de Shapley promedia las 720 contribuciones de cada cambio.
- **Un escenario da +5,58 millones y la simulación da una mediana de 3,3 millones. ¿Se contradicen?**
  Respuesta: No: el escenario supone cumplir los cuatro cambios al 100 %; la simulación supone que se cumplen en una fracción incierta. Responden preguntas distintas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **juego superaditivo** (*superadditive game*) y qué dice sobre cuándo conviene cooperar?
   Pista: busca «superadditive cooperative game».
2. ¿Qué es el **núcleo** (*core*) de un juego cooperativo y en qué se diferencia de Shapley?
   Pista: busca «core of a cooperative game vs Shapley value».
3. ¿Qué es el **error estándar** de una estimación de Monte Carlo y cómo cambia al pasar de 500 a 5.000 sorteos?
   Pista: busca «Monte Carlo standard error square root of N».
4. ¿En qué se diferencia la **distribución PERT** (*Program Evaluation and Review Technique*) de la triangular, y por qué se usa en estimaciones de tres puntos?
   Pista: busca «PERT beta distribution three-point estimate».

### Para saber más

- [Premio Nobel de Economía 2012: Alvin Roth y Lloyd Shapley (inglés)](https://www.nobelprize.org/prizes/economic-sciences/2012/summary/) · referencia
- [Lundberg y Lee, «A Unified Approach to Interpreting Model Predictions» (SHAP, 2017, inglés)](https://arxiv.org/abs/1705.07874) · lectura
- [Christoph Molnar, «Interpretable Machine Learning»: valores de Shapley (inglés)](https://christophm.github.io/interpretable-ml-book/shap.html) · lectura
- [Biblioteca estándar de Python: random.triangular (inglés)](https://docs.python.org/3/library/random.html) · referencia
- [«Matemática de simulación»: curso sobre Monte Carlo](https://aaramirez.github.io/mate-simulacion/temario.html) · lectura
