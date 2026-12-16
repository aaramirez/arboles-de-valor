---
titulo: "EVI: la especificación de una plataforma de inteligencia de valor"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 17 de 23"
url: https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# EVI: la especificación de una plataforma de inteligencia de valor

*Valeria Saavedra, directora financiera de Alimentos Ejemplo, tiene sobre la mesa una especificación de producto de varias decenas de páginas. Este capítulo enseña a leerla: qué problema resuelve EVI, para quién, con qué módulos, qué cuenta y qué no cuenta cada tipo de relación, qué se promete en la primera versión y cómo se comprueba cada promesa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html.

Valeria Saavedra, directora financiera de Alimentos Ejemplo, quiere responder una pregunta que su comité le repite cada trimestre: «si Sebastián Prieto, el gerente de compras, baja el costo del material, ¿cuánto sube el EBITDA?». Hasta ahora la respuesta salía de una hoja de cálculo con cuatro pestañas y una persona que sabía cuál era la buena. Para dejar de depender de esa persona, la empresa estudia **EVI** (*Enterprise Value Intelligence*, «inteligencia de valor empresarial»), una plataforma de referencia cuya especificación leeremos en estos cuatro capítulos (17 a 20). Este es el primero: el producto visto desde afuera. El [capítulo 18](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html) abre el modelo de datos, el [19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html) el motor y el [20](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html) la arquitectura y las pruebas.

