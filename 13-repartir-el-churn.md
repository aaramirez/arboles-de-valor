---
titulo: "Indicadores compartidos: cómo repartir el churn entre las áreas"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 13 de 23"
url: https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Indicadores compartidos: cómo repartir el churn entre las áreas

*Alimentos Ejemplo pierde el 2,0 % de sus clientes cada mes, y logística, calidad, atención, precio y cobranza dicen que la culpa es de otra. Este capítulo explica seis métodos para saber cuánto le toca a cada área, uno por uno y con su procedimiento, sus supuestos, sus límites y cuándo usarlo, y cómo combinarlos sin contar dos veces.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html.

Valeria Saavedra, directora financiera de **Alimentos Ejemplo**, tiene en su árbol un indicador que ninguna área quiere firmar: el **churn** (*churn*, tasa de bajas de clientes) de noviembre de 2026 fue del 2,0 %, es decir, 240 bajas entre 12.000 clientes en riesgo. Cada área dice que la culpa es de otra. El comité pregunta «¿cuánto le toca a cada área?» y «¿cuánto le cobramos?». Este capítulo responde con **seis métodos** y las cifras que imprime `evi-ejemplo`. El reparto de un total se vio en el [capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html); la evidencia causal, en el [capítulo 12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html); los otros indicadores compartidos, en el [capítulo 14](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html).

## La cuenta del restaurante compartido: por qué el churn no tiene un solo dueño

> **Imagínalo así.** Cinco amigos cenan y piden una cuenta única: hay platos de cada uno (se asignan sin discusión), una botella compartida (hay que decidir cómo) y una propina. Ninguna regla de reparto es «la verdadera»: son acuerdos, y la peor es no tener ninguna. El churn es esa cuenta: una cifra con consumos individuales (bajas por entregas fallidas) y compartidos (entrega tardía, reclamo mal atendido y un precio que ya no convenía).

El churn es un **resultado de cadena**: un cliente se va después de una serie de momentos que tocan a varias áreas. Dos casos para tener en mente:

- **Alimentos Ejemplo**: las tiendas de barrio, los minimercados, las cadenas y los compradores en línea que dejan de comprarle. Seis motivos declarados (falta de pago o crédito, entregas fallidas o incompletas, problemas de calidad, mala atención, precio o competencia, cierre del negocio o mudanza), cada uno con un área dueña.
- **Fibra Ejemplo**, el operador de fibra de los cursos de [«Cómo funciona un telco»](https://aaramirez.github.io/telco/), con dos datos inventados para este curso: churn mensual de 1,5 % y un **ARPU** (*Average Revenue Per User*, ingreso medio por usuario) de US$40, impuesto incluido. Tiene unos 100.000 clientes de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) que se van por una falla sin resolver, mala atención, una factura inesperada, un precio de la competencia, una mala venta o una mora que terminó en corte.

*Diagrama: **Una cifra, muchas manos.** El churn de noviembre de 2026 de Alimentos Ejemplo (2,0 %, 240 bajas) partido por motivo y por área dueña. Cada caja muestra los **puntos porcentuales** (**pp**) que dijeron los clientes al irse y los que quedan al cruzarlos con los registros (la corrección, que explica el método 1: 6 clientes pasan de «precio» a logística y 6 a calidad; el total no cambia). Debajo, las dos preguntas de la sección siguiente: una de efecto, que se mide, y una de gestión, que se acuerda.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-diagrama-1))

## Dos preguntas que no se mezclan: cuánto causa cada área y cuánto pesa en su score o en su bono

Casi todos los conflictos nacen de mezclar dos preguntas que se parecen.

**La pregunta de efecto** (*effect*): ¿cuántas bajas **causa** cada área? Tiene una respuesta factual, aunque difícil: se mide con motivos, modelos y experimentos.

**La pregunta de gestión** (*governance*): ¿cuánto del churn **se le exige** a cada área en su score o bono? Es una decisión que se **acuerda**, según lo que cada área **controla** y lo que la empresa **prioriza**.

Los dos números pueden diferir sin que nadie esté mal: a logística se le asignan 0,55 pp de los 2,0 por motivo corregido (efecto) pero pesa 5 % en el score (gestión). El error es mezclarlos. Es la distinción del [capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html): un peso estratégico dice qué importa; una sensibilidad dice cuánto vale.

Los métodos 1, 3, 4, 5 y 6 responden **efecto**, con distinta fuerza; el método 2 responde **gestión**, y la receta final los junta: la gestión se acuerda **informada** por el efecto. El método 3 usa **SHAP** (*SHapley Additive exPlanations*), el reparto de Shapley aplicado a las predicciones de un modelo, que se explica en su sección.

## Método 1, descomponer por motivo de baja: una identidad que suma el total

**Qué responde.** ¿Por qué dicen los clientes que se van, y qué dicen los registros? Es una **identidad**: el churn total es la suma del churn por motivo. 2,00 pp = 0,40 + 0,50 + 0,30 + 0,30 + 0,40 + 0,10. No hay estimación, hay clasificación.

**Procedimiento.**

