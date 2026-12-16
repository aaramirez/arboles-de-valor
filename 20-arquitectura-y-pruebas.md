---
titulo: "Arquitectura, pruebas y la primera entrega de EVI"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 20 de 23"
url: https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Arquitectura, pruebas y la primera entrega de EVI

*Valeria Saavedra aprobó construir EVI y ahora tiene que preguntar lo que pregunta cualquier financiera antes de firmar: cómo sabrá que el EBITDA de la pantalla es el del motor, y qué se construye primero. Este capítulo recorre la arquitectura por capas, la pila tecnológica, los contratos, las pruebas con los casos dorados, los requisitos de rendimiento y accesibilidad, y el orden de construcción que demuestra el modelo antes de cargar 200 indicadores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html.

Alimentos Ejemplo ya tiene el motor de cálculo del [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html) (fórmulas guardadas como **AST**, *abstract syntax tree*, un árbol de sintaxis abstracta, y calculadas en el orden de un **DAG**, *directed acyclic graph*, un grafo dirigido sin ciclos) y un modelo de datos. Ahora Valeria Saavedra, su directora financiera, se enfrenta a la pregunta de quien va a pagar la obra: **¿cómo sabré que el EBITDA que veo en pantalla es el que calculó el motor, y qué se construye primero para no gastar un año en pantallas que no cuadran?** Este capítulo responde con la arquitectura de EVI, la plataforma de referencia cuya especificación estudiamos, y con la estrategia de pruebas y de entrega que la acompaña.

*Un aviso de honestidad: EVI v0.1 es una especificación, no un producto instalado. Lo que sigue describe lo que se pide construir y por qué. El código que sí puedes correr es `evi-ejemplo`, el motor pequeño en Python del curso (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)), que cumple los mismos casos de prueba.*

> **Imagínalo así.** Piensa en un edificio de oficinas. En el sótano están los cimientos y la estructura; sobre ellos, las instalaciones (agua, electricidad); arriba, las oficinas donde trabaja la gente. Las reglas del edificio son simples: **las oficinas dependen de las instalaciones y las instalaciones de la estructura, nunca al revés**. Nadie diseña los cimientos para que un inquilino pueda mover una pared de carga. Una aplicación bien hecha es igual: la pantalla pide, el motor calcula, el dominio define qué son las cosas, y ninguna capa de abajo sabe que existen las de arriba. Por eso puedes cambiar las oficinas (la interfaz) sin tocar los cimientos (las cuentas).

*Diagrama: **Las capas de EVI y la dirección de las dependencias.** Arriba la interfaz web (React); debajo, la **aplicación** con los casos de uso, que es el futuro **API** (*application programming interface*, interfaz de programación de aplicaciones: la puerta por la que un programa le pide cosas a otro); luego, a la izquierda, el **motor de cálculo** y, a la derecha, el **almacenamiento** con sus puertos; abajo el **dominio**, con las entidades, los esquemas, el dinero decimal y las unidades. Cada flecha continua dice «depende de» y todas bajan: son seis (interfaz a aplicación; aplicación a motor, a almacenamiento y a dominio; motor a dominio; almacenamiento a dominio). Las dos flechas naranjas rotas son las dependencias que la arquitectura prohíbe: un motor que conoce la pantalla y un dominio que mira al motor.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html#20-diagrama-1))

## Capas y dirección de dependencias: dominio, motor, aplicación, almacenamiento e interfaz

La especificación pide un **monorepo ligero** (*monorepo*: un solo repositorio de código con varios paquetes) donde cada capa es un paquete con su propia carpeta. Lo importante no son las carpetas, sino **quién puede importar a quién**:

| Capa (paquete) | Qué contiene | De quién puede depender |
|---|---|---|
| **Dominio** (`domain`) | Entidades (nodo, fórmula, escenario), esquemas, identificadores, dinero y unidades | De nadie |
| **Motor** (`engine`) | Orden topológico, evaluación de fórmulas, escenarios, score, sensibilidad, puente | Del dominio |
| **Almacenamiento** (`storage`) | Los **puertos** (*ports*, interfaces que dicen qué se necesita guardar), la memoria, IndexedDB, importar y exportar **JSON** (*JavaScript Object Notation*, un formato de texto para guardar datos) | Del dominio |
| **Aplicación** (`application`) | Los casos de uso: validar, evaluar, publicar una revisión, exportar | Del motor, del dominio y de los puertos |
| **Interfaz** (`apps/web`) | Las nueve vistas, el estado de pantalla | De la aplicación |

Esta forma se conoce como **arquitectura por capas con inversión de dependencias**, y está emparentada con la **arquitectura hexagonal** (*hexagonal architecture*, o «puertos y adaptadores»), que Alistair Cockburn describió hacia 2005, y con la regla de dependencia de la «arquitectura limpia» (*clean architecture*) de Robert C. Martin: el núcleo del negocio no sabe nada de la base de datos ni de la pantalla. Aquí el núcleo es el dominio más el motor.

¿Por qué tanto cuidado? Por tres razones que se ven con números de Alimentos Ejemplo:

1. **El motor tiene que ser puro**: mismas entradas, mismo resultado (lo vimos en el [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html)). Si el motor importara React o leyera una base de datos, dos usuarios con el mismo modelo podrían ver EBITDA distintos según el estado de su pantalla.
2. **Una sola fuente de verdad para el cálculo**. Si la pantalla «ayudara» recalculando el EBITDA, tendrías dos fórmulas, y la primera vez que difieran en un centavo Valeria dejará de confiar en las dos. La especificación lo dice sin rodeos: no hay lógica financiera en los componentes ni se duplica el cálculo en los gráficos.
3. **La capa de aplicación es la futura frontera de un servidor.** Hoy todo corre en el navegador; mañana, esa misma capa se pone detrás de una red.

Estas reglas no se mantienen con buenas intenciones: se **prueban**. Una **prueba de arquitectura** (*architecture test*) es una regla automática en la **integración continua** (*continuous integration*, CI: el servidor que corre las pruebas cada vez que alguien propone un cambio) que falla si un paquete importa a otro que no debe. Pruébalo tú mismo.

> **Laboratorio interactivo: Capas que no se cruzan**
>
> Hay cinco capas y seis dependencias permitidas. Arrastra desde una capa hasta otra (o haz clic en una y después en la otra) para proponer una dependencia nueva, y mira si la arquitectura la acepta, por qué la rechaza y cuándo tu propuesta cierra un ciclo.
>
> Arrastra desde una capa hasta otra (o haz clic en una y luego en la otra; también sirven las dos listas) para proponer que la primera dependa de la segunda. La regla es la de la especificación: el dominio no depende de nada, el motor solo del dominio, la aplicación orquesta el motor y el almacenamiento y usa las entidades del dominio, y la interfaz solo consume la aplicación. Son seis las dependencias permitidas; cualquier otra rompe la regla.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html#20-lab-1

## La pila: React, TypeScript estricto, Vite, React Flow, ECharts, Zustand y Zod

La especificación elige una pila concreta, pero con una cláusula que conviene subrayar: las versiones exactas se escogen cuando se arranca el proyecto, se congelan en un **archivo de bloqueo** (*lockfile*: el archivo que fija la versión exacta de cada dependencia) y ninguna se impone sin haberla verificado. Los nombres son una decisión; los números de versión, no. Cada pieza resuelve un problema:

*Diagrama: **La pila de EVI v0.1, pieza por pieza.** Tres columnas: qué se necesita, qué se eligió y por qué. Los colores repiten los de las capas del diagrama anterior: rosa para lo que se ve en pantalla (interfaz, árbol, gráficos), violeta para el estado y la validación, azul para el motor, verde para las pruebas y naranja para los datos locales. Lo que no aparece es lo que la especificación deja fuera a propósito: servidor, base de datos de grafos, **microservicios** (*microservices*: muchos programas pequeños que se hablan por la red) y agentes.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html#20-diagrama-2))