*Un aviso de honestidad: EVI v0.1 es una especificación, no un producto instalado. Lo que sí puedes correr es `evi-ejemplo`, el motor pequeño en Python del curso (su instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Cada vez que el capítulo diga «EVI pide», habla de la especificación; cada vez que muestre una salida de terminal, viene de `evi-ejemplo`.*

## El problema que resuelve EVI y los principios: modelo antes que IA, trazabilidad antes que automatización

> **Imagínalo así.** Piensa en la cocina de un restaurante con una receta escrita. Cualquier cocinero puede leerla, cambiar la cantidad de sal en un cuaderno de pruebas y ver cuánto cambia el costo del plato, sin tocar la receta original. Si un cocinero «de memoria» añade ingredientes por su cuenta, el plato sale distinto cada día y nadie sabe por qué. EVI es la receta escrita de la empresa: los indicadores son los ingredientes, las fórmulas son los pasos y los escenarios son los cuadernos de pruebas.

Los tableros tradicionales muestran cifras; no dicen **de qué depende** cada una ni **cuánto vale** moverla. La especificación define el problema así: una empresa tiene muchos indicadores (en la demostración, 200) repartidos en áreas y procesos, y nadie ve en una sola pantalla cómo un cambio en uno llega hasta el EBITDA. EVI propone un **modelo explícito** donde cada indicador es un nodo, cada fórmula es un dato visible y cada resultado se puede reproducir. El modelo se guarda como un archivo **JSON** (*JavaScript Object Notation*, un formato de texto para guardar datos) y cada cálculo queda en una **instantánea de cálculo** (*snapshot*): la fotografía de las cifras junto con las entradas que las produjeron y un **hash**, una huella digital de esas entradas (si cambia una sola, la huella cambia).

Dos principios ordenan toda la especificación:

- **Modelo antes que IA.** Primero un modelo explícito y un motor determinista; la inteligencia artificial, si llega, lee el resultado y propone, pero no calcula ni cambia fórmulas. En la versión 0.1 los agentes aparecen como capacidades futuras marcadas «no conectadas».
- **Trazabilidad antes que automatización.** Cada cifra debe poder explicarse: con qué revisión del modelo, con qué entradas y con qué evidencia se calculó. Una persona aprueba; nada se ejecuta solo. Es la misma idea que en un libro contable: lo importante no es solo que el total cuadre, sino que se pueda rastrear cada asiento.

*Diagrama: **El orden de EVI.** De izquierda a derecha: datos y supuestos, modelo explícito, motor determinista, instantánea reproducible y las nueve pantallas. Debajo, los agentes de IA, futuros y no conectados: leen la instantánea y proponen, pero no calculan ni cambian fórmulas; una persona aprueba.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html#17-diagrama-1))

Esta idea ya la viste desde el lado de los datos en el [capítulo 15](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html): una definición única de cada métrica. EVI la lleva más lejos, porque la definición incluye la fórmula, el responsable y la historia de cambios.

## Usuarios y recorrido principal: del EBITDA al costo de materiales, a una iniciativa y a la evidencia

La especificación nombra siete roles conceptuales: director general (CEO, *chief executive officer*), director financiero (CFO, *chief financial officer*), director funcional, gerente de proceso, analista, administrador del modelo y, a futuro, un agente de IA. La tabla toma **cuatro de los siete** y los mira con las caras de Alimentos Ejemplo:

| Perfil | Quién es en la empresa | Qué quiere de EVI |
|---|---|---|
| Dirección financiera | Valeria Saavedra | Ver que el EBITDA de la pantalla es el del motor y qué lo mueve |
| Dueño de un área | Sebastián Prieto, gerente de compras | Saber cuánto vale su indicador para el resultado de toda la empresa |
| Analista de valor | Quien construye y mantiene el modelo | Editar fórmulas en borrador, validarlas y publicar una revisión |
| Administrador del modelo | Quien custodia las fuentes y las versiones | Mantener la integridad: validar, versionar y exportar con evidencia |

Un detalle de seguridad: en P0 el selector de rol (la especificación lo llama «selector de perspectiva») es **navegación y no autorización**. Cambiar de rol solo cambia lo que se ve primero; no impide a nadie hacer nada, porque la versión 0.1 no tiene seguridad real. La identidad y los permisos por entidad son de P2.

El corazón de la especificación es un **recorrido principal** de once pasos, que sirve a la vez de guion de demostración y de prueba de aceptación. Va de lo general a lo concreto y de vuelta a la acción: abrir el resumen, elegir el EBITDA, expandir COGS, abrir Compras, ver el costo de material, leer su fórmula y su dueño, variar el costo de 13,50 a 12,15 dólares, comparar, crear una oportunidad, registrar una iniciativa y exportar la evidencia.

*Diagrama: **El recorrido principal en once pasos.** La fila de arriba mira, del resultado al indicador; la de abajo simula y actúa, del indicador a la evidencia. Todo usa una sola instantánea de cálculo: las pantallas no calculan por su cuenta.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html#17-diagrama-2))

Ese recorrido es el mejor resumen del producto. Pruébalo con una maqueta navegable de las nueve pantallas, que usa las fórmulas reales del modelo de `evi-ejemplo`:

> **Laboratorio interactivo: Recorrido por EVI**
>
> Navega las nueve pantallas de EVI como una maqueta y sigue el recorrido principal con «Siguiente paso». En cada pantalla, el mensaje dice qué pregunta responde ese módulo. Cambia el costo del material y mira cómo se mueven el COGS y el EBITDA, y crea una oportunidad desde el escenario.
>
> Es una maqueta de las nueve pantallas de EVI, pero no calcula con cifras escritas a mano: el EBITDA, el COGS y el hash salen de evaluar las fórmulas del modelo real de `evi-ejemplo` con decimales exactos, igual que la especificación exige. Puedes navegar libremente o dejarte llevar por el recorrido de once pasos.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html#17-lab-1

## Los nueve módulos: resumen ejecutivo, árbol y grafo, organización, procesos, KPI, escenarios, oportunidades, inteligencia y gobierno

Piensa en el producto como una oficina de nueve ventanillas que atienden a un mismo archivo. Cada una responde una pregunta distinta, pero todas consultan la **misma instantánea de cálculo**, de modo que dos ventanillas nunca dan cifras distintas.

| Módulo | Ruta | La pregunta que responde |
|---|---|---|
| Resumen ejecutivo | `/overview` | ¿Cómo va la empresa y dónde están las brechas? |
| Árbol y grafo | `/value-tree` | ¿De qué se compone el EBITDA y cómo se calcula cada parte? |
| Organización | `/organization` | ¿Qué área responde de qué y cuánto pesa? |
| Procesos | `/processes` | ¿En qué proceso se produce cada indicador? |
| KPI | `/kpis` | ¿Cuál es el indicador, su fórmula y su dueño? |
| Escenarios | `/scenarios` | ¿Qué pasa si cambio un inductor? |
| Oportunidades | `/opportunities` | ¿Qué mejora vale la pena y cómo la sigo? |
| Inteligencia | `/intelligence` | ¿Qué está fuera de objetivo y cuánto vale? |
| Gobierno | `/governance` | ¿Con qué versión y evidencia se calculó esto? |

*Diagrama: **Los nueve módulos agrupados por función.** Mirar (azul): resumen, árbol, organización, procesos y KPI. Simular (verde): escenarios. Actuar (rosa): oportunidades e iniciativas. Inteligencia (morado): diagnóstico por reglas. Gobierno (naranja): versiones y validación. Debajo de todos, un solo motor y una sola instantánea.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html#17-diagrama-3))

La inteligencia de la versión 0.1 merece un matiz. No es IA generativa: es **diagnóstico por reglas**. La regla de la especificación es **KPI bajo objetivo + inductor cuantificado + mejora factible**, esta última definida por una persona; cuando se cumplen las tres, se lista como oportunidad. Qué significa «bajo objetivo» lo decide cada implementación: en `evi-ejemplo` es un score menor que 45, una regla de ese proyecto y no de la especificación. La especificación insiste en que una brecha por sí sola no demuestra impacto financiero: si no hay ruta de fórmula hasta el EBITDA, el módulo no inventa una cifra.

## Cinco perspectivas conectadas: financiera, organizacional, de procesos, de KPI y de mejora

Alimentos Ejemplo se puede mirar de cinco maneras, y la mayoría de las empresas guarda cada una en un archivo distinto: el estado de resultados, el organigrama, el mapa de procesos, el catálogo de indicadores, con su **scorecard** (*tablero de puntuación*: los indicadores de cada área con su peso) y la cartera de proyectos. El problema es que los archivos se contradicen. EVI las conecta con un truco simple: **las cinco perspectivas comparten nodos**.

*Diagrama: **Cinco perspectivas, un solo nodo canónico.** Árbol financiero (fórmulas y cuentas), árbol organizacional (unidades y roles), mapa de procesos, catálogo de KPI y cartera de mejora, todos apuntando al mismo nodo con un ID y un valor.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html#17-diagrama-4))

El costo de material por unidad es, a la vez, una entrada de la fórmula de Materiales (perspectiva financiera), un indicador del que responde Compras (organizacional), un resultado del proceso de abastecimiento (procesos), una fila del catálogo con su fórmula y peso (KPI) y el objetivo de una iniciativa de renegociación (mejora). Es **un** nodo, con **un** valor; cinco vistas lo miran. En el [capítulo 18](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html) verás cómo se guarda así.

## Los tipos de relación: entrada de fórmula, inductor estimado, miembro de scorecard, restricción y los descriptivos

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

Si todo se conecta con todo, el mapa se vuelve una telaraña. La especificación lo evita con una regla: **cada relación tiene un tipo, y el tipo decide qué hace**. Piensa en las conexiones de un edificio: unas llevan electricidad (la luz se apaga si las cortas), otras son carteles que indican dónde queda cada oficina (si las quitas, la luz sigue encendida).

*Diagrama: **Qué hace cada tipo de relación.** Una matriz con cuatro efectos posibles: calcular el EBITDA, entrar al score, validar escenarios o solo describir. `FORMULA_INPUT` y `ACCOUNT_COMPONENT` calculan; `ESTIMATED_DRIVER` solo si está activada y validada; `SCORECARD_MEMBER` entra al score; `CONSTRAINS` valida; el resto describe.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html#17-diagrama-5))

| Tipo | Qué significa | ¿Calcula el EBITDA? |
|---|---|---|
| `FORMULA_INPUT` | Un nodo es entrada de la fórmula de otro | Sí |
| `ACCOUNT_COMPONENT` | Una partida suma a su cuenta (OPEX es suma de siete partidas) | Sí |
| `ESTIMATED_DRIVER` | Una hipótesis estimada con función y evidencia (más **OTIF**, *On Time In Full*, entregas a tiempo y completas; menos **churn**, la fracción de clientes que se van) | Solo si está activada y validada |
| `SCORECARD_MEMBER` | Un indicador pesa dentro de un grupo de score | No: solo el score |
| `CONSTRAINS` | Un umbral que un escenario no puede cruzar | No: valida |
| `OWNED_BY`, `MEASURED_BY`, `EXECUTED_BY`, `SUPPORTS`, `CORRELATED_WITH`, `IMPROVES`, `EVIDENCED_BY` | Quién responde, qué proceso mide, qué apoya, qué se correlaciona, qué mejora y con qué evidencia | No: solo describen |

Por qué importa se ve con una pregunta de Valeria: «si el OTIF sube de 91 % a 96 %, ¿cuánto baja el churn y cuánto sube el EBITDA?». En el modelo, el OTIF es un nodo **observado**: se mide, no se escoge, así que ni siquiera se puede poner en un escenario (`python -m evi escenario --set KPI.LOGISTICS.OTIF=0.96` termina con el error `INVALID_OVERRIDE`). Y la relación entre OTIF y churn es una hipótesis: el motor no tiene todavía una función validada que las una, así que **no calcula**. Cuando el diagnóstico o la ficha del nodo tienen que decir cuánto vale esa mejora para el EBITDA, escriben «No cuantificado», no cero. Esta separación entre lo que calcula y lo que solo orienta retoma la distinción entre árbol con fórmulas y árbol por dimensiones del [capítulo 16](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html). Compruébalo con el selector:

> **Laboratorio interactivo: ¿Calcula o describe?**
>
> Elige un tipo de relación y mira en cuáles de cuatro cosas participa: el cálculo del EBITDA, el score, la validación de escenarios o solo la descripción. Después pulsa el experimento para ver el antes y el después del EBITDA al mover el nodo de origen.
>
> El experimento mueve el nodo de origen de la relación elegida y recalcula el modelo real de Alimentos Ejemplo con decimales exactos. «Sí» significa que la relación está en el cálculo; «cond.» que solo cuenta si se activa y valida. Los tipos descriptivos no mueven nada, y eso también es una respuesta.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html#17-lab-2

### Práctica (en la terminal): Cuenta las relaciones del modelo por tipo

Vas a contar las 72 relaciones del modelo de Alimentos Ejemplo y a comprobar cuáles calculan. Necesitas el proyecto `evi-ejemplo` descargado y preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html). Corre el comando desde la carpeta `evi-ejemplo`.