1. Define motivos **MECE** (*mutually exclusive, collectively exhaustive*: mutuamente excluyentes y colectivamente exhaustivos, como en el [capítulo 3](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html)), voluntarios e involuntarios.
2. Registra **un** motivo principal en cada baja y **cruza con los registros** (pedidos fallidos, reclamos y tickets de los últimos 90 días): si no coincide con lo declarado, se reclasifica con una regla escrita.
3. Convierte clientes en pp: bajas del motivo ÷ clientes en riesgo × 100.
4. Asigna cada motivo a su área dueña y marca los **no controlables**.

**Con las cifras del proyecto.** Esta es la salida de `python -m evi churn --motivos`:

| Motivo | Área dueña | Declarado (clientes · pp) | Corregido (clientes · pp) |
|---|---|---|---|
| Falta de pago o crédito | Finanzas y cobranza | 48 · 0,40 | 48 · 0,40 |
| Entregas fallidas o incompletas | Logística y distribución | 60 · 0,50 | 66 · **0,55** |
| Problemas de calidad | Calidad | 36 · 0,30 | 42 · **0,35** |
| Mala atención | Servicio al cliente | 36 · 0,30 | 36 · 0,30 |
| Precio o competencia | Pricing | 48 · 0,40 | 36 · **0,30** |
| Cierre del negocio o mudanza | (no controlable) | 12 · 0,10 | 12 · 0,10 |
| **Total** |  | **240 · 2,00** | **240 · 2,00** |

La regla de corrección: solo se revisa «precio o competencia», el motivo comodín. Con 2 o más pedidos fallidos en los 90 días el cliente pasa a logística; con 2 o más reclamos de calidad, a calidad; con 2 o más tickets sin resolver, a atención. Pasan 6 clientes de «precio» a «logística» y 6 a «calidad». **El total no cambia**: la corrección reparte, no crea ni borra bajas.

**Supuestos y límites.** Motivo registrado fiel, lista MECE y **un** motivo principal por baja. Pero los clientes tienden a decir «precio», una respuesta cómoda (**sesgo de cortesía**), y una baja casi nunca tiene un solo motivo. Es una **contabilidad de motivos**, no una medición de efecto: no dice cuántos clientes se habrían quedado si el área hubiera mejorado.

**Cuándo usarlo.** Siempre, como **primer paso**: es barato, auditable y suma el total exacto.

> **Laboratorio interactivo: Repartidor por motivos**
>
> Ajusta los motivos de baja declarados y los registros de los clientes que dijeron «precio» (cuántos tuvieron pedidos fallidos, reclamos o tickets) y mira cómo se corrige la parte de cada área, cuánto pasa de un área a otra y cuánto queda sin dueño por ser no controlable.
>
> Base: 12.000 clientes en riesgo en el mes (los valores iniciales son los del proyecto: 240 bajas, 2,00 %). Solo se revisa «precio o competencia»; los tres últimos controles dicen cuántos de esos clientes muestran en los registros pedidos fallidos, reclamos o tickets. Barra gris: declarado; barra azul: corregido.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-lab-1

## Método 2, controlabilidad y consenso: RACI, AHP y Delphi

Este método responde la pregunta de **gestión**: cuánto se le exige a cada área. Usa tres herramientas, de la más simple a la más matemática.

### RACI: quién responde de qué

La matriz **RACI** (*Responsible, Accountable, Consulted, Informed*) pone actividades en filas y áreas en columnas, con una letra por celda y **una sola A** (quien rinde cuentas) por fila. Dice **quién responde de qué**, no **cuánto**: es el primer filtro de **controlabilidad**.

### AHP: pesos a partir de comparaciones de a pares

El **AHP** (*Analytic Hierarchy Process*, proceso analítico jerárquico) lo propuso Thomas Saaty (su libro es de 1980). Convierte juicios de personas en pesos que suman 100 %, con una medida de si los juicios son coherentes: la **razón de consistencia** (*consistency ratio*).

**Procedimiento, con tres áreas.**

1. **Elige las áreas** (los criterios): logística, atención y precio.
2. **Compara de a pares** con la **escala de Saaty**: 1 igual importancia, 3 moderada, 5 fuerte, 7 muy fuerte, 9 extrema (2, 4, 6 y 8 son intermedios). La pregunta es «¿cuánto más importante es A que B para el churn?». Con $n$ áreas hay $n(n-1)/2$ comparaciones.
3. **Arma la matriz recíproca**: si logística contra atención es 3, atención contra logística es 1/3. La diagonal es 1.
4. **Calcula el vector propio** (*eigenvector*) principal: el vector de pesos que la matriz solo estira sin girar, con el método de las potencias (multiplicar y normalizar hasta que se estabiliza).
5. **Mide la consistencia.** Se calcula el valor propio mayor $\lambda_{\max}$, el **índice de consistencia** $CI=\dfrac{\lambda_{\max}-n}{n-1}$ y la **razón de consistencia** $CR=CI/RI$, donde $RI$ es un índice aleatorio de la tabla de Saaty (0,58 para $n=3$; 0,90 para 4; 1,12 para 5). Saaty pide $CR<0{,}05$ con tres áreas, $CR<0{,}08$ con cuatro y $CR<0{,}10$ desde cinco; **el curso simplifica y usa 0,10 para todos los casos**. Si la razón pasa el umbral, hay que revisar los juicios.