- **React** (biblioteca para construir interfaces) con **TypeScript estricto** (*strict mode*: el compilador rechaza los tipos dudosos) y **Vite** (la herramienta que compila y sirve la aplicación en desarrollo). La interfaz, la sintaxis y el tipado a fondo están en los cursos [«TypeScript»](https://aaramirez.github.io/typescript/) y [«Frontend»](https://aaramirez.github.io/frontend/).
- **React Flow** dibuja el árbol y el grafo: cada nodo es una caja arrastrable, cada arista una línea tipada, con zoom y minimapa. Para este fin hay alternativas; lo que importa es no dibujar el grafo a mano.
- **ECharts** pinta los históricos de 36 meses y el puente de impactos. «O equivalente si hay justificación», dice la especificación.
- **Zustand** guarda el **estado de interacción** (qué nodo está seleccionado, qué filtros hay, cuál es el escenario activo) y **nada más**: el cálculo nunca vive en el estado de la pantalla.
- **Zod** declara los **esquemas** y los valida: el mismo esquema sirve para revisar un archivo JSON importado y para los formularios del editor. Es la defensa en la puerta.
- **decimal.js** (o equivalente) para el dinero; ver el [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html).
- **Vitest** y **Playwright** para las pruebas; la sección siguiente las ordena.

Y las decisiones de **lo que no se usa** valen tanto como las que sí. La especificación pide en v0.1 **sin servidor, sin cuentas de usuario y sin servicios externos**: un sitio estático servido desde la computadora o desde un alojamiento simple. Sin Neo4j (una base de datos de grafos), sin microservicios, sin **Kubernetes** (una plataforma para repartir y vigilar programas en muchos servidores), sin agentes: el grafo cabe en memoria como un diccionario de adyacencias y el modelo se puede exportar luego a PostgreSQL. La regla es **no introducir una tecnología antes de necesitarla**.

Hay también una advertencia sobre el almacenamiento: el navegador tiene **IndexedDB** (una base de datos local), pero no se promete que funcione al abrir la página desde un archivo (`file://`) en todos los navegadores. Por eso la exportación e importación de JSON es obligatoria: es la copia de seguridad cuando la persistencia local falla.

*En otra empresa:* una aseguradora o un operador de telecomunicaciones puede elegir Angular en vez de React o Plotly en vez de ECharts; la arquitectura no cambia, porque lo que se fija es la separación de capas, no la marca.

## Los contratos de aplicación como futuros *endpoints*

En la capa de aplicación viven doce funciones que la especificación llama **contratos** (*application contracts*): `getModel`, `validateModel`, `publishRevision`, `getKpiDetail`, `evaluateScenario`, `computeSensitivity`, `compareScenarios`, `saveScenario`, `upsertOpportunity`, `recordInitiativeEvidence`, `importBundle` y `exportBundle`. Hoy son funciones locales. Cada una tiene su **endpoint** orientativo, es decir, la dirección **HTTP** (*HyperText Transfer Protocol*, el protocolo con que se pide todo en la web) que tendría si mañana el motor viviera en un servidor.

*Diagrama: **De la función local al endpoint.** A la izquierda, seis de las doce funciones de la capa de aplicación con sus entradas; a la derecha, el endpoint HTTP que las expondría. Una franja superior dice lo esencial: la capa de aplicación es la frontera. Las funciones devuelven siempre un estado, errores por campo, códigos estables (`CYCLE`, `UNIT_MISMATCH`, `BENEFIT_OVERLAP`...) y la versión del modelo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html#20-diagrama-3))

Piensa en el mostrador de una oficina de atención: el cliente no entra al archivo, pide una gestión y recibe un resultado con su comprobante. Cada contrato es una **gestión** con entradas definidas y una respuesta estructurada: por ejemplo, `evaluateScenario(revisionId, horizon, overrides)` recibe la revisión del modelo, el horizonte y los ajustes, y devuelve una **instantánea de cálculo** (*snapshot*) con los valores, los errores, los avisos y el **hash** de las entradas (su huella digital; ver el [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html)).

Hay un detalle de diseño que conviene entender: la respuesta incluye **códigos de error estables** y **errores por campo**. Un código estable es una etiqueta que no cambia entre versiones (`DIV_ZERO`), de modo que otro programa (un agente, por ejemplo) puede reaccionar a ella sin leer un mensaje en español. No se implementa ningún endpoint HTTP en v0.1; son contratos anticipados. La especificación dice que, para el nivel de producción (P2), se agregan cuatro cosas: **autorización en el servidor**, **idempotencia** (repetir la misma petición no duplica el efecto), **paginación** (*pagination*: devolver los resultados por páginas y no todos de golpe) y **concurrencia optimista** (si dos personas cambian la misma revisión, la segunda recibe `REVISION_CONFLICT` en vez de pisar a la primera).

## Pruebas: unitarias, de integración, de extremo a extremo y los casos dorados T-FIN-01 a T-FIN-08

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio de la sección 7.*

Una **prueba automática** (*automated test*) es un programa que ejecuta otro programa y compara el resultado con lo esperado. La **pirámide de pruebas** (*test pyramid*, idea popularizada por Mike Cohn) las ordena por costo: muchas **unitarias** (*unit tests*) en la base, porque son rápidas y baratas; algunas de **integración** (*integration tests*) en el medio, que prueban varias piezas juntas; y pocas de **extremo a extremo** (*end-to-end*, E2E) en la cima, que manejan la aplicación como lo haría una persona.

*Diagrama: **La pirámide de pruebas de EVI.** En la base, las pruebas unitarias del motor, los pesos, la agregación, la normalización, las restricciones, los ciclos, las unidades y la división por cero. En el medio, las de integración, que recorren casos de uso con el repositorio: validar, guardar, exportar y volver a importar. En la cima, pocas pruebas con Playwright, como el recorrido del EBITDA al material, a Compras, al proceso, al escenario y a la iniciativa. A la derecha, los casos dorados, que no son un nivel sino números que se verifican en todos.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html#20-diagrama-4))

La especificación exige tres cosas distintas, y conviene no mezclarlas:

1. **Los casos dorados** (*golden cases*): ocho escenarios cuyo resultado se conoce de antemano, con un error monetario permitido de **US$0,01**. Cada uno parte del baseline de US$100 millones de ingresos, 60 de COGS y 20 de EBITDA. Son los de la tabla (los hemos usado desde el capítulo 2):

| Caso | Cambio | EBITDA esperado |
|---|---|---|
| T-FIN-01 | Ninguno | 20.000.000 |
| T-FIN-02 | Precio neto +1 % | 21.000.000 |
| T-FIN-03 | Clientes activos +1 % | 20.490.000 |
| T-FIN-04 | Tres costos variables unitarios −1 % | 20.510.000 |
| T-FIN-05 | Todas las partidas de OPEX −5 % | 21.000.000 |
| T-FIN-06 | Rotación de 20 % a 15 % | 20.500.000 |
| T-FIN-07 | Precio +2 %, clientes +3 %, tres costos variables −2 % y OPEX −5 % | 25.580.600 |
| T-FIN-08 | Costo de material −10 % | 22.700.000 |

2. **Las veinte pruebas de aceptación** QA-01 a QA-20 (*quality assurance*, aseguramiento de la calidad), que cubren el catálogo (20 áreas, 200 KPI, 60 procesos), la reconciliación, el ciclo `A → B → A` rechazado con su ruta, las unidades y la división por cero, el peso local por global (Ventas 15 % × Volumen 40 % = 6 %), los datos faltantes, los ajustes, la fórmula con código arbitrario, la importación y exportación, el versionado, el doble conteo, los históricos, el diagnóstico, el rendimiento y la accesibilidad.
3. **La cobertura**: al menos 90 % de las líneas del motor y del dominio crítico, con una advertencia: la cobertura mide cuánto código se ejecutó, **no si la economía es correcta**. Por eso se complementa con las pruebas de ramas y con los casos dorados.

Una de las pruebas más reveladoras no está en la lista de la especificación y sí en `evi-ejemplo`: la que compara `float` con `Decimal`. La explica el [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html); aquí nos interesa otra cosa: cuánto tardan las pruebas.

### Práctica (en la terminal): Corre las pruebas y mide el motor

Vas a ejecutar las 98 pruebas de `evi-ejemplo` y a ver cuáles son las más lentas. Necesitas el proyecto descargado y preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html), con `pytest` instalado. Corre los comandos desde la carpeta `evi-ejemplo`.

