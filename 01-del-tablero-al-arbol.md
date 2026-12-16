---
titulo: "Del tablero de indicadores al árbol de valor"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 01 de 23"
url: https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del tablero de indicadores al árbol de valor

*Alimentos Ejemplo tiene 200 indicadores funcionales y ninguno responde la pregunta que Valeria Saavedra, su directora financiera, se hace cada lunes: cuánto vale mejorar uno. Este capítulo explica qué cambia cuando cada indicador cuelga de un resultado financiero, fija el vocabulario y los seis niveles del árbol, y deja instalado en tu computadora el pequeño motor de valor con el que practicarás todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html.

**Valeria Saavedra**, directora financiera de **Alimentos Ejemplo**, recibe cada lunes un tablero con decenas de tarjetas verdes, amarillas y rojas. Ese lunes **Sebastián Prieto**, el gerente de compras, le cuenta que su equipo puede bajar un 10 % el costo de los materiales. Es una buena noticia, pero Valeria necesita un número: ¿cuántos dólares son, al año, en el resultado de la empresa? El tablero no lo sabe. Tiene el costo de material en una tarjeta, el EBITDA en otra, y ninguna línea que las una. Este capítulo explica por qué falta esa línea, cómo se dibuja y qué cambia cuando existe. Al final instalas `evi-ejemplo`, el motor de valor que usaremos capítulo tras capítulo, y miras con él el estado de resultados de la empresa.

## El árbol genealógico de las cifras: cada resultado tiene padres, y cada padre tiene los suyos

Imagina que quieres explicarle a alguien quién es tu tía abuela. No le das su fecha de nacimiento: le dices de quién es hija, y de quién era hija esa persona, hasta llegar a alguien que él ya conoce. Un **árbol genealógico** (*family tree*) no es una lista de personas, es una lista de **parentescos**: lo que importa es quién viene de quién.

Con las cifras de una empresa pasa igual. El EBITDA de Alimentos Ejemplo, **US$20,0 millones** al año, no nació solo: es el resultado de restar a los ingresos el costo de lo vendido y los gastos de operar. Los ingresos son las unidades vendidas por el precio de cada una; las unidades son los clientes por cuántas veces compran por cuántas unidades se llevan cada vez. Cada cifra tiene **padres** (de dónde sale) y, hacia abajo, **hijos** (lo que ella alimenta). Dibujar esos parentescos es construir un **árbol de valor**.

> **Imagínalo así.** Un árbol genealógico de una cifra. Para saber si una persona es de tu familia no miras su cara: sigues la cadena de padres hasta encontrarte con alguien tuyo. Para saber si un indicador le importa al resultado de la empresa, haces lo mismo: sigues la cadena de fórmulas hasta llegar al EBITDA. Si la cadena existe, el indicador es de la familia y puedes decir cuánto pesa. Si no existe, es un desconocido con buena presentación.

La pregunta de Valeria se contesta recorriendo una de esas cadenas. El costo de material por unidad pasa de 13,50 a 12,15 USD (un 10 % menos). Multiplicado por los dos millones de unidades que vende la empresa al año, los **materiales** bajan de 27,0 a 24,3 millones. Los materiales son una parte del costo de ventas, que baja de 60,0 a 57,3 millones. Y como el EBITDA es ingresos menos costo de ventas menos gastos operativos, sube de 20,0 a **22,7 millones**: +2,7 millones, un 13,5 % más. La idea de Sebastián vale US$2.700.000 al año. Y lo sabemos sin opinión de nadie: solo sumas, restas y multiplicaciones que cualquiera puede revisar.

*Diagrama: **La genealogía de una mejora.** Cuatro cajas en cadena, de abajo hacia arriba, con sus cifras de antes y después: costo de material por unidad (13,50 a 12,15 USD), materiales (27,0 a 24,3 M), costo de ventas (**COGS**, *Cost of Goods Sold*; 60,0 a 57,3 M) y EBITDA (20,0 a 22,7 M). Cada flecha lleva la fórmula del paso («× 2.000.000 unidades», «+ producción + logística», «ingresos − costo de ventas − gastos operativos»; estos últimos son el **OPEX**, *Operating Expenses*). El cambio de 10 % en la hoja se vuelve +2,7 M en la copa del árbol.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html#01-diagrama-1))