**Ejemplo resuelto.** Un comité juzga: logística contra atención = 3, logística contra precio = 5, atención contra precio = 3. La matriz está en la figura de abajo. Normalizar columnas y promediar filas da una aproximación (63,34 %, 26,05 % y 10,61 %); el vector propio exacto es **63,7 %, 25,8 % y 10,5 %**. Para la consistencia, $\lambda_{\max}=3{,}0385$; entonces $CI=(3{,}0385-3)/2=0{,}0193$ y $CR=0{,}0193/0{,}58=0{,}033$, menor que 0,05 (el umbral de Saaty para tres áreas) y que 0,10 (el del curso): **coherente**.

Con juicios de 5, 3 y 2 (no cuadran: logística supera mucho a atención pero poco a precio, y atención supera a precio) la razón sube a 0,141, y con «A > B, B > C y C > A» llega a 2,76.

*Diagrama: **AHP en cuatro pasos.** Comparar de a pares con la escala de Saaty, armar la matriz recíproca, calcular el vector propio (los pesos) y medir la consistencia. Abajo, el ejemplo resuelto del texto: tres áreas, pesos de 63,7 %, 25,8 % y 10,5 %, razón de consistencia de 0,033 (menor que el umbral de Saaty de 0,05 para tres áreas).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-diagrama-2))

**Supuestos.** Que los juicios vengan de personas que conocen el problema y que la escala de 1 a 9 represente lo que piensan.

**Límites.** Es una **opinión organizada**, no una medición: un comité puede ser coherente y equivocado, la escala limita las razones a 9 y con muchas áreas las comparaciones se disparan.

**Cuándo usarlo.** Para fijar **pesos de gestión** (qué parte del churn se le exige a cada área en el score) cuando faltan datos o se quiere un acuerdo explícito y firmado.

### Delphi: converger sin presión social

El método **Delphi** lo desarrolló en los años cincuenta el grupo de RAND (Helmer y Dalkey). Reúne la opinión de expertos en **rondas anónimas** con retroalimentación controlada.

**Procedimiento.**

1. Un **panel** de 8 a 15 expertos de áreas distintas responde por escrito y **anónimamente** una pregunta cuantitativa («¿qué % del churn de logística es atribuible a entregas fallidas?») con su justificación.
2. El facilitador resume **mediana, cuartiles y argumentos**, sin nombres, y cada experto revisa su respuesta; quien está lejos de la mediana explica por qué.
3. Se repite hasta que la dispersión (por ejemplo el **rango intercuartílico**, *interquartile range*: la distancia entre el cuartil 1 y el cuartil 3) baje de un umbral o hasta 3 o 4 rondas.

**Supuestos y límites.** El anonimato evita la presión del jefe o del más elocuente. Pero el **consenso no es verdad**: converger no significa acertar. Hay **anclaje** (todos se acercan a la mediana mostrada), sesgos compartidos entre expertos del mismo gremio y fatiga si las rondas son muchas.

**Cuándo usarlo.** Cuando hay que dar un número que no existe en los datos (un **prior**, la creencia inicial de un modelo bayesiano antes de ver datos, o un peso de gestión sin historia) sin que lo decida la persona de más rango.

> **Laboratorio interactivo: AHP en vivo**
>
> Compara cuatro áreas de a pares con la escala de Saaty y mira los pesos que salen, la razón de consistencia y la alarma cuando tus juicios se contradicen. Hay tres juegos de juicios de ejemplo: coherente, con un juicio que no cuadra y en círculo.
>
> Cada control compara dos áreas: 0 es «igual importancia»; hacia la derecha la primera es más importante (3 moderada, 5 fuerte, 7 muy fuerte, 9 extrema); hacia la izquierda, la segunda. Con 4 áreas el índice aleatorio es 0,90 y Saaty pide una razón menor que 0,08 con 4 áreas (0,05 con 3 y 0,10 desde 5); el curso simplifica y usa 0,10 para todas.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-lab-2

### Práctica (en la terminal): Un AHP con tres áreas

Corre el AHP del texto desde la raíz de `evi-ejemplo` (instalación en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)).

```
# Windows
python -m cap13.ahp
copy cap13\ahp.py cap13\ahp_prueba.py

# macOS y Linux
python3 -m cap13.ahp
cp cap13/ahp.py cap13/ahp_prueba.py
```

1. Mira el caso A: debes ver pesos de 63,7 %, 25,8 % y 10,5 % y una razón de consistencia de 0,033.
2. Compara con el caso B (un juicio que no cuadra) y el C (juicios en círculo): anota sus razones de consistencia.
3. Cambia solo la copia `cap13/ahp_prueba.py` (el original queda intacto): en el caso A, el juicio de atención contra precio de 3 a 1, y córrela con `python -m cap13.ahp_prueba` (`python3` en macOS y Linux). ¿Qué pasa con la razón? Al terminar, borra la copia.

**Qué observar:** los pesos salen siempre, aunque los juicios sean un disparate; lo que avisa es la razón de consistencia (0,033, 0,141 y 2,76).

## Método 3, modelos de riesgo de baja: regresión logística, supervivencia y SHAP