```
# Windows
python -m pytest -q --durations=5
python -m pytest -q -s tests/test_rendimiento.py

# macOS y Linux
python3 -m pytest -q --durations=5
python3 -m pytest -q -s tests/test_rendimiento.py
```

1. Con el primer comando, mira que termina con `98 passed`, y la lista de las cinco pruebas más lentas.
2. Con el segundo, mira la línea `RENDIMIENTO: 100 evaluaciones...` con el **p50** (la mediana: la mitad de las evaluaciones tarda menos que esto), el **p95** (el valor por debajo del cual queda el 95 % de las mediciones: «casi siempre tarda menos que esto») y el máximo.

**Qué observar:** que las pruebas del motor son casi instantáneas: la más lenta de la lista, con algo más de un segundo en esta máquina, es el modelo estadístico del churn, que trabaja con una cartera sintética de 20.000 clientes y no es del motor. Lo lento son los datos, no las fórmulas. Observa también que el **p95** de 100 evaluaciones de un modelo de 38 nodos es menor a 1 ms (unos 0,4 a 0,5 ms en una computadora corriente); en la tuya será otro valor, porque cambia con el equipo, así que tómalo como orden de magnitud. La especificación pide **menos de 100 ms** para su motor en TypeScript con el catálogo completo, medido en **Chromium** (el navegador de código abierto sobre el que se construyen Chrome y Edge) con un equipo documentado: es un objetivo que hay que verificar (QA-17), no una medición existente.