```
# Windows
python -m cap17.tipos_de_relacion

# macOS y Linux
python3 -m cap17.tipos_de_relacion
```

La salida es esta:

```
72 relaciones en rev-demo-001

Tipo                 Cuántas  ¿Calcula?  Qué es
FORMULA_INPUT             47  sí (DAG)   entrada de una fórmula
ACCOUNT_COMPONENT         12  sí (DAG)   partida que suma a su cuenta
OWNED_BY                   8  no         quién responde del indicador
ESTIMATED_DRIVER           2  no         hipótesis (no calcula)
CORRELATED_WITH            1  no         correlación (no es causa)
SUPPORTS                   1  no         vínculo descriptivo
CONSTRAINS                 1  no         control del escenario

Aristas que salen de las fórmulas: 47
Relaciones FORMULA_INPUT declaradas: 47
¿Son las mismas? sí
R.068 KPI.LOGISTICS.OTIF → KPI.SERVICE.CHURN [hypothesis] entra al cálculo: no
R.069 KPI.SERVICE.CHURN → KPI.SALES.ACTIVE_CUSTOMERS [hypothesis] entra al cálculo: no
```

1. Mira la tabla: cuántas relaciones hay de cada tipo y cuáles marca como parte del **DAG** de cálculo (*directed acyclic graph*, «grafo dirigido sin ciclos»: las flechas por las que viaja el cálculo, que nunca vuelven a su punto de partida).
2. Mira las dos cifras de cierre: cuántas flechas de cálculo hay y cuántas relaciones `FORMULA_INPUT` se declararon, y la respuesta a «¿son las mismas?». Por qué esa pregunta tiene sentido lo explica el [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html).
3. Mira las dos líneas finales sobre las hipótesis `ESTIMATED_DRIVER`.