## Lo que un tablero no responde: cinco preguntas que sí responde un árbol de inductores de valor (*Value Driver Tree*, VDT)

Un **tablero** (*dashboard*) es una pantalla con indicadores: tarjetas, gráficas, semáforos. Es excelente para ver **qué pasó**: las ventas de ayer, el **OTIF** (*On Time In Full*, pedidos entregados completos y a tiempo) de la semana, la rotación del mes. Casi toda empresa tiene decenas de ellos, uno por área, cada uno con su dueño y su propia definición. Son **silos** (*silos*): cada área mira sus cifras, y lo que no está en su pantalla no existe para ella. (Cómo salen esos números de un ERP, y por qué dos reportes dan ventas distintas, está en el capítulo [«Reportes y analítica»](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html) del curso de **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa).)

Lo que el tablero no hace es **conectar**. Un **árbol de inductores de valor** (*Value Driver Tree*, VDT) es un modelo en el que cada indicador está unido, mediante una fórmula, al resultado financiero que mueve, de modo que se puede calcular cuánto contribuye. Es la diferencia entre una lista de contactos y un mapa de carreteras. Esas conexiones permiten contestar cinco preguntas que ningún tablero responde:

1. **¿Cómo contribuye cada área al EBITDA?** No «cuánto vende», sino por qué rama del resultado pasa su trabajo.
2. **¿Qué indicadores operativos mueven más el resultado?** De doscientos indicadores, ¿cuáles son los diez que importan?
3. **¿Qué pasa si un proceso mejora un 5 %?** Un número en dólares, no un «sería positivo».
4. **¿Dónde conviene invertir?** Comparar dos iniciativas con la misma vara: dólares de EBITDA.
5. **¿Qué debe mirar cada persona?** El director general no necesita los kilos recibidos en la bodega, y la bodega no necesita el EBITDA; cada uno ve el nivel que puede mover.

El **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización) es, por ahora, «lo que queda de lo que se vende después de pagar lo que cuesta producirlo y operar». El capítulo [2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html) lo explica desde cero. Aquí basta saber que es la cifra de la copa del árbol.

*Diagrama: **El mismo negocio visto como tablero y como árbol.** A la izquierda, doce tarjetas de indicadores de Alimentos Ejemplo sueltas (clientes activos, frecuencia, precio neto, costo de material, rotación, OTIF, churn y otras; el **churn** (*customer churn*, pérdida de clientes) es el porcentaje de clientes que se van cada mes), cada una con su dueño y sin ninguna línea entre ellas. A la derecha, las mismas cifras colgadas de un árbol: el EBITDA arriba, ingresos, costo de ventas y gastos operativos debajo, y los indicadores como hojas. Dos tarjetas, OTIF y churn, quedan sin camino de fórmula hacia el EBITDA: el árbol las marca como pendientes en lugar de esconderlas.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html#01-diagrama-2))

El primer laboratorio pone las dos pantallas lado a lado con la misma empresa.

> **Laboratorio interactivo: Tablero contra árbol**
>
> Primero mira la empresa como un tablero de 12 tarjetas y elige una: verás que el tablero te da la cifra pero no su peso en el resultado. Después pasa a «Árbol de valor» con la misma tarjeta elegida: el camino hasta el EBITDA se ilumina y un deslizador te deja cambiar el indicador y ver cuánto cambia el resultado. Abre y cierra ramas con el signo + o −, y prueba el OTIF y el churn, que no tienen camino de fórmula.
>
> Todos los datos son **sintéticos**: Alimentos Ejemplo S.A. es una empresa inventada. El árbol usa las cifras del modelo de referencia (`modelos/alimentos-ejemplo.json` de `evi-ejemplo`); los cambios son relativos, salvo la rotación, que se mueve en puntos porcentuales (pp). Con el costo de material en −10 % obtienes el primer hito: 13,50 a 12,15 USD por unidad y EBITDA de 20,0 a 22,7 millones.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html#01-lab-1

Una advertencia sobre los números del laboratorio: son los de una empresa **inventada**. Las ramas del árbol se arman con fórmulas simples y las cifras se comprueban con el motor que instalarás al final del capítulo.

## KPI, métrica, inductor (*driver*) y resultado: el vocabulario mínimo

Las palabras se usan sueltas en las empresas y generan confusión. Para este curso, cuatro:

- Una **métrica** (*metric*) es cualquier cosa que se puede medir: los pedidos de hoy, los kilos de harina recibidos, el tiempo de entrega.
- Un **KPI** (*Key Performance Indicator*, indicador clave de desempeño) es una métrica elegida para seguir un objetivo, con meta, dueño y frecuencia. Los pedidos de hoy son una métrica; «pedidos entregados completos y a tiempo, meta 95 %, dueño de logística, semanal» es un KPI.
- Un **inductor de valor** (*value driver*) es una variable que, al moverse, mueve un resultado financiero por una relación que se puede escribir. El costo de material por unidad es un inductor del costo de ventas: si cambia, el costo cambia en una cuenta que podemos calcular.
- Un **resultado** (*outcome*) es lo que se obtiene al final de una cadena: los ingresos, el EBITDA.

Todo inductor es una métrica, pero no toda métrica es un inductor: **la diferencia es la relación**. Y el mismo número puede ser las dos cosas según desde dónde lo mires: el volumen vendido es un **resultado** de los clientes, su frecuencia y sus unidades por pedido, y a la vez un **inductor** de los ingresos. Por eso el árbol no es una lista de tipos de indicador sino una lista de **relaciones**.

*Diagrama: **De la métrica al resultado.** Una cadena de izquierda a derecha con un ejemplo de Alimentos Ejemplo en cada paso: métrica (kilos de harina recibidos), KPI (costo de material por unidad, con meta y dueño), inductor (el mismo costo, ahora unido por fórmula al costo de ventas) y resultado (EBITDA). Debajo, una banda aclara que «el volumen es resultado de la fila de abajo e inductor de la de arriba»: el mismo nodo cumple dos papeles. Lo que convierte a un KPI en inductor es la línea de fórmula hacia arriba.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html#01-diagrama-3))

## Los seis niveles, de L0 a L5: del EBITDA del director general a la tarea del equipo

Un árbol tiene altura. Para que cada persona sepa en qué piso trabaja, el curso usa **seis niveles** (*levels*), de L0 a L5, los mismos de la especificación de EVI (*Enterprise Value Intelligence*, una plataforma de referencia cuya especificación estudiaremos en la tercera parte):

| Nivel | Qué es | En Alimentos Ejemplo | Quién lo mira |
|---|---|---|---|
| L0 | Resultado corporativo | EBITDA, US$20,0 M | director general (CEO, *Chief Executive Officer*) |
| L1 | Resultado financiero | Ingresos, costo de ventas (**COGS**), gastos operativos (**OPEX**) | directora financiera (CFO, *Chief Financial Officer*), Valeria |
| L2 | Inductor financiero | Volumen, precio neto, materiales | vicepresidencias y direcciones de negocio |
| L3 | Indicador funcional | Costo de material por unidad | director o gerente del área, Sebastián en compras |
| L4 | Indicador de proceso | Precio de compra por proveedor | jefes de proceso |
| L5 | Variable de ejecución | Cantidad consumida, precio de cada orden | equipos y operarios |

Dos precisiones para no usar la tabla como un molde. La primera: **el nivel dice dónde está un indicador en el camino al resultado, no qué tan importante es**. Un L5 puede valer millones si la ruta es corta y la cifra grande. La segunda: no todos los caminos tienen seis niveles. El capítulo [3](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html) explica por qué la profundidad la decide la ruta y no la plantilla.

*Diagrama: **Los seis niveles del árbol.** Una escalera de seis peldaños, de L0 arriba a L5 abajo, cada uno más ancho que el anterior (hay pocos resultados y muchas variables). A la izquierda, el nombre del nivel; en el centro, el ejemplo de Alimentos Ejemplo; a la derecha, quién lo mira. Una flecha de la izquierda baja del director general al equipo («cuánto vale») y otra sube del equipo al director general («qué tarea lo mueve»).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html#01-diagrama-4))

El nivel importa porque ordena las conversaciones. Cuando Sebastián habla de L3 (el costo de material) y Valeria de L1 (el costo de ventas), no discuten: hablan del mismo camino a distinta altura. El segundo laboratorio te deja ponerte en el lugar de cada rol.