## Requisitos no funcionales: rendimiento, reproducibilidad, accesibilidad WCAG 2.2, privacidad y seguridad

Un **requisito no funcional** (*non-functional requirement*, NFR) no dice **qué** hace el sistema sino **cómo** debe comportarse: qué tan rápido, qué tan seguro, qué tan accesible. EVI v0.1 fija once. Los cinco que más pesan en un modelo de valor:

| ID | Qué pide | Cómo se acepta |
|---|---|---|
| NFR-01 Rendimiento | Evaluar el DAG en menos de 100 ms (p95) y actualizar un escenario en pantalla en menos de 250 ms | 100 ejecuciones tras calentamiento, en una compilación de producción, con el equipo documentado |
| NFR-03 Reproducibilidad | Mismo modelo, mismas entradas, misma versión del motor y mismo horizonte dan los mismos valores y el mismo hash | Dos ejecuciones comparadas (propuesta del curso) |
| NFR-06 Accesibilidad | **WCAG 2.2** nivel AA como objetivo de diseño: teclado, foco visible, contraste, alternativa en tabla para el grafo | Recorrido con teclado; **no se afirma certificación** |
| NFR-07 Privacidad | Solo datos ficticios en la demostración; nada de telemetría ni credenciales hacia terceros | Revisión de las llamadas de red (propuesta del curso) |
| NFR-08 Seguridad | Validar tamaño y esquema de lo que se importa; **nunca ejecutar fórmulas como código**; límites de nodos y de profundidad | Prueba QA-09 con una fórmula maliciosa |