Este método construye un **modelo de riesgo de baja** con **inductores que tienen dueño** (pedidos fallidos, reclamos, tickets, mora, precio percibido) y lee cuánto pesa cada grupo.

### Regresión logística

**Primero, un ejemplo con los números del proyecto.** En la cartera sintética, cada pedido fallido en los 90 días previos suma +0,802 al log-odds de baja de un cliente (coeficiente por unidad). Como $e^{0{,}802}\approx 2{,}23$, **un pedido fallido más multiplica por 2,23 las odds de irse**, es decir, la razón entre la probabilidad de irse y la de quedarse.

Ahora en general. La **regresión logística** (*logistic regression*) estima la probabilidad de baja de un cliente como $p=1/(1+e^{-z})$, con $z=\beta_0+\sum_j \beta_j x_j$. Cada coeficiente $\beta_j$ es el cambio en el **log-odds** (el logaritmo de las odds) por unidad de la variable; $e^{\beta_j}$ es el **odds ratio**. **Procedimiento**: definir la respuesta (baja en noviembre), reunir las variables de los 90 días previos, estandarizar, ajustar y leer los coeficientes. Con `python -m evi churn --modelo`, para comparar variables de escalas distintas se usan los coeficientes **por desvío estándar**; los más altos son los pedidos fallidos (+0,534), la banda de mora (+0,473) y los reclamos de calidad (+0,429); el índice de precio es el más bajo (+0,153). Los odds ratios **por unidad** de esas mismas variables son 2,23, 2,62, 2,36 y 1,29.

La pérdida logarítmica baja de 0,0980 a 0,0797: el modelo aprende algo.

### Análisis de supervivencia: Kaplan-Meier y Cox

El **análisis de supervivencia** (*survival analysis*) mira **cuándo** se van y no solo **si** se van. Maneja un problema que la regresión ignora: los clientes que todavía no se han ido (**censura**, *censoring*: se sabe que siguen activos hasta hoy, pero no cuándo se irán).

**Kaplan-Meier** (Edward Kaplan y Paul Meier, 1958): estima la curva de supervivencia $S(t)$, la proporción que sigue activa después de $t$ meses. **Un ejemplo con el proyecto:** en el mes 1, la «tienda de barrio» conserva el 97,58 % de sus clientes ($S(1)=0{,}9758$: se fue el 2,42 %); en el mes 6 conserva el 86,28 %. **Procedimiento**: en cada mes con bajas, calcula $1-d_i/n_i$, donde $d_i$ son las bajas del mes y $n_i$ los clientes todavía en riesgo al empezar el mes (los censurados salen del riesgo sin contar como baja), y **multiplica** esos factores: $S(t)=\prod (1-d_i/n_i)$. Con `python -m evi churn --curva` sale la curva de cada segmento. Dice **en qué momento de la vida** se concentra la pérdida y qué área es dueña de ese momento.

**Cox** (David Cox, 1972): el **modelo de riesgos proporcionales** (*proportional hazards*) estima cuánto cambian las **tasas de riesgo** (*hazard*) con las variables. Un ejemplo inventado: con una razón de riesgos de 1,5 para «dos o más pedidos fallidos», quien los tiene se va a una tasa 1,5 veces mayor en cada mes. En general: $h(t\mid x)=h_0(t)\,e^{\beta^\top x}$, y $e^{\beta_j}$ es la **razón de riesgos** (*hazard ratio*). **Procedimiento**: definir evento, tiempo y censura; ajustar; leer las razones con su intervalo y verificar el supuesto de **riesgos proporcionales** (que la razón sea la misma en todo momento). El proyecto implementa Kaplan-Meier y la logística, no Cox; [`lifelines`](https://lifelines.readthedocs.io/en/latest/) lo implementa.

### Práctica (en la terminal): La curva de supervivencia de cada segmento

Pide las curvas de Kaplan-Meier desde la raíz de `evi-ejemplo` (instalación en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). El comando imprime una tabla y no escribe archivos.

```
# Windows
python -m evi churn --curva

# macOS y Linux
python3 -m evi churn --curva
```

1. Lee $S$ en los meses 1, 3, 6, 12, 18 y 24 de cada segmento.
2. Calcula lo que se pierde en los primeros 6 meses, $100-S(6)$ (barrio 13,72 pp, cadena 5,30, en línea 15,68), y compáralo con el ritmo de los meses 6 a 24, $(S(6)-S(24))/18$: barrio 1,73 pp por mes contra 2,29 al inicio; cadena 0,79 contra 0,88; en línea 1,87 contra 2,61.

**Qué observar:** las bajas se concentran en los primeros meses: en los tres segmentos se pierde más por mes al principio que después. El segmento en línea pierde más y la cadena menos.

*Diagrama: **Supervivencia e importancia.** A la izquierda, las curvas de Kaplan-Meier de los cuatro segmentos de la cartera sintética a lo largo de 24 meses. A la derecha, la importancia por área del modelo logístico, medida con valores tipo SHAP: la magnitud media en todos los clientes (azul) y la contribución media en los que se fueron (naranja).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-diagrama-3))

### SHAP: importancia por grupo de variables