> **Laboratorio interactivo: ¿Quién mira qué?**
>
> Elige un rol (director general, directora financiera, gerente de compras u operario) y mira qué niveles del árbol son los suyos y cuáles solo ve como contexto. El camino de ejemplo es el del costo de material, de L0 a L5. Prueba el interruptor «mostrar también lo que está debajo»: una persona rara vez necesita ver cinco niveles hacia abajo, pero sí necesita poder bajar uno.
>
> El camino es el del costo de material de Alimentos Ejemplo (empresa inventada, datos sintéticos): L0 EBITDA, L1 costo de ventas (COGS), L2 materiales, L3 costo de material por unidad, L4 precio de compra por proveedor y L5 las órdenes y las cantidades recibidas. Las cifras de L0 a L3 son las del modelo de referencia; en L4 y L5 el laboratorio solo muestra el cambio relativo, porque son indicadores de proceso que el modelo no valora en dólares.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html#01-lab-2

## Lo que el árbol no es: ni un organigrama, ni un tablero bonito, ni una predicción

Tres confusiones frecuentes conviene despejar antes de seguir.

**No es un organigrama.** Un organigrama dibuja quién le responde a quién: personas y cargos. Un árbol de valor dibuja qué cifra alimenta a cuál. Los dos tienen forma de árbol y por eso se confunden, pero sus aristas significan cosas distintas. Un mismo indicador puede ser de un área (el costo de material es de compras) y afectar a las cuentas de otra (el costo de ventas está en finanzas). Quién es el dueño de cada indicador es un dato del nodo, no la estructura del árbol.

**No es un tablero bonito.** Un tablero con un diagrama de ramas y colores sigue siendo un tablero si las líneas no calculan nada. La prueba es sencilla: si cambias un valor de una hoja, ¿se recalcula todo lo que cuelga de ella? Si no, es un dibujo. En un árbol de valor, el dibujo es la consecuencia de las fórmulas, no al revés.

**No es una predicción.** El árbol responde «si este indicador cambia **en esta cantidad**, manteniendo lo demás igual (*ceteris paribus*), ¿cuánto cambia el resultado?». Es una **simulación de qué pasaría si** (*what-if*), no un pronóstico de lo que pasará. Que el costo de material baje un 10 % es un supuesto; que Compras lo consiga es otro asunto, de gestión, con riesgos y plazos. El árbol dice lo que valdría. No dice si ocurrirá. Tampoco prueba causalidad: una fórmula contable sí es exacta (los ingresos **son** unidades por precio), pero una relación como «más OTIF, menos churn» es una hipótesis hasta que alguien la valida con datos, y por eso en el árbol se dibuja de otra manera.

Esa distinción entre lo que se calcula y lo que se supone ordena todo el curso. Está en el laboratorio, con las líneas continuas (fórmulas) y discontinuas (hipótesis), y es el tema del capítulo 3.

> **En la práctica.** Los árboles de inductores no son un invento nuevo ni de un solo proveedor: la consultora McKinsey los describe como forma de ligar indicadores operativos a las ganancias y pérdidas, **SAP** (empresa alemana de software empresarial) los ofrece dentro de su producto de planificación y analítica (*SAP Analytics Cloud*), y Microsoft tiene en Power BI un visual de «árbol de descomposición» que parte una cifra en sus factores. Cada herramienta resuelve a su manera la parte visual; lo que cambia de una empresa a otra es la parte difícil: qué fórmula conecta cada indicador y quién la mantiene. El capítulo [16](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html) compara las herramientas y el [4](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html) cuenta de dónde viene la idea.

## Alimentos Ejemplo y su hoja de cálculo: el ejemplo que se construye en todo el curso

**Alimentos Ejemplo S.A.** es un fabricante ficticio de alimentos envasados: galletas, pastas, salsas y bebidas en polvo. Fabrica, vende y distribuye en «la región», factura en dólares y vende a **200.000 clientes activos**: tiendas de barrio, minimercados, cadenas pequeñas y compradores de su tienda en línea. Tiene 20 áreas, 60 procesos y 200 indicadores funcionales. Vende 100 millones de dólares al año y su EBITDA es de 20 millones. **Todos sus datos son sintéticos**: la empresa, los clientes y las cifras son inventados, y todo lo que ves en este curso es para aprender, no es contabilidad.

Las dos personas que mueven el ejemplo son **Valeria Saavedra**, directora financiera, dueña del modelo y de que todo cuadre, y **Sebastián Prieto**, gerente de compras, dueño del costo de los materiales. La historia tiene tres tiempos:

- En los capítulos 1 a 7, Valeria arma el primer árbol **en una hoja de cálculo**: cuenta el estado de resultados, descompone los ingresos y los costos, y los conecta con los indicadores de cada área.
- En los capítulos 8 a 14 lo pondera y lo simula: pesos por área, un puntaje, escenarios, qué cambia más el resultado y cómo repartir indicadores compartidos como el churn.
- En los capítulos 15 a 23, en 2026, la empresa encarga una plataforma completa, EVI, y el árbol pasa de la hoja a un sistema con datos, motor de cálculo y agentes.

Los datos tienen fecha de corte: el **30 de noviembre de 2026**, con 36 meses cerrados de historia sintética, de diciembre de 2023 a noviembre de 2026.

*Diagrama: **La ruta del curso con Alimentos Ejemplo.** Tres tramos en horizontal. «La hoja de cálculo» (capítulos 1 a 7): Valeria arma el árbol y lo descompone, con la mirada de las fuentes y los marcos (DuPont, balanced scorecard, procesos). «Pesos y simulación» (8 a 14): cuatro pesos, el score, la sensibilidad, escenarios, calibrar con datos y repartir el churn. «EVI» (15 a 23): datos y capa semántica, modelo de datos, motor de cálculo, arquitectura, iniciativas, agentes y el gemelo digital. Debajo, el hilo constante: la empresa de 100 M, 200.000 clientes, 20 áreas y un EBITDA de 20 M.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html#01-diagrama-5))

La hoja de cálculo es el mejor primer vehículo porque todo el mundo la entiende. Y también muestra sus límites cuando el árbol crece: fórmulas copiadas que se desalinean, una versión por persona, ninguna prueba que diga si el total cuadra. Esos límites son la razón por la que el curso termina en una plataforma, y por la que desde ahora trabajamos con un motor pequeño de verdad.

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.*

`evi-ejemplo` es ese motor: un proyecto de Python que lee el modelo de Alimentos Ejemplo desde un archivo JSON (*JavaScript Object Notation*, formato de texto para datos), evalúa sus fórmulas con aritmética decimal exacta y trae los casos de prueba de la especificación. Solo usa la biblioteca estándar de Python: no necesitas cuentas, internet para correrlo ni nada más que Python 3.11 o más nuevo. **Este es el único capítulo que explica cómo descargarlo y prepararlo**; los demás remiten aquí y al `README.md` del proyecto, que manda si algo difiere.

### Práctica (en la terminal): Descarga evi-ejemplo y mira el estado de resultados de Alimentos Ejemplo

Descarga el proyecto, descomprímelo y abre una terminal dentro de la carpeta `evi-ejemplo`. Comprueba que tienes Python:

```
# Windows (PowerShell)
python --version

# macOS y Linux
python3 --version
```

Si el número empieza por 3.11 o más (3.12, 3.13), sigue. Si no, instala Python desde la página oficial. Descarga y descomprime el proyecto en una carpeta de trabajo:

```
# Windows (PowerShell)
Invoke-WebRequest https://aaramirez.github.io/arboles-de-valor/evi-ejemplo.zip -OutFile evi-ejemplo.zip
Expand-Archive evi-ejemplo.zip -DestinationPath .

# macOS y Linux
curl -L -o evi-ejemplo.zip https://aaramirez.github.io/arboles-de-valor/evi-ejemplo.zip
unzip evi-ejemplo.zip
```

Entra a la carpeta y, si quieres correr también las pruebas, crea un entorno virtual (opcional) e instala `pytest`, lo único que trae `requirements.txt`. Un **entorno virtual** (*virtual environment*) es una carpeta aislada con su propia copia de Python y de las bibliotecas que instalas, para no tocar el Python del sistema; `pytest` es la biblioteca que corre las pruebas automáticas del proyecto:

```
# Windows (PowerShell)
cd evi-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# macOS y Linux
cd evi-ejemplo
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Con el entorno activado (en macOS y Linux, `python` ya apunta al del entorno), corre las pruebas y el resumen:

```
python -m pytest -q
python -m evi resumen
```

1. Las pruebas deben terminar en verde (98 pruebas). Si no tienes `pytest`, sáltalas: `evi` no lo necesita.
2. En la salida de `resumen`, anota el EBITDA, el margen bruto y la contribución unitaria.
3. Cuenta cuántos nodos son **entrada**, cuántos **observados** y cuántos **calculados**. Busca el EBITDA en cuál de las tres listas está.
4. Mira la columna «Fórmula» de los calculados y busca el volumen vendido y el costo de ventas.

**Qué observar:** el estado de resultados cuadra con lo que ya conoces (ingresos US$100.000.000,00; COGS US$60.000.000,00; OPEX US$20.000.000,00; EBITDA US$20.000.000,00) y la salida usa coma de miles y punto decimal (`20,000,000.00`): es el formato del código, no el del texto. El modelo tiene 19 entradas (las hojas que se pueden cambiar: clientes, precio, costo de material…), 3 observados (OTIF, churn y la disponibilidad de servicios: se miran, no entran a ninguna fórmula) y 16 calculados. El EBITDA **no** es un dato que alguien teclea: es un resultado calculado, con la fórmula «Ingresos − COGS − OPEX», y ese es el punto del capítulo. Como prueba de que el árbol conecta, corre `python -m evi escenario --caso T-FIN-08`: baja el costo de material un 10 %, el EBITDA pasa de 20.000.000,00 a 22.700.000,00 y el camino de propagación muestra los cuatro nodos de la genealogía de arriba.

Valeria, con ese motor, ya puede contestar en segundos lo que antes llevaba una tarde de hojas de cálculo. En el capítulo [2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html) miramos con calma el tronco del árbol, el estado de resultados, para que ninguna cifra de este curso quede sin explicar.

La idea clave: **Un indicador vale lo que vale su camino hasta el resultado: sin ese camino es una cifra, no un inductor.**

### Pruébate

- **Un tablero muestra el costo de material (13,50 USD por unidad) y el EBITDA (US$20,0 millones) en tarjetas distintas. ¿Qué le falta para responder cuánto vale bajar el costo de material un 10 %?**
  Respuesta: Le falta la relación entre las dos cifras: la cadena de fórmulas (materiales = unidades × costo, costo de ventas = suma de partidas, EBITDA = ingresos − costo de ventas − gastos). Con ella el resultado es +US$2.700.000.
- **¿Cuál es la diferencia entre un KPI y un inductor de valor?**
  Respuesta: Un KPI es una métrica con meta, dueño y frecuencia. Un inductor es una variable unida por una fórmula a un resultado financiero. Un KPI sin camino al resultado no es un inductor.
- **¿Por qué el volumen vendido puede ser resultado e inductor a la vez?**
  Respuesta: Porque es el resultado de clientes × frecuencia × unidades por pedido, y a la vez uno de los factores de los ingresos (volumen × precio). El papel lo da la relación, no el indicador.
- **El nivel L5 de un árbol está más lejos del EBITDA que el L2. ¿Significa que importa menos?**
  Respuesta: No. El nivel dice la distancia en el camino, no el peso. Un L5 de una ruta corta y de una cifra grande puede mover más el resultado que un L2 pequeño.
- **Un compañero afirma que «el árbol predice que el EBITDA subirá 2,7 millones». ¿Qué corregirías?**
  Respuesta: El árbol no predice: calcula qué pasaría **si** el costo de material bajara un 10 %, manteniendo lo demás igual. Que ocurra depende de que Compras lo consiga.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **planificación basada en inductores** (*driver-based planning*) en el trabajo de FP&A (*Financial Planning & Analysis*, planificación y análisis financiero)?
   Pista: busca «driver-based planning FP&A».
2. ¿Qué es el **linaje de datos** (*data lineage*) y en qué se parece a la genealogía de una cifra?
   Pista: busca «data lineage definición».
3. ¿Qué diferencia hay entre **contabilidad financiera** y **contabilidad de gestión** (*management accounting*)?
   Pista: busca «management accounting vs financial accounting».
4. ¿Qué significa **ceteris paribus** y por qué toda sensibilidad lo supone?
   Pista: busca «ceteris paribus».

### Para saber más

- [SAP Analytics Cloud: Value Driver Trees for Planning (inglés)](https://help.sap.com/docs/SAP_ANALYTICS_CLOUD/00f68c2e08b941f081002fd3691d86a7/f6189755175940f3a4e007c3d6b83ee5.html) · referencia
- [Microsoft Learn: árbol de descomposición de Power BI (inglés)](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree) · referencia
- [«Reportes y analítica», curso de ERP](https://aaramirez.github.io/sistemas-erp/10-reportes-y-analitica.html) · lectura