**Qué observar:** que solo `FORMULA_INPUT` y `ACCOUNT_COMPONENT` entran al cálculo (47 y 12), que las dos cifras de cierre coinciden (47 y 47), y que las dos hipótesis de churn no entran al cálculo.

## Alcance P0, P1 y P2, y lo que el prototipo dice claramente que no hace

Una buena especificación se reconoce porque **dice no**. EVI ordena su alcance en tres niveles de prioridad: **P0**, lo imprescindible para aceptar la versión 0.1; **P1**, ampliaciones posteriores; y **P2**, lo que haría falta para producción en una empresa real. Ojo con una sutileza de lectura: la especificación **solo separa P1 de P2 en pocos casos**. Son P1 la atribución de Shapley, el `if` y las funciones estadísticas en las fórmulas, e invalidar solo los descendientes de un cambio; son P2 la identidad, los permisos por entidad y el inicio de sesión único con control de acceso por roles. Casi todo lo demás aparece como «P1/P2», sin decidir cuál de los dos, y la figura lo agrupa en una caja aparte.

*Diagrama: **El alcance por prioridad.** P0: árbol y ficha, motor con casos T-FIN, escenarios, catálogo de 200 KPI, oportunidades, diagnóstico por reglas, importar y exportar JSON. P1: Shapley, `if` y funciones estadísticas, invalidar solo descendientes, análisis de incertidumbre. P2: identidad, permisos, acceso por roles, separación de funciones, cifrado, autorización en el servidor, auditoría protegida. En una caja aparte, lo que la especificación deja como «P1 o P2» sin distinguir (Monte Carlo, calibración, alertas, colaboración, integración con fuentes, backend, agentes). Abajo, lo que la versión 0.1 no presenta como activo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html#17-diagrama-6))