**SHAP** (el reparto de Shapley aplicado a un modelo, que se presentó al abrir los métodos) es el método de Scott Lundberg y Su-In Lee (2017) que aplica Shapley a un **modelo**: reparte la predicción de cada cliente entre sus variables.

**Primero, un cliente del proyecto.** El coeficiente por unidad de los pedidos fallidos es +0,802 y su media en la cartera es 0,278. Un cliente con 2 pedidos fallidos recibe $\varphi=0{,}802\times(2-0{,}278)\approx+1{,}38$ log-odds: esa variable lo empuja 1,38 hacia la baja respecto de un cliente promedio. En general, en un modelo lineal con variables independientes, $\varphi_j=\beta_j\,(x_j-\bar x_j)$.

**Procedimiento.** (1) Ajusta el modelo. (2) Calcula $\varphi_j$ para cada cliente y variable. (3) **Agrupa** las variables por área (pedidos fallidos y entregas tardías, de logística; reclamos, de calidad; tickets y contactos, de atención; mora, de pago; índice de precio, de precio). (4) Resume la **magnitud media** $|\varphi|$ en todos los clientes (cuánto pesa el área en el modelo) y la **contribución media entre quienes se fueron** (cuánto empujó hacia la baja). Con `python -m evi churn --modelo` salen, por magnitud media: logística 0,427, atención 0,298, pago 0,254, calidad 0,251 y precio 0,130.

Observa a precio: los 0,30 pp que le quedan tras la corrección (método 1) contrastan con una contribución de apenas +0,018 log-odds en los que se fueron. **El modelo casi no encuentra señal de precio; hay que validarlo con un experimento** (método 4), porque una variable de precio débil puede deberse a cómo se midió. La biblioteca [`shap`](https://shap.readthedocs.io/) calcula estos valores para cualquier modelo.

**Supuestos y límites.** Que el modelo capte bien la baja y que las variables midan el área. **Explicar no es causar.** SHAP dice qué variables separan a quien se va de quien se queda **en este modelo**, no qué pasaría si se cambian. Con variables correlacionadas (el cliente con entregas tardías suele tener pedidos fallidos), el reparto entre ellas es arbitrario.

**Cuándo usarlo.** Para **priorizar** dónde mirar e identificar clientes en riesgo; no para pagar un bono ni afirmar que un área «causó» una baja.

## Método 4, evidencia causal: experimentos, diferencias en diferencias, *uplift* y grafo causal

Este método responde la pregunta de efecto de verdad: **¿qué pasaría con el churn si esta área mejorara?** La idea está en el [capítulo 12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html).

### Experimento con grupo de control

**Procedimiento.** (1) Define la intervención (un piloto de «entrega confirmada por mensaje»). (2) Elige al **azar** quién la recibe. (3) Mide el churn de ambos grupos el mismo periodo; la diferencia es el efecto, con su incertidumbre. **Supuestos**: asignación al azar y sin **contagio** entre clientes. **Límites**: cuesta, tarda y vale para esa población y época.

### Diferencias en diferencias

Cuando no se puede aleatorizar, se compara el **cambio** del grupo tratado con el de uno parecido que no recibió el tratamiento. El método, con su procedimiento y sus supuestos (sobre todo las tendencias paralelas), es del [capítulo 12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html); aquí solo va el caso del churn.

Un ejemplo inventado: Alimentos Ejemplo prueba la entrega confirmada en dos de cuatro zonas. El churn mensual de las zonas con piloto baja de 2,4 % a 2,0 % (−0,4 pp); el de las de control, de 2,2 % a 2,1 % (−0,1 pp). El efecto del piloto es $-0{,}4-(-0{,}1)=-0{,}3$ pp: mirar solo «antes y después» atribuiría −0,4 pp, y 0,1 pp eran mejora general.

### *Uplift*: a quién le sirve la intervención

El **modelo de *uplift*** (*uplift modeling*, modelo de incremento) no pregunta «¿quién se va?», sino **«¿a quién le cambia la decisión la intervención?»**. **Procedimiento**: con datos de un experimento, ajusta un modelo de baja para el grupo tratado y otro para el control, y resta las dos predicciones de cada cliente. Salen cuatro tipos: **persuadibles** (la oferta los salva), **seguros**, **causas perdidas** y **«no molestar»** (la oferta los empuja a irse). **Límites**: necesita un experimento previo y muchos datos. **Cuándo**: para decidir **a quién** dirigir una oferta de retención, no para repartir el churn.

### Grafo causal con mediadores

Un **grafo causal** (*causal graph*) dibuja flechas de causa a efecto y no admite ciclos: por eso se llama **DAG** (*directed acyclic graph*, grafo dirigido sin ciclos). Un **mediador** (*mediator*) es una variable por la que pasa el efecto. Una entrega fallida lleva a la baja por un camino **directo** y por otro **indirecto** (ticket sin resolver, mala atención). El **efecto total** de logística suma ambos; repartir **por camino** permite cobrarle a atención lo que dependía de atención.

*Diagrama: **Causalidad aplicada al churn.** A la izquierda, diferencias en diferencias con un piloto didáctico: el churn baja de 2,4 % a 2,0 % en las zonas con piloto y de 2,2 % a 2,1 % en las de control; el efecto es −0,3 pp. A la derecha, un grafo causal con un mediador: la entrega fallida llega a la baja por un camino directo y por otro, vía ticket sin resolver y mala atención.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-diagrama-4))

