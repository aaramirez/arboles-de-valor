---
titulo: "Alternativas del mercado: hojas de cálculo, BI, EPM y plataformas propias"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 16 de 23"
url: https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Alternativas del mercado: hojas de cálculo, BI, EPM y plataformas propias

*Valeria Saavedra quiere llevar el árbol de Alimentos Ejemplo a una herramienta que lo mantenga, y cada proveedor le promete lo mismo con palabras distintas. Este capítulo ordena el mercado en cinco familias, verifica en la documentación oficial lo que cada producto dice de sí mismo y propone una pregunta previa a cualquier compra: ¿necesitas un árbol que explique o uno que simule?*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html.

El árbol de **Alimentos Ejemplo** vive hoy en una hoja de cálculo y en el proyecto `evi-ejemplo`. Antes de ponerlo en manos de las áreas, Valeria Saavedra, la directora financiera, pide un mapa de lo que ofrece el mercado. Este capítulo responde una pregunta: **¿qué familias de herramientas existen para trabajar un árbol de valor, qué hace bien cada una y cómo se decide entre comprar, construir o combinar?**

*Todos los productos que se nombran son ejemplos del mercado: el curso no recomienda ninguno ni compara precios. Lo que se dice de cada uno se verificó en su documentación oficial, que se enlaza; las funciones cambian con las versiones, así que antes de decidir lee la página vigente. Los puntos de la matriz de criterios son un juicio del curso, no una medición.*

> **Imagínalo así.** Piensa en tres maneras de entender un viaje en taxi que costó 60 dólares. Una es abrir el recibo y ver por qué dimensiones se parte: tarifa base, distancia, espera, propina. Otra es usar la fórmula de la tarifa y preguntar qué pasaría con el total si el trayecto fuera 5 kilómetros más corto. La primera **explica** lo que ya ocurrió; la segunda **simula** lo que podría ocurrir. Un árbol de valor sirve para las dos cosas, pero las herramientas del mercado suelen estar mejor hechas para una que para la otra.

## La hoja de cálculo: rápida, flexible y frágil

La hoja de cálculo es el punto de partida de casi todo árbol: se arma en una tarde, cualquier analista la lee y permite probar una fórmula antes de pedir presupuesto. Sus límites aparecen con el uso. Las **versiones** se guardan como archivos con nombres como «final_v3_ok»; una fórmula copiada con un error se propaga sin aviso; las definiciones viven dentro de las celdas y nadie sabe quién las cambió. No hay forma natural de cerrar un escenario aprobado y compararlo con el real.

Eso no la descalifica: para un árbol de pocas docenas de nodos y un único autor, es la herramienta correcta. El problema empieza cuando el modelo tiene varios dueños, cuando el árbol se actualiza cada mes o cuando el **EBITDA** (*earnings before interest, taxes, depreciation and amortization*, utilidad antes de intereses, impuestos, depreciación y amortización) del tablero se discute con el de la hoja ([capítulo 15](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html)).

## Inteligencia de negocios (BI): el árbol de descomposición de Power BI, Tableau y Looker

Las herramientas de **inteligencia de negocios** (*business intelligence*, BI) se dedican a explorar y mostrar datos. Su aporte al árbol de valor es la **descomposición por dimensiones**.

**Power BI** (Microsoft) incluye un visual llamado **árbol de descomposición** (*decomposition tree*). Según su [documentación](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree), tiene un campo «Analizar» (*Analyze*), que es una medida o un agregado, y un campo «Explicar por» (*Explain by*), que contiene las dimensiones por las que se abre. Se puede bajar en cualquier orden, el visual puede sugerir la dimensión que más explica un valor alto o bajo mediante divisiones de inteligencia artificial, y se pueden bloquear niveles. La documentación define un máximo de 50 niveles y 5.000 puntos de datos, con los diez primeros valores por nivel, y lo presenta como útil para «exploración ad hoc y análisis de causa raíz». No hay una fórmula entre nodos: el visual reparte una cifra por categorías.