Lo valioso es la lista de lo que el prototipo **no hace**: no es contabilidad oficial, no consolida varias empresas, no predice con estadística real, no infiere causalidad sola, no tiene IA generativa conectada, no ejecuta de forma autónoma, no se conecta a un ERP ni tiene autenticación empresarial. Declararlo evita lo peor que le puede pasar a una demostración: que alguien tome un dato ficticio por real o una hipótesis por un resultado.

Un detalle ilustra cómo se lee esta tabla: la especificación coloca la atribución de Shapley en P1, pero `evi-ejemplo` ya la implementa como ejercicio extra (la verás en el [capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html)). Que el código vaya más lejos que el P0 no contradice la especificación; solo conviene no confundir lo que se promete con lo que, por gusto, ya existe.

## Requisitos funcionales con criterio verificable y la experiencia de usuario: la ficha lateral y «No cuantificado»

Un requisito como «el sistema debe mostrar bien el EBITDA» no se puede comprobar. La especificación los escribe con un **criterio verificable**: una frase que otra persona puede comprobar con un sí o un no. Son 24 requisitos funcionales (FR-01 a FR-24) y once no funcionales (NFR-01 a NFR-11), y los mejores se leen así:

| Requisito | Criterio verificable |
|---|---|
| FR-01, dashboard corporativo | Ingresos, COGS, OPEX, EBITDA y márgenes **iguales** a los de la instantánea del motor |
| FR-04, ficha de KPI | Fórmula legible, unidad, valor, dueño, proceso, histórico, objetivos y fuente |
| FR-11, comparación | Base contra escenario, variación absoluta y relativa, y margen |
| FR-16, control del doble conteo | Un beneficio queda ligado a una línea financiera, un periodo y una clave económica |
| FR-20, restricciones | Rechazar un escenario que viole un límite duro; advertir si es blando |
| NFR-03, reproducibilidad | Mismo modelo, mismas entradas, misma versión y horizonte: mismos valores y mismo hash |

> **En la práctica.** Esta forma de escribir es la que se usa en la práctica: el requisito dice qué se observa y una prueba lo verifica. Para su estilo, busca «Given-When-Then» o «criterios de aceptación», que traducen un requisito a un guion de tres frases: dado un estado, cuando ocurre algo, entonces se ve esto.