**Supuestos y límites del grafo**: las flechas son **supuestos** que alguien dibujó; el grafo no los demuestra. Se necesita medir los mediadores y tener experimentos o datos de control para estimar cada camino.

## Método 5, el valor de Shapley con las áreas como jugadores

El [capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html) explicó Shapley. Aquí los **jugadores** son **áreas** y se reparte la **reducción del churn** cuando cada una llega a su objetivo.

**Procedimiento.**

1. **Función característica.** Define $v(S)$: cuánto baja el churn cuando las áreas del conjunto $S$ llegan a su objetivo y las demás no cambian. Con «un cliente se queda solo si ningún motivo lo saca»: $\text{churn}=1-\prod_k(1-h_k)$, con $h_k$ la tasa del motivo $k$, calibrada para que el total dé 2,0000 %.
2. **Objetivos.** Logística de 0,55 a 0,30 pp, atención de 0,30 a 0,15 y precio de 0,30 a 0,25.
3. **Coaliciones y órdenes.** Con tres áreas hay 8 coaliciones; se calcula $v$ de cada una y se **promedian** las contribuciones marginales de cada área sobre los $3!=6$ órdenes.

La salida de `python -m evi churn --shapley --areas logistica,atencion,precio` (reducción conjunta: 0,4465 pp):

| Área | Shapley (pp) | % del total | Aislada (pp) | Clientes al mes (sobre 200.000) |
|---|---|---|---|---|
| Logística | 0,2480 | 55,56 % | 0,2478 | 496 |
| Atención | 0,1488 | 33,33 % | 0,1486 | 298 |
| Precio | 0,0496 | 11,11 % | 0,0495 | 99 |

La suma de Shapley es la reducción conjunta, 0,4465 pp (893 clientes al mes).

*Diagrama: **Las ocho coaliciones.** Cada caja es un conjunto de áreas que alcanzan su objetivo y muestra cuánto baja el churn. Las flechas llevan la contribución marginal de cada área al sumarse a la coalición. Shapley promedia esas contribuciones sobre todos los órdenes en que pueden llegar.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-diagrama-5))

**La lección de los 0,0006 pp.** La suma de las reducciones **aisladas** (0,2478 + 0,1486 + 0,0495 = 0,4459) casi iguala la conjunta (0,4465): la interacción es de **0,0006 pp**, un 0,13 % del total, y Shapley casi no se aparta de lo aislado (0,2480 contra 0,2478). No es un error, sino una **propiedad de las tasas pequeñas**: con cada $h_k$ cerca de 0,3 % o 0,5 %, $1-\prod(1-h_k)$ es casi $\sum h_k$. **Con tasas pequeñas los efectos casi se suman**, y Shapley se justifica por dejar el reparto **escrito y auditable**.

Para ver una interacción grande hay que cambiar las tasas. Un **escenario didáctico** (inventado, con tasas mucho mayores): tres causas con tasas de 30 %, 25 % y 20 % por periodo. El churn base es $1-0{,}7\times0{,}75\times0{,}8=0{,}58$. Eliminar cada causa sola baja 0,180, 0,140 y 0,105 (suma 0,425), pero eliminar las tres baja 0,58: la interacción es de 0,155, el 27 % del total. Shapley da 0,2375, 0,1925 y 0,1500 (suman 0,58). El tercer laboratorio deja jugar con las dos escalas.

**Supuestos y límites.** Que la función característica sea razonable (aquí, motivos independientes que se combinan como probabilidades) y que los objetivos sean alcanzables. Cuesta $2^n$ coaliciones (el proyecto llega a 8 áreas), el reparto depende de la función elegida y, como todo Shapley, reparte la cuenta **del modelo**, no prueba causalidad. **Cuándo usarlo**: para repartir una **mejora conjunta** entre áreas que mejoran a la vez, con objetivos y una función que los combina.

### Práctica (en la terminal): Shapley de tres áreas sobre el churn

Pide al proyecto el reparto de Shapley y compáralo con la importancia SHAP del modelo, desde la raíz de `evi-ejemplo`.

```
# Windows
python -m evi churn --shapley --areas logistica,atencion,precio
python -m evi churn --modelo
python -m evi churn --shapley --areas logistica,atencion,precio,calidad,pago

# macOS y Linux
python3 -m evi churn --shapley --areas logistica,atencion,precio
python3 -m evi churn --modelo
python3 -m evi churn --shapley --areas logistica,atencion,precio,calidad,pago
```

1. Comprueba que las tres contribuciones suman 0,4465 pp y compara «Shapley» con «Aislada».
2. Compara la magnitud SHAP de cada área con su Shapley.
3. Con cinco áreas, mira cómo cambian los porcentajes.

**Qué observar:** Shapley suma el total y casi coincide con lo aislado (interacción de 0,0006 pp). SHAP da otro orden porque responde otra pregunta: qué variables separan a los que se van, no cuánto baja el churn si un área llega a su meta.