**WCAG 2.2** son las pautas de accesibilidad del contenido web (*Web Content Accessibility Guidelines*) del W3C, versión 2.2 de 2023. «AA» es el nivel intermedio. Para un grafo, que es muy visual, la pauta obliga a ofrecer una **alternativa tabular** y a no indicar el estado de un KPI solo con el color. La accesibilidad a fondo está en [«Interacción humano-computador»](https://aaramirez.github.io/interaccion-humano-computador/).

Hay una frase en la especificación que merece subrayarse porque es poco común en un documento de producto: **«objetivos, no mediciones existentes»**. Los números de rendimiento son metas; se miden al final y se reportan con el ambiente y las desviaciones. Un requisito que se declara cumplido sin medirlo es una promesa, no un resultado.

También sobre la **auditoría**: en v0.1 el registro de cambios vive en el navegador y lo puede modificar quien tenga acceso a él. La especificación dice con todas las letras que **no se considera un control de cumplimiento real**. Para producción (el nivel P2) pide inicio de sesión único y control de acceso por roles, cifrado, copias de seguridad, separación por cliente, observabilidad central, prevención de fuga de datos y una auditoría protegida. Lo retomamos en el [capítulo 23](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html).

## La primera entrega vertical (*vertical slice*): demostrar el modelo antes de cargar 200 indicadores

Hay dos maneras de construir un sistema por capas. La primera es **horizontal**: terminar todo el dominio, luego todo el motor, luego toda la aplicación y por último todas las pantallas. Parece ordenada, pero la primera pantalla que alguien puede usar llega al final y el primer error de concepto se descubre tarde. La segunda es **vertical**: una rebanada delgada que cruza todas las capas con un caso mínimo pero completo.

*Diagrama: **Construir por capas contra construir por rebanadas.** A la izquierda, cuatro capas completas, una tras otra: nada se puede usar hasta que existe la interfaz. A la derecha, cuatro capas del mismo grosor mínimo, cada una con solo lo necesario para el modelo financiero: el dominio y las pruebas T-FIN, el motor que evalúa y reconcilia, los casos de uso del escenario y una ficha que edita cuatro entradas. Debajo, el primer hito de aceptación: material de 13,50 a 12,15 y EBITDA de 20 a 22,7 millones.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html#20-diagrama-5))

La especificación lo llama la **primera rebanada vertical** y lo define con precisión (sección 17.1): incluye **únicamente** el modelo financiero de la sección 5, el árbol de nodos calculados, la ficha de un nodo y la edición de **precio, clientes, costos y rotación**, con recálculo. La especificación no enumera lo que queda fuera: es consecuencia de ese «únicamente» y de su objetivo (demostrar el modelo antes de cargar los 200 KPI). Por eso esperan sus turnos el catálogo completo, los 60 procesos, los 36 meses de historia, los escenarios guardados y los beneficios. El criterio de demostración es una frase: **un usuario selecciona una entrada, cambia su valor y ve el nuevo EBITDA y el camino exacto de propagación**. Y una regla dura: **si falla la reconciliación, no se continúa con tableros adicionales**.

El **primer hito de aceptación** es el que Valeria puede verificar sin saber programar: cambiar el costo unitario de materiales de 13,50 a 12,15 dólares, ver el COGS caer de 60 a 57,3 millones y el EBITDA subir de 20 a 22,7 millones, inspeccionar la fórmula, el área responsable (Compras, de Sebastián Prieto) y el camino de propagación, y **volver a la base intacta**. Además, la demostración debe salir **del motor real, no de cifras escritas a mano en la interfaz**: es la diferencia entre una maqueta y un sistema. La especificación lo reitera en su regla de terminado: no se aceptan funciones que solo muestran una maqueta sin lógica detrás.

Esto es lo que otras disciplinas llaman un **esqueleto andante** (*walking skeleton*): la implementación mínima que de verdad une las piezas de punta a punta. Se construye antes de la carne.

## El backlog por dependencias, la definición de listo y la definición de terminado

Un **backlog** (*product backlog*) es la lista ordenada de lo que falta construir. La especificación lo escribe como una tabla de 24 **épicas** (*epics*: unidades grandes de trabajo), cada una con su prioridad, su dependencia y su **criterio de salida**, es decir, qué debe ser cierto para darla por terminada. Por ejemplo: `E2.3 Motor de escenarios y reconciliación` depende de `E1.2` (los datos semilla) y de `E2.2` (el DAG), y su salida es que **T-FIN-01 a T-FIN-08 pasen**. Todo el trabajo es **P0** (imprescindible para aceptar v0.1) salvo `E9` (calibración, servidor y agentes), que es P1 y P2 y solo empieza cuando la versión 0.1 está validada.

*Diagrama: **Las diez familias de épicas y su orden.** De izquierda a derecha: E0 repositorio y CI; E1 dominio y datos semilla; E2 motor; luego, en paralelo, E3 aplicación y almacenamiento y E4 árbol, grafo y fichas; E5 catálogo e históricos y E6 escenarios y beneficios; E7 diagnóstico y gobierno; E8 pruebas de extremo a extremo y entrega; y E9, lo posterior. El recuadro punteado verde marca la primera rebanada vertical. Una flecha dice «necesita que esté terminada». No es un calendario: es el orden en que las piezas pueden construirse sin rehacer nada.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html#20-diagrama-6))

Mira cómo el orden protege a Valeria de un error clásico: arrancar por los tableros. Los tableros (`E4`, `E5`, `E6`) **dependen** del motor y de los datos; un tablero sin motor mostraría números inventados. El laboratorio siguiente deja experimentarlo.

> **Laboratorio interactivo: Backlog por dependencias**
>
> Son las 24 épicas de la especificación. Haz clic en las que estén listas para terminarlas y mira qué otras se desbloquean. Intenta llegar al primer hito (la rebanada vertical) con la menor cantidad posible de épicas, y luego reabre una de las primeras para ver cuántas dependían de ella.
>
> Las 24 épicas y sus dependencias son las de la tabla de la sección 17 de la especificación; las dependencias escritas con el nombre de un grupo («E2») se tomaron como todas las tareas del grupo. El primer hito es la rebanada vertical de la sección 17.1: E0.1 a E2.3 y la primera parte de E4.1.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html#20-lab-2

Dos definiciones completan el método, y son las que impiden que «terminado» signifique «me parece que sí»:

- **Definición de listo** (*Definition of Ready*, DoR): una historia está lista para empezar cuando tiene objetivo, dependencias, datos, fórmula o reglas, estados de error, criterio de aceptación y alcance definido. Si no, es una idea, no una tarea.
- **Definición de terminado** (*Definition of Done*, DoD): implementación, revisión de código, pruebas, validación de fórmulas, documentación y trazabilidad, estados de error, navegación accesible, integración continua en verde y **ninguna deuda crítica sin declarar**. Y la regla final: no se declara completado un requisito no probado.

La instrucción de arranque para un equipo humano o una **fábrica de software** (*software factory*: un sistema de agentes que construye software, a fondo en [«Fábricas de software»](https://aaramirez.github.io/fabricas-de-software/)) cierra con tres prohibiciones: no inventar fórmulas, pesos ni relaciones causales; no declarar completado lo no probado; y, si un requisito es ambiguo, **registrar una decisión provisional y su supuesto**, y escalar al responsable antes de publicar lo que afecte la integridad financiera o la seguridad. En el [capítulo 22](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html) vemos cómo este puente se usa con un agente.

> **Un caso real.** Una empresa de consumo masivo de la región encargó un tablero de desempeño y empezó, como suele pasar, por las pantallas: doce vistas con gráficos listos en tres meses. A la hora de la verdad, el EBITDA de la pantalla de resumen y el de la de escenarios diferían en unos cientos de dólares porque cada vista redondeaba y sumaba a su manera. Nadie supo cuál era el correcto, y la directora financiera pidió congelar el proyecto. Lo retomaron al revés: un núcleo de cálculo con ocho casos de prueba que debían cuadrar al centavo, una sola pantalla para editar cuatro entradas y, solo después, las demás vistas leyendo el mismo resultado. Las pantallas nuevas tardaron menos que las primeras, porque ya no tenían que decidir cuánto valía nada.

> **En la práctica.** Cada pieza de la pila tiene alternativas públicas y maduras. Para el grafo, además de **React Flow**, existen **Cytoscape.js** y **D3**; para los gráficos, **ECharts**, **Plotly** o **Recharts**; para validar esquemas, **Zod**, **Valibot** o **JSON Schema**; para decimales, **decimal.js** o **big.js**; para pruebas de extremo a extremo, **Playwright** o **Cypress**. Lo que no cambia de un producto a otro es la regla de dependencia: el cálculo no depende de la pantalla.

La idea clave: **Se construye primero lo que demuestra que el modelo es correcto; las pantallas vienen después y nunca calculan por su cuenta.**

### Pruébate

- **¿Por qué el motor no puede importar nada de React?**
  Respuesta: Porque entonces su resultado podría depender del estado de la pantalla y dejaría de ser reproducible; además, no se podría mover a un servidor ni probar sin una interfaz.
- **Un desarrollador propone que la pantalla de escenarios recalcule el EBITDA «para ir más rápido». ¿Qué le responde la arquitectura?**
  Respuesta: Que no: habría dos fuentes de verdad para el cálculo. La pantalla pide la evaluación a la capa de aplicación y muestra lo que el motor devuelve.
- **El motor TypeScript evalúa en 80 ms (p95) con el catálogo completo. ¿Cumple el NFR-01?**
  Respuesta: Sí, porque el objetivo es menor a 100 ms; pero solo si se midió en una compilación de producción, con 100 ejecuciones tras calentamiento y con el equipo documentado.
- **¿Por qué la cobertura de 90 % no basta para aceptar el motor?**
  Respuesta: Porque mide cuánto código se ejecuta, no si los números son correctos. Por eso se exigen los ocho casos dorados con error de US$0,01.
- **En el backlog, ¿por qué E4.1 (el árbol de valor) no se construye antes que E2.3 (escenarios y reconciliación)?**
  Respuesta: Porque la pantalla necesita un motor que cuadre; si no, mostraría cifras sin respaldo y el primer error de cálculo se descubriría ya con la interfaz construida.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **ADR** (*architecture decision record*) y por qué la especificación pide uno para el decimal, el DAG, el almacenamiento y la pila?
   Pista: busca «architecture decision record Michael Nygard».
2. ¿Qué es una **clave de idempotencia** (*idempotency key*) y cómo la usan las interfaces de pago para no cobrar dos veces cuando un cliente reintenta?
   Pista: busca «idempotency key API payments».
3. ¿Qué es el **origen** (*origin*) de una página web y por qué el navegador aplica reglas de seguridad distintas a una página abierta desde `file://` que a una servida por `https://`?
   Pista: busca «same-origin policy».
4. ¿Qué es una **prueba de mutación** (*mutation testing*) y qué le agrega a una cobertura de 90 %?
   Pista: busca «mutation testing coverage».
5. ¿Qué cambió de WCAG 2.1 a **WCAG 2.2**?
   Pista: busca «What's new in WCAG 2.2».

### Para saber más

- [WCAG 2.2, Recomendación del W3C (inglés)](https://www.w3.org/TR/WCAG22/) · referencia
- [La pirámide de pruebas práctica, por Ham Vocke (inglés)](https://martinfowler.com/articles/practical-test-pyramid.html) · lectura
- [Arquitectura hexagonal, por Alistair Cockburn (inglés)](https://alistair.cockburn.us/hexagonal-architecture) · lectura
- [Guía de Scrum: la definición de terminado (inglés)](https://scrumguides.org/scrum-guide.html) · referencia
- [React Flow: documentación (inglés)](https://reactflow.dev/) · referencia
- [decimal.js: documentación (inglés)](https://mikemcl.github.io/decimal.js/) · referencia