**Tableau** (Salesforce) ofrece **jerarquías** (*hierarchies*) para bajar de una categoría a la siguiente con el ícono más o menos ([documentación](https://help.tableau.com/current/pro/desktop/en-us/qs_hierarchies.htm)) y la función **Explain Data**, que según su [página oficial](https://help.tableau.com/current/pro/desktop/en-us/explain_data.htm) «construye modelos estadísticos y propone posibles explicaciones para marcas individuales», con una advertencia clara: no puede decir qué causa las relaciones que encuentra. Es una pista, no una prueba, igual que los modelos del [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html).

**Looker** (Google Cloud) trabaja con **LookML**, el lenguaje de modelos semánticos que se vio en el capítulo 15. Sus [campos de detalle](https://docs.cloud.google.com/looker/docs/reference/param-field-drill-fields) (`drill_fields`) controlan lo que ocurre cuando el usuario hace clic en un valor, es decir, por dónde se baja. Y como una medida de tipo `number` puede combinar otras, la fórmula de un indicador compuesto vive en el modelo y no en el gráfico ([tipos de medida](https://docs.cloud.google.com/looker/docs/reference/param-measure-types)).

*Diagrama: **Dos tipos de árbol.** A la izquierda, el de descomposición: parte del gasto comercial de 6,0 millones y lo abre por dimensiones (concepto, segmento, trimestre) en el orden que elija el usuario; responde «¿dónde está el gasto?». A la derecha, el de fórmulas: EBITDA igual a ingresos menos COGS (costo de lo vendido) menos OPEX (gastos operativos), donde cambiar un inductor, por ejemplo la fuerza de ventas en −10 %, recalcula todo; responde «¿qué pasa si cambio esto?».* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html#16-diagrama-2))

> **Laboratorio interactivo: Árbol de descomposición**
>
> Navega el gasto comercial de Alimentos Ejemplo (6,0 millones) eligiendo por qué dimensión partir en cada nivel, como en una herramienta de BI, y compáralo con un árbol de fórmulas donde cambiar un inductor recalcula el EBITDA.
>
> Datos inventados de Alimentos Ejemplo (en miles de dólares). El gasto comercial es parte del OPEX de 20,0 millones; la proporción de cada segmento y trimestre es ilustrativa. El panel de la izquierda descompone una cifra ya calculada; el de la derecha recalcula el EBITDA desde sus fórmulas.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html#16-lab-2

La lección es de diseño: un visual de descomposición responde muy bien «¿en qué segmento se concentra este gasto?», pero si el comité pregunta «¿cuánto subiría el EBITDA si recortamos promociones 10 %?», necesita un modelo con fórmulas detrás.

## Planificación y EPM: SAP Analytics Cloud, Anaplan, Oracle EPM, OneStream, Board, Pigment y Workday Adaptive Planning como ejemplos

La **planificación del desempeño empresarial** (*enterprise performance management*, EPM) es la familia que prepara presupuestos, pronósticos y escenarios con versiones y aprobaciones. Estos son siete ejemplos del mercado; seis se describen solo con lo que dice la propia documentación de cada uno y Board solo se nombra.

- **SAP Analytics Cloud** (**SAC**, por su sigla en inglés) ofrece un componente de historia (*story*) para **árboles de valor** (*value driver trees*). Su [guía](https://help.sap.com/doc/00f68c2e08b941f081002fd3691d86a7/2023.9/en-US/f6189755175940f3a4e007c3d6b83ee5.html) dice que permite visualizar la cadena de valor completa en lugar de indicadores aislados; los nodos se pueden crear a partir de la jerarquía de cuentas y la estructura de cálculo del modelo, o a partir de medidas. Una precisión importante: según la misma guía, los **vínculos** entre nodos son solo para visualizar y no afectan el cálculo de los valores; el cálculo viene del modelo. Quien tiene licencia de planificación puede introducir valores para ajustar el plan.
- **Anaplan** documenta que su plataforma usa dos motores de cálculo basados en la tecnología Hyperblock, Classic y Polaris, y que el motor no se puede cambiar una vez creado el espacio de trabajo ([ayuda](https://help.anaplan.com/8b466778-42b2-4e35-b318-e5e4128b63b7)). Su [blog](https://www.anaplan.com/blog/put-drivers-in-front-steer-planning-with-confidence/) describe la planificación basada en inductores. No se encontró en su documentación el término «árbol de valor» como producto.
- **Oracle EPM** (planificación y presupuestación) describe en su [documentación](https://docs.oracle.com/en/cloud/saas/planning-budgeting-cloud/epbug/general_driver_based_108xf8106f48.html) tres métodos: basado en inductores (supuestos globales y de ingresos o gastos que usan cuentas y cálculos incorporados), basado en tendencias (solo para estados financieros) y entrada directa («sin lógica incorporada»).
- **OneStream** dice en su [página de cierre financiero y consolidación](https://www.onestream.com/solutions/financial-close-and-consolidation/) que unifica la consolidación, la conciliación de cuentas, el cuadre de transacciones (*transaction matching*) y la gestión de asientos contables. Esa página trata del cierre financiero, no de planificación por inductores.
- **Board** es otro ejemplo del mercado de plataformas de planificación; aquí solo se nombra.
- **Pigment** se presenta en su [sitio oficial](https://www.pigment.com/) como una «AI platform built for real-time business planning» (una plataforma de IA hecha para la planificación empresarial en tiempo real).
- **Workday Adaptive Planning** anuncia en su [página](https://www.workday.com/en-us/products/adaptive-planning/overview.html) pronóstico basado en inductores y escenarios «qué pasaría si». El ejemplo de ajustar tasas, rendimientos y precios es del apartado de banca de esa página.

Lo que tienen en común, y es lo que importa para el árbol, es el patrón del siguiente apartado. Lo que los diferencia (modelo de licencia, lenguaje de modelado, ecosistema de conectores) conviene averiguarlo en una prueba con datos propios, no en un capítulo.

### Práctica (en el navegador): Un árbol que explica y uno que calcula

Vas a leer dos páginas de documentación pública y decidir cuál describe un árbol por dimensiones y cuál uno con fórmulas.

1. Abre la documentación del [árbol de descomposición de Power BI](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree).
2. Busca «Explain by» y anota qué tipo de campos acepta.
3. Abre la guía de los [árboles de valor de SAP Analytics Cloud](https://help.sap.com/doc/00f68c2e08b941f081002fd3691d86a7/2023.9/en-US/f6189755175940f3a4e007c3d6b83ee5.html) y busca de dónde salen los nodos y qué dice de los vínculos.

**Qué observar:** el árbol de Power BI parte una medida con dimensiones, en el orden que eliges, y no tiene fórmulas entre nodos. El de SAP Analytics Cloud arma los nodos con la estructura de cálculo del modelo y permite ajustar valores para el plan. La pregunta de compra se vuelve concreta: ¿necesitas encontrar dónde está una cifra o probar qué pasa si cambia un inductor?

*Diagrama: **Cinco familias de herramientas.** Hoja de cálculo (rápida y conocida, pero con versiones y control débiles), BI (explora y explica por dimensiones, pero las fórmulas viven en cada informe), EPM (planifica con inductores y escenarios, con licencia y proyecto de implementación), capa semántica (una definición por indicador, pero no dibuja ni simula sola) y plataforma propia (se ajusta al modelo, pero la mantiene el equipo). Debajo de cada una, los ejemplos del mercado; **SAC** es SAP Analytics Cloud.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html#16-diagrama-1))

## Modelado de escenarios y planificación por inductores (*driver-based planning*)

La **planificación por inductores** (*driver-based planning*) construye el plan a partir de supuestos operativos (precio, volumen, rotación, plazo de pago) en lugar de proyectar cada línea contable por separado. Es exactamente el árbol del curso: los inductores son las hojas y las fórmulas, las ramas. Su valor aparece con los **escenarios**: base, optimista y adverso comparten el mismo modelo y cambian solo los supuestos, de modo que la diferencia entre ellos se explica por los inductores y no por fórmulas distintas.

*Diagrama: **Ciclo de planificación por inductores.** Los inductores alimentan un modelo con fórmulas; el modelo produce escenarios; se comparan y se aprueba una versión; durante el año se compara lo real con esa versión y los resultados obligan a revisar los inductores. Es un ciclo, no una foto.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html#16-diagrama-3))

Para Alimentos Ejemplo, el inductor más conocido es la rotación: bajarla de 20 % a 15 % vale 500.000 dólares al año (1.000 empleados × 5 pp × 10.000 de costo de reemplazo). En una herramienta de planificación, ese cambio sería un escenario con su nombre, su dueño y su versión aprobada; en una hoja suelta, sería una celda cambiada.

## Plataformas propias: cuándo vale construir un motor y un modelo propios

Una **plataforma propia** reúne el modelo, el motor de cálculo y la interfaz dentro de la empresa. Este curso estudia una de referencia, **EVI** (*Enterprise Value Intelligence*), cuya especificación sirve de ejemplo, no de recomendación, y el proyecto `evi-ejemplo` es una pequeña muestra de ese tipo de motor. Construir vale la pena cuando el modelo es el activo de la empresa y no hay una herramienta que lo exprese; cuesta el mantenimiento perpetuo, la seguridad y la formación de usuarios. Es la opción con menos dependencia de un proveedor y con mayor costo de equipo.

## Criterios de elección: reconciliación, versiones y escenarios, gobierno, integración, costo y dependencia del proveedor

Seis criterios ordenan la discusión, y vale la pena fijar los pesos antes de ver demostraciones:

1. **Reconciliación**: ¿el árbol cuadra con el libro mayor y avisa cuando no? ([capítulo 15](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html)).
2. **Versiones y escenarios**: ¿se puede congelar un plan aprobado y compararlo con el real, y varios supuestos comparten el mismo modelo?
3. **Gobierno**: ¿quién define cada indicador y quién aprueba un cambio?
4. **Integración**: ¿se conecta con el **ERP** (*enterprise resource planning*, el sistema que lleva la empresa), el **CRM** (*customer relationship management*, el sistema de clientes) y el almacén sin copias manuales?
5. **Costo**: licencia, implementación y personas, no solo el precio de la lista.
6. **Dependencia del proveedor**: ¿qué pasa con tu modelo si dejas de pagar o el proveedor cambia?

*Diagrama: **Criterios por familia, según el juicio del curso.** Una matriz de seis criterios contra cinco familias, con uno a tres puntos por celda. La hoja de cálculo gana en costo inicial e independencia; la planificación, en versiones y escenarios; la capa semántica, en gobierno de definiciones; la plataforma propia, en ajuste y control. Es una guía para discutir, no un estudio de mercado.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html#16-diagrama-4))

> **Laboratorio interactivo: Matriz de decisión**
>
> Pondera los criterios que te importan y mira cómo se reordenan las cinco familias de herramientas. Después pon un solo criterio en el máximo y los demás en cero, y comprueba que ninguna familia gana con todos los pesos.
>
> Los puntos (1 a 3) son el juicio del curso, el mismo de la figura 4, y no una medición de ningún producto. Cambia los pesos con lo que importa en tu empresa: el orden que salga es tuyo, no del laboratorio.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html#16-lab-1

## Comprar, construir o combinar: la decisión de Alimentos Ejemplo

Alimentos Ejemplo tiene un árbol de unos doscientos nodos, un equipo de datos pequeño y un comité que discute definiciones antes que fórmulas. Con eso, a nivel de familias y sin nombrar un producto, el curso propone **combinar**: la capa semántica y el modelo del árbol, que son el activo, se mantienen en casa y bajo control de versiones; la visualización y, si el volumen de planificación lo justifica, la planificación con escenarios se compran. Así cambiar de visualizador no obliga a reescribir las definiciones.

*Diagrama: **Comprar, construir o combinar.** Comprar da rapidez y soporte pero depende del proveedor y de su modelo; construir da ajuste exacto y obliga a mantenerlo todo; combinar mantiene las definiciones propias y compra la visualización o la planificación. La pregunta no es qué producto, sino qué se define por cuenta propia.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html#16-diagrama-5))

> **Un caso real.** Un operador de consumo masivo de la región compró una herramienta de planificación para modelar escenarios y descubrió a los seis meses que sus definiciones de margen estaban escritas dentro de la herramienta, en un formato propietario. Cuando quiso mostrar los mismos números en otro visualizador, tuvo que reescribirlas. Para el siguiente proyecto escribió primero las definiciones en una capa de métricas independiente y dejó la herramienta como consumidora.

> **En la práctica.** Antes de firmar con cualquier proveedor, pide una prueba con tus datos: cargar el árbol de tu empresa, reproducir un escenario que ya conoces (por ejemplo la rotación bajando de 20 % a 15 %) y verificar que sale 500.000 dólares. Si el proveedor no puede reproducir una cifra que tú ya sabes, no hay demostración que lo compense.

La idea clave: **Un árbol que descompone por dimensiones explica; un árbol con fórmulas simula. Elegir la herramienta empieza por saber cuál de los dos necesitas.**

### Pruébate

- **¿Qué campo de un árbol de descomposición de Power BI recibe una medida y cuál las dimensiones?**
  Respuesta: «Analizar» recibe la medida; «Explicar por» recibe las dimensiones.
- **¿Un árbol de descomposición recalcula el EBITDA si cambias un supuesto?**
  Respuesta: No: reparte una cifra por dimensiones; para simular hace falta un modelo con fórmulas.
- **¿Qué dice la guía de SAP Analytics Cloud sobre los vínculos entre nodos?**
  Respuesta: Que son solo para visualizar y no afectan el cálculo de los valores.
- **¿Qué es la planificación por inductores?**
  Respuesta: Construir el plan a partir de supuestos operativos como precio, volumen o rotación, en lugar de proyectar cada línea contable.
- **¿Por qué combinar puede ser mejor que comprar todo?**
  Respuesta: Porque las definiciones quedan bajo control propio y se puede cambiar de visualizador sin reescribirlas.
- **¿Qué advierte Tableau sobre Explain Data?**
  Respuesta: Que propone explicaciones estadísticas, pero no puede decir qué causa las relaciones.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la tecnología de cálculo en memoria multidimensional y en qué se diferencia de una hoja de cálculo?
   Pista: busca «multidimensional in-memory calculation engine planning».
2. ¿Cómo se calcula el costo total de propiedad (*total cost of ownership*, TCO) de una herramienta de planificación?
   Pista: busca «TCO software licencias implementación».
3. ¿Qué certificaciones de seguridad suelen pedirse a un proveedor de datos financieros?
   Pista: busca «SOC 2 ISO 27001 proveedor SaaS» (dos certificaciones de seguridad muy usadas).
4. ¿Qué significa «portabilidad» de un modelo y qué formatos abiertos existen para exportarlo?
   Pista: busca «data portability semantic layer open standard».
5. ¿Qué documenta EuSpRIG sobre errores en hojas de cálculo?
   Pista: busca «EuSpRIG spreadsheet risk horror stories».

### Para saber más

- [Power BI: árbol de descomposición (inglés)](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree) · referencia
- [SAP Analytics Cloud: árboles de valor para planificación (inglés)](https://help.sap.com/doc/00f68c2e08b941f081002fd3691d86a7/2023.9/en-US/f6189755175940f3a4e007c3d6b83ee5.html) · referencia
- [Oracle EPM: planificación basada en inductores (inglés)](https://docs.oracle.com/en/cloud/saas/planning-budgeting-cloud/epbug/general_driver_based_108xf8106f48.html) · referencia
- [Tableau: Explain Data (inglés)](https://help.tableau.com/current/pro/desktop/en-us/explain_data.htm) · referencia
- [Looker: drill_fields (inglés)](https://docs.cloud.google.com/looker/docs/reference/param-field-drill-fields) · referencia
- [Anaplan: planificación basada en inductores (inglés)](https://www.anaplan.com/blog/put-drivers-in-front-steer-planning-with-confidence/) · lectura
- [Workday Adaptive Planning (inglés)](https://www.workday.com/en-us/products/adaptive-planning/overview.html) · referencia