## Método 6, atribución por recorrido del cliente: los momentos de verdad

Este método viene del marketing y de la experiencia del cliente. En vez de mirar áreas, mira el **recorrido** (*customer journey*): la secuencia de contactos del cliente con la empresa. Los **momentos de verdad** (*moments of truth*, expresión de Jan Carlzon, de la aerolínea SAS, en su libro *Moments of Truth*, 1987) son los contactos que más pesan en la opinión del cliente. En Fibra Ejemplo son cinco: la **venta**, la **instalación**, la **primera factura**, la **primera falla** y el **primer reclamo**.

**Procedimiento.** (1) Define los **momentos** y la ventana: desde el alta hasta la baja. (2) Reconstruye el **recorrido** de cada cliente con los registros (el **CRM**, *Customer Relationship Management*, el sistema de clientes; facturación; tickets). (3) Elige un **modelo de atribución**: la regla con que se reparte el crédito de la baja entre los momentos. (4) Suma el crédito por momento (y por área dueña) en toda la cartera que se fue.

Los modelos más usados:

| Modelo | Regla | Quién carga con el crédito |
|---|---|---|
| **Último contacto** (*last touch*) | Todo el crédito al último momento antes de la baja | El área del final del recorrido (atención, que recibe el reclamo) |
| **Primer contacto** (*first touch*) | Todo al primero | El área del comienzo (ventas) |
| **Lineal** (*linear*) | Igual para todos los momentos | Todos por igual: no distingue |
| **Decaimiento en el tiempo** (*time decay*) | Más peso a los momentos más cercanos a la baja | Los últimos momentos, de forma gradual |
| **Basado en datos** (*data-driven*) | Se estima con un modelo (por ejemplo, Shapley o cadenas de Markov) sobre recorridos de clientes que se fueron y que se quedaron | Los momentos que, según los datos, separan a unos clientes de otros |

*Diagrama: **Un recorrido, cuatro repartos.** Los cinco momentos de un cliente de Fibra Ejemplo (caso inventado) y el crédito de su baja según cuatro modelos: el último contacto le carga todo el crédito (100 %) a Atención, por el reclamo; el lineal, 20 % a cada uno; el decaimiento con la mitad de peso por paso hacia atrás, de 3,2 % a 51,6 %; y uno basado en datos (pesos ilustrativos). El mismo recorrido, repartos distintos.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-diagrama-6))

**Supuestos y límites.** Que el recorrido esté completo y bien ordenado, y que haya un vínculo entre el momento y la baja. Confunde **orden** con **causa** (el reclamo llega justo antes de la baja porque el cliente ya se iba), favorece a quien está al final y los modelos basados en datos necesitan muchos recorridos. **Cuándo usarlo**: para **orientar la experiencia** (qué momento mejorar primero) y diseñar alertas, no como único criterio de reparto.

## Del churn al dinero: el valor del cliente en el tiempo, los clientes activos, los ingresos y el EBITDA

Repartir el churn en pp es la mitad de la cuenta; la otra es ponerle precio. El **valor del cliente en el tiempo** (*Customer Lifetime Value*, CLV) es lo que un cliente aporta mientras se queda; sin descontar, es el aporte mensual dividido entre el churn mensual, porque la vida esperada es $1/\text{churn}$ meses.

- **Fibra Ejemplo** (datos inventados): con churn de 1,5 %, la vida esperada es 66,7 meses y un cliente de US$40 genera unos US$2.667. Ojo: el ARPU lleva impuesto y es **ingreso, no margen**; un CLV serio parte del margen sin impuesto. Las 1.500 bajas mensuales son US$60.000 de ARPU al mes que dejan de entrar.
- **Alimentos Ejemplo**: cada cliente deja unos US$20,42 de contribución al mes (US$245 al año). Con churn de 2,0 %, su CLV es unos US$1.021; con 1,5535 % (la reducción conjunta de 0,4465 pp), unos US$1.314.

El camino al árbol es **churn → clientes activos → unidades → ingresos → EBITDA**. Con altas constantes de 4.000 al mes, bajar el churn a 1,5535 % lleva los clientes a unos 209.900 en doce meses (+4,9 %); con el [capítulo 10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) (cada 1 % de clientes vale 490.000 dólares), son unos 2,4 millones de EBITDA: una **simulación estimada** (altas constantes, sin costo de la retención), no un dato.

Para evitar el doble conteo ([capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html)), el valor del churn entra al árbol **una sola vez**, por la cuenta de clientes activos: si logística, atención y precio reclaman cada una el valor de «retener clientes» y se suman, el total es mayor que el real.

## La receta combinada y su gobierno

Ningún método basta. La receta que propone el curso los ordena según la pregunta:

| Paso | Método | Qué produce | Pregunta |
|---|---|---|---|
| 1 | Motivo de baja, corregido con registros (1) | La partición de base, que suma el total | Efecto (contable) |
| 2 | Modelos y supervivencia (3) | Dónde y cuándo se concentra el riesgo; a quién mirar | Efecto (descriptivo) |
| 3 | Experimentos y diferencias en diferencias (4) | El efecto de cada intervención, con control | Efecto (causal) |
| 4 | Shapley (5) o recorrido (6) | Reparto de una mejora conjunta o del recorrido | Efecto (reparto) |
| 5 | AHP, RACI y Delphi (2) | Los pesos de gestión acordados, **informados** por los anteriores | Gestión |