En experiencia de usuario, la especificación define cuatro regiones: una barra superior (empresa, periodo, revisión, escenario y la insignia **DEMO**), una navegación lateral, un área central y un panel derecho. En ese panel vive la **ficha lateral**: al elegir cualquier nodo aparece su nombre, ID, fórmula, tipo, unidad, valor base y de escenario, objetivo, responsable, datos, padres e hijos, hipótesis y la acción «Crear escenario». La ficha es donde la trazabilidad se vuelve visible.

Y una regla de honestidad que se ve en la interfaz: cuando una cifra no se puede calcular porque falta un dato o una función validada, la pantalla muestra **«No cuantificado»**, nunca 0. Un cero parece un dato; es una afirmación («esto vale cero»). `evi-ejemplo` la respeta. Corre este comando desde la carpeta `evi-ejemplo`:

```
# Windows
python -m evi resumen

# macOS y Linux
python3 -m evi resumen
```

Entre las últimas líneas de la salida está esta, la de un indicador sin dato:

```
KPI.IT.SERVICE_AVAILABILITY  Disponibilidad de servicios críticos        ratio   No cuantificado
```

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región armó un tablero de gestión con 120 indicadores y descubrió, en la primera revisión trimestral, que el área comercial y la financiera llamaban igual a dos cifras distintas de ingreso por cliente. Cada vista guardaba su propia copia. Rehacerlo con un nodo por indicador y la fórmula a la vista tomó menos tiempo que discutir cuál de las dos era la buena.

La idea clave: **Una buena especificación dice qué hace el producto, qué no hace todavía y cómo se comprueba cada requisito.**

### Pruébate

- **¿Qué significa «modelo antes que IA» en EVI?**
  Respuesta: Que primero hay un modelo explícito y un motor determinista, y que la IA, si llega, lee el resultado y propone, pero no calcula ni cambia fórmulas.
- **¿Por qué todas las pantallas usan la misma instantánea de cálculo?**
  Respuesta: Para que dos pantallas nunca muestren cifras distintas del mismo indicador: ninguna calcula por su cuenta.
- **¿Se puede poner el OTIF en un escenario de `evi-ejemplo`?**
  Respuesta: No: el OTIF es un nodo observado, no una entrada editable, y `escenario --set KPI.LOGISTICS.OTIF=0.96` termina con `INVALID_OVERRIDE`. Su efecto sobre el EBITDA se muestra como «No cuantificado» en el diagnóstico y en la ficha, porque la relación entre OTIF y churn es un `ESTIMATED_DRIVER` en estado de hipótesis: no calcula.
- **¿Qué tipos de relación calculan el EBITDA siempre?**
  Respuesta: `FORMULA_INPUT` y `ACCOUNT_COMPONENT`; el resto valida, entra al score, calcula condicionalmente o solo describe.
- **¿Por qué «mostrar bien el EBITDA» no es un buen requisito y FR-01 sí?**
  Respuesta: Porque FR-01 tiene un criterio verificable: las cifras deben ser iguales a las de la instantánea del motor; cualquiera puede comprobarlo con un sí o un no.
- **¿Para qué sirve la lista de lo que el prototipo no hace?**
  Respuesta: Para evitar que se tomen datos ficticios por reales o hipótesis por resultados, y para fijar qué falta si se quisiera usar en producción.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **PRD** (*product requirements document*) y en qué se diferencia de una especificación técnica?
   Pista: busca «PRD vs technical specification».
2. ¿Qué significa la prioridad **MoSCoW** y qué relación tiene con P0, P1 y P2?
   Pista: busca «MoSCoW prioritization».
3. ¿Qué es una **matriz de trazabilidad de requisitos** (*requirements traceability matrix*) y qué une con qué?
   Pista: busca «requirements traceability matrix».
4. ¿Qué es una **rebanada vertical** (*vertical slice*) y por qué se usa para validar una especificación?
   Pista: busca «vertical slice software».

### Para saber más

- [Given-When-Then, por Martin Fowler (inglés)](https://martinfowler.com/bliki/GivenWhenThen.html) · lectura
- [MoSCoW, el método de priorización, en Wikipedia (inglés)](https://en.wikipedia.org/wiki/MoSCoW_method) · lectura
- [Trazabilidad de requisitos, en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Requirements_traceability) · lectura