Y se gobierna con cuatro reglas: (1) **un subindicador por área**, medible y con dueño (por ejemplo, «bajas con 2 o más pedidos fallidos» para Logística); (2) **meta compartida, contada una vez**, con un dueño que la reporta y metas de área derivadas de ella; (3) **crédito espejo en los bonos, nunca en el valor**: dos áreas pueden compartir el mérito de una retención en el bono, pero en el árbol se cuenta **una sola vez**; (4) **recalibrar con cadencia fija**, y cada cambio deja una revisión.

> **Laboratorio interactivo: Tres métodos, los mismos datos**
>
> Reparte una reducción del churn entre logística, atención y precio con la descomposición, el modelo SHAP y Shapley, y compara cuánto le da cada método a cada área. Cambia los objetivos de cada área y mira cuál de los tres métodos responde; cambia a un escenario didáctico con tasas mayores y mira cuándo Shapley se aparta de lo aislado.
>
> Escenario de Alimentos Ejemplo: el churn de 2,00 % se compone de seis motivos (corregidos: pago 0,40; logística 0,55; calidad 0,35; atención 0,30; precio 0,30; cierre 0,10 pp) y cada área tiene un objetivo en pp; las cifras en clientes suponen 200.000 clientes. Escenario didáctico, inventado y sin relación con Alimentos Ejemplo: tres causas con tasas de 30 %, 25 % y 20 % por periodo, y la meta de cada una es una tasa objetivo. En el escenario de Alimentos Ejemplo, las columnas de descomposición y SHAP son del proyecto (sintético) y fijas; solo Shapley responde a los objetivos. En el escenario didáctico no hay motivos ni modelo y esas dos columnas muestran «—».
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html#13-lab-3

> **Un caso real.** Caso ilustrativo, sin cifras reales: un operador de fibra de la región repartía su churn con el motivo que el cliente daba al cancelar. Una parte importante decía «precio» y la dirección bajó tarifas; el churn casi no se movió. Al cruzar esos casos con los registros de 90 días, la mayoría tenía una falla sin resolver o visitas técnicas repetidas. Corrigieron la partición, hicieron un piloto con barrios de control, midieron con diferencias en diferencias y acordaron los pesos de los bonos con AHP. Dejaron de discutir de quién era la culpa y empezaron a discutir cuánto costaba cada mejora.

> **En la práctica.** Las herramientas de atribución cambian con el tiempo: según [la documentación de Google Analytics 4](https://support.google.com/analytics/answer/10596866), hoy ofrece solo el modelo basado en datos (*data-driven*) y el de último clic (*last click*); los de primer clic, lineal, decaimiento y por posición se retiraron en noviembre de 2023. Para valores SHAP, la biblioteca [`shap`](https://shap.readthedocs.io/); para supervivencia, [`lifelines`](https://lifelines.readthedocs.io/en/latest/). Ninguna herramienta decide el reparto de un indicador compartido: lo decide un método declarado y un comité.

La idea clave: **Un indicador compartido se reparte con un método declarado: primero se descompone lo que es identidad, después se estima con datos y se valida con experimentos, y el peso de gestión se acuerda informado por ambos.**

### Pruébate

- **¿Qué diferencia hay entre «cuánto causa cada área» y «cuánto pesa en su bono»?**
  Respuesta: La primera es un efecto que se mide con datos; la segunda es una decisión de gestión que se acuerda. Pueden diferir sin que nadie esté mal.
- **Un AHP da una razón de consistencia de 0,25. ¿Qué haces?**
  Respuesta: Revisar los juicios: 0,25 supera cualquier umbral de Saaty (0,05, 0,08 o 0,10) y hay contradicciones.
- **¿Por qué un valor SHAP alto no prueba que un área cause la baja?**
  Respuesta: Porque SHAP explica el modelo (qué variables separan a los que se van), no qué pasaría si se cambiaran; para el efecto hay que comparar con un control.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **proceso estocástico de Markov** y cómo se usa en un modelo de atribución basado en datos?
   Pista: busca «Markov chain attribution model removal effect».
2. ¿Qué son la **censura por la izquierda** y el **truncamiento** en supervivencia, y en qué se distinguen de la censura por la derecha que vimos?
   Pista: busca «left censoring left truncation survival analysis».
3. ¿Cuál es la **tasa de descuento** y por qué un CLV serio descuenta los ingresos futuros?
   Pista: busca «customer lifetime value discount rate».

### Para saber más

- [Lundberg y Lee, «A Unified Approach to Interpreting Model Predictions» (2017, inglés)](https://arxiv.org/abs/1705.07874) · artículo original de SHAP
- [lifelines: análisis de supervivencia en Python (inglés)](https://lifelines.readthedocs.io/en/latest/Survival%20analysis%20with%20lifelines.html) · referencia
- [Matheus Facure, «Causal Inference for the Brave and True»: diferencias en diferencias (inglés)](https://matheusfacure.github.io/python-causality-handbook/13-Difference-in-Differences.html) · lectura
