# Árboles de valor: del indicador al EBITDA

> El árbol de inductores de valor (VDT, Value Driver Tree): cómo se conecta cada indicador de cada área con los ingresos, los costos y el EBITDA, qué fuentes y marcos lo sostienen (DuPont, gestión basada en valor, Balanced Scorecard, OKR, EPM, APQC, costeo ABC), las metodologías para construirlo, la matemática de pesos, sensibilidad y atribución, cómo repartir entre las áreas indicadores compartidos como el churn, las herramientas del mercado y una plataforma completa, EVI, con su modelo de datos, su motor de cálculo y sus agentes de IA.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/arboles-de-valor/

---

# Tabla de contenido

*Los 23 capítulos con sus secciones, sus laboratorios y sus prácticas. Está en revisión: todavía puede cambiar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/temario.html.

## Parte 1 · La idea: del indicador al resultado

Qué es un árbol de valor, cuál es su tronco financiero y cómo se descompone un resultado sin trampas.

### 01. Del tablero de indicadores al árbol de valor

Por qué cientos de indicadores en silos no responden cuánto vale mejorar uno, y qué cambia cuando cada indicador cuelga de un resultado financiero.

- El árbol genealógico de las cifras: cada resultado tiene padres, y cada padre tiene los suyos
- Lo que un tablero no responde: cinco preguntas que sí responde un árbol de inductores de valor (*Value Driver Tree*, VDT)
- KPI, métrica, inductor (*driver*) y resultado: el vocabulario mínimo
- Los seis niveles, de L0 a L5: del EBITDA del director general a la tarea del equipo
- Lo que el árbol no es: ni un organigrama, ni un tablero bonito, ni una predicción
- Alimentos Ejemplo y su hoja de cálculo: el ejemplo que se construye en todo el curso

**Laboratorios**

- Tablero contra árbol: la misma empresa vista como 12 tarjetas de indicadores y como árbol; haz clic en una hoja y mira el camino hasta el EBITDA
- ¿Quién mira qué?: elige un rol (director general, directora financiera, gerente de compras, operario) y mira qué nivel del árbol le corresponde

**Prácticas**

- Descarga evi-ejemplo y corre `python -m evi resumen` para ver el estado de resultados de Alimentos Ejemplo. Qué observar: qué cifras son datos de entrada y cuáles se calculan

**La idea clave:** Un indicador vale lo que vale su camino hasta el resultado: sin ese camino es una cifra, no un inductor.

### 02. El tronco del árbol: estado de resultados, márgenes y EBITDA

Ingresos, costo de ventas, gastos operativos y EBITDA explicados desde cero, con la diferencia entre costo variable y costo fijo que el resto del curso necesita.

- La cuenta del almacén de barrio: lo que entra, lo que cuesta lo vendido y lo que cuesta mantener abierto
- Ingresos, COGS (*Cost of Goods Sold*, costo de ventas) y OPEX (*Operating Expenses*, gastos operativos)
- EBITDA y margen EBITDA: qué deja fuera y por qué no es caja
- Variable no es lo mismo que COGS, ni fijo lo mismo que OPEX: la clasificación que evita errores
- Margen bruto y contribución unitaria: los 24,50 dólares por unidad de Alimentos Ejemplo
- Las ramas que el EBITDA no ve: flujo de caja, capital de trabajo y ROIC (*Return on Invested Capital*, retorno sobre el capital invertido)
- Reconciliar: que las ramas sumen exactamente el tronco

**Laboratorios**

- Estado de resultados vivo: cambia ingresos, costos variables y fijos y mira el margen bruto, el margen EBITDA y una barra apilada que siempre reconcilia
- ¿Variable o fijo?: clasifica diez partidas de Alimentos Ejemplo y mira qué pasa con el EBITDA cuando el volumen sube un 10 % según tu clasificación

**Prácticas**

- Corre `python -m evi reconciliar` con el modelo de ejemplo y luego con una versión que trae un error a propósito. Qué observar: qué partida no cuadra y por cuánto

**La idea clave:** El EBITDA es una identidad: ingresos menos COGS menos OPEX. Todo lo que el árbol diga después tiene que reconciliar con ella.

### 03. Descomponer un resultado: identidades, MECE y el grafo que hay debajo

Cómo se parte un resultado en sus inductores con fórmulas que suman o multiplican exacto, cuándo una relación es solo una hipótesis y por qué la empresa real es un grafo.

- La receta y sus ingredientes: ingresos = unidades × precio neto, y unidades = clientes × frecuencia × unidades por pedido
- MECE (*Mutually Exclusive, Collectively Exhaustive*): ramas que no se pisan y no dejan huecos
- Identidad contable, fórmula de negocio y relación estimada: tres tipos de arista que no valen lo mismo
- No forzar seis niveles: la profundidad la decide la ruta, no la plantilla
- Un KPI con dos padres: el inventario que afecta a ventas y a costos
- El árbol como vista, el grafo dirigido como modelo
- Descuentos y disponibilidad: cómo se cuenta dos veces un mismo efecto sin darse cuenta

**Laboratorios**

- Constructor de árboles: parte los ingresos de Alimentos Ejemplo en ramas y el laboratorio te avisa si una rama se superpone con otra o si falta un hueco para reconciliar
- Árbol o grafo: activa los vínculos transversales (calidad, inventario, rotación) y mira cómo el árbol limpio se vuelve un grafo con caminos compartidos

**La idea clave:** Una descomposición útil se puede auditar: cada arista dice si es una identidad, una fórmula de negocio o una hipótesis.

## Parte 2 · Las fuentes, los marcos y las metodologías

De dónde viene la idea del árbol de valor, con qué marcos se combina y cómo se construye en una empresa de verdad.

### 04. De DuPont a la gestión basada en valor: la historia y las fuentes del árbol

Un siglo de árboles financieros, desde la fórmula de DuPont hasta los árboles de valor de la consultoría y del software de planificación, y cómo leer cada fuente con ojo crítico.

- 1919: la fórmula de DuPont y el primer árbol del retorno sobre la inversión
- Rappaport y los siete inductores del valor para el accionista
- EVA (*Economic Value Added*, valor económico agregado) y la gestión basada en valor (*Value-Based Management*, VBM)
- La consultoría: árboles de problemas, KPI ligados al estado de resultados y transformaciones operativas
- El software de planificación: los árboles de valor de SAP Analytics Cloud y la planificación por inductores
- Libros, artículos, documentación de producto y blogs: qué vale cada tipo de fuente y qué le falta
- Lo que dicen todas las fuentes y lo que ninguna resuelve: pesos, causalidad y doble conteo

**Laboratorios**

- El árbol de DuPont: mueve el margen neto, la rotación de activos y el apalancamiento y mira cómo cambia el retorno sobre el patrimonio
- Línea de tiempo de las fuentes: recorre un siglo de marcos y mira qué pregunta nueva respondió cada uno

**Prácticas**

- Abre la documentación pública de los árboles de valor de SAP Analytics Cloud y el artículo de McKinsey sobre KPI ligados al estado de resultados. Qué observar: qué tipos de nodo y de relación propone cada uno y cuáles se parecen a los de este curso

**La idea clave:** El árbol de valor no es una moda: es la fórmula de DuPont llevada hasta la operación, y sus límites están documentados hace décadas.

### 05. Balanced Scorecard, OKR, EPM e IBP: con qué se combina el árbol

Los marcos de gestión del desempeño que conviven con el árbol de valor, qué aporta cada uno y dónde se pisan.

- El BSC (*Balanced Scorecard*, cuadro de mando integral) y sus mapas estratégicos: cuatro perspectivas y relaciones de causa y efecto
- OKR (*Objectives and Key Results*, objetivos y resultados clave): ambición y despliegue por equipos
- EPM (*Enterprise Performance Management*, gestión del desempeño empresarial): presupuesto, pronóstico y cierre conectados
- IBP (*Integrated Business Planning*, planificación integrada del negocio) y S&OP: la demanda, el suministro y las finanzas en una sola mesa
- Hoshin Kanri y la matriz X: desplegar pocas prioridades hasta el piso de la planta
- Métricas de producto: la métrica estrella del norte (*North Star Metric*) y los árboles de métricas digitales
- Tabla comparada: qué responde cada marco y cuándo el árbol de valor es la columna vertebral

**Laboratorios**

- Un objetivo, cinco marcos: elige «bajar el costo de materiales» y mira cómo lo escribe cada marco (perspectiva, OKR, línea de presupuesto, decisión de IBP, rama del árbol)
- Mapa estratégico contra árbol de valor: arrastra una relación del mapa y mira si el árbol la puede calcular o solo describir

**La idea clave:** Los marcos no compiten: el BSC y los OKR dicen qué importa, el EPM planifica, y el árbol de valor dice cuánto vale cada cosa en dinero.

### 06. Procesos y costos: APQC, la cadena de valor y el costeo ABC

Cómo se baja del indicador al proceso que lo produce y al costo que consume, con los catálogos y métodos que usan las empresas.

- La cadena de valor de Porter: actividades primarias y de apoyo
- El APQC PCF (*Process Classification Framework*, marco de clasificación de procesos): un catálogo común de procesos
- Macroproceso, proceso y actividad: los 60 procesos de Alimentos Ejemplo
- ABC (*Activity-Based Costing*, costeo basado en actividades) y su versión por tiempo (TDABC)
- Del proceso al KPI y del KPI a la cuenta: el triángulo que conecta operación y finanzas
- Minería de procesos (*process mining*): medir el proceso real con los registros de los sistemas

**Laboratorios**

- Costeo tradicional contra ABC: reparte los costos indirectos de Alimentos Ejemplo por volumen o por actividad y mira qué producto deja de ser rentable
- Del proceso a la cuenta: elige un proceso de compras y sigue sus KPI hasta la línea del estado de resultados que mueven

**Prácticas**

- Abre el APQC PCF en su sitio público y busca dónde están la compra de materiales y la gestión de la rotación de personal. Qué observar: en qué nivel de la jerarquía cae cada uno

**La idea clave:** Un indicador se mejora en un proceso, y un proceso consume costos: el árbol de valor necesita los tres para ser accionable.

### 07. Metodologías para construir el árbol: de arriba abajo, de abajo arriba y en talleres

Los caminos para levantar un árbol de valor en una empresa real, el catálogo de indicadores con su ficha técnica y los errores que lo arruinan.

- De arriba abajo: partir del estado de resultados y bajar hasta la operación
- De abajo arriba: partir de los procesos y los indicadores que ya existen
- El camino híbrido y los talleres con los dueños de cada área
- La ficha técnica de un indicador: identificador, fórmula, unidad, dueño, fuente, frecuencia, dirección y umbrales
- El diccionario de indicadores: nombres calificados para que productividad de planta y productividad administrativa no se confundan
- La ley de Goodhart y las métricas de vanidad: cuando la medida se vuelve objetivo
- El primer árbol en una hoja de cálculo, y el momento en que la hoja deja de alcanzar

**Laboratorios**

- Ficha técnica en vivo: completa la ficha de WAPE (*Weighted Absolute Percentage Error*, error porcentual absoluto ponderado) y el validador marca qué falta para que entre al catálogo
- Goodhart en acción: premia al call center por tiempo de atención y mira qué pasa con la resolución en el primer contacto y la retención

**Prácticas**

- Corre `python -m evi catalogo --validar` sobre el catálogo de ejemplo. Qué observar: qué indicadores no tienen dueño, unidad o dirección y por qué el validador los rechaza

**La idea clave:** Un árbol se construye con los dueños de cada rama, no para ellos: el catálogo con fichas técnicas es el contrato entre las áreas y finanzas.

## Parte 3 · La matemática del valor

Pesos, scores, sensibilidad, escenarios, atribución e indicadores compartidos: los números que el árbol produce, los que nunca hay que confundir y cómo se reparte lo que depende de varias áreas.

### 08. Los cuatro pesos que no son lo mismo

Participación contable, peso estratégico, sensibilidad económica y participación de oportunidad: qué mide cada uno y por qué no se pueden intercambiar.

- Tres números de 45 %, 6 % y un millón: el ejemplo que muestra el problema
- Participación contable: materiales sobre COGS
- Peso estratégico: una prioridad acordada que suma 100 % por grupo
- Propagar el peso: peso global = peso del área × peso local
- Sensibilidad económica: cuánto cambia el EBITDA, sin obligación de sumar 100 %
- Participación de oportunidad: normalizar impactos de un conjunto de escenarios
- Guardar los pesos en puntos básicos enteros y no renormalizar a escondidas

**Laboratorios**

- Cuatro lentes, un árbol: cambia de lente (contable, estratégico, sensibilidad, oportunidad) y mira cómo se reordenan las mismas ramas
- Propagador de pesos: ajusta los pesos de las áreas y de sus indicadores y mira el peso global de cada hoja y la alarma cuando un grupo no suma 100 %

**La idea clave:** Un peso estratégico dice qué importa; una sensibilidad dice cuánto vale. Mezclarlos es el error más caro del árbol de valor.

### 09. El score: normalizar, ponderar y lidiar con datos faltantes

Cómo se convierte cada indicador en una nota de 0 a 100 con un umbral malo y un objetivo, cómo se agregan las notas y qué hacer cuando falta un dato.

- La nota del colegio: llevar indicadores con unidades distintas a una misma escala
- La fórmula con umbral malo (`bad`) y objetivo (`target`), y el recorte entre 0 y 100
- Indicadores que se quieren bajar: la misma fórmula al revés
- Agregar: del indicador al área y del área a la empresa
- Datos faltantes: cobertura, score provisional y por qué un faltante no es un cero
- Sobrecumplimiento, indicadores diagnósticos sin peso y el peligro de un KPI en dos scores

**Laboratorios**

- Normalizador: mueve el valor actual, el umbral malo y el objetivo de un indicador y mira la nota, el recorte y qué pasa al invertir la dirección
- Scorecard de Alimentos Ejemplo: borra el dato de un indicador y mira la cobertura, el score provisional renormalizado y el oficial que queda incompleto

**Prácticas**

- Corre `python -m evi score --area ventas` y luego con un dato faltante. Qué observar: cómo cambian el score provisional y la cobertura

**La idea clave:** Un score es una convención acordada, no una medida del valor: se publica completo o se rotula como provisional.

### 10. Sensibilidad, elasticidad y el gráfico de tornado

Cuánto mueve el EBITDA un cambio de 1 % en cada inductor, cómo se calcula sin derivadas a mano y cómo se presenta para decidir.

- La palanca: por qué subir el precio un 1 % vale cinco veces más que bajar un 1 % los gastos fijos
- Derivada parcial y elasticidad, con números de Alimentos Ejemplo
- Diferencias centrales: calcular la elasticidad perturbando el modelo hacia arriba y hacia abajo
- Porcentaje relativo contra puntos porcentuales: de 20 % a 15 % son −5 pp, no −5 %
- El gráfico de tornado y el ranking de inductores
- Apalancamiento operativo y lo que el modelo no ve: la elasticidad de la demanda y la capacidad

**Laboratorios**

- Tornado en vivo: elige el tamaño de la perturbación y mira el ranking de inductores de Alimentos Ejemplo y su impacto en dólares
- Precio contra volumen: sube el precio y activa una demanda elástica; mira desde qué elasticidad la subida de precio destruye EBITDA

**Prácticas**

- Corre `python -m evi sensibilidad --h 0.01`. Qué observar: qué inductores encabezan el ranking y por qué rotación y precio no se perturban en la misma unidad

**La idea clave:** La sensibilidad dice dónde está la palanca, pero solo dentro del rango en que el modelo es cierto.

### 11. Escenarios combinados: interacciones, puente secuencial y Shapley

Por qué los impactos de varios cambios no se suman, cómo se reparte el total con un puente reproducible y qué aporta el valor de Shapley.

- Dos cambios a la vez: precio y volumen y el término cruzado que nadie pidió
- El escenario T-FIN-07: +5,58 millones de EBITDA y por qué no es la suma de sus partes
- El puente secuencial (*bridge*): un orden explícito y una suma que reconcilia
- El problema del orden: el mismo total repartido de otra manera
- El valor de Shapley: repartir las interacciones promediando todos los órdenes, y por qué no prueba causalidad
- Incertidumbre: rangos, escenarios y simulación de Monte Carlo

**Laboratorios**

- Puente de EBITDA: reordena los cuatro cambios del escenario combinado y mira cómo cambia la contribución de cada uno mientras el total se queda quieto
- Shapley paso a paso: activa o desactiva cada inductor y mira las contribuciones marginales de todos los órdenes y su promedio

**Prácticas**

- Corre `python -m evi puente T-FIN-07` con dos órdenes distintos. Qué observar: qué contribuciones cambian y cuál es la suma en los dos casos

**La idea clave:** Los impactos aislados no se suman: el total se reparte con un método declarado, y el método se escribe junto al número.

### 12. Calibrar el árbol con datos: históricos, relaciones estimadas y causalidad

Cómo se pasa de relaciones supuestas a relaciones estimadas con historia, qué se puede agregar y qué no, y por qué una correlación no autoriza a calcular.

- Flujos, saldos y razones: qué se suma, qué se toma al cierre y qué se recalcula
- Treinta y seis meses de historia sintética de Alimentos Ejemplo y su fecha de corte
- Estimar una relación: de la regresión simple a la elasticidad estimada
- Correlación no es causalidad: el helado y los ahogados, y el churn y el NPS
- Evidencia causal: experimentos, grupos de control y diferencias en diferencias
- El estado de una relación: hipótesis, estimada, validada; con su nivel de confianza

**Laboratorios**

- Agregador: cambia el periodo de mensual a trimestral y anual y mira qué pasa si sumas una razón o un saldo en vez de recalcularlo
- Correlación engañosa: genera dos series con una causa común y mira cómo la regresión encuentra una relación que una intervención no confirma

**Prácticas**

- Corre `python -m evi historico --kpi KPI.SALES.VOLUME --agregar trimestre` y abre el CSV que genera. Qué observar: cómo se agregan las ventas, la rotación y los clientes activos

**La idea clave:** Una relación entra al cálculo solo con su evidencia y su estado: lo que es hipótesis se rotula como hipótesis.

### 13. Indicadores compartidos: cómo repartir el churn entre las áreas

El churn lo mueven la red, la atención, la facturación, el precio, ventas y la cobranza: seis metodologías para saber cuánto le toca a cada una y cómo combinarlas sin contar dos veces.

- La cuenta del restaurante compartido: por qué el churn (*churn*, tasa de bajas) no tiene un solo dueño, con dos casos: las tiendas que dejan de comprarle a Alimentos Ejemplo y los suscriptores que se van de Fibra Ejemplo, el operador de fibra de los cursos de Telco
- Dos preguntas que no se mezclan: cuánto causa cada área (efecto, se mide) y cuánto pesa en su score o en su bono (gestión, se acuerda)
- Método 1, descomponer por motivo de baja: voluntario e involuntario, técnico, atención, precio, mala venta y mudanza; una identidad que suma el total y la validación cruzada con tickets, reclamos y contactos
- Método 2, controlabilidad y consenso: la matriz RACI (*Responsible, Accountable, Consulted, Informed*), el AHP (*Analytic Hierarchy Process*, proceso analítico jerárquico) con sus comparaciones de a pares y su razón de consistencia, y las rondas Delphi
- Método 3, modelos de riesgo de baja con inductores que tienen dueño: regresión logística, análisis de supervivencia (Kaplan-Meier y Cox) e importancia por grupo de variables con valores SHAP (*SHapley Additive exPlanations*); explicar no es causar
- Método 4, evidencia causal: experimentos con grupo de control, diferencias en diferencias, modelos de *uplift* y el grafo causal con mediadores (falla de red → llamadas → mala atención → baja) para repartir por camino
- Método 5, el valor de Shapley con las áreas como jugadores: la función característica, las mejoras conjuntas y cuánto cuesta calcularlo con muchas áreas
- Método 6, atribución por recorrido del cliente: los momentos de verdad (venta, instalación, primera factura, primera falla, primer reclamo) y los modelos de último contacto, lineal, decaimiento en el tiempo y basados en datos
- Del churn al dinero: valor del cliente en el tiempo (*Customer Lifetime Value*, CLV), clientes activos, ingresos y EBITDA en el árbol
- La receta combinada y su gobierno: subindicadores por área, meta compartida contada una vez, crédito espejo en los bonos pero nunca en la contabilidad del valor, y cada cuánto se recalibra

**Laboratorios**

- Repartidor por motivos: ajusta los motivos de baja declarados, cruza con los tickets reales y mira cómo se corrige la parte de cada área y cuánto queda sin dueño (no controlable)
- AHP en vivo: compara las áreas de a pares con la escala de Saaty y mira los pesos que salen, la razón de consistencia y la alarma cuando tus juicios se contradicen
- Tres métodos, los mismos datos: reparte una baja de 0,4 pp de churn entre logística, atención y precio con descomposición, SHAP y Shapley y compara cuánto le da cada método a cada área

**Prácticas**

- Corre `python -m evi churn --curva` con la cartera sintética y lee la tabla de la curva de supervivencia por segmento. Qué observar: en qué meses de antigüedad se concentran las bajas y qué área es dueña de ese momento
- Corre `python -m evi churn --shapley --areas logistica,atencion,precio`. Qué observar: que las contribuciones suman la reducción total y en qué se diferencian de la importancia SHAP del modelo

**La idea clave:** Un indicador compartido se reparte con un método declarado: primero se descompone lo que es identidad, después se estima con datos y se valida con experimentos, y el peso de gestión se acuerda informado por ambos.

### 14. Satisfacción, OTIF, quiebres, calidad, mora y rotación: otros indicadores que se comparten como el churn

Los indicadores que, como el churn, dependen de varias áreas a la vez: su cadena de causas, quién influye en cada eslabón y qué método de reparto conviene a cada uno.

- Cómo reconocer un indicador compartido: resultado de cadena, varios dueños de palancas y riesgo de doble crédito
- Satisfacción y recomendación: NPS (*Net Promoter Score*, índice de recomendación neta) y CSAT, con el análisis de comentarios por tema y la regresión de inductores de satisfacción
- OTIF (*On Time In Full*, a tiempo y completo) y nivel de servicio: pronóstico, compras, producción, almacén y transporte en una cadena; el árbol de causas de cada pedido fallido
- Quiebres de stock y disponibilidad: el error del pronóstico, el plazo del proveedor y la política de inventario repartidos con una descomposición de la varianza
- Costo de no calidad y devoluciones: diseño, proveedor, planta y transporte; el diagrama de Ishikawa, el Pareto y el modelo PAF (prevención, evaluación y falla)
- Mora y días de cobro (DSO, *Days Sales Outstanding*): la venta a quien no debía, la factura con errores y la cobranza tardía
- Rotación de personal: el jefe directo, la compensación, la carga de trabajo y el mercado; encuestas de salida cruzadas con datos
- Margen por cliente y ARPU (*Average Revenue Per User*, ingreso medio por usuario): precio, mezcla, descuentos de ventas y costo de servir
- Tiempo de instalación y de lanzamiento: procesos en serie, el cuello de botella y el reparto por etapa del tiempo total
- Tabla de decisión: para cada tipo de indicador compartido, el método de reparto que conviene y la evidencia que pide

**Laboratorios**

- Árbol de causas de un pedido fallido: marca qué falló en 50 pedidos fuera de OTIF y mira cómo se reparte la culpa entre pronóstico, compras, planta, almacén y transporte
- Tiempos en serie: alarga una etapa de la instalación o del lanzamiento y mira cuánto cambia el tiempo total y cuál es el cuello de botella que manda
- ¿Qué método uso?: elige un indicador compartido, responde cuatro preguntas (¿hay identidad?, ¿hay datos?, ¿se puede experimentar?, ¿hay mejoras conjuntas?) y mira el método recomendado

**Prácticas**

- Corre `python -m evi otif --causas` sobre los pedidos sintéticos de noviembre de 2026. Qué observar: el Pareto de causas y cuántos pedidos fallan por más de una causa a la vez

**La idea clave:** Todo indicador que nace de una cadena se comparte: se reparte por eslabón cuando la cadena es una identidad y con modelos y experimentos cuando no lo es.

## Parte 4 · Plataformas y tecnología

De dónde salen los datos, qué herramientas existen y cómo se construye EVI por dentro, del producto al motor de cálculo.

### 15. De dónde salen los números: plataforma de datos y capa semántica

Los sistemas que alimentan el árbol, cómo se integran y por qué una capa semántica evita que cada tablero calcule su propio EBITDA.

- Las fuentes: ERP, CRM, HRIS, MES, SCM e ITSM, cada sigla con lo que aporta al árbol
- Integrar: ETL, ELT y el almacén o *lakehouse* (a fondo en «Ingeniería de datos»)
- La capa semántica y de métricas: una sola definición por indicador, como en dbt MetricFlow, Cube o LookML
- Linaje, frescura y calidad: de qué tabla sale cada número y cuándo dejó de ser confiable
- Planes de cuentas y mapeo contable: del libro mayor a los nodos del árbol
- Datos sintéticos para prototipar sin exponer la empresa

**Laboratorios**

- El viaje de un número: haz clic en el costo de materiales y sigue su linaje hacia atrás, del árbol a la capa semántica, al almacén y al ERP
- Cuatro tableros, cuatro márgenes: define el margen de varias maneras y mira cómo una capa semántica obliga a elegir una sola

**Prácticas**

- Corre `python -m evi semilla --meses 36 --semilla 42` dos veces y compara los archivos. Qué observar: por qué una semilla fija hace reproducible el dataset

**La idea clave:** Si dos tableros calculan distinto el mismo indicador, el árbol se cae: la definición vive en una capa semántica, no en cada gráfico.

### 16. Alternativas del mercado: hojas de cálculo, BI, EPM y plataformas propias

Las familias de herramientas con que se arma un árbol de valor, qué hace bien cada una, dónde se queda corta y cómo decidir entre comprar y construir.

- La hoja de cálculo: rápida, flexible y frágil
- Inteligencia de negocios (BI): el árbol de descomposición de Power BI, Tableau y Looker
- Planificación y EPM: SAP Analytics Cloud, Anaplan, Oracle EPM, OneStream, Board, Pigment y Workday Adaptive Planning como ejemplos
- Modelado de escenarios y planificación por inductores (*driver-based planning*)
- Plataformas propias: cuándo vale construir un motor y un modelo propios
- Criterios de elección: reconciliación, versiones y escenarios, gobierno, integración, costo y dependencia del proveedor
- Comprar, construir o combinar: la decisión de Alimentos Ejemplo

**Laboratorios**

- Matriz de decisión: pondera los criterios que te importan y mira cómo se reordenan las cinco familias de herramientas
- Árbol de descomposición: navega un gasto de Alimentos Ejemplo eligiendo por qué dimensión partir en cada nivel, como en una herramienta de BI, y compáralo con un árbol con fórmulas

**Prácticas**

- Abre la documentación pública del árbol de descomposición de Power BI y la de los árboles de valor de SAP Analytics Cloud. Qué observar: cuál parte una cifra por dimensiones y cuál la calcula con fórmulas

**La idea clave:** Un árbol que descompone por dimensiones explica; un árbol con fórmulas simula. Elegir la herramienta empieza por saber cuál de los dos necesitas.

### 17. EVI: la especificación de una plataforma de inteligencia de valor

La visión, los usuarios, los nueve módulos y el recorrido principal de Enterprise Value Intelligence, y cómo se lee una especificación de producto.

- El problema que resuelve EVI y los principios: modelo antes que IA, trazabilidad antes que automatización
- Usuarios y recorrido principal: del EBITDA al costo de materiales, a una iniciativa y a la evidencia
- Los nueve módulos: resumen ejecutivo, árbol y grafo, organización, procesos, KPI, escenarios, oportunidades, inteligencia y gobierno
- Cinco perspectivas conectadas: financiera, organizacional, de procesos, de KPI y de mejora
- Los tipos de relación: entrada de fórmula, inductor estimado, miembro de scorecard, restricción y los descriptivos
- Alcance P0, P1 y P2, y lo que el prototipo dice claramente que no hace
- Requisitos funcionales con criterio verificable y la experiencia de usuario: la ficha lateral y «No cuantificado»

**Laboratorios**

- Recorrido por EVI: una maqueta navegable de las nueve pantallas; sigue el recorrido principal y mira qué módulo responde cada pregunta
- ¿Calcula o describe?: elige un tipo de relación y mira si participa en el cálculo, en el score o en ninguno

**Prácticas**

- Corre `python -m cap17.tipos_de_relacion` y cuenta las relaciones del modelo por tipo. Qué observar: cuántas entran al cálculo y cuántas solo describen

**La idea clave:** Una buena especificación dice qué hace el producto, qué no hace todavía y cómo se comprueba cada requisito.

### 18. El modelo de datos de EVI: nodos, fórmulas, relaciones y revisiones

Las entidades de EVI, sus cardinalidades y el contrato JSON que permite exportar, versionar y validar el modelo de la empresa.

- Un nodo canónico por indicador: un solo valor aunque aparezca en muchas vistas
- Las entidades: empresa, revisión, unidad organizativa, proceso, nodo de métrica, fórmula, relación, grupo y miembro de score
- Escenarios, instantáneas de cálculo, oportunidades, iniciativas, beneficios y evidencia
- Revisiones inmutables y `schemaVersion`: cambiar la estructura crea una revisión, no un escenario
- El contrato JSON y su validación con uniones discriminadas (Zod en TypeScript, Pydantic en Python)
- Importar en *staging*: validar todo antes de tocar el estado
- Del almacenamiento local a PostgreSQL y, solo si hace falta, a una base de grafos

**Laboratorios**

- Validador de contratos: edita el JSON de un fragmento del modelo y mira los errores tipados (`MISSING_REFERENCE`, `DUPLICATE_ID`, `SCHEMA_INVALID`) en vivo
- Diagrama de entidades: haz clic en una entidad y mira sus campos, sus relaciones y su cardinalidad

**Prácticas**

- Corre `python -m evi validar modelos/alimentos-ejemplo.json` y luego sobre `modelos/roto.json`. Qué observar: cuántos errores encuentra y si alguno impide cargar el modelo

**La idea clave:** El modelo de la empresa es un dato versionado y validado, no un archivo que se edita a mano: cada cambio deja una revisión.

### 19. El motor de cálculo: un lenguaje de fórmulas seguro, el DAG y el decimal

Cómo calcula EVI sin ejecutar código ajeno: fórmulas como árbol sintáctico, orden topológico, unidades, precisión decimal y una instantánea reproducible.

- Por qué nunca `eval`: la fórmula como AST (*Abstract Syntax Tree*, árbol de sintaxis abstracta) con operadores permitidos
- Unidades y dimensiones: no sumar dólares con kilos ni una tasa mensual con un importe anual
- El DAG (*Directed Acyclic Graph*, grafo dirigido acíclico) y el orden topológico de Kahn; detectar un ciclo
- Ajustes absolutos, relativos y en puntos porcentuales; un ajuste por entrada
- Dinero en decimal, no en coma flotante, y dividir por cero sin inventar ceros
- Restricciones duras y blandas, y las que se marcan como desconocidas
- La instantánea de cálculo: valores, errores, avisos y un hash de las entradas

**Laboratorios**

- Evaluador de fórmulas: construye una fórmula con bloques y mira su AST, su unidad y su valor, y el error cuando mezclas unidades o divides por cero
- Orden topológico: mira cómo el algoritmo de Kahn ordena los nodos del modelo paso a paso y qué pasa cuando agregas una arista que cierra un ciclo
- El primer hito: baja el costo de materiales de 13,50 a 12,15 dólares y mira el COGS caer a 57,3 millones, el EBITDA subir a 22,7 y el camino exacto de propagación

**Prácticas**

- Corre `python -m evi escenario --set KPI.PROCUREMENT.MATERIAL_UNIT_COST=12.15` y luego `python -m evi escenario` sin ajustes. Qué observar: que la base queda intacta y que el hash cambia solo cuando cambian las entradas
- Corre `python -m pytest` en evi-ejemplo. Qué observar: los ocho casos dorados T-FIN de la especificación y cuál fallaría con números en coma flotante

**La idea clave:** Un motor de valor es una función pura: mismo modelo, mismas entradas y misma versión dan los mismos números, al centavo.

### 20. Arquitectura, pruebas y la primera entrega de EVI

La aplicación por capas, la pila tecnológica elegida, los casos dorados, los requisitos no funcionales y el orden en que se construye.

- Capas y dirección de dependencias: dominio, motor, aplicación, almacenamiento e interfaz
- La pila: React, TypeScript estricto, Vite, React Flow para el grafo, ECharts para los gráficos, Zustand y Zod (a fondo en «TypeScript» y «Frontend»)
- Los contratos de aplicación como futuros *endpoints*
- Pruebas: unitarias, de integración, de extremo a extremo y los casos dorados T-FIN-01 a T-FIN-08
- Requisitos no funcionales: rendimiento, reproducibilidad, accesibilidad WCAG 2.2, privacidad y seguridad
- La primera entrega vertical (*vertical slice*): demostrar el modelo antes de cargar 200 indicadores
- El backlog por dependencias, la definición de listo y la definición de terminado

**Laboratorios**

- Capas que no se cruzan: arrastra una dependencia entre capas y mira cuáles rompen la arquitectura
- Backlog por dependencias: marca épicas como terminadas y mira cuáles se desbloquean, hasta llegar al primer hito

**Prácticas**

- Corre `python -m pytest -q --durations=5` en evi-ejemplo. Qué observar: cuánto tarda evaluar el modelo completo y cómo se compara con el objetivo de 100 ms de la especificación

**La idea clave:** Se construye primero lo que demuestra que el modelo es correcto; las pantallas vienen después y nunca calculan por su cuenta.

## Parte 5 · Del modelo a la acción

Convertir el árbol en decisiones: oportunidades e iniciativas medidas, agentes que ayudan sin inventar y el camino al gemelo digital.

### 21. Oportunidades, iniciativas y beneficios sin contarlos dos veces

Cómo una brecha se vuelve oportunidad, la oportunidad iniciativa y la iniciativa un beneficio con evidencia, sin que dos áreas reclamen el mismo ahorro.

- De la brecha a la oportunidad: una brecha sola no demuestra impacto
- Beneficio bruto, costo de implementación y EBITDA incremental neto
- OPEX, CAPEX y caja: lo que se resta del EBITDA y lo que no
- Recurrente, primer año y una sola vez: el caso de la rotación de 20 % a 15 %
- Los ciclos de vida: oportunidad, iniciativa y beneficio, con sus estados
- La clave económica: cuenta, alcance, periodo y causa contra el doble conteo
- Evidencia: observado no es lo mismo que atribuido

**Laboratorios**

- Radar de oportunidades: ajusta mejora factible, costo y confianza y mira el ranking por EBITDA neto y la cola de lo no cuantificado
- Dos áreas, un ahorro: compras y producción reclaman el mismo ahorro de material; mira cómo la clave económica detecta el solapamiento y pide una regla de reparto

**Prácticas**

- Corre `python -m evi beneficios --validar` sobre el registro de iniciativas de ejemplo. Qué observar: qué beneficios se solapan y por qué el total validado es menor que la suma

**La idea clave:** Un beneficio se cuenta una vez, en una cuenta, un periodo y un alcance, y solo se da por realizado con evidencia.

### 22. Agentes de IA sobre el árbol: monitorear, explicar y proponer

Qué pueden hacer los agentes de IA con un árbol de valor, por qué el cálculo lo hace siempre el motor y cómo se evita que un agente se atribuya ahorros.

- El árbol como mapa para los agentes: qué optimizar y cómo saber si funcionó
- Los agentes: monitoreo de KPI, causa raíz, impacto financiero, pronóstico, optimización, calidad de datos, evaluación y gobierno
- El diagnóstico por reglas de EVI: brecha, rutas afectadas, supuestos y evidencia, sin un modelo de lenguaje
- El motor calcula, el agente propone: nada de aritmética libre de un modelo de lenguaje
- El contrato `ImprovementRequest` y el puente hacia una fábrica de software (a fondo en «Fábricas de software»)
- Permisos, aprobación humana y la regla de oro: ningún agente cambia fórmulas ni pesos para mejorar su propia evaluación (la plataforma, en «Plataforma agéntica empresarial»)

**Laboratorios**

- Diagnóstico por reglas: elige un indicador fuera de objetivo y mira la brecha, las rutas afectadas, los escenarios válidos y los supuestos que el diagnóstico muestra
- El agente tramposo: un agente de optimización intenta subir su puntaje cambiando un peso; mira qué control lo detiene y qué queda en la auditoría

**Prácticas**

- Corre `python -m evi diagnostico` sobre el modelo con datos de noviembre de 2026. Qué observar: que cada afirmación trae su regla y su supuesto, y qué indicadores quedan sin cuantificar

**La idea clave:** Los agentes leen el árbol y proponen; el motor determinista calcula y una persona aprueba.

### 23. Hacia el gemelo digital del desempeño: implantar, gobernar y crecer

Los cinco árboles conectados, el mismo método en otras industrias y la hoja de ruta para llevar el árbol de valor de prototipo a sistema de gestión.

- El grafo de valor de la empresa: árbol financiero, organizacional, de procesos, de KPI y de automatización
- El mismo método en otra industria: un operador de telecomunicaciones (suscriptores, ARPU y churn) y un banco (cartera, margen y riesgo)
- Implantar en una empresa real: plan de cuentas, dueños, fuentes, permisos y reglas de atribución
- Gobierno del modelo: quién aprueba fórmulas, pesos y restricciones, y cada cuánto se recalibra
- Riesgo y cumplimiento como restricciones, no como descuentos del score
- Del prototipo a producción: identidad, permisos, auditoría inmutable y backend
- El gemelo digital del desempeño (*Enterprise Performance Digital Twin*): qué falta para que lo sea de verdad

**Laboratorios**

- Cinco árboles, un grafo: activa cada perspectiva y navega del EBITDA a una actividad de un empleado o de un agente, y de vuelta
- El árbol de un operador: arma el árbol de ingresos de un operador de fibra con suscriptores, ARPU y churn y mira qué inductor pesa más

**Prácticas**

- Corre `python -m evi exportar --revision rev-demo-001` y abre el paquete JSON. Qué observar: qué incluye la evidencia de un escenario (versión, periodo, entradas, fórmulas y resultados)

**La idea clave:** Un gemelo digital no se instala: se calibra con la empresa real, se gobierna como un sistema contable y crece rama por rama.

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

---

# Descomponer un resultado: identidades, MECE y el grafo que hay debajo

*Valeria Saavedra tiene el tronco; ahora hay que partir cada rama en sus inductores sin que dos ramas cuenten lo mismo ni quede un hueco. Este capítulo enseña a descomponer ingresos con fórmulas exactas, a distinguir una identidad, una fórmula de negocio y una hipótesis, a no forzar seis niveles y a ver que, debajo del árbol, la empresa real es un grafo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html.

Valeria ya sabe de qué está hecho el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización) de Alimentos Ejemplo. Ahora le pide a cada área que cuelgue sus indicadores del árbol, y a la primera reunión llegan tres propuestas para partir los ingresos: una por producto, otra por canal y otra por «clientes nuevos y antiguos». Las tres suenan razonables, pero si se ponen en la misma lista suman 300 millones en una empresa que vende 100. Este capítulo enseña a partir un resultado sin esa trampa, a decir qué clase de relación hay entre dos cifras y a aceptar que la empresa, mirada de cerca, no es un árbol puro.

## La receta y sus ingredientes: ingresos = unidades × precio neto, y unidades = clientes × frecuencia × unidades por pedido

Una receta de cocina descompone un plato en ingredientes y cantidades, y si multiplicas la receta por dos obtienes el doble de plato. Descomponer un resultado funciona igual: se parte en **factores** que, al combinarse, **reproducen exactamente** la cifra de arriba. En Alimentos Ejemplo, los ingresos de US$100,0 millones son:

$$
\text{ingresos} = \text{unidades vendidas} \times \text{precio neto} = 2.000.000 \times 50 = 100.000.000
$$

y las unidades, a su vez:

$$
\text{unidades} = \text{clientes activos} \times \text{frecuencia} \times \text{unidades por pedido} = 200.000 \times 5 \times 2 = 2.000.000
$$

Se lee así: 200.000 clientes compran 5 veces al año y cada vez se llevan 2 unidades; cada unidad se cobra a 50 dólares. Cada factor tiene un **dueño distinto**: los clientes activos son de Ventas y Marketing, la frecuencia depende de Ventas y del servicio, las unidades por pedido de Ventas y de los incentivos, el precio de Pricing. Por eso se parte así y no en «volumen» a secas: para que cada área vea su palanca.

Dos reglas de oficio. Primera: **las unidades tienen que cuadrar**. Clientes por (pedidos por cliente) por (unidades por pedido) da unidades porque «cliente» y «por cliente» se cancelan, igual que «pedido» y «por pedido». Si una descomposición no cuadra en unidades, está mal armada (el motor de `evi-ejemplo` lo comprueba: sumar dólares con unidades da el error `UNIT_MISMATCH`). Segunda: **se parte con operaciones que se pueden auditar**. Un total que es suma de partidas se parte en sumas (el **COGS**, *Cost of Goods Sold*, costo de ventas, es materiales + producción + logística). Un total que es un producto de factores se parte en productos. Mezclar «más o menos» no sirve.

*Diagrama: **La receta de los ingresos.** Un árbol de tres niveles con sus cifras. Arriba, ingresos de US$100,0 M. Debajo, unidades vendidas (2.000.000) y precio neto (50 USD por unidad), unidas por un signo ×. Debajo de las unidades, tres factores unidos por signos ×: clientes activos (200.000), frecuencia de compra (5 pedidos por cliente al año) y unidades por pedido (2). Al lado de cada factor, el área que lo mueve: Ventas, Ventas y Marketing, Ventas y Pricing. Una nota al pie recuerda que 200.000 × 5 × 2 = 2.000.000 y que 2.000.000 × 50 = 100.000.000.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-1))

## MECE (*Mutually Exclusive, Collectively Exhaustive*): ramas que no se pisan y no dejan huecos

Cuando un resultado se parte en **sumandos** (partes que se suman) hay una condición que se conoce como **MECE** (*Mutually Exclusive, Collectively Exhaustive*, mutuamente excluyentes y colectivamente exhaustivas): las ramas no se pisan (cada dólar está en una sola) y no dejan huecos (entre todas suman el total). El nombre se asocia con Barbara Minto, de McKinsey, y su «principio de la pirámide». Las dos mitades son independientes, y cada una falla de una manera:

- **Se pisan** (no son excluyentes): una rama contiene dólares que también están en otra. Partir los ingresos por **producto** (galletas, pastas, salsas, bebidas en polvo) y por **canal** (tiendas de barrio, minimercados, cadenas, tienda en línea) *a la vez, en el mismo nivel*, cuenta cada venta dos veces. Cada una de esas particiones es correcta por separado.
- **Dejan huecos** (no son exhaustivas): faltan dólares. Si solo cuentas tres de los cuatro productos, la suma queda corta, y el hueco aparece justo en la reconciliación del capítulo anterior.

La regla práctica: **cada nivel se parte con un solo criterio** (una «lente»). Si quieres ver producto y canal, haces dos ramas del árbol (o una tabla cruzada), no una lista mezclada. Atención con los **cajones de sastre**: una rama «Otros» que se calcula como «lo que falta» siempre cuadra, y por eso esconde el hueco en lugar de mostrarlo. Es útil solo si lo que cae allí es pequeño y se revisa.

*Diagrama: **MECE: bien partido, pisado y con hueco.** Tres barras que representan los ingresos de US$100 M. La primera, bien partida por producto: galletas 36, pastas 28, salsas 22 y bebidas en polvo 14 suman exactamente 100 (ilustrativo). La segunda mezcla producto y canal en el mismo nivel: dos de sus tramos cubren los mismos dólares y la suma llega a 200, con la zona pisada marcada. La tercera deja fuera un producto: suma 86 y queda un hueco de 14 señalado con borde discontinuo. Debajo de cada una, el veredicto: «MECE», «se pisan» y «falta».* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-2))

La condición MECE vale para las **sumas**. Las descomposiciones en **producto** de factores (las de la sección anterior) cumplen otra: que los factores sean independientes en su definición (que «unidades por pedido» no incluya ya la frecuencia) y que la multiplicación reproduzca el total. Y nada de esto garantiza que el árbol sea útil: una partición MECE por el color del empaque es perfecta y no sirve de nada. La partición buena es la que **sigue una palanca de gestión**.

> **Laboratorio interactivo: Constructor de árboles**
>
> Parte los ingresos de Alimentos Ejemplo (US$100 millones) en ramas: elige entre las ramas de dos criterios, producto y canal, y de otros dos que se pisan, como «clientes nuevos» o «ventas de noviembre». El laboratorio suma tus ramas, te avisa cuánto se pisan y cuánto falta, y te deja probar el cajón de sastre «Otros». Las cifras por producto y por canal son ilustrativas (inventadas para el laboratorio), no del modelo de referencia.
>
> Las cifras por producto y por canal (US$ millones) son **ilustrativas**, inventadas para el laboratorio, de una empresa de datos sintéticos; solo los 100 millones de ingresos son los del modelo de referencia. «Clientes nuevos» y «Ventas de noviembre» son lentes distintas (antigüedad y tiempo): cada una cubre una parte de los mismos dólares que ya están en producto y en canal.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-lab-1

## Identidad contable, fórmula de negocio y relación estimada: tres tipos de arista que no valen lo mismo

En un árbol de valor, cada línea (**arista**, *edge*) entre dos cifras afirma algo. No todas afirman lo mismo, y confundirlas es la principal fuente de errores:

1. **Identidad contable** (*accounting identity*): una igualdad que es cierta por definición, porque las partidas **son** el total. El COGS es materiales + producción + logística directa; el EBITDA es ingresos − COGS − OPEX (**OPEX**, *Operating Expenses*, gastos operativos). No se discuten, se reconcilian. En el modelo se llaman `ACCOUNT_COMPONENT`.
2. **Fórmula de negocio** (*business formula*): una relación exacta, pero que describe **cómo funciona el negocio**, no una definición de cuentas: los materiales son unidades × costo de material; la producción es unidades × costo variable + fijo. Es exacta dentro del modelo, aunque depende de una decisión («el costo de material por unidad es el mismo para cualquier volumen»). En el modelo, `FORMULA_INPUT`.
3. **Relación estimada** (*estimated driver*): una hipótesis sobre cómo se mueven dos cifras, sin fórmula exacta: «más **OTIF** (*On Time In Full*, entregas completas y a tiempo), menos **churn** (*customer churn*, pérdida de clientes)», «más calidad, menos devoluciones». Hace falta una función, unos supuestos y evidencia. Mientras no se valida, **no entra al cálculo**: se dibuja discontinua y se rotula como hipótesis. En el modelo, `ESTIMATED_DRIVER`.

Hay además vínculos **descriptivos** que no calculan nada: que dos indicadores se mueven juntos (`CORRELATED_WITH`, una correlación, no una causa), que uno apoya al otro (`SUPPORTS`), quién es el dueño de cada uno (`OWNED_BY`) o que hay un control que no se puede violar (`CONSTRAINS`, como la disponibilidad mínima de servicios críticos, `KPI.IT.SERVICE_AVAILABILITY`). El modelo de Alimentos Ejemplo tiene 72 relaciones: 47 de fórmula, 12 de componente de cuenta, 8 de dueño, 2 estimadas (hipótesis) y 3 descriptivas o de control.

*Diagrama: **Tres tipos de arista.** Tres filas, cada una con su trazo y un ejemplo de Alimentos Ejemplo. Línea continua, identidad contable: materiales + producción + logística = COGS (US$60 M); «se reconcilia, no se discute». Línea continua más fina, fórmula de negocio: unidades × costo de material = materiales; «se calcula, se audita». Línea discontinua, relación estimada: OTIF → churn, «hipótesis: no calcula hasta que alguien la valide». Una cuarta fila, línea punteada: descriptiva (el precio y el churn se mueven juntos, correlación observada). A la derecha, una columna dice si entra al cálculo del EBITDA: sí, sí, no, no.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-3))

¿Por qué importa? Porque la pregunta «¿cuánto vale esto?» tiene un valor de verdad distinto según la arista. Si el camino de un indicador al EBITDA es todo fórmulas, el número es exacto (dentro del modelo). Si pasa por una hipótesis, el número es una **estimación con supuestos**, y hay que decirlo. Por eso el diagnóstico del motor marca algunos indicadores como «No cuantificado»: no tienen una ruta de fórmula al EBITDA.

## No forzar seis niveles: la profundidad la decide la ruta, no la plantilla

En el capítulo [1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) vimos los niveles L0 a L5. La tentación es llenarlos todos para cada rama, y la plantilla gana sobre la realidad: se inventa un «indicador de proceso» que no calcula nada solo para que haya L4. Es un error, porque cada nivel que se agrega tiene que cumplir la regla de la sección anterior: una arista **real**.

En Alimentos Ejemplo, las rutas tienen alturas distintas:

- **Precio neto**: EBITDA (L0) → ingresos (L1) → precio neto (L2). Tres niveles, y está bien.
- **Costo de material**: EBITDA → COGS (L1) → materiales (L2) → costo de material por unidad (L3). Cuatro.
- **Rotación de personal**: EBITDA → OPEX (L1) → personal administrativo (L2) → gasto de reemplazo (L3) → rotación (L4). Cinco.

Ninguna ruta del modelo llega a L5: no hay todavía una fórmula que una una variable de ejecución con el resto, y la especificación de referencia prefiere dejar el nivel vacío antes que inventar una relación matemática artificial. L5 aparecerá cuando una plataforma conecte las órdenes y los registros de operación (capítulos 15 en adelante). Un árbol honesto es **irregular**: unas ramas son cortas y otras largas, y eso informa.

*Diagrama: **La profundidad la decide la ruta.** Cuatro columnas, una por indicador, cada una con la altura de su camino al EBITDA: precio neto, tres niveles (L0, L1, L2); costo de material, cuatro (hasta L3); rotación de personal, cinco (hasta L4); comercial, tres (OPEX, comercial). Al lado, una columna punteada «L5: vacío» con la nota «no se rellena con relaciones inventadas». Cada peldaño lleva el nombre del nodo y su cifra.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-4))

## Un KPI con dos padres: el inventario que afecta a ventas y a costos

Un **KPI** (*Key Performance Indicator*, indicador clave de desempeño) puede colgar de dos ramas, y un árbol puro tiene una regla: cada nodo tiene **un solo padre**. La empresa real no la cumple. El **volumen vendido** alimenta a los ingresos, pero también al costo de materiales, al de producción y al de logística: sin él no se calcula ninguno. El proyecto lo muestra: corre `python cap03/padres.py` y verás que el volumen tiene cinco consumidores directos. Lo mismo el precio neto (ingresos y contribución unitaria) o el costo de material por unidad (materiales, COGS variable y contribución).

Un caso más delicado es el **inventario**. Si es muy bajo, se pierden ventas por falta de producto (efecto en ingresos); si es muy alto, se pagan almacenaje, mermas y productos vencidos (efecto en costos). Un solo indicador afecta a dos ramas, por caminos que probablemente son hipótesis y no fórmulas. Hay dos maneras equivocadas de dibujarlo: **duplicarlo** (un «inventario de ventas» y un «inventario de costos» con valores que pueden diferir) o **repartirlo a ojo**. La buena práctica es la de la especificación de referencia: un KPI tiene **un solo ID y un solo valor**, aunque aparezca en varias vistas; sus efectos en cada rama se escriben como aristas distintas, cada una con su tipo, y **cada beneficio se cuenta una sola vez** (el capítulo [21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html) vuelve sobre esto con iniciativas).

*Diagrama: **Árbol contra grafo.** A la izquierda, un árbol que duplica el volumen vendido: cuatro copias, una bajo cada rama que lo usa (ingresos, materiales, producción, logística), con una nota «¿cuál es el verdadero?». A la derecha, el mismo volumen como un solo nodo con cuatro flechas de fórmula hacia arriba, y debajo el inventario como un nodo con dos flechas estimadas (discontinuas), una hacia ingresos (ventas perdidas) y otra hacia costos (almacenaje y mermas). Una leyenda aclara que las flechas continuas calculan y las discontinuas son hipótesis.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-5))

## El árbol como vista, el grafo dirigido como modelo

Un **grafo** (*graph*) es un conjunto de **nodos** (cifras) unidos por **aristas** (relaciones). Es **dirigido** (*directed*) si cada arista tiene sentido: «el precio alimenta a los ingresos», no al revés. El grafo de **cálculo** de una empresa tiene que ser además **acíclico**: no puede haber un camino que vuelva a su punto de partida, porque entonces una cifra dependería de sí misma y no habría orden posible de cálculo. Un grafo dirigido sin ciclos se llama **DAG** (*Directed Acyclic Graph*, grafo dirigido acíclico). Cómo lo ordena el motor, paso a paso, es el tema del capítulo [19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html).

La idea importante: **el árbol es una vista del grafo**, no el almacenamiento. El árbol es lo que se le enseña a un director, que quiere seguir un camino de arriba abajo; el grafo es lo que el motor guarda y calcula, con cada nodo una sola vez. Un mismo grafo admite varias vistas en árbol (por área, por proceso, por cuenta), y todas muestran los mismos números porque salen del mismo nodo.

Solo el grafo de **cálculo** tiene que ser acíclico. El grafo **descriptivo** puede tener ciclos, y el modelo de referencia tiene uno a propósito: «más OTIF, menos churn» (estimada) y «el churn apoya al OTIF» (descriptiva). Como esas aristas no calculan, el ciclo es inocuo. Un ciclo **de fórmulas** sí es un error, y el validador lo atrapa con su ruta: en el modelo `roto.json`, `X.A → X.B → X.A`. El segundo laboratorio te deja ver cómo el árbol limpio se convierte en grafo.

> **Laboratorio interactivo: Árbol o grafo**
>
> Activa, uno por uno, los vínculos transversales (calidad, inventario, rotación) sobre el árbol de Alimentos Ejemplo y mira cómo cambian el número de aristas, los nodos con más de un padre y los caminos que llegan al EBITDA desde el indicador que elijas. Los vínculos son hipótesis de ejemplo: ninguno cambia el cálculo.
>
> Línea continua: fórmula del modelo de referencia (calcula). Línea discontinua naranja: vínculo transversal de ejemplo, **hipótesis que no calcula**. Un borde verde marca un nodo con más de un padre. «Caminos» cuenta rutas distintas del indicador al EBITDA, de cualquier tipo; «caminos de fórmula» solo las que usan aristas continuas. Datos sintéticos de una empresa inventada. Pista: el árbol de partida está simplificado; en el modelo real ya hay nodos con varios padres.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-lab-2

## Descuentos y disponibilidad: cómo se cuenta dos veces un mismo efecto sin darse cuenta

La trampa más silenciosa de una descomposición es el **doble conteo** (*double counting*): que un mismo efecto entre dos veces al resultado por dos caminos. Dos casos de Alimentos Ejemplo, ambos con cifras de ejemplo.

**Los descuentos.** El **precio neto** (50 USD) ya es el precio de lista menos los descuentos. Suponte que la lista es de 55 y el descuento promedio es de 5 (cifras inventadas). Si el árbol dice «ingresos = unidades × precio neto» y además resta una rama aparte de «descuentos comerciales» de 10 millones (2.000.000 × 5), restó los descuentos **dos veces**: 100 − 10 = 90 millones, y el EBITDA parece de 10 en vez de 20. La corrección es una sola: o precio neto (que ya los incluye), o precio de lista menos descuentos, nunca ambos.

**La disponibilidad.** Las 2.000.000 de unidades son ventas **realizadas**: ya reflejan los pedidos que se perdieron por falta de producto. Si alguien construye «ingresos = demanda × tasa de cumplimiento (*fill rate*) × precio» y usa esas 2.000.000 como demanda, aplica la falta de producto de nuevo. Para modelar de verdad el efecto de la disponibilidad hay que cambiar la fórmula, no sumarle un factor: partir de la **demanda potencial** y multiplicar por la disponibilidad, o sumar por producto y canal, y publicar el modelo como una versión nueva. Mientras no se haga, el modelo de referencia trata el descuento y el OTIF como **indicadores de diagnóstico**: se miran, no multiplican.

*Diagrama: **El mismo descuento, contado una y dos veces.** Dos columnas. A la izquierda, «Correcto»: precio de lista 55, descuento promedio 5, precio neto 50; ingresos = 2.000.000 × 50 = US$100 M; EBITDA = 100 − 60 − 20 = US$20 M. A la derecha, «Doble conteo»: el mismo precio neto 50 y además una rama de descuentos de −10 M; ingresos = 100 − 10 = US$90 M; EBITDA = 90 − 60 − 20 = US$10 M, marcado en rojo. Una flecha entre las dos señala el descuento repetido. Todas las cifras de lista y de descuento son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html#03-diagrama-6))

Para cazar estos errores sirve una regla: **un efecto, un camino**. El capítulo [21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html) la desarrolla.

### Práctica (en la terminal): Valida un modelo con errores, mira los tipos de relación y los nodos con varios padres

Corre estos comandos desde la carpeta `evi-ejemplo` (instalación en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html); en macOS y Linux escribe `python3`). Los dos primeros validan el modelo correcto y el que trae errores a propósito; el tercero busca el ciclo; el cuarto es un programa corto, `cap03/padres.py`, que cuenta las relaciones por tipo y lista los nodos con más de un padre; el quinto valida el catálogo de KPI.

```
python -m evi validar modelos/alimentos-ejemplo.json
python -m evi validar modelos/roto.json
python -m evi orden --modelo modelos/roto.json
python cap03/padres.py
python -m evi catalogo --validar
```

1. En `validar modelos/roto.json`, anota los cinco códigos de error y en qué nodo ocurre cada uno.
2. En `orden`, mira la ruta del ciclo.
3. En `padres.py`, cuenta cuántos padres tiene el volumen vendido y cuántas relaciones no calculan.
4. En `catalogo --validar`, mira cuál de los 5 KPI propuestos se rechaza por «ID duplicado» y por qué eso es el equivalente del problema de duplicar un KPI.

**Qué observar:** el modelo correcto sale «válido (0 errores)»; el roto muestra **los cinco errores juntos**, no el primero: `DUPLICATE_ID` (`X.COSTO`), `MISSING_REFERENCE` (`F.MARGEN`), `UNIT_MISMATCH` (`F.MEZCLA`, dólares con unidades), `CYCLE` (`X.A → X.B → X.A`) y `WEIGHT_SUM` (pesos que suman 9500 puntos básicos, no 10000). El ciclo impide ordenar el cálculo. `padres.py` cuenta 47 relaciones de fórmula, 12 de componente de cuenta y 13 que no calculan (8 de dueño, 2 estimadas, 1 de correlación, 1 de apoyo y 1 de control), y muestra que el volumen vendido alimenta a ingresos, materiales, producción, logística y COGS variable: es un grafo, no un árbol. Y `KPI.SALES.VOLUME` aparece rechazado en el catálogo por ID duplicado: un KPI, un ID, un valor.

Valeria recoge las tres propuestas del principio: la de producto y la de canal son buenas, pero en ramas distintas del árbol; la de «clientes nuevos y antiguos» es una lente más, no un nivel. Y deja un letrero en la sala: cada línea del árbol dice si es una identidad, una fórmula o una hipótesis. Con el árbol bien armado, el capítulo [4](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html) cuenta de dónde viene la idea y qué marcos la rodean.

La idea clave: **Una descomposición útil se puede auditar: cada arista dice si es una identidad, una fórmula de negocio o una hipótesis.**

### Pruébate

- **Alguien parte los ingresos por producto y por canal en el mismo nivel y la suma da 200 millones. ¿Qué falla y cómo se arregla?**
  Respuesta: Las ramas se pisan: cada venta está en un producto y en un canal. Se arregla con un solo criterio por nivel (o dos ramas separadas, o una tabla cruzada).
- **¿Por qué un «Otros» calculado como «lo que falta» es peligroso?**
  Respuesta: Porque siempre cuadra: esconde el hueco en lugar de mostrarlo. Solo es aceptable si lo que cae ahí es pequeño y se revisa.
- **¿En qué se diferencia una identidad contable de una fórmula de negocio?**
  Respuesta: La identidad es cierta por definición (COGS = suma de sus partidas). La fórmula describe cómo funciona el negocio (materiales = unidades × costo) y depende de un supuesto de modelado. Las dos calculan.
- **«Más OTIF, menos churn»: ¿entra al cálculo del EBITDA?**
  Respuesta: No. Es una relación estimada, una hipótesis; no calcula hasta que alguien la valide con una función, supuestos y evidencia. Se dibuja discontinua.
- **¿Por qué el modelo no tiene ningún nodo en L5?**
  Respuesta: Porque ninguna ruta tiene todavía una fórmula que llegue hasta una variable de ejecución, y no se inventan relaciones matemáticas para llenar los seis niveles.
- **El volumen vendido alimenta a cinco nodos. ¿Es un error del árbol?**
  Respuesta: No: es la señal de que la empresa es un grafo. Se guarda una sola vez (un ID, un valor) y el árbol es una vista que lo muestra donde haga falta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **ordenación topológica** (*topological sorting*) de un grafo dirigido acíclico?
   Pista: busca «topological sort DAG».
2. ¿Qué es la **independencia** entre factores de una multiplicación y por qué «unidades por pedido» no debe incluir ya la frecuencia?
   Pista: busca «driver tree independent drivers».
3. ¿Qué es el **principio de la pirámide** de Barbara Minto?
   Pista: busca «Minto pyramid principle».
4. ¿Qué es la **tasa de cumplimiento** (*fill rate*) y en qué se diferencia del OTIF?
   Pista: busca «fill rate vs OTIF».
5. ¿Qué es una **dimensión** en un cubo de datos y cómo se parece a una «lente» de partición?
   Pista: busca «dimensiones medidas cubo OLAP».

### Para saber más

- [Principio MECE (inglés)](https://en.wikipedia.org/wiki/MECE_principle) · lectura
- [Grafo dirigido acíclico (inglés)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) · lectura
- [Árbol en teoría de grafos (inglés)](https://en.wikipedia.org/wiki/Tree_%28graph_theory%29) · lectura
- [Doble conteo (inglés)](https://en.wikipedia.org/wiki/Double_counting_%28fallacy%29) · lectura
- [SAP Analytics Cloud: Value Driver Trees for Planning (inglés)](https://help.sap.com/docs/SAP_ANALYTICS_CLOUD/00f68c2e08b941f081002fd3691d86a7/f6189755175940f3a4e007c3d6b83ee5.html) · referencia

---

# De DuPont a la gestión basada en valor: la historia y las fuentes del árbol

*Sebastián Prieto, el gerente de compras de Alimentos Ejemplo, le pregunta a Valeria Saavedra si el árbol de valor no será otra moda de consultoría. Valeria responde con un siglo de historia: una fórmula de la química DuPont, un libro de 1986, el valor económico agregado, los árboles de la consultoría y las herramientas de planificación. Este capítulo recorre cada fuente con las fechas que se pueden comprobar, aprende a leer cada tipo de fuente con ojo crítico y termina en lo que ninguna resuelve.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html.

Después de tres capítulos, **Sebastián Prieto** levanta la mano en la reunión: «Valeria, ¿esto del árbol de valor no es otra moda? El año pasado fue el cuadro de mando, antes fueron los OKR (*Objectives and Key Results*, objetivos y resultados clave)». **Valeria Saavedra** sonríe: la pregunta es buena y tiene respuesta. El árbol de **Alimentos Ejemplo** descompone el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización) en ingresos, costo de ventas (**COGS**, *Cost of Goods Sold*) y gastos operativos (**OPEX**, *Operating Expenses*), y cada uno en sus inductores. Esa forma de pensar tiene más de cien años, y los límites del método (qué peso darle a cada rama, cuándo una relación es causa, cómo no contar dos veces) están documentados desde hace décadas. Este capítulo recorre las fuentes en orden cronológico, dice qué pregunta respondió cada una y qué se debe verificar antes de citarla.

> **Imagínalo así.** Piensa en la receta de una salsa de familia. Parece una sola receta, pero tiene capas: la de la abuela (sofrito, sal, tiempo), la que le agregó la madre (una hierba nueva) y la que escribió el nieto con medidas exactas para que salga igual en una fábrica. Nadie inventó la salsa de un día para otro, y para saber qué hace cada ingrediente tienes que conocer **quién lo agregó y para qué problema**. El árbol de valor es igual: una receta con capas, y cada capa resuelve una pregunta que la anterior dejó abierta.

*Diagrama: **Un siglo de fuentes en cuatro carriles.** Una línea de tiempo de 1914 a 2004 con cuatro carriles: finanzas (la fórmula de DuPont, el valor económico agregado o EVA, y Rappaport), estrategia (los OKR, el cuadro de mando integral y los mapas estratégicos), procesos y costos (la cadena de valor de Porter, el costeo basado en actividades o ABC, *Activity-Based Costing*, y el costeo por tiempo o TDABC, *Time-Driven Activity-Based Costing*) y medición (la ley de Goodhart y la frase de Strathern). Cada punto lleva su año; el cuadro del final dice lo que ninguna fuente resuelve: los pesos, la causalidad y el doble conteo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html#04-diagrama-1))

## 1914 y 1919: la fórmula de DuPont y el primer árbol del retorno sobre la inversión

Un tendero de barrio puede ganar mucho por cada venta (vende caro y de poco movimiento) o ganar poco por venta pero vender mil veces al día (el puesto de pan). Los dos pueden rendir lo mismo sobre el dinero que pusieron en el negocio. La **rentabilidad** (*profitability*) tiene dos palancas que se **multiplican**: cuánto queda de cada dólar vendido y cuántas veces al año se vende el mismo capital.

Esa es la idea de la **fórmula de DuPont** (*DuPont formula*), llamada así por la empresa química estadounidense donde nació. El archivo histórico de Hagley, la biblioteca que guarda los papeles de la compañía, cuenta que **Donaldson Brown**, entonces subtesorero (*Assistant Treasurer*), ideó hacia **1914** una medida que combinaba las ganancias, el capital de trabajo y la inversión en plantas y propiedades en una sola cifra: el **retorno sobre la inversión** (*return on investment*, ROI). En **1919**, según el mismo archivo, la empresa abrió su «sala de gráficos» (*Chart Room*), donde la dirección veía por cada negocio las ventas, los gastos, las ganancias, los activos y el ROI con diez años de historia; se usó durante más de cincuenta años y, en 1950, DuPont la mostró por primera vez fuera de la empresa en una conferencia de la American Management Association. (Son dos fechas distintas, 1914 para la medida y 1919 para la sala: un buen ejemplo de por qué conviene abrir el archivo y no repetir lo que dice un resumen.)

Veámoslo con **Alimentos Ejemplo**. El curso no modela balance ni impuestos, así que esta sección usa tres supuestos solo de este capítulo: una utilidad neta de US$8,0 millones sobre los US$100,0 millones de ingresos, activos de US$80,0 millones y patrimonio de US$50,0 millones. El EBITDA de US$20,0 millones **no** es utilidad neta, y por eso no se enchufa tal cual:

- **Margen neto** = utilidad ÷ ingresos = 8,0 ÷ 100,0 = **8,0 %**: de cada dólar vendido quedan ocho centavos.
- **Rotación de activos** (*asset turnover*) = ingresos ÷ activos = 100,0 ÷ 80,0 = **1,25 veces**: cada dólar de activos produce 1,25 dólares de ventas al año.
- **Retorno sobre los activos** (*return on assets*, ROA) = 8,0 % × 1,25 = **10,0 %**. Es la fórmula original: margen por rotación.
- **Apalancamiento** (*equity multiplier*) = activos ÷ patrimonio = 80,0 ÷ 50,0 = **1,6 veces**: parte de los activos se financia con deuda.
- **Retorno sobre el patrimonio** (*return on equity*, ROE) = 10,0 % × 1,6 = **16,0 %**, que es 8,0 ÷ 50,0, la utilidad sobre lo que pusieron los accionistas.

En general, $\text{ROE} = \dfrac{U}{V} \times \dfrac{V}{A} \times \dfrac{A}{P}$, con $U$ la utilidad, $V$ las ventas, $A$ los activos y $P$ el patrimonio. En palabras: las ventas y los activos se cancelan en cadena y queda utilidad sobre patrimonio. Cada factor se puede partir otra vez (el margen es ingresos menos cada costo), y eso es un árbol.

*Diagrama: **El árbol de DuPont con las cifras de Alimentos Ejemplo.** Arriba, el retorno sobre el patrimonio, 16,0 %. Debajo, dos ramas unidas por «×»: el retorno sobre los activos (10,0 %) y el apalancamiento (1,6 veces). El retorno sobre los activos se parte en margen neto (8,0 %) y rotación de activos (1,25 veces). A la derecha, la lectura de cada factor: el margen es lo que se gana por venta; la rotación, qué tan rápido trabaja el capital; el apalancamiento, cuánta deuda hay detrás. Los supuestos de balance son solo de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html#04-diagrama-2))

Dos lecciones de este primer árbol sirven para todo el curso. La primera: es un árbol **multiplicativo**, y por eso una mejora de 10 % en cualquier factor sube el ROE exactamente 10 %. La segunda: el apalancamiento sube el ROE **sin que el negocio mejore** (el ROA no cambia), a cambio de más riesgo. Pruébalo.

> **Laboratorio interactivo: El árbol de DuPont**
>
> Mueve el margen neto, la rotación de activos y el apalancamiento de Alimentos Ejemplo y mira cómo cambia el retorno sobre el patrimonio. Compara tres caminos para subirlo de 16,0 % a 17,6 %: ganar más por venta, vender más con el mismo capital o endeudarse más, y fíjate en cuál de ellos deja el ROA sin tocar.
>
> Base: utilidad neta 8,0 M, ventas 100,0 M, activos 80,0 M y patrimonio 50,0 M (supuestos solo de este capítulo). Un recuadro azul marca lo que cambió respecto de la base; la barra inferior compara el ROE con el de la base (16,0 %).
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html#04-lab-1

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* El proyecto `evi-ejemplo` no trae balance, así que la práctica de este capítulo es un programa pequeño, `cap04/dupont_eva.py`, que repite estas cuentas con aritmética decimal exacta.

### Práctica (en la terminal): Las cuentas de DuPont y del EVA, con decimales exactos

Vas a correr un programa corto que calcula el árbol de DuPont de arriba y el valor económico agregado que verás dos secciones más abajo. Necesitas `evi-ejemplo` ya descargado (el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) lo explica). Desde la carpeta del proyecto:

```
# Windows (PowerShell)
python -m cap04.dupont_eva

# macOS y Linux
python3 -m cap04.dupont_eva
```

1. Mira el ROE: debe dar 16,00 %. Comprueba con calculadora que 8,0 ÷ 50,0 da lo mismo que 8,0 % × 1,25 × 1,6.
2. Mira la tabla «cada factor sube 10 %»: los tres dan el mismo ROE. ¿Cuánto cambió el ROA en cada caso?
3. Abre `cap04/dupont_eva.py` y cambia la línea `APALANCAMIENTO = ACTIVOS / PATRIMONIO` por `APALANCAMIENTO = D("2.0")` (sin tocar el margen ni la rotación). Corre de nuevo el mismo comando, con `python3` en macOS y Linux.
4. Cuando termines, vuelve a dejar la línea original: `APALANCAMIENTO = ACTIVOS / PATRIMONIO`.

**Qué observar:** el ROE sube a 20,00 % y el ROA se queda en 10,00 %. El negocio no mejoró: la empresa pide más prestado, y el mismo retorno se reparte entre un patrimonio más chico (con apalancamiento 2,0, el patrimonio sería de US$40,0 millones). Por eso la línea de «control» sigue dando 16,00 %: todavía usa un patrimonio de 50,0 que ya no corresponde. Un ROE alto solo se puede leer junto al ROA y al apalancamiento.

## Rappaport y los siete inductores del valor para el accionista

DuPont mide cuánto rinde el capital **este año**. Pero el valor de una empresa no es lo que ganó, sino lo que se espera que gane. El profesor **Alfred Rappaport** publicó en 1986 *Creating Shareholder Value* (*Creación de valor para el accionista*), que llevó la idea a la gestión: el valor de una empresa para sus accionistas es el valor de los flujos de caja que generará en el futuro, **traídos a hoy** con una tasa de descuento. Piensa en una huerta: no vale por los frutos de este año sino por todos los que dará, cada uno recortado porque tardará en llegar.

De ese cálculo, Rappaport extrae **siete inductores de valor** (*value drivers*), las siete palancas que un gerente puede mover:

| # | Inductor | Qué es | En Alimentos Ejemplo |
|---|---|---|---|
| 1 | Crecimiento de las ventas | cuánto crece el ingreso por año | unidades × precio neto |
| 2 | Margen de utilidad operativa | cuánto queda de cada venta antes de impuestos | el margen EBITDA, 20 % (con salvedades) |
| 3 | Tasa de impuestos | qué parte se lleva el fisco | **no está en el árbol de EBITDA** |
| 4 | Inversión en capital de trabajo | dinero atado en inventarios y cuentas por cobrar | rama de «lo que el EBITDA no ve» (capítulo 2) |
| 5 | Inversión en capital fijo | plantas, equipos, bodegas | idem |
| 6 | Costo del capital | lo que exigen quienes financian | **no está en el árbol de EBITDA** |
| 7 | Duración del crecimiento de valor | cuántos años dura la ventaja | **no está en el árbol de EBITDA** |

Tres de las siete palancas no están en el árbol de EBITDA de Alimentos Ejemplo, y eso no es un defecto: el EBITDA mira la operación de un año; el valor del accionista mira años de flujos, impuestos y capital. El mensaje de Rappaport es que **cada decisión se evalúa por sus efectos en esas siete palancas**, no por la utilidad contable. El árbol de este curso es la mitad operativa de esa idea, y las ramas de caja, capital de trabajo y retorno sobre el capital son su puente con el resto. (La valoración de empresas, el descuento de flujos y el costo del capital están en el curso [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html).)

*Diagrama: **Los siete inductores del valor para el accionista.** A la izquierda, cuatro de los inductores forman el flujo de caja operativo: crecimiento de las ventas, margen de utilidad operativa, tasa de impuestos y las inversiones (capital de trabajo y capital fijo). En el centro, ese flujo, descontado con el costo del capital y durante la duración del crecimiento de valor, da el valor para el accionista. Las casillas dicen cuáles aparecen en el árbol de EBITDA de Alimentos Ejemplo (ventas, margen) y cuáles son ramas aparte (inversiones, impuestos, costo del capital, duración).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html#04-diagrama-3))

## EVA y la gestión basada en valor

Rappaport mira el valor futuro; otra pregunta es más cercana: ¿la empresa ganó este año **más de lo que cuesta el dinero que usó**? Una empresa puede tener utilidad contable y destruir valor, porque el capital que usa tiene un costo que la contabilidad no resta. El **valor económico agregado** (*Economic Value Added*, EVA) responde con una resta:

$$
\text{EVA} = \text{NOPAT} - \text{WACC} \times \text{capital invertido}
$$

El **NOPAT** (*Net Operating Profit After Taxes*) es la utilidad operativa después de impuestos, y el **WACC** (*Weighted Average Cost of Capital*, costo promedio ponderado del capital) es lo que, en promedio, cuesta financiarse con deuda y con patrimonio. Con supuestos de este capítulo, Alimentos Ejemplo tiene un NOPAT de US$10,0 millones y un capital invertido de US$80,0 millones. Su retorno sobre el capital invertido (**ROIC**, *Return on Invested Capital*) es 10,0 ÷ 80,0 = **12,5 %**. Si el WACC es 9,0 %, el capital «cobra» 80,0 × 9,0 % = US$7,2 millones, y el EVA es 10,0 − 7,2 = **US$2,8 millones**. De otra forma: $\text{EVA} = (\text{ROIC} - \text{WACC}) \times \text{capital} = (12{,}5\,\% - 9{,}0\,\%) \times 80{,}0 = 2{,}8$.

*Diagrama: **Del NOPAT al EVA con las cifras de Alimentos Ejemplo.** Una barra de US$10,0 millones (el NOPAT) se parte en dos tramos: US$7,2 millones que el capital «cobra» (80,0 millones por un WACC de 9,0 %) y US$2,8 millones de EVA. Debajo, la misma historia en tasas: ROIC de 12,5 %, costo del capital de 9,0 % y un margen de 3,5 puntos porcentuales que, por el capital, da los 2,8 millones. Si el ROIC cayera por debajo del 9,0 %, el EVA sería negativo aunque la utilidad siguiera siendo positiva.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html#04-diagrama-4))

La consultora **Stern Stewart & Co.** (hoy Stern Value Management), fundada en noviembre de 1982, desarrolló y popularizó esta medida; su propia historia corporativa la ubica en 1983 y cita, entre los primeros sistemas de gestión basada en valor, el de Coca-Cola en 1988. Desde entonces, EVA es el nombre de una medida y de una **marca registrada**, así que otras empresas hablan de «beneficio económico» o «utilidad residual» (*residual income*) para lo mismo.

La **gestión basada en valor** (*Value-Based Management*, VBM) es la práctica de gestionar la empresa con esta lógica: toda decisión debe aumentar el valor, y el valor nace de dos cosas, **el retorno del capital y el crecimiento**. La referencia más conocida es *Valuation: Measuring and Managing the Value of Companies* (*Valoración: medir y gestionar el valor de las empresas*), de Tim Koller, Marc Goedhart y David Wessels, de la consultora McKinsey: la octava edición es de 2025. Para el árbol, la lección es doble. Primero, EVA es un **mini árbol** de tres hojas (NOPAT, capital y costo del capital) que no se detiene en el EBITDA, porque mira también el capital. Segundo, sus fortalezas y sus debilidades son las de todo árbol: depende de supuestos (la estimación del WACC, los ajustes contables para llegar al NOPAT) que hay que declarar.

## La consultoría: árboles de problemas, KPI ligados al estado de resultados y transformaciones operativas

Las consultoras llevaron los árboles a la práctica con dos herramientas distintas que conviene no confundir:

- Un **árbol de problemas** o **de hipótesis** (*issue tree*) parte una pregunta («¿por qué cayó el margen?») en ramas que no se pisan y que cubren todo (**MECE**, *Mutually Exclusive, Collectively Exhaustive*: el capítulo [3](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html) lo desarrolla). Sirve para **pensar**: cada rama es una explicación posible que se confirma o se descarta con datos. No suma ni multiplica.
- Un **árbol de inductores** (*driver tree*) parte un **resultado** en fórmulas. Sirve para **calcular**: cada rama tiene una cifra y la suma de las ramas es el total.

*Diagrama: **Árbol de problemas contra árbol de inductores.** A la izquierda, la pregunta «¿por qué el margen EBITDA de Alimentos Ejemplo bajó de 21 % a 20 % (cifras hipotéticas)?» partida en cuatro hipótesis (precio, volumen, costo de materiales, gastos operativos), cada una con su prueba («comparar el precio neto de cada trimestre»): ninguna rama tiene fórmula. A la derecha, el EBITDA partido en ingresos, costo de ventas y gastos con las cifras de la base: 100,0, 60,0 y 20,0 millones, unidas por «ingresos − COGS − OPEX». El primero se usa para encontrar la causa y el segundo, para medir cuánto vale.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html#04-diagrama-5))

Sobre el uso de árboles para elegir indicadores, un artículo de McKinsey, «Selecting P&L-linked KPIs for industrial transformations» (*Seleccionar KPI ligados al estado de resultados en transformaciones industriales*), propone ligar los KPI (*Key Performance Indicators*, indicadores clave de desempeño) operativos con el estado de resultados mediante árboles de inductores. Es el mismo orden de ideas que sigue este curso: primero el resultado, después el indicador. Una **transformación operativa** (*operational transformation*) es un programa de mejora de costos y desempeño con metas y dueños, y por eso necesita un árbol que diga cuánto vale cada meta.

## El software de planificación: los árboles de valor de SAP Analytics Cloud y la planificación por inductores

En paralelo, el software de planificación incorporó los árboles. **SAP Analytics Cloud** es la plataforma de analítica y planificación de SAP, y permite planificar con **árboles de inductores de valor** (*value driver trees*) que conectan nodos con fórmulas. Es un buen recordatorio de que la **documentación de producto cambia con las versiones**: lo que hoy dice una página puede no valer mañana.

Esto es **planificación por inductores** (*driver-based planning*): en lugar de presupuestar cada línea de gasto con un número, se presupuestan los inductores (clientes, precio, costo por unidad) y las líneas se calculan. Es lo que Valeria hace en su hoja de cálculo, con una diferencia: en la herramienta, el modelo de cuentas, las versiones y los permisos ya están resueltos. La comparación entre herramientas está en el capítulo [16](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html). Aquí importa verla como una **fuente**: cuando SAP, Anaplan u otra marca describe su árbol, está documentando un producto, no estableciendo cómo debe hacerse el método.

### Práctica (en el navegador): Compara un árbol de la consultoría con uno de un producto de planificación

Vas a leer dos fuentes públicas y a ponerlas lado a lado. No necesitas registro. Abre en dos pestañas, la de la consultoría y la del producto:

- el artículo de McKinsey «Selecting P&L-linked KPIs for industrial transformations» (inglés): búscalo por su título en el sitio de McKinsey;
- la ayuda de SAP Analytics Cloud, [«Set Up Value Driver Trees for Planning»](https://help.sap.com/docs/SAP_ANALYTICS_CLOUD/00f68c2e08b941f081002fd3691d86a7/f6189755175940f3a4e007c3d6b83ee5.html) (inglés).

1. En el artículo, busca qué resultado financiero está en la cima del árbol y en qué grupos se abre.
2. En la ayuda de SAP, anota qué tipos de nodo existen y cómo se crean.
3. Arma una tabla de dos columnas («McKinsey» y «SAP») con: ¿qué hay en la cima?, ¿cómo se relacionan los nodos?, ¿se puede simular?, ¿quién es el dueño del árbol?
4. Marca con un círculo lo que ya conoces de este curso (el resultado financiero en la cima, las fórmulas entre nodos, la simulación).

**Qué observar:** la consultoría propone el **método** (qué indicadores elegir y por qué) y el producto de software el **mecanismo** (cómo se construye y se calcula). Compara si los dos unen cada nodo al resultado financiero por una relación explícita. Ninguno dice cuánto pesa cada rama para evaluar a una persona, y esa pregunta es de los capítulos [8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html) y [9](https://aaramirez.github.io/arboles-de-valor/09-el-score.html). Si el contenido de la página cambió desde que se escribió este capítulo, anótalo: es parte de leer fuentes.

## Libros, artículos, documentación de producto y blogs: qué vale cada tipo de fuente y qué le falta

Las fuentes de arriba son de cuatro tipos, y cada uno vale distinto:

| Tipo | Ejemplo en este capítulo | Qué vale | Qué le falta |
|---|---|---|---|
| **Libro** | *Creating Shareholder Value*; *Valuation* | profundidad, argumento completo, ejemplos | se desactualiza; rara vez trae código o datos abiertos |
| **Artículo** (revista, consultora) | Hagley; McKinsey sobre KPI | fecha y autores claros; síntesis breve | muestras pequeñas o propias; el incentivo de vender servicios |
| **Documentación de producto** | ayuda de SAP Analytics Cloud | dice con precisión qué hace *ese* producto hoy | calla el porqué; cambia con cada versión; es la voz del proveedor |
| **Blog o foro** | tutoriales de un árbol en una hoja de cálculo | rápido, con ejemplos concretos | sin revisión; sin fecha ni autor identificable a veces |

Para leer cualquiera con ojo crítico, hazle cinco preguntas: **¿quién lo escribe y qué gana con ello?**, **¿de cuándo es y de qué versión?**, **¿qué dato o experimento sostiene la afirmación?**, **¿cita su fuente y puedo abrirla?** y **¿qué dice que NO hace?** La regla que sigue este curso es sencilla: cada fecha, nombre y obra se verifica en una fuente que se pueda abrir, y lo que no se pudo confirmar, no se escribe. Por eso este capítulo dice «hacia 1914» para la fórmula y da aparte 1919 para la sala de gráficos, cada una con su archivo.

> **En la práctica.** Hoy estas ideas viven en tres sitios. En la **contabilidad de gestión**, la fórmula de DuPont y el EVA son tablas de ratios que el equipo de FP&A (*Financial Planning & Analysis*, planificación y análisis financiero) calcula cada trimestre. En la **consultoría**, los árboles de problemas y de inductores son el primer papel de casi todo proyecto de mejora de resultados. En el **software de planificación** (SAP Analytics Cloud, Anaplan, Oracle EPM, *Enterprise Performance Management*, gestión del desempeño empresarial, y otros del mercado, que el capítulo 16 compara), el árbol es una pantalla donde se cambia un inductor y se mira el resultado. Son ejemplos públicos del mercado, no una recomendación.

## Lo que dicen todas las fuentes y lo que ninguna resuelve: pesos, causalidad y doble conteo

Lo que todas las fuentes comparten es la **estructura**: un resultado arriba, inductores abajo, relaciones explícitas, y la promesa de que mover uno cambia el otro. Lo que ninguna resuelve del todo son tres problemas, y los tres tienen capítulo propio:

1. **Los pesos.** DuPont multiplica; Rappaport descuenta; el cuadro de mando suma con pesos acordados. Pero ¿cuánto «pesa» Compras en la empresa? Alimentos Ejemplo ya tiene tres números que no se pueden intercambiar: materiales son **45 %** del costo de ventas (27 de 60 millones, participación contable), el volumen de ventas tiene un peso de **6 %** en el índice de desempeño (peso estratégico acordado) y subir el precio un 1 % vale **US$1.000.000** de EBITDA (sensibilidad). El capítulo [8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html) los separa.
2. **La causalidad.** La fórmula de DuPont es una **identidad**: es cierta por definición, como «ingresos − costos = utilidad». Pero la relación entre «capacitación» y «rotación del personal» es una **hipótesis**; si se calcula con ella como si fuera una identidad, el árbol miente con apariencia de exactitud. El capítulo [12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html) trata cómo se estima una relación.
3. **El doble conteo.** Si Compras y Producción reclaman el mismo ahorro de harinas, la suma de beneficios supera lo que el EBITDA realmente mejoró. Ninguna de las fuentes de este capítulo define una **clave** que evite esto; el capítulo [21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html) la propone.

*Diagrama: **Tres preguntas abiertas con el ejemplo de Alimentos Ejemplo.** Tres columnas. Pesos: 45 % del costo de ventas (participación contable), 6 % del índice (peso estratégico) y US$1.000.000 por +1 % de precio (sensibilidad), tres números para tres preguntas. Causalidad: una identidad («ingresos − COGS − OPEX = EBITDA») frente a una hipótesis («más capacitación, menos rotación»). Doble conteo: dos áreas que reclaman el mismo ahorro de materiales y una suma que supera el resultado real. Debajo de cada una, el capítulo del curso que la resuelve.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html#04-diagrama-6))

Hay además una cuarta advertencia, tan antigua como los tableros. El economista británico **Charles Goodhart** escribió en 1975, en un trabajo sobre la política monetaria del Reino Unido, que las regularidades estadísticas dejan de valer cuando se las usa para controlar. La frase popular, «cuando una medida se convierte en objetivo, deja de ser una buena medida», es de Marilyn Strathern, que en 1997 resumió así la idea, y se conoce como la **ley de Goodhart** (*Goodhart's law*). Es el tema del capítulo [7](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html).

> **Laboratorio interactivo: Línea de tiempo de las fuentes**
>
> Mueve el año y mira qué marcos existían y qué pregunta había aprendido a contestar la gestión en ese momento. Filtra por familia (finanzas, estrategia, procesos y costos, medición) y toca un punto para leer qué respondió y qué dejó abierto.
>
> Cada punto es un hito con su fuente abierta en «Para saber más». Toca un punto, o muévete con Tab y Enter. Los años son los de la primera publicación citada, salvo que el punto diga otra cosa.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html#04-lab-2

Con esa historia, la respuesta de Valeria a Sebastián es corta: el árbol de valor no es una moda, es la fórmula de DuPont llevada hasta la operación, y las limitaciones que tiene están documentadas desde hace décadas. Lo nuevo es el **cálculo** (hoy se puede simular en segundos y con datos de varios sistemas), no la idea.

La idea clave: **El árbol de valor no es una moda: es la fórmula de DuPont llevada hasta la operación, y sus límites están documentados hace décadas.**

### Pruébate

- **¿Por qué el ROE de Alimentos Ejemplo sube de 16,0 % a 20,0 % si la empresa pide más prestado sin mejorar el negocio?**
  Respuesta: Porque el ROE es el ROA por el apalancamiento (activos ÷ patrimonio). Con el mismo ROA de 10,0 %, un apalancamiento de 2,0 en lugar de 1,6 da 20,0 %. El negocio rinde lo mismo y el riesgo es mayor.
- **¿Cuántos de los siete inductores de Rappaport aparecen en el árbol de EBITDA y cuáles no?**
  Respuesta: Aparecen el crecimiento de las ventas y el margen operativo. Quedan fuera los impuestos, el costo del capital y la duración del crecimiento; las inversiones en capital de trabajo y fijo van como rama aparte.
- **Alimentos Ejemplo tiene un NOPAT de US$10,0 millones, capital de US$80,0 millones y un WACC de 9,0 %. ¿Cuál es el EVA y qué pasa si el WACC sube a 13,0 %?**
  Respuesta: EVA = 10,0 − 80,0 × 9,0 % = US$2,8 millones. Con 13,0 %, el capital cobra US$10,4 millones y el EVA es −US$0,4 millones: hay utilidad, pero destruye valor.
- **¿En qué se diferencia un árbol de problemas de un árbol de inductores?**
  Respuesta: El de problemas parte una pregunta en hipótesis para pensar y probar; el de inductores parte un resultado en fórmulas para calcular. El primero no suma, el segundo sí.
- **La documentación de un producto dice que su árbol «simula el EBITDA». ¿Qué debes preguntar antes de citarla como autoridad del método?**
  Respuesta: De qué versión es, qué dice que no hace, quién la escribe y qué gana con ello. Es la voz del proveedor y describe el producto, no el método.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se estima el **costo del patrimonio** (*cost of equity*) con el modelo CAPM (*Capital Asset Pricing Model*) y por qué el WACC depende de él?
   Pista: busca «CAPM cost of equity WACC».
2. ¿Qué es el **valor terminal** (*terminal value*) de una valoración por flujos descontados y qué tiene que ver con la «duración del crecimiento de valor» de Rappaport?
   Pista: busca «terminal value DCF».
3. ¿Qué agregan el **análisis DuPont de cinco factores** (la carga tributaria y la carga de intereses) frente al de tres?
   Pista: busca «five-step DuPont analysis».
4. ¿Qué es el **apalancamiento operativo** (*operating leverage*) y cómo se relaciona con los costos fijos?
   Pista: busca «operating leverage fixed costs».

### Para saber más

- [Hagley: «The Father of ROI: Donaldson Brown» (inglés)](https://www.hagley.org/librarynews/father-roi-donaldson-brown) · lectura
- [Hagley: «The DuPont Company's Chart Room» (inglés)](https://www.hagley.org/librarynews/dupont-companys-chart-room) · lectura
- [Wikipedia: Análisis DuPont (inglés)](https://en.wikipedia.org/wiki/DuPont_analysis) · referencia
- [Stern Value Management: historia del EVA (inglés)](https://sternvaluemanagement.com/about-us/our-history) · lectura
- [Rappaport, Creating Shareholder Value (edición revisada, inglés)](https://campusstore.miamioh.edu/creating-shareholder-value-guide-managers/bk/9780684844107) · libro
- [Wikipedia: cadena de valor de Porter, 1985 (inglés)](https://en.wikipedia.org/wiki/Value_chain) · referencia
- [Cooper y Kaplan, «Measure Costs Right», Harvard Business Review, 1988 (inglés)](https://hbr.org/1988/09/measure-costs-right-make-the-right-decisions) · artículo
- [Kaplan y Norton, «The Balanced Scorecard», Harvard Business Review, 1992 (inglés)](https://hbr.org/1992/01/the-balanced-scorecard-measures-that-drive-performance-2) · artículo
- [Kaplan y Norton, «Having Trouble with Your Strategy? Then Map It», Harvard Business Review, 2000 (inglés)](https://hbr.org/2000/09/having-trouble-with-your-strategy-then-map-it) · artículo
- [Kaplan y Anderson, «Time-Driven Activity-Based Costing», Harvard Business Review, 2004 (inglés)](https://hbr.org/2004/11/time-driven-activity-based-costing) · artículo
- [Wikipedia: OKR, con Grove en Intel y Doerr en Google (inglés)](https://en.wikipedia.org/wiki/OKR) · referencia
- [Goodhart y Strathern: la ley de Goodhart (inglés)](https://en.wikipedia.org/wiki/Goodhart%27s_law) · referencia
- [SAP Analytics Cloud: Set Up Value Driver Trees for Planning (inglés)](https://help.sap.com/docs/SAP_ANALYTICS_CLOUD/00f68c2e08b941f081002fd3691d86a7/f6189755175940f3a4e007c3d6b83ee5.html) · referencia
- [«Finanzas», curso de la biblioteca (en preparación)](https://aaramirez.github.io/finanzas/temario.html) · lectura

---

# Balanced Scorecard, OKR, EPM e IBP: con qué se combina el árbol

*El director general de Alimentos Ejemplo ya tiene un cuadro de mando, los OKR de tecnología, un presupuesto anual y una reunión mensual de planificación, y le pregunta a Valeria Saavedra dónde encaja el árbol de valor. Este capítulo pone a los marcos de gestión del desempeño lado a lado, con un mismo objetivo (bajar el costo de los materiales) escrito en cada uno, para ver qué responde cada marco, dónde se pisan y por qué el árbol es la columna vertebral que los une.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html.

En el comité de lunes, el director general de **Alimentos Ejemplo** hace una pregunta razonable: «Ya tenemos un cuadro de mando, los equipos de tecnología trabajan con **OKR** (*Objectives and Key Results*, objetivos y resultados clave), finanzas hace el presupuesto y cada mes nos reunimos a planificar demanda y suministro. ¿Para qué otro marco?». **Valeria Saavedra** responde con un caso concreto: **Sebastián Prieto** quiere «bajar el costo de los materiales». Ese mismo objetivo aparece en cinco documentos distintos, cada uno con su lenguaje, y ninguno dice cuántos dólares vale. Este capítulo escribe el mismo objetivo en cada marco, uno por sección, y al final los pone en una tabla. La conclusión adelantada: **los marcos no compiten, se complementan**, y lo que le falta a todos es lo que el árbol aporta.

> **Imagínalo así.** Piensa en un viaje en carro. El **cuadro de mando** es el tablero con el velocímetro, el nivel de gasolina y la temperatura: te dice si todo está en rango. Los **OKR** son el destino y las metas por tramo («llegar a la costa antes del mediodía»). El **presupuesto** es el dinero que separaste para gasolina y peajes. La **reunión de planificación** es la conversación con quien conduce el otro carro de la caravana. Y el **árbol de valor** es el mapa con los kilómetros: dice cuánto cuesta cada tramo y cuánto se ahorra si tomas otro camino. Ningún instrumento reemplaza a los demás.

> **Laboratorio interactivo: Un objetivo, cinco marcos**
>
> Elige uno de tres objetivos de Alimentos Ejemplo y mira cómo lo escribe cada marco: perspectiva del cuadro de mando, OKR, línea de presupuesto, decisión de la planificación integrada y rama del árbol de valor. Mueve el avance hacia la meta y compara lo que dice el puntaje de un OKR con lo que dice el árbol en dólares.
>
> El OTIF parte de 91 % (noviembre de 2026) y su meta es 97 %, como en el catálogo de ejemplo. En el modelo de referencia es un indicador observado, sin fórmula al EBITDA.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html#05-lab-1

## El BSC y sus mapas estratégicos: cuatro perspectivas y relaciones de causa y efecto

El **cuadro de mando integral** (*Balanced Scorecard*, BSC) nació de una queja: las empresas se dirigían mirando solo cifras financieras, que llegan tarde. **Robert Kaplan**, de la Escuela de Negocios de Harvard, y **David Norton**, consultor, lo presentaron en el artículo «The Balanced Scorecard: Measures That Drive Performance» (*Harvard Business Review*, enero-febrero de 1992). Propone mirar la empresa desde cuatro **perspectivas** (*perspectives*): la financiera, la de los clientes, la de los procesos internos y la de innovación y aprendizaje (en versiones posteriores, «aprendizaje y crecimiento»). Un antecedente directo fue el cuadro que Art Schneiderman armó en 1987 en la empresa de semiconductores Analog Devices, cuyos detalles Kaplan y Norton incluyeron, sin nombrarlo, en el artículo.

Años después añadieron el **mapa estratégico** (*strategy map*), que dibuja los objetivos de las cuatro perspectivas unidos por flechas de **causa y efecto**: si el equipo aprende, mejoran los procesos; si mejoran los procesos, el cliente está más satisfecho; si el cliente está más satisfecho, mejoran los resultados financieros. El artículo «Having Trouble with Your Strategy? Then Map It» (*Harvard Business Review*, septiembre-octubre de 2000) lo presentó, y el libro *Strategy Maps* (Harvard Business School Press, 2004) lo desarrolló.

Con **Alimentos Ejemplo**, el objetivo de Sebastián se dibuja así: en la perspectiva de **aprendizaje**, «analistas de compras entrenados en costeo por categoría»; en la de **procesos**, «negociar contratos anuales con los proveedores de las materias primas principales»; en la de **clientes**, «mantener la entrega completa y a tiempo»; y en la **financiera**, «bajar el costo de ventas». Cada flecha es una **hipótesis**: nadie ha demostrado, con números, que entrenar a los analistas baje el costo un 10 %.

*Diagrama: **Mapa estratégico de «bajar el costo de los materiales».** Cuatro filas, de abajo hacia arriba: aprendizaje (analistas de compras entrenados), procesos internos (contratos anuales negociados; calidad del proveedor), clientes (entrega completa y a tiempo, que es una restricción: no se baja el costo a costa del servicio) y finanzas (costo de materiales, costo de ventas, EBITDA, la utilidad antes de intereses, impuestos, depreciación y amortización). Las flechas punteadas son hipótesis de causa y efecto; la flecha continua del costo unitario de material al EBITDA es la única que se puede calcular con fórmulas: 13,50 a 12,15 USD son +US$2.700.000.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html#05-diagrama-1))

La virtud del mapa es que fuerza una **historia coherente**. Su límite, para este curso, es que las flechas **describen** pero no **calculan**: el mapa no dice cuánto del EBITDA se mueve si el entrenamiento mejora un punto. Eso es lo que el árbol agrega, y lo que el segundo laboratorio del capítulo pone a prueba.

> **Laboratorio interactivo: Mapa estratégico contra árbol de valor**
>
> Elige un indicador de la parte baja del mapa de Alimentos Ejemplo y mira si el árbol puede calcular su camino hasta el EBITDA o solo describirlo. Activa las relaciones estimadas que quieras dar por validadas y mira cuándo el camino se completa y cuándo se rompe.
>
> Marca «Tengo evidencia» en una hipótesis para convertirla en una relación estimada. El árbol la dibuja punteada y la reporta aparte, con la etiqueta «estimado».
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html#05-lab-2

## OKR: ambición y despliegue por equipos

Los **OKR** (*Objectives and Key Results*, objetivos y resultados clave) son un método de metas ambiciosas. Un **objetivo** (*objective*) dice a dónde quieres llegar, en palabras que inspiran; cada **resultado clave** (*key result*) es una medida que, si se cumple, demuestra que llegaste. La guía pública de Google sobre OKR lo dice así: el objetivo responde a «¿a dónde quiero ir?» y el resultado clave describe resultados, no actividades. Andy Grove lo documentó en su libro *High Output Management* (1983), a partir de lo que hacía en Intel; John Doerr, que lo aprendió allí, lo llevó a Google en 1999 y lo contó en *Measure What Matters* (2018).

Dos rasgos distinguen a los OKR de un cuadro de mando. El primero es el **despliegue**: los objetivos de la empresa se bajan a los equipos, y cada equipo escribe los suyos de modo que sumen a los de arriba. El segundo es el **puntaje**: Google califica cada resultado clave de 0,0 a 1,0 y considera que lo sano está entre 0,6 y 0,7, porque un puntaje de 1,0 casi siempre indica que la meta no era lo bastante ambiciosa. La guía recomienda de tres a cinco objetivos por ciclo, con unos tres resultados clave cada uno.

El OKR de Sebastián sería: **Objetivo**: «Pagar menos por lo que cocinamos». **Resultado clave 1**: costo unitario de material de 13,50 a 12,15 USD. **Resultado clave 2**: contratos anuales firmados para las materias primas principales. Con un puntaje de 0,74 (el costo está en 12,50), el equipo sabe que va bien. Pero ¿cuánto vale 0,74? Ni el objetivo ni el resultado clave lo dicen. Ahí entra el árbol: ese avance vale US$2.000.000 de EBITDA.

*Diagrama: **Del objetivo de la empresa a los resultados clave de los equipos.** Arriba, un objetivo de la empresa («Crecer rentablemente»). Debajo, tres objetivos de área, y bajo el de Compras sus dos resultados clave: costo unitario de material de 13,50 a 12,15 USD y contratos firmados. A la derecha, la escala del puntaje, de 0,0 a 1,0, con la franja de 0,6 a 0,7 que la guía de Google considera sana. Cada resultado clave se enlaza con un nodo del árbol (un indicador clave de desempeño o KPI, *key performance indicator*: KPI.PROCUREMENT.MATERIAL_UNIT_COST) que lo traduce a dólares.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html#05-diagrama-2))

### Práctica (en la terminal): El puntaje de un OKR contra lo que vale en el árbol

Vas a calcular el puntaje de 0 a 1 del resultado clave de Compras para varios avances y, al lado, el valor que el motor de `evi-ejemplo` le da en EBITDA. Necesitas el proyecto ya descargado (el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) lo explica). El programa está en `cap05/okr_a_dolares.py`:

```
# Windows
python -m cap05.okr_a_dolares
python -m cap05.okr_a_dolares 12.80

# macOS y Linux
python3 -m cap05.okr_a_dolares
python3 -m cap05.okr_a_dolares 12.80
```

1. Mira la tabla: con un costo de 13,00 el puntaje es 0,37 y el valor de 1.000.000; con 12,50, 0,74 y 2.000.000; con 12,15, 1,00 y 2.700.000.
2. Fíjate en la última fila (11,80): el puntaje sigue en 1,00 y el valor en dólares sigue subiendo.
3. Corre el segundo comando con tu propio valor (12,80) y comprueba a mano el puntaje: (13,50 − 12,80) ÷ (13,50 − 12,15).

**Qué observar:** el puntaje del OKR es una **escala de avance** hacia una meta; no mide dinero y se detiene en 1,0. El valor en el árbol es **lineal en el costo** y no tiene techo. Son dos instrumentos con dos preguntas: «¿qué tan cerca estamos de la meta?» y «¿cuánto vale lo logrado?».

## EPM: presupuesto, pronóstico y cierre conectados

La **gestión del desempeño empresarial** (*Enterprise Performance Management*, EPM) agrupa los procesos y las herramientas con que la empresa planifica, presupuesta, pronostica, cierra sus libros y reporta. IBM la define como las prácticas, los procesos y las herramientas para planificar, pronosticar, presupuestar y mejorar el desempeño; y señala que a veces se usa como sinónimo de *corporate performance management* (CPM), *business performance management* (BPM) y FP&A (*financial planning and analysis*, planificación y análisis financiero). Otros proveedores atribuyen a la consultora Gartner la definición de EPM como el proceso de monitorear el desempeño en toda la empresa para mejorarlo, aunque esa atribución viene de segunda mano.

El **ciclo** del EPM es siempre el mismo: se fija un **plan** de varios años, se convierte en un **presupuesto** anual (*budget*), se actualiza durante el año con un **pronóstico** (*forecast*), se cierra el periodo con la contabilidad y se **reporta** contra el presupuesto. En ese ciclo, el objetivo de Sebastián es una **línea de presupuesto**: «Costo de materiales: US$27.000.000», que baja a US$24.300.000 si logra el 10 %.

El EPM resuelve muy bien la **disciplina**: quién entrega qué número, cuándo, en qué versión. Lo que suele ser débil es la **conexión entre las líneas**: el presupuesto de materiales y el de ingresos se calculan en hojas separadas. La **planificación por inductores** (*driver-based planning*, la del capítulo [4](https://aaramirez.github.io/arboles-de-valor/04-historia-y-fuentes.html)) cierra esa brecha: se presupuestan los inductores y las líneas salen de fórmulas, que es justo el árbol. Por eso el árbol suele ser el **modelo de cálculo** dentro del EPM.

*Diagrama: **El ciclo de la gestión del desempeño empresarial.** Cinco pasos en círculo: plan (varios años), presupuesto (el año), pronóstico (se actualiza durante el año), cierre y consolidación (la contabilidad), informes (real contra presupuesto). En el centro, el árbol de valor como modelo de cálculo: de él salen los números del presupuesto y del pronóstico (por ejemplo, materiales = unidades × costo unitario) y a él vuelve el real para explicar las diferencias.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html#05-diagrama-3))

## IBP y S&OP: la demanda, el suministro y las finanzas en una sola mesa

El **S&OP** (*Sales and Operations Planning*, planificación de ventas y operaciones) es una reunión mensual donde ventas, operaciones y compras ponen de acuerdo la demanda con el suministro: cuánto se espera vender, cuánto se puede producir. La **planificación integrada del negocio** (*Integrated Business Planning*, IBP) es su evolución. Según Oliver Wight, la consultora que la impulsó, el S&OP tradicional era táctico, con horizonte de 6 a 12 meses y dueño en la cadena de suministro; el IBP cubre cuatro dimensiones (portafolio de productos, demanda, suministro y finanzas), extiende el horizonte a por lo menos 24 meses y pone a las finanzas **en el centro** del proceso. Es una fuente de consultoría, y otros autores definen el IBP de formas distintas: conviene leerla como una posición, no como un estándar.

Para Alimentos Ejemplo, la reunión de IBP es donde la decisión de Compras se vuelve plan. Si Sebastián consigue un contrato anual de harina con un costo menor, la mesa pregunta: ¿el proveedor puede entregar el volumen que pide el pronóstico de ventas?, ¿cuánto inventario hay que inmovilizar para el precio acordado?, ¿cómo cambia el margen del portafolio?, ¿se reflejó en el plan financiero? Ninguna de esas preguntas se contesta con un solo indicador: son **decisiones con restricciones cruzadas**, y el árbol aporta el cálculo de cada una.

*Diagrama: **Cuatro dimensiones en una mesa.** Un círculo central, «Reunión ejecutiva de planificación integrada», rodeado de cuatro dimensiones: portafolio de productos, demanda, suministro y finanzas. Cada una tiene su pregunta con el ejemplo de Alimentos Ejemplo (¿qué lanzamos o retiramos?, ¿cuánto esperamos vender?, ¿podemos entregarlo y a qué costo?, ¿qué EBITDA resulta?). A la izquierda, el S&OP clásico (horizonte de 6 a 12 meses); a la derecha, el IBP (24 meses o más, con las finanzas en el centro), según la posición de Oliver Wight.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html#05-diagrama-4))

## Hoshin Kanri y la matriz X: desplegar pocas prioridades hasta el piso de la planta

El **Hoshin Kanri** (en japonés, algo como «gestión de la brújula»; en inglés, *policy deployment*, despliegue de políticas) es un método de gestión japonés para escoger **pocas** prioridades estratégicas y desplegarlas nivel por nivel, desde la dirección hasta el piso de la planta, con un diálogo de ida y vuelta entre niveles que se llama *catchball*. Se desarrolló en Japón durante la segunda mitad del siglo XX. El libro en inglés más citado es el editado por Yoji Akao, *Hoshin Kanri: Policy Deployment for Successful TQM* (1991).

La herramienta de síntesis es la **matriz X** (*X-matrix*): una página con cuatro lados que forman una «X». Según una descripción pública: abajo, los objetivos de largo plazo; a la izquierda, los objetivos anuales; arriba, las prioridades (lo que hay que hacer); a la derecha, las metas de mejora, casi siempre numéricas; y, al extremo, los responsables de cada prioridad. En los cruces se marca qué se relaciona con qué. Algunos profesionales la critican porque agrega complejidad sin claridad, y otras fuentes sostienen que es una adaptación occidental: úsala como una forma de ver el despliegue, no como un dogma.

En **Alimentos Ejemplo**, la matriz se leería así: objetivo de largo plazo, «ser el proveedor más rentable de la región»; objetivo anual, «subir el margen bruto del 40 % al 42 %»; prioridad, «bajar el costo de materiales»; meta de mejora, «de 13,50 a 12,15 USD»; responsable, Sebastián. El Hoshin Kanri **elige y reparte**; el árbol **valora**: dos prioridades con la misma importancia estratégica y la misma mejora (−10 %) pueden valer US$2.700.000 (materiales) y US$1.800.000 (producción variable).

*Diagrama: **La matriz X de Alimentos Ejemplo.** Una «X» al centro y cuatro cuadros en sus lados: abajo, objetivo de largo plazo («proveedor más rentable de la región»); a la izquierda, objetivo anual («margen bruto de 40 % a 42 %»); arriba, prioridad («bajar el costo de materiales»); a la derecha, meta de mejora («13,50 a 12,15 USD»). A la derecha de todo, el responsable (Sebastián Prieto, compras). Una flecha de «catchball» une los niveles de la empresa en los dos sentidos. La esquina inferior derecha agrega la traducción del árbol: +US$2.700.000.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html#05-diagrama-5))

## Métricas de producto: la métrica estrella del norte (*North Star Metric*) y los árboles de métricas digitales

Las empresas digitales usan una variante: la **métrica estrella del norte** (*North Star Metric*), una sola cifra que capta el valor que el cliente recibe del producto y hacia la cual se alinean los equipos. El *North Star Playbook* de Amplitude, una empresa de analítica de producto, la presenta como parte de un marco que conecta tres perspectivas: la del cliente, la del producto y la del negocio. Alrededor de la métrica estrella hay **métricas de entrada** (*input metrics*), las pocas palancas que los equipos sí controlan y que la mueven. Es un **árbol de métricas**: la estrella arriba, sus entradas abajo.

Alimentos Ejemplo vende también en su tienda en línea. Su métrica estrella podría ser «**pedidos completos a tiempo por cliente activo cada mes**». Sus entradas: cuántos clientes hacen pedidos (amplitud), cuántos pedidos por cliente (frecuencia), cuántas unidades por pedido (profundidad) y cuántos pedidos llegan completos y a tiempo (eficiencia). Tres de ellas coinciden, a propósito, con los inductores del árbol de valor: **clientes activos**, **frecuencia** y **unidades por pedido** de la rama de ingresos.

La diferencia es el **destino**. El árbol de métricas de producto **explica por qué sube un indicador de uso** y no tiene por qué terminar en dinero; el árbol de valor **termina en el estado de resultados**. Cuando se conectan, la métrica estrella se convierte en un **inductor** más: si mover «pedidos por cliente» de 5 a 5,05 vale US$490.000... esa cuenta la hace el árbol (el capítulo [10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) la explica). Y hay un riesgo conocido: una métrica estrella mal elegida invita a **optimizar la métrica** y no el valor, el problema que el capítulo [7](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html) trata con Goodhart.

*Diagrama: **Un árbol de métricas digitales.** Arriba, la métrica estrella: pedidos completos a tiempo por cliente activo al mes. Debajo, cuatro entradas: amplitud (clientes que piden), frecuencia (pedidos por cliente), profundidad (unidades por pedido) y eficiencia (pedidos completos y a tiempo). Cada entrada tiene una etiqueta que la liga con el árbol de valor: clientes activos, frecuencia de compra y unidades por pedido son nodos del modelo de Alimentos Ejemplo; el OTIF (*on time in full*, entrega completa y a tiempo) es un indicador observado, sin fórmula al EBITDA.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html#05-diagrama-6))

## Tabla comparada: qué responde cada marco y cuándo el árbol de valor es la columna vertebral

| Marco | Pregunta que responde | Unidad de lo que produce | Horizonte típico | Lo que no calcula |
|---|---|---|---|---|
| **BSC** y mapa estratégico | ¿La estrategia es coherente en las cuatro perspectivas? | objetivos con medida y meta | de 1 a 3 años | cuánto vale cada relación |
| **OKR** | ¿Hacia dónde empujamos este trimestre? | resultados clave con puntaje de 0 a 1 | trimestre o año | dinero ni interacciones |
| **EPM** | ¿Cuánto vamos a gastar y a ganar, y cómo vamos? | presupuesto, pronóstico, cierre | año | por qué cambia una línea |
| **IBP / S&OP** | ¿Podemos entregar lo que esperamos vender, con qué resultado? | plan integrado de demanda, suministro y finanzas | de 6 a 24 meses o más | el efecto de un indicador en el EBITDA |
| **Hoshin Kanri** | ¿Qué pocas cosas desplegamos hasta la planta? | prioridades y metas por nivel | año | el valor de cada prioridad |
| **Métrica estrella** | ¿Qué cifra resume el valor para el cliente? | una métrica y sus entradas | continuo | el vínculo con el estado de resultados |
| **Árbol de valor** | ¿Cuánto vale, en dinero, mover cada inductor? | dólares de EBITDA por inductor | el del modelo (anual) | qué prioridad elegir (eso lo dicen los demás) |

Por eso el árbol de valor es la **columna vertebral**: todos los marcos hablan de objetivos, medidas y metas, y el árbol es el único que traduce **cada una** a la misma unidad, que es dinero en el estado de resultados. Los otros marcos eligen y reparten; el árbol pone el precio.

Lo que se pisa en la práctica es el **vocabulario**: el «KPI» del cuadro de mando, el «resultado clave» del OKR, la «línea» del presupuesto y el «inductor» del árbol son, a menudo, el mismo indicador con cuatro nombres. La solución es la del capítulo [7](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html): un solo catálogo con un identificador por indicador, y cada marco apunta a ese identificador.

> **En la práctica.** Hoy estos marcos viven en productos distintos. El cuadro de mando y los OKR se llevan en herramientas de gestión de estrategia y en hojas compartidas; el EPM, en suites de planificación (SAP Analytics Cloud, Oracle, Anaplan y otras del mercado, que el capítulo [16](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html) compara); el IBP, en módulos de planificación de la cadena de suministro. Casi todos permiten **vincular** un objetivo con un indicador, pero pocos **calculan** la fórmula que lo une con el resultado. Son ejemplos públicos del mercado, no una recomendación.

La idea clave: **Los marcos no compiten: el BSC y los OKR dicen qué importa, el EPM planifica, y el árbol de valor dice cuánto vale cada cosa en dinero.**

### Pruébate

- **Sebastián lleva el costo de material a 12,50 USD. ¿Qué puntaje tiene su resultado clave y cuánto vale en EBITDA?**
  Respuesta: Puntaje (13,50 − 12,50) ÷ (13,50 − 12,15) = 0,74. Cada dólar menos de costo unitario vale US$2.000.000, porque se venden 2.000.000 de unidades; bajó un dólar, así que vale +US$2.000.000.
- **Un mapa estratégico dice «más capacitación → más satisfacción → más ingresos». ¿Puede el árbol calcular esa cadena?**
  Respuesta: Solo si cada flecha es una fórmula o una relación estimada y validada. Las flechas de causa y efecto del mapa son hipótesis; el árbol las rotula como tales y no las usa en el cálculo hasta que tengan evidencia.
- **¿Por qué un puntaje de 1,0 en todos los OKR no es buena señal, según la guía de Google?**
  Respuesta: Porque los OKR son ambiciosos a propósito: lo sano está entre 0,6 y 0,7. Un 1,0 constante indica metas demasiado fáciles.
- **¿Qué agrega el IBP al S&OP tradicional, según Oliver Wight?**
  Respuesta: Cuatro dimensiones (portafolio, demanda, suministro y finanzas), un horizonte de por lo menos 24 meses y las finanzas en el centro del proceso. Es una posición de una consultora, no un estándar.
- **Dos prioridades de la matriz X tienen la misma importancia estratégica. ¿Por qué pueden valer US$2.700.000 y US$180.000?**
  Respuesta: Porque la matriz X expresa prioridad, no dinero. El valor sale de la fórmula del árbol: con la misma mejora de −10 %, material vale US$2.700.000 y producción variable, US$1.800.000.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **gestión basada en el valor** (*value-based management*) y en qué se parece a un árbol de valor?
   Pista: busca «value-based management Rappaport».
2. ¿Qué es el **ciclo PDCA** (*Plan-Do-Check-Act*) y por qué los críticos de la matriz X dicen que lo descuida?
   Pista: busca «ciclo PDCA Deming».
3. ¿Qué son los **pronósticos móviles** (*rolling forecast*) y en qué se distinguen del presupuesto anual?
   Pista: busca «rolling forecast vs annual budget».
4. ¿Qué es la **planificación de capacidad** (*capacity planning*) en el S&OP y qué restricciones considera?
   Pista: busca «S&OP capacity planning».

### Para saber más

- [HBR: «The Balanced Scorecard—Measures That Drive Performance», Kaplan y Norton, 1992 (inglés)](https://hbr.org/1992/01/the-balanced-scorecard-measures-that-drive-performance-2) · artículo
- [HBR: «Having Trouble with Your Strategy? Then Map It», Kaplan y Norton, 2000 (inglés)](https://hbr.org/2000/09/having-trouble-with-your-strategy-then-map-it) · artículo
- [Google re:Work: fijar metas con OKR (inglés)](https://rework.withgoogle.com/en/guides/set-goals-with-okrs) · guía
- [What Matters: qué son los OKR, de John Doerr (inglés)](https://www.whatmatters.com/faqs/okr-meaning-definition-example) · referencia
- [IBM: qué es la gestión del desempeño empresarial (inglés)](https://www.ibm.com/think/topics/enterprise-performance-management) · referencia
- [Oliver Wight: diferencia entre S&OP e IBP (inglés)](https://www.oliverwight-americas.com/blog/difference-between-sop-and-ibp/) · lectura
- [Akao, Hoshin Kanri: Policy Deployment for Successful TQM (inglés)](https://archive.org/details/hoshinkanripolic0000akao) · libro
- [All About Lean: la matriz X del Hoshin Kanri, con una mirada crítica (inglés)](https://www.allaboutlean.com/hoshin-kanri-x-matrix/) · lectura
- [Amplitude: North Star Playbook (inglés)](https://amplitude.com/books/north-star/about-north-star-framework) · guía

---

# Procesos y costos: APQC, la cadena de valor y el costeo ABC

*Sebastián Prieto tiene un indicador (el costo unitario de material) y Valeria Saavedra una línea del estado de resultados (el costo de ventas). Entre los dos hay un proceso, el que negocia y compra, y un costo, el de hacerlo. Este capítulo baja del indicador al proceso que lo produce y al costo que consume, con los catálogos y los métodos que usan las empresas: la cadena de valor de Porter, el catálogo de procesos de APQC, el costeo basado en actividades y la minería de procesos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html.

**Alimentos Ejemplo** reporta 20,0 millones de EBITDA (utilidad antes de intereses, impuestos, depreciación y amortización). Cuando **Valeria Saavedra** pregunta «¿de dónde sale el costo de ventas?», el árbol contesta con inductores: unidades, costo de material, costo variable de producción. Pero cuando **Sebastián Prieto** pregunta «¿quién tiene que hacer qué para bajar el costo de material?», el árbol necesita otra pieza: el **proceso**. Un indicador no mejora solo: lo mejora un proceso (negociar, comprar, programar la planta), y cada proceso consume gente, máquinas y tiempo, que son costos. Este capítulo une las tres piezas: indicador, proceso y costo.

> **Imagínalo así.** Piensa en una receta de cocina. El **indicador** es el sabor del plato; el **proceso** es la receta con sus pasos; el **costo** es lo que gastan los ingredientes, el gas y las horas de cocinero. Si quieres mejorar el sabor, no regañas al plato: revisas un paso de la receta. Y si quieres saber cuánto cuesta cada plato, no reparte el gasto del restaurante en partes iguales: miras cuánto tiempo de cocina y cuántos ingredientes usó cada uno.

## La cadena de valor de Porter: actividades primarias y de apoyo

**Michael Porter**, de la Escuela de Negocios de Harvard, propuso la **cadena de valor** (*value chain*) en su libro *Competitive Advantage* (1985). La idea: una empresa no es una caja negra, sino una secuencia de **actividades** en las que se crea (o se pierde) valor, y la diferencia entre lo que el cliente paga y lo que cuestan las actividades es el **margen**. Porter distingue cinco actividades **primarias**, las que llevan el producto al cliente: logística de entrada, operaciones, logística de salida, marketing y ventas, y servicio. Y cuatro de **apoyo**, que las sostienen a todas: aprovisionamiento (compras), desarrollo de tecnología, gestión de recursos humanos e infraestructura de la empresa.

Para **Alimentos Ejemplo**, la cadena sirve de índice: cada una de las 20 áreas del catálogo cae en una de las nueve actividades. Compras es de apoyo y alimenta a las primarias; producción es «operaciones»; el almacén y el transporte son «logística de salida». Cuando decimos que el costo de material vale US$2.700.000 de EBITDA, la cadena nos recuerda **en qué actividad** se genera esa palanca.

*Diagrama: **La cadena de valor de Porter aplicada a Alimentos Ejemplo.** Arriba, las cuatro actividades de apoyo (compras, tecnología, recursos humanos e infraestructura); abajo, las cinco primarias (logística de entrada, operaciones, logística de salida, marketing y ventas, y servicio); a la derecha, el margen, que en la empresa es el EBITDA de 20,0 millones (20 % de los ingresos). Compras aparece resaltada porque es el ejemplo que sigue el capítulo.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-1))

## El APQC PCF: un catálogo común de procesos

Un catálogo de procesos propio puede quedar muy bien o muy mal, pero siempre queda aislado: no se puede comparar con el de otra empresa. El **APQC PCF** (*Process Classification Framework*, marco de clasificación de procesos) es un catálogo **abierto y común** que mantiene APQC, una organización sin fines de lucro dedicada a la productividad y las prácticas de gestión, fundada en 1977. Según su documento introductorio, es una **taxonomía** (una lista ordenada), no un mapa de procesos: no dice cómo fluye el trabajo, solo cómo se llama cada pieza.

El marco organiza los procesos en cinco **niveles** de detalle: categoría, grupo de procesos, proceso, actividad y tarea. Cada elemento lleva un número jerárquico (por ejemplo, 4.2.2) y un identificador único. En la versión 6.0 de 2012 del marco «entre industrias» hay 12 categorías; en una de ellas, la 4.0 «Entregar productos y servicios», aparece el grupo 4.2 «Comprar materiales y servicios» y, dentro de él, el 4.2.2 «Seleccionar proveedores y desarrollar y mantener contratos». La categoría 6.0 es «Desarrollar y gestionar el capital humano». La introducción de 2018 habla de 13 categorías: la numeración **cambia entre versiones**, y por eso lo estable es el identificador del elemento.

*Diagrama: **Los cinco niveles del PCF y cómo se modela Alimentos Ejemplo.** A la izquierda, los niveles con un ejemplo de compras: categoría 4.0, grupo 4.2, proceso 4.2.2, actividad y tarea. A la derecha, la equivalencia: las 20 áreas de la empresa equivalen a categorías y grupos; los 60 procesos del catálogo son tres por área; las actividades y las tareas quedan fuera del catálogo, las ve el equipo. Una nota advierte que la numeración cambia entre versiones.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-2))

### Práctica (en el navegador): Dónde caen la compra de materiales y la rotación de personal en el PCF

Vas a buscar en el documento público de APQC dos procesos de Alimentos Ejemplo: la compra de materiales y la gestión de la rotación de personal.

1. Abre la [introducción al PCF (PDF de APQC, en inglés)](https://www.apqc.org/sites/default/files/files/PCF%20Collateral/Intro%20to%20PCF%20-%20FINAL.pdf) y lee cómo se explican los niveles y los números.
2. Abre la [versión 6.0 entre industrias (PDF, copia de un repositorio universitario)](https://dspace.uevora.pt/rdpc/bitstream/10174/20829/1/APQC_K03785_PCF_Cross_Industry_v6_July2012.pdf) y busca «Procure materials and services» (compra de materiales) en la categoría 4.0, y «Reward and retain employees» (retener a los empleados) en la 6.0.
3. Anota en qué nivel cae cada uno (categoría, grupo, proceso) y cuál es su número.
4. Compara con los nombres de los procesos de Alimentos Ejemplo (por ejemplo, `PROC.PROCUREMENT.NEGOTIATION` y `PROC.HR.DEVELOPMENT`, el proceso del catálogo cuyo KPI (*key performance indicator*, indicador clave de desempeño) es la rotación, `KPI.HR.TURNOVER`).

**Qué observar:** la compra de materiales es un **grupo de procesos** (nivel 2) con varios procesos debajo; la rotación de personal aparece en la parte de retención de empleados, dentro del capital humano. Fíjate en que el catálogo de Alimentos Ejemplo la asigna a `PROC.HR.DEVELOPMENT` («Desarrollo»), mientras que el PCF la ubica bajo «retener»: **el nombre del proceso del catálogo no coincide con el del PCF**, y eso es parte de la lección, porque lo que une a los dos es el identificador y no el nombre. Los 60 procesos de Alimentos Ejemplo son más gruesos que el PCF (nivel 3 aproximado) y tienen un solo KPI cada uno. Si abres una versión más nueva, los números serán distintos: es normal.

## Macroproceso, proceso y actividad: los 60 procesos de Alimentos Ejemplo

El catálogo del curso no copia el PCF completo, que tiene cientos de elementos. Tiene **20 áreas** y **tres procesos por área**, es decir, **60 procesos**. Cada proceso tiene un **dueño** (un rol, no una persona), un KPI principal y un área. Compras, por ejemplo, tiene tres:

| Proceso | KPI principal | ¿El árbol lo valora? |
|---|---|---|
| `PROC.PROCUREMENT.SOURCING` (abastecimiento) | Ahorro realizado de compras | No cuantificado: es un indicador observado |
| `PROC.PROCUREMENT.NEGOTIATION` (negociación) | Costo unitario de material | Sí: 13,50 a 12,15 USD = +US$2.700.000 |
| `PROC.PROCUREMENT.PURCHASING` (compra) | Entrega del proveedor a tiempo | No cuantificado: es un indicador observado |

La jerarquía de tres niveles que usamos es **macroproceso** (el área, como Compras), **proceso** (los tres de arriba) y **actividad** (lo que hace el equipo: pedir cotizaciones, comparar, firmar). El árbol llega hasta el proceso; las actividades las ve el equipo y, si hace falta costearlas, entra el método de la siguiente sección.

## ABC y su versión por tiempo (TDABC)

El **costeo basado en actividades** (*Activity-Based Costing*, ABC) lo propusieron **Robin Cooper** y **Robert Kaplan** en el artículo «Measure Costs Right: Make the Right Decisions» (*Harvard Business Review*, septiembre-octubre de 1988). El problema que atacaba: la contabilidad tradicional reparte los **costos indirectos** (los que no se pueden asignar a un producto directamente, como los de la planta) en proporción al volumen, y eso hace que los productos pequeños y complejos parezcan más rentables de lo que son.

El método tiene tres pasos: (1) agrupar los costos indirectos en **actividades** (cambios de línea, horas de máquina, preparación de pedidos en bodega o *picking*, inspección); (2) calcular una **tasa** por unidad de consumo de cada actividad (costo de la actividad ÷ cantidad total que se consume); (3) cargar a cada producto lo que **consume**.

Con **Alimentos Ejemplo**, los cuatro productos son los de la tabla (supuestos solo de este capítulo, armados para que las sumas coincidan con el modelo de referencia): Galletas, Pastas, Salsas y Bebidas en polvo. El costo fijo del modelo es 9,0 millones (producción fija 6,0 más logística fija 3,0). **Por volumen**, cada producto carga con su parte de las unidades: Galletas y Pastas 3,15 M cada una, Salsas 1,80 M y Bebidas 0,90 M. **Por actividad**, el costo se reparte por cambios de línea, horas de máquina, líneas de preparación de pedidos (*picking*) y lotes inspeccionados, y Bebidas en polvo (que vende pocas unidades pero exige 300 de los 600 cambios de línea y 80.000 de las 180.000 líneas de preparación de pedidos) carga con 2,85 M.

| Producto | Unidades | Contribución | Margen por volumen | Margen por ABC |
|---|---|---|---|---|
| Galletas | 700.000 | US$20.650.000 | US$17.500.000 | US$18.400.000 |
| Pastas | 700.000 | US$13.650.000 | US$10.500.000 | US$11.480.000 |
| Salsas | 400.000 | US$12.100.000 | US$10.300.000 | US$10.370.000 |
| Bebidas en polvo | 200.000 | US$2.600.000 | US$1.700.000 | −US$250.000 |
| **Total** | 2.000.000 | US$49.000.000 | US$40.000.000 | US$40.000.000 |

El total no cambia: **el ABC no crea ni destruye dinero, solo cambia quién carga con él**. Y cambia la conclusión: con el volumen, Bebidas en polvo «gana» 1,7 M; con ABC, pierde 0,25 M.

*Diagrama: **El costo fijo de 9,0 millones, repartido por actividad.** A la izquierda, las cuatro actividades con su costo y su cantidad (cambios de línea 2,4 M y 600 cambios; horas de máquina 3,6 M y 36.000 horas; picking 1,8 M y 180.000 líneas; inspección de lotes 1,2 M y 2.400 lotes). Cada una se reparte entre los cuatro productos según lo que consumen. A la derecha, el costo asignado: Galletas 2,25 M, Pastas 2,17 M, Salsas 1,73 M y Bebidas en polvo 2,85 M, que por volumen serían 0,90 M.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-3))

El ABC tradicional exige **entrevistar** a los equipos para saber cuánto tiempo dedica cada uno a cada actividad, y se vuelve caro de mantener. **Robert Kaplan** y **Steven Anderson** propusieron una versión más simple en «Time-Driven Activity-Based Costing» (*Harvard Business Review*, noviembre de 2004): el **TDABC** (*Time-Driven ABC*, ABC por tiempo). En lugar de preguntar cuánto tiempo toma todo, se calcula la **tasa de capacidad** (costo del recurso ÷ minutos prácticos disponibles) y se escribe una **ecuación de tiempo** para cada actividad, con los factores que la alargan o acortan. Con la preparación de pedidos: 1,8 M ÷ 900.000 minutos = **2,00 USD por minuto**, y la ecuación «4 minutos por línea + 2 minutos si hay unidades sueltas» da 440.000 minutos para Bebidas en polvo, que cuestan 880.000 USD.

*Diagrama: **TDABC con el picking de Alimentos Ejemplo.** Tres pasos: la tasa de capacidad (1,8 M ÷ 900.000 minutos prácticos = 2,00 USD por minuto), la ecuación de tiempo (4 minutos por línea más 2 minutos si hay unidades sueltas) y el costo (minutos × tasa). Ejemplo de Bebidas en polvo: 80.000 líneas × 4 + 60.000 líneas con unidades sueltas × 2 = 440.000 minutos × 2,00 = 880.000 USD.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-4))

> **Laboratorio interactivo: Costeo tradicional contra ABC**
>
> Reparte los 9,0 millones de costo fijo de Alimentos Ejemplo por volumen o por actividad y mira qué producto deja de ser rentable. Mueve los cambios de línea de Bebidas en polvo y ve cómo cambia su margen.
>
> Productos y consumos: supuestos de este capítulo, armados para que la suma cuadre con el modelo de referencia (contribución 49,0 M, costo fijo 9,0 M, margen 40,0 M). Con 300 cambios de Bebidas, el total de cambios es 600; al mover el deslizador, el total cambia con él.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-lab-1

### Práctica (en la terminal): Repartir el costo fijo por volumen, por ABC y por TDABC

El programa `cap06/abc.py` reproduce las tablas de este capítulo con aritmética decimal. Desde la carpeta `evi-ejemplo` (el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) explica cómo obtenerla):

```
# Windows
python -m cap06.abc
python -m cap06.abc 600

# macOS y Linux
python3 -m cap06.abc
python3 -m cap06.abc 600
```

1. Mira la primera tabla: la contribución por producto suma 49.000.000,00.
2. Compara las tres columnas de margen: por volumen, por ABC y por TDABC. La fila de Bebidas en polvo pasa de 1.700.000,00 a −250.000,00 (ABC) y −330.000,00 (TDABC).
3. Corre el segundo comando: 600 cambios de línea para Bebidas. Su margen por ABC baja a −650.000,00, y el de los demás productos sube.

**Qué observar:** el total de 40.000.000,00 no cambia en ninguna columna. Eso es la señal de que el método **reparte** y no inventa. Y mira cuánto se mueve el margen de un producto solo con cambiar un consumo (los cambios de línea): la decisión de «retirar el producto» depende de cómo se reparte.

**Una advertencia:** que Bebidas en polvo tenga margen negativo por ABC no significa que retirarla suba el EBITDA. Su **contribución** es 2,6 M positiva. Si se retira, se pierden esos 2,6 M y los 9,0 M de costo fijo siguen ahí (salvo que de verdad desaparezcan cambios de línea, picking y lotes). El ABC dice dónde **reparar el proceso**: bajar los 300 cambios de línea, por ejemplo con lotes más largos, antes que dónde cerrar.

## Del proceso al KPI y del KPI a la cuenta: el triángulo que conecta operación y finanzas

Con los tres elementos se forma un **triángulo**. El **proceso** (negociar contratos) **produce** un **KPI** (el costo unitario de material). El KPI se conecta con una **cuenta** del estado de resultados por una **fórmula**: materiales = unidades × costo unitario. Y la cuenta, a su vez, es el **costo** que consume el proceso. En el modelo de referencia, bajar el costo de 13,50 a 12,15 USD mueve el costo de ventas de 60,0 M a 57,3 M y el EBITDA de 20,0 M a 22,7 M (+US$2.700.000).

Pero no todos los procesos cierran el triángulo. Los otros dos de Compras (abastecimiento y compra) tienen KPI observados (ahorro realizado, entrega del proveedor) y, en el modelo de referencia, **no tienen fórmula** que los una a una cuenta: el árbol los muestra como **«No cuantificado»**. Es la misma lógica de RR.HH.: la rotación del personal sí tiene fórmula (1.000 empleados × rotación × costo de reemplazo de 10.000 USD): bajar la rotación de 20 % a 15 % vale +US$500.000, mientras la productividad por empleado equivalente de tiempo completo (FTE, *full-time equivalent*) queda sin cifra. **Un proceso sin triángulo cerrado puede ser importante; solo que el árbol aún no sabe cuánto.**

*Diagrama: **El triángulo de Compras.** En la cima, el proceso (negociación, `PROC.PROCUREMENT.NEGOTIATION`); abajo a la izquierda, el KPI (`KPI.PROCUREMENT.MATERIAL_UNIT_COST`, de 13,50 a 12,15 USD); abajo a la derecha, la cuenta (materiales en el costo de ventas, −2,7 M). El proceso produce el KPI, el KPI se une a la cuenta con una fórmula y la cuenta es el costo que consume el proceso. Una nota recuerda que los otros dos procesos de Compras quedan «No cuantificado».* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-5))

> **Laboratorio interactivo: Del proceso a la cuenta**
>
> Elige un proceso de Compras o de RR.HH. y sigue sus KPI hasta la línea del estado de resultados que mueven. Verás cuáles cierran el triángulo, con su valor en dólares, y cuáles quedan «No cuantificado».
>
> Los procesos y KPI vienen del catálogo de ejemplo. El deslizador va de la base (0) a la meta del catálogo (100). Los valores en dólares coinciden con el modelo de referencia (capítulos 2 y 3).
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-lab-2

## Minería de procesos: medir el proceso real con los registros de los sistemas

Hasta aquí el proceso es **el que se diseñó**. La **minería de procesos** (*process mining*) mide **el que ocurre**: toma los registros de los sistemas (el ERP, o *Enterprise Resource Planning*, sistema de planificación de recursos empresariales; compras; atención) y reconstruye el flujo real. Cada fila del registro dice tres cosas: de qué caso se trata (un pedido), qué actividad ocurrió y cuándo. Al unir las filas se obtiene un **mapa** con los caminos reales, cuántos casos siguen cada uno y cuánto tardan. La comunidad académica que lo desarrolló mantiene un portal público (processmining.org) con definiciones y herramientas libres.

En **Alimentos Ejemplo**, el proceso diseñado de compras es una línea recta (solicitar, aprobar, emitir la orden, recibir, facturar, pagar). El registro puede mostrar que una parte de los pedidos se factura antes de recibir la mercancía o que algunos se emiten antes de aprobarse. Cada desvío se mide: tiempo de ciclo, repeticiones, esperas. Es la fuente de un KPI como «tiempo de compra», y de los **datos** que el capítulo [15](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html) estudia en la capa semántica.

*Diagrama: **De los registros al mapa del proceso real.** A la izquierda, un registro de eventos de compras con tres pedidos (cada fila: pedido, actividad, hora), cifras ilustrativas. A la derecha, el mapa que sale de unirlas: crear solicitud, aprobar, emitir orden, recibir mercancía, registrar factura y pagar, con un desvío frecuente (facturar antes de recibir). Una nota dice qué agrega el mapa al diseño: desvíos, esperas y repeticiones que se pueden medir.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html#06-diagrama-6))

> **En la práctica.** Los registros de eventos se obtienen de los mismos sistemas que ya existen (compras, almacén, atención). Existen herramientas comerciales y de código abierto de minería de procesos; el curso de [sistemas ERP](https://aaramirez.github.io/sistemas-erp/) explica de dónde salen esos datos. Una advertencia: el mapa solo ve lo que el sistema registra; lo que pasa por teléfono o en una hoja de cálculo es invisible.

La idea clave: **Un indicador se mejora en un proceso, y un proceso consume costos: el árbol de valor necesita los tres para ser accionable.**

### Pruébate

- **¿Cuáles son las actividades primarias y de apoyo de Porter?**
  Respuesta: Primarias: logística de entrada, operaciones, logística de salida, marketing y ventas, y servicio. De apoyo: aprovisionamiento, desarrollo de tecnología, gestión de recursos humanos e infraestructura de la empresa.
- **Si el PCF cambia la numeración entre versiones, ¿qué dato usarías para enlazar tu proceso con él?**
  Respuesta: El identificador único del elemento, no el número jerárquico.
- **¿Por qué el ABC no cambia el total de 40.000.000 de margen?**
  Respuesta: Porque solo reparte los mismos 9,0 M de costo fijo de otra manera; no crea ni destruye costo.
- **Bebidas en polvo tiene margen ABC de −250.000 pero contribución de +2.600.000. ¿Retirarla sube el EBITDA?**
  Respuesta: No, mientras los costos fijos asignados sigan existiendo: se perderían los 2,6 M. El ABC señala dónde arreglar el proceso.
- **¿Por qué `PROC.PROCUREMENT.SOURCING` queda «No cuantificado»?**
  Respuesta: Porque su KPI (ahorro realizado) es observado y no tiene fórmula que lo una a una cuenta del modelo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **costeo directo** (*direct costing*) y en qué se distingue del costeo por absorción?
   Pista: busca «variable costing vs absorption costing».
2. ¿Qué es la **teoría de restricciones** (*Theory of Constraints*) y cómo cambia el análisis de qué producto retirar?
   Pista: busca «throughput accounting Goldratt».
3. ¿Qué es un **gemelo digital de la organización** (*digital twin of an organization*) y cómo usa la minería de procesos?
   Pista: busca «digital twin of an organization».
4. ¿Qué formato estándar se usa para intercambiar registros de eventos entre herramientas de minería de procesos?
   Pista: busca «XES event log standard».

### Para saber más

- [Wikipedia: cadena de valor (inglés)](https://en.wikipedia.org/wiki/Value_chain) · referencia
- [Harvard Institute for Strategy and Competitiveness: la cadena de valor de Porter (inglés)](https://www.isc.hbs.edu/strategy/business-strategy/Pages/the-value-chain.aspx) · referencia
- [APQC: introducción al Process Classification Framework, PDF (inglés)](https://www.apqc.org/sites/default/files/files/PCF%20Collateral/Intro%20to%20PCF%20-%20FINAL.pdf) · referencia
- [APQC PCF versión 6.0 entre industrias, PDF de 2012 (inglés)](https://dspace.uevora.pt/rdpc/bitstream/10174/20829/1/APQC_K03785_PCF_Cross_Industry_v6_July2012.pdf) · referencia
- [HBR: «Measure Costs Right: Make the Right Decisions», Cooper y Kaplan, 1988 (inglés)](https://store.hbr.org/product/measure-costs-right-make-the-right-decisions/88503) · artículo
- [HBR: «Time-Driven Activity-Based Costing», Kaplan y Anderson, 2004 (inglés)](https://hbr.org/2004/11/time-driven-activity-based-costing) · artículo
- [Harvard Business School Working Knowledge: añadir el tiempo al ABC (inglés)](https://www.library.hbs.edu/working-knowledge/adding-time-to-activity-based-costing) · lectura
- [Wikipedia: costeo basado en actividades (inglés)](https://en.wikipedia.org/wiki/Activity-based_costing) · referencia
- [Process Mining: portal de la comunidad académica (inglés)](https://www.processmining.org/) · referencia

---

# Metodologías para construir el árbol: de arriba abajo, de abajo arriba y en talleres

*Valeria Saavedra ya sabe qué quiere: un árbol de valor para Alimentos Ejemplo. Lo que no sabe es por dónde empezar. Este capítulo muestra los caminos para levantarlo en una empresa real (de arriba abajo, de abajo arriba o híbrido), el catálogo de indicadores con su ficha técnica, el diccionario que evita que dos áreas llamen igual a cosas distintas y los errores que arruinan un árbol, empezando por la ley de Goodhart.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html.

Hasta aquí el curso mostró árboles terminados. Construir uno en una empresa es otro oficio: hay que decidir por dónde empezar, quién participa, qué se anota de cada indicador y cómo se evita que la medición misma estropee lo medido. En **Alimentos Ejemplo**, **Valeria Saavedra** tiene 200 **KPI** (*key performance indicators*, indicadores clave de desempeño) repartidos en 20 áreas y quiere un árbol que llegue al **EBITDA** (utilidad antes de intereses, impuestos, depreciación y amortización) de 20,0 millones. El camino que elija decide si en seis meses tiene un modelo que usan las áreas o una lámina bonita que nadie abre.

> **Imagínalo así.** Construir un árbol de valor se parece a levantar el plano de una casa que ya está habitada. Puedes **medir desde el techo** hacia abajo (el plano general, y luego cada cuarto), o **desde las habitaciones** hacia arriba (lo que cada habitante ya tiene y sabe), o las dos cosas a la vez. Pero al final los vecinos tienen que reconocer su cuarto en el plano: si el plano no se discute con ellos, nadie lo usa.

## De arriba abajo: partir del estado de resultados y bajar hasta la operación

El camino **de arriba abajo** (*top-down*) empieza por el **estado de resultados**: EBITDA = ingresos − **COGS** (*cost of goods sold*, costo de ventas) − **OPEX** (*operating expenses*, gastos operativos), con 20,0 M = 100,0 M − 60,0 M − 20,0 M. Cada rama se divide con fórmulas que cierran (ingresos = unidades × precio; unidades = clientes × frecuencia × unidades por pedido) hasta llegar a los **inductores** (*drivers*), los números que un equipo puede mover. Los capítulos [2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html) y [3](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html) son este camino.

Sus ventajas: es **rápido** (en pocos días hay un tronco), es **coherente con finanzas** (las cuentas son las que son) y garantiza que todo cierra. Su riesgo: nace en finanzas y puede **ignorar lo que la operación ya mide**. Un tronco perfecto cuyos inductores nadie reconoce se convierte en un ejercicio de escritorio.

## De abajo arriba: partir de los procesos y los indicadores que ya existen

El camino **de abajo arriba** (*bottom-up*) parte de lo que la empresa ya tiene: los procesos y sus KPI. En Alimentos Ejemplo, los 200 KPI funcionales (80 estratégicos y 120 diagnósticos) y los 60 procesos del catálogo. Se sube desde cada indicador hasta preguntar: «¿qué cuenta mueve?». Aprovecha el trabajo hecho y cada dueño reconoce sus números desde el primer día.

Su riesgo es el **bosque**: 200 indicadores sin conexión a una cuenta, donde casi todo parece importante. Cuando preguntas «¿cuánto vale mejorar este?», la respuesta es «no cuantificado», y eso, como se vio en el capítulo [6](https://aaramirez.github.io/arboles-de-valor/06-procesos-y-costos.html), le pasa a más de uno aun en un buen árbol.

*Diagrama: **Tres caminos para levantar un árbol.** De arriba abajo: parte del estado de resultados (EBITDA = ingresos − COGS − OPEX) y baja hasta los inductores; es rápido y coherente con finanzas, pero puede ignorar lo que la operación ya mide. De abajo arriba: parte de los 200 KPI y los procesos que ya existen y sube hasta una cuenta; aprovecha lo que hay, pero tiende a un bosque sin conexión con las cuentas. Híbrido: tronco financiero de arriba abajo y ramas de los dueños de abajo arriba, con talleres para encontrarse.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-1))

## El camino híbrido y los talleres con los dueños de cada área

Lo que recomienda este curso es el camino **híbrido**: finanzas construye el **tronco** de arriba abajo (EBITDA y sus ramas principales) y cada área aporta su **rama** de abajo arriba, con los indicadores que sus dueños realmente usan. Los dos extremos se encuentran en los **talleres**: sesiones de trabajo de una o dos horas con el dueño de cada área, en las que se contesta, en este orden:

1. ¿Cuáles son los **cuatro indicadores** que mejor cuentan cómo va su área? (El catálogo de ejemplo exige cuatro estratégicos y seis diagnósticos por área.)
2. ¿Qué **proceso** produce cada uno y quién es su **dueño**?
3. ¿Con qué **cuenta** o inductor del tronco se conecta cada uno: por fórmula, por relación estimada o solo por descripción?
4. ¿Qué **cuesta** y cuánto tarda conseguir el dato?

Los talleres cumplen dos funciones que ningún software cumple. La primera es técnica: salen las fichas. La segunda es **política**: el dueño que participó defiende su rama, y el que la recibió ya hecha, no. Un árbol se construye **con** los dueños de cada rama, no **para** ellos.

*Diagrama: **El ciclo de construcción con talleres.** Seis pasos: (1) alcance y tronco financiero con finanzas, (2) taller con cada área para elegir sus cuatro indicadores estratégicos, (3) fichas técnicas con dueño y fórmula, (4) validación del catálogo, que rechaza lo incompleto, (5) calibración de pesos y relaciones con datos y (6) publicar y mantener con revisión periódica. Del paso 6 se vuelve al 2: cambia la estrategia, cambia una rama.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-2))

## La ficha técnica de un indicador

Un indicador que solo tiene nombre no sirve: «rotación» puede significar mensual o anual, de toda la empresa o solo de planta, con o sin practicantes. La **ficha técnica** (*metric card*) es el contrato de cada indicador. En el catálogo de ejemplo, la ficha incluye: **identificador** (único y estable), **nombre**, **fórmula**, **unidad**, **dueño** (un rol, no una persona), **fuente** (de dónde sale el dato), **periodicidad** (con qué frecuencia se mide), **agregación** (cómo se resume en el tiempo: suma, promedio, último valor), **dirección** (maximizar o minimizar) y **umbrales** (cuánto se considera malo, *bad*, y cuánto la meta, *target*).

La ficha del **WAPE** (*Weighted Absolute Percentage Error*, error porcentual absoluto ponderado) de demanda es un ejemplo. Su fórmula es Σ|real − pronóstico| ÷ Σ real: si la suma de los errores absolutos es 31 y la venta real total es 100, el WAPE es 31 %. Es del área de demanda, su dueño es el rol `ROL.DEMAND`, se mide cada mes, se promedia, **menos es mejor** y los umbrales son: malo 0,40, meta 0,20 y línea base 0,31.

*Diagrama: **Ficha técnica de `KPI.DEMAND.WAPE`.** Identificador, nombre (WAPE, error porcentual absoluto ponderado), fórmula Σ|real − pronóstico| ÷ Σ real, unidad (razón), dueño (`ROL.DEMAND`), fuente (`SRC.SEED`, datos sintéticos del ejemplo), frecuencia mensual, agregación promedio, dirección minimizar, umbrales (malo 0,40, meta 0,20, base 0,31) y proceso (`PROC.DEMAND.REPLENISHMENT`). Una nota: sin dueño, unidad o dirección, el catálogo la rechaza.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-3))

> **Laboratorio interactivo: Ficha técnica en vivo**
>
> Completa la ficha del WAPE campo por campo y el validador marca qué falta para que entre al catálogo. También puedes llenarla con un ejemplo completo o vaciarla para ver cada rechazo.
>
> Reglas del validador del catálogo de ejemplo: dueño, unidad y dirección obligatorios; el identificador no puede repetirse (ya existen, por ejemplo, `KPI.DEMAND.WAPE` y `KPI.SALES.VOLUME`); y en un estratégico, *bad* y *target* deben ser distintos y apuntar en el sentido de la dirección.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-lab-1

El catálogo de Alimentos Ejemplo **rechaza** un indicador propuesto si no tiene dueño, unidad o dirección, o si su identificador ya existe. Es la práctica del capítulo, y el validador lo hace de verdad.

### Práctica (en la terminal): Validar el catálogo y mirar una ficha

Desde la carpeta `evi-ejemplo` (el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) explica cómo obtenerla), corre el validador y después imprime la ficha del WAPE con el programa nuevo del capítulo:

```
# Windows
python -m evi catalogo --validar
python -m cap07.ver_ficha KPI.DEMAND.WAPE

# macOS y Linux
python3 -m evi catalogo --validar
python3 -m cap07.ver_ficha KPI.DEMAND.WAPE
```

1. Lee la primera parte de la salida: 20 áreas, 200 KPI funcionales únicos (80 estratégicos y 120 diagnósticos) y 60 procesos, validación del catálogo: OK.
2. Lee la segunda: cinco KPI propuestos y cinco **rechazados**. Anota el motivo de cada uno.
3. Corre el segundo comando y compara la ficha impresa con la del diagrama. La fórmula del diagrama es **explicativa**: la ficha impresa no la trae, y en cambio agrega el tipo (observado o de entrada), si el indicador es estratégico y su peso en puntos base.
4. Prueba un identificador que no existe (por ejemplo `KPI.DEMAND.NO_EXISTE`) y lee el mensaje.

**Qué observar:** el validador rechaza `KPI.SALES.CHURN_RISK_INDEX` (sin dueño), `KPI.MARKETING.SOCIAL_ENGAGEMENT` (sin unidad), `KPI.PRICING.PRICE_PERCEPTION` (sin dirección), `KPI.OPS.GENERAL_EFFICIENCY` (sin dueño y sin unidad) y `KPI.SALES.VOLUME` (identificador duplicado). Ninguno de los cinco es un mal indicador por su nombre; es que **a ninguno se le puede pedir cuentas**: sin dueño nadie responde, sin unidad no se puede comparar, sin dirección no se sabe si subir es bueno.

## El diccionario de indicadores: nombres calificados

Cuando la empresa crece, dos áreas usan la misma palabra para cosas distintas. «Productividad» es **unidades por hora** en la planta y **dólares por empleado** en recursos humanos. Si ambas aparecen como «Productividad» en un reporte, alguien suma o compara lo que no se puede. El **diccionario de indicadores** da a cada uno un **nombre calificado**: `KPI.ÁREA.NOMBRE`, con una sola definición por identificador. El catálogo de ejemplo usa `KPI.HR.FTE_PRODUCTIVITY` (dólares por empleado equivalente de tiempo completo, FTE) y, para planta, `KPI.PRODUCTION.UNITS_PER_HOUR` («Unidades por hora», `unit/hour`).

El diccionario es también la **traducción entre marcos**: el KPI del cuadro de mando, el resultado clave del OKR (*Objectives and Key Results*) y la línea del presupuesto (capítulo [5](https://aaramirez.github.io/arboles-de-valor/05-marcos-de-desempeno.html)) apuntan al mismo identificador.

*Diagrama: **El diccionario de nombres calificados.** Producción dice «productividad» y quiere decir unidades por hora; RR.HH. dice «productividad» y quiere decir dólares por empleado equivalente. Cada una se convierte en un nombre calificado: `KPI.PRODUCTION.UNITS_PER_HOUR` (`unit/hour`) y `KPI.HR.FTE_PRODUCTIVITY` (`USD/FTE`), los dos del catálogo. Regla: ÁREA.NOMBRE con una definición por identificador.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-4))

## La ley de Goodhart y las métricas de vanidad

Una vez que un indicador es una meta con premio, la gente se adapta a él. El economista británico **Charles Goodhart** escribió en 1975, sobre política monetaria, que las regularidades estadísticas tienden a fallar cuando se presionan para controlar. La frase popular, «cuando una medida se convierte en objetivo, deja de ser una buena medida», la formuló la antropóloga **Marilyn Strathern** en 1997, y el nombre «ley de Goodhart» se difundió en los años noventa. Más allá de quién la dijo primero, el hecho es sencillo: **un indicador usado para controlar deja de medir lo que medía**.

Las **métricas de vanidad** (*vanity metrics*) son la versión barata: cifras que suben fácil y se muestran bien (seguidores, descargas, visitas) pero no se conectan con el estado de resultados. Un buen antídoto es el propio árbol: si un indicador no llega a una cuenta ni a un inductor, hay que preguntar para qué sirve.

Un ejemplo con un **call center** (modelo ilustrativo de este capítulo, no datos de una empresa; el curso de [call center](https://aaramirez.github.io/call-center/) estudia estas medidas a fondo). Se premia al equipo por reducir el **tiempo medio de atención** (AHT, *average handling time*): de 10,0 minutos a 6,5, un 35 % menos. La **resolución en el primer contacto** (FCR, *first contact resolution*) cae de 80 % a 50 %, porque los agentes cortan llamadas, y el cliente vuelve a llamar. El costo por caso **resuelto** sube de US$7,50 a US$7,80. La medida premiada mejoró y el resultado empeoró.

*Diagrama: **Goodhart en un call center (modelo ilustrativo).** Sin premio por tiempo: tiempo medio de 10,0 minutos, resolución en el primer contacto 80 % y costo por caso resuelto US$7,50. Con premio total por tiempo: 6,5 minutos, 50 % y US$7,80. La medida premiada mejora 35 %; la resolución cae 30 pp y el costo por caso sube.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-5))

> **Laboratorio interactivo: Goodhart en acción**
>
> Premia al call center por tiempo de atención y mira qué pasa con la resolución en el primer contacto, el costo por caso y la retención de clientes. Después agrega una segunda medida al premio y compara.
>
> Modelo ilustrativo de este capítulo, no datos de una empresa: sin premio, el tiempo es 10,0 minutos, la resolución 80 %, la retención 88 % y cada minuto cuesta US$0,60. Los efectos son supuestos, hechos para ver el mecanismo.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-lab-2

La defensa no es dejar de medir, sino **medir en pares**: el indicador de eficiencia (tiempo) junto con el de resultado (resolución). El árbol ayuda porque obliga a ligar cada indicador con la cuenta que debería mover.

## El primer árbol en una hoja de cálculo, y el momento en que la hoja deja de alcanzar

El primer árbol casi siempre vive en una **hoja de cálculo**, y está bien: es la forma más barata de aprender. Una hoja sirve mientras el árbol es pequeño, hay un solo autor y pocos escenarios. Deja de alcanzar cuando aparecen cinco señales: **varias versiones** circulando, **más de un autor** editando a la vez, **fórmulas que nadie se atreve a tocar**, necesidad de **historial y aprobaciones** y escenarios que hay que **comparar** muchos a la vez. Entonces conviene una plataforma que dé versión única, permisos, validación del catálogo y cálculo reproducible. En el curso, esa plataforma de referencia es **EVI**, cuya especificación estudiamos en la cuarta parte (capítulo [17](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html)); el [curso de finanzas](https://aaramirez.github.io/finanzas/temario.html) (en preparación) trata los modelos financieros.

*Diagrama: **Cuándo deja de alcanzar la hoja.** La hoja sirve con un árbol pequeño, un autor y pocos escenarios. Las cinco señales de cambio: varias versiones circulando, más de un autor editando, fórmulas que nadie se atreve a tocar, historial y aprobaciones, y muchos escenarios por comparar. Una plataforma agrega versión única, permisos, validación del catálogo, trazabilidad y cálculo reproducible. Regla: empieza en la hoja y cambia cuando las señales aparezcan, no antes.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html#07-diagrama-6))

> **En la práctica.** Lo que una hoja de cálculo no puede hacer bien es **rechazar** un indicador incompleto: cualquiera puede escribir una fila sin dueño. Por eso las plataformas de planificación y de gestión del desempeño del mercado (SAP Analytics Cloud, Anaplan y otras) incluyen validaciones y flujos de aprobación; y por eso, en el catálogo de ejemplo, el validador es una parte del contrato. Son ejemplos del mercado, no una recomendación.

La idea clave: **Un árbol se construye con los dueños de cada rama, no para ellos: el catálogo con fichas técnicas es el contrato entre las áreas y finanzas.**

### Pruébate

- **¿Cuál es el riesgo del camino de arriba abajo y cuál el del camino de abajo arriba?**
  Respuesta: De arriba abajo: ignorar los indicadores que la operación ya usa. De abajo arriba: un bosque de indicadores sin conexión con las cuentas.
- **¿Qué campos de la ficha técnica hacen que el validador rechace un indicador propuesto?**
  Respuesta: Falta de dueño (responsable), de unidad o de dirección, y un identificador repetido.
- **¿Por qué «productividad de planta» y «productividad administrativa» necesitan nombres calificados?**
  Respuesta: Porque miden cosas distintas (unidades por hora y dólares por empleado) y sumarlas o compararlas sin calificar produce reportes confusos.
- **Un call center baja su tiempo medio de atención de 10,0 a 6,5 minutos y su resolución cae de 80 % a 50 %. ¿Qué ley describe esto?**
  Respuesta: La ley de Goodhart: el indicador se convirtió en meta y dejó de medir lo que medía; el costo por caso resuelto subió de US$7,50 a US$7,80.
- **¿Cuál de estas es señal de que la hoja de cálculo dejó de alcanzar: tres personas editan a la vez, un solo autor, un árbol de 20 nodos?**
  Respuesta: Que tres personas editen a la vez. Un autor y 20 nodos son casos donde la hoja aún sirve.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un indicador **adelantado** (*leading*) frente a uno **rezagado** (*lagging*), y cuál conviene vigilar en cada nivel del árbol?
   Pista: busca «leading vs lagging indicators».
2. ¿Qué es el **gobierno de datos** (*data governance*) y quién debería ser el dueño de un indicador compartido por dos áreas?
   Pista: busca «data governance owner steward».
3. ¿Qué es la **ley de Campbell** y en qué se parece a la de Goodhart?
   Pista: busca «Campbell's law».
4. ¿Qué es un **comité de cambios** de un modelo (*model change board*) y por qué ayuda cuando muchos autores editan un árbol?
   Pista: busca «model governance change control».

### Para saber más

- [Wikipedia: ley de Goodhart (inglés)](https://en.wikipedia.org/wiki/Goodhart%27s_law) · referencia
- [Wikipedia: indicador clave de desempeño (inglés)](https://en.wikipedia.org/wiki/Key_performance_indicator) · referencia
- [IBM: qué es la gestión del desempeño empresarial (inglés)](https://www.ibm.com/think/topics/enterprise-performance-management) · referencia
- [Microsoft Learn: el visual de árbol de descomposición de Power BI (inglés)](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree) · referencia
- [Amplitude: cómo elegir una buena métrica estrella (inglés)](https://amplitude.com/blog/good-bad-north-star-metric) · lectura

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

---

# El score: normalizar, ponderar y lidiar con datos faltantes

*Valeria Saavedra quiere una sola nota para el desempeño de Alimentos Ejemplo, pero sus indicadores se miden en unidades, dólares, razones y días. Este capítulo muestra cómo cada indicador se lleva a una escala de 0 a 100 con un umbral malo y un objetivo, cómo se promedian las notas por área y por empresa, qué se hace cuando falta un dato y por qué un score es una convención acordada y no una medida del valor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/09-el-score.html.

El comité de Alimentos Ejemplo ya sabe qué pesa cada área ([capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html)). Ahora Valeria Saavedra, la directora financiera, necesita la nota: ¿cómo va la empresa, de 0 a 100? El problema es que Ventas mide **unidades** (2.000.000), conversión como **razón** (0,24), ticket en **dólares por pedido** (100) y Compras mide **dólares por unidad** (13,50). No se pueden promediar. Este capítulo responde la pregunta de la empresa: **¿cómo se convierte cada indicador en una nota comparable, cómo se agregan las notas y qué se publica cuando falta un dato?**

*Este capítulo usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) y en su `README.md`). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

## La nota del colegio: llevar indicadores con unidades distintas a una misma escala

> **Imagínalo así.** Una estudiante saca 14 sobre 20 en matemáticas y 8,5 sobre 10 en historia. ¿En cuál le fue mejor? Para compararlas se lleva cada nota a una escala común: 14/20 es 70 sobre 100 y 8,5/10 es 85 sobre 100. Ahora sí se pueden promediar. Un indicador de la empresa necesita lo mismo, con una diferencia: nadie dice «sobre cuánto» está el volumen de ventas. Hay que acordar dos puntos de la regla: cuánto es una nota cero (**el umbral malo**) y cuánto es una nota cien (**el objetivo**). Entre los dos, la nota crece en línea recta.

El **score** (*scorecard score*, puntaje o nota) de un indicador es su posición, de 0 a 100, entre un umbral malo y un objetivo. Los cuatro indicadores de Ventas de Alimentos Ejemplo muestran el efecto: cada uno tiene su unidad y todos terminan en la misma escala.

*Diagrama: **Cuatro unidades, una escala.** Cuatro filas, una por indicador de Ventas, con su valor, su umbral malo (*bad*) y su objetivo (*target*) a la izquierda, y una barra de 0 a 100 a la derecha. Volumen vendido: 2.000.000 unidades, malo 1.600.000, objetivo 2.200.000, nota 66,67. Conversión comercial: 0,24, malo 0,18, objetivo 0,30, nota 50,00. Ticket neto: 100 dólares por pedido, malo 80, objetivo 110, nota 66,67. Ventas por empleado comercial: 480.000 dólares, malo 400.000, objetivo 560.000, nota 50,00. Debajo, la nota sirve para ordenar y promediar, pero ya no dice «unidades» ni «dólares».* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-1))

Una nota de 66,67 no es una probabilidad ni un porcentaje de cumplimiento del objetivo: es la **posición en la regla** que alguien acordó. Por eso un score es una convención y no una medida del valor, algo que conviene repetir al final del capítulo.

## La fórmula con umbral malo (`bad`) y objetivo (`target`), y el recorte entre 0 y 100

La nota de un indicador con valor actual $x$ es:

$$
\text{score} = \operatorname{clamp}\!\left(100 \times \frac{x - \text{bad}}{\text{target} - \text{bad}},\ 0,\ 100\right)
$$

En palabras: **qué fracción del camino entre el umbral malo y el objetivo ya se recorrió, por cien, y si se pasó de los extremos se deja en 0 o en 100.** La función `clamp` (recortar) devuelve el valor si está entre 0 y 100, 0 si es menor y 100 si es mayor.

Con el volumen de Alimentos Ejemplo, el umbral malo es 1.600.000 unidades y el objetivo, 2.200.000. El valor actual es 2.000.000:

1. Lo recorrido: 2.000.000 − 1.600.000 = 400.000.
2. El camino total: 2.200.000 − 1.600.000 = 600.000.
3. La fracción: 400.000 / 600.000 = 0,6667, que por cien da **66,67**.

La conversión (0,24, malo 0,18, objetivo 0,30) da (0,24 − 0,18) / (0,30 − 0,18) = 0,06 / 0,12 = 0,5, o sea **50,00**.

*Diagrama: **La regla entre el umbral malo y el objetivo.** Una recta horizontal con tres marcas: el umbral malo a la izquierda (1.600.000 unidades, nota 0), el valor actual en el medio (2.000.000, nota 66,67) y el objetivo a la derecha (2.200.000, nota 100). A la izquierda del umbral malo, un tramo achurado indica que la nota se queda en 0 (por ejemplo, 1.500.000 daría −16,67 y se recorta a 0). A la derecha del objetivo, otro tramo indica que se queda en 100 (2.300.000 daría 116,67 y se recorta a 100, con 16,67 de **sobrecumplimiento** (*overachievement*, lo que se pasa del objetivo) que se muestra aparte). Debajo, la cuenta paso a paso.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-2))

El recorte tiene una razón de fondo. Sin él, una caída muy fuerte del volumen daría una nota de −300 y arrastraría el promedio del área mucho más allá de lo que la gerencia quiso decir con «malo». Y un resultado excelente en un indicador no puede tapar más de lo que su peso permite: con el tope de 100, cada indicador aporta como máximo su peso.

Dos condiciones deben cumplirse al definir un indicador: el umbral malo y el objetivo **tienen que ser distintos** (si no, la fórmula divide por cero) y **coherentes con la dirección** del indicador. Los dos son decisiones de gestión, igual que los pesos: el umbral malo no es «lo peor que ha pasado» sino el punto a partir del cual la dirección considera que el indicador no aporta nada.

*Esta sección tiene código; si no programas, lee el párrafo anterior y salta al laboratorio.* La fórmula completa cabe en cuatro líneas de `score.py`, y devuelve también el sobrecumplimiento:

```
def puntaje(actual, bad, target):
    bruto = 100 * (actual - bad) / (target - bad)
    score = max(Decimal(0), min(bruto, Decimal(100)))
    return score, max(Decimal(0), bruto - 100)
```

> **Laboratorio interactivo: Normalizador**
>
> Elige un indicador de Alimentos Ejemplo (volumen, conversión, costo de material o rotación) y mueve el valor actual, el umbral malo y el objetivo. Mira dónde cae la aguja sobre la regla, la cuenta paso a paso, el recorte y el sobrecumplimiento. Con el botón «Invertir dirección» intercambias umbral malo y objetivo y ves qué pasa cuando un indicador de costo se configura al revés.
>
> Alimentos Ejemplo (datos sintéticos): volumen 2.000.000 con malo 1.600.000 y objetivo 2.200.000; conversión 0,24 (0,18 y 0,30); costo de material 13,50 USD/unidad (malo 14,40, objetivo 12,15); rotación 0,20 (malo 0,24, objetivo 0,15). Es la misma fórmula de `score.py`: nota = recortar(100 × (actual − malo) / (objetivo − malo), 0, 100).
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-lab-1

## Indicadores que se quieren bajar: la misma fórmula al revés

Hay indicadores donde menos es mejor: el costo de material, la rotación del personal, los defectos. La fórmula no cambia; lo que cambia es que **el umbral malo es mayor que el objetivo**. Con el costo unitario de material de Alimentos Ejemplo, el umbral malo es 14,40 dólares por unidad, el objetivo es 12,15 y el valor actual es 13,50:

$$
\frac{13{,}50 - 14{,}40}{12{,}15 - 14{,}40} = \frac{-0{,}90}{-2{,}25} = 0{,}40 \quad\Rightarrow\quad 40{,}00
$$

Los dos signos negativos se cancelan y el resultado queda entre 0 y 1, como debe ser. Con la rotación de personal (actual 0,20; malo 0,24; objetivo 0,15) pasa lo mismo: (0,20 − 0,24) / (0,15 − 0,24) = 0,04 / 0,09 = 0,4444, o sea **44,44**. Una sola fórmula sirve para subir y para bajar, y la dirección queda guardada en el propio par `bad` y `target`.

*Diagrama: **La misma fórmula, dos direcciones.** Dos rectas con su escala de 0 a 100. Arriba, un indicador que se quiere subir (volumen): el umbral malo a la izquierda con 0 y el objetivo a la derecha con 100, y la aguja en 66,67. Abajo, un indicador que se quiere bajar (costo unitario de material, en dólares por unidad): el umbral malo a la izquierda con 14,40 y nota 0, y el objetivo, 12,15 con nota 100, a la derecha: en esta recta los valores decrecen de izquierda a derecha; la aguja en 13,50 da 40,00. Una nota recuerda que, al invertir bad y target, un costo que baja sube la nota.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-3))

El peligro de esta elegancia es el error silencioso: si alguien configura un costo con el umbral malo **menor** que el objetivo, la fórmula sigue funcionando y premia los costos altos. Por eso la especificación pide que el umbral malo y el objetivo sean coherentes con la dirección, y por eso el catálogo de `evi-ejemplo` guarda la dirección (`maximize` o `minimize`) y se valida contra ella. En el laboratorio anterior puedes provocarlo con el botón «Invertir dirección».

Hay un dato de gestión escondido en estas notas: el costo de material saca 40,00 y la rotación 44,44, los dos por debajo de 45. Esa es exactamente la regla que usará el diagnóstico del [capítulo 22](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html) para decidir qué indicadores merecen atención.

### Práctica (en la terminal): Una nota de un indicador

Vas a calcular el score de un indicador de costo, el de material, con distintos valores actuales, con un programa pequeño que usa la misma función `puntaje` del motor. Está en `cap09/normalizador.py`.

```
# Windows
python -m cap09.normalizador

# macOS y Linux
python3 -m cap09.normalizador
```

La salida es una tabla con siete filas, tres del volumen y cuatro del costo de material. Para probar un valor tuyo, escribe el KPI y el valor actual:

```
# Windows
python -m cap09.normalizador KPI.PROCUREMENT.MATERIAL_UNIT_COST 12.80

# macOS y Linux
python3 -m cap09.normalizador KPI.PROCUREMENT.MATERIAL_UNIT_COST 12.80
```

1. En la fila de 13,50 el score debe ser 40,00: compáralo con la cuenta de la sección «Indicadores que se quieren bajar».
2. Mira las filas de 12,15 y de 11,80: ¿qué score tienen y cuánto es el sobrecumplimiento de cada una?
3. Mira la fila de 15,00 (peor que el umbral malo): ¿qué score tiene y por qué no es negativo?

**Qué observar:** 12,15 es justo el objetivo y da 100,00; 11,80 es mejor que el objetivo y también da 100,00, con 15,56 puntos de sobrecumplimiento que se informan aparte. El valor de 15,00, peor que el umbral malo, se recorta a 0,00. Con el valor de 12,80 la nota sale en 71,11: la regla funciona igual para indicadores que se quieren subir y que se quieren bajar.

## Agregar: del indicador al área y del área a la empresa

Con las notas de los indicadores, el área es una **media ponderada** (*weighted average*): cada nota multiplicada por su peso local y todo sumado. Y la empresa es lo mismo un nivel más arriba:

$$
\text{score}_{\text{área}} = \sum_i w_i \cdot \text{score}_i \qquad\qquad \text{score}_{\text{empresa}} = \sum_j W_j \cdot \text{score}_{\text{área } j}
$$

En Ventas, con los pesos del [capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html):

$$
0{,}40 \times 66{,}67 + 0{,}25 \times 50{,}00 + 0{,}20 \times 66{,}67 + 0{,}15 \times 50{,}00 = 26{,}67 + 12{,}50 + 13{,}33 + 7{,}50 = 60{,}00
$$

El área de Ventas obtiene **60,00**. Compras, con sus cuatro indicadores (ahorro realizado 33,33, costo de material 40,00, entrega del proveedor 62,50 y defectos 60,00), obtiene 0,40 × 33,33 + 0,30 × 40,00 + 0,15 × 62,50 + 0,15 × 60,00 = **43,71**. La empresa completa, con las veinte áreas y sus pesos, obtiene **56,00**.

*Diagrama: **Del indicador al área y del área a la empresa.** Tres niveles. Abajo, los cuatro indicadores de Ventas con su nota (66,67; 50,00; 66,67; 50,00) y su peso local (40, 25, 20 y 15 %). En el medio, el área Ventas con nota 60,00 y peso 15 % en la empresa. A la derecha de Ventas, otras tres áreas como ejemplo: Producción 48,20 con 10 %, Compras 43,71 con 10 % y Ciberseguridad 71,55 con 2 %, y una barra que dice «las demás áreas». Arriba, la empresa con 56,00. Una nota recuerda que el peso de cada área en el promedio es el peso estratégico del capítulo 8.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-4))

La contribución de cada área al puntaje de la empresa es su peso por su nota: Ventas aporta 0,15 × 60,00 = 9,00 puntos; Compras, 0,10 × 43,71 = 4,37; Producción, 0,10 × 48,20 = 4,82. Eso ordena la conversación, porque mira los puntos que cada área deja sobre la mesa (100 menos su nota, por su peso): Ventas pierde 0,15 × 40,00 = 6,00; Compras, 0,10 × 56,29 = 5,63; Producción, 0,10 × 51,80 = 5,18. Compras y Producción tienen las notas más bajas, pero Ventas, por su peso de 15 %, es la que más puntos deja sobre la mesa. Entre las 20 áreas, las notas más bajas son Compras (43,71), Producción (48,20) y Recursos humanos (49,49), y la más alta es Ciberseguridad (71,55).

Un promedio **compensa**: una nota excelente en un área sube el puntaje de la empresa aunque otra esté mal. Para lo que no se debe compensar, como el cumplimiento legal o la seguridad, la especificación usa restricciones y no pesos ([capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html)).

## Datos faltantes: cobertura, score provisional y por qué un faltante no es un cero

Es noviembre de 2026 y el sistema no recibió el volumen de ventas del mes: falló una carga de datos. ¿Qué nota tiene Ventas? Hay tres respuestas posibles, y solo una es honesta:

1. **Tratar el faltante como cero.** Se calcula 0,25 × 50 + 0,20 × 66,67 + 0,15 × 50 = **33,33**. Es el error más común. Un dato que no llegó se vuelve un volumen «malo», y se castiga al área por un problema de los datos.
2. **Ignorar el indicador y dividir entre lo que hay.** Se renormaliza: la suma de pesos con dato es 60 % y la nota es 33,33 / 0,60 = **55,56**. Es una estimación razonable, pero no es la nota de Ventas.
3. **Decir las dos cosas.** El score **oficial** queda **incompleto**, se muestra el **provisional** (55,56) y se informa la **cobertura ponderada** (*weighted coverage*, 60 %), que es la parte del peso que tiene dato.

La regla de la especificación es la tercera: **el grupo solo se publica como completo cuando su cobertura es 100 %**; antes de eso, se muestra el provisional rotulado como provisional y su cobertura. Un faltante no es un cero: «no sé» y «es malo» son dos afirmaciones distintas.

*Diagrama: **Tres maneras de tratar un dato que falta.** Tres columnas para el área Ventas sin el volumen. Izquierda, «faltante como cero»: 33,33, el error, marcado con un aviso. Centro, «provisional renormalizado»: 55,56 con cobertura 60 %, marcado como provisional. Derecha, «oficial»: INCOMPLETO hasta que llegue el dato. Debajo, la nota con el dato completo (60,00) como referencia, y una barra con la cobertura ponderada: 60 % con dato, 40 % sin dato. Un renglón aparte explica que, en la empresa, la cobertura es 94 % y el provisional 55,34.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-5))

El faltante en un área viaja hacia arriba: sin el volumen, la empresa tiene un score corporativo **provisional de 55,34** y una cobertura de **94 %** (Ventas pesa 15 % y su volumen, el 40 % de eso: 6 % de la empresa queda sin dato). La empresa también se rotula como incompleta.

Conviene no confundir un dato **faltante** con un indicador **sin peso**. Los indicadores diagnósticos, de los que se habla en la siguiente sección, no tienen peso a propósito (en el modelo su peso es «nulo»); un indicador con peso al que no llegó su valor es un faltante.

> **Laboratorio interactivo: Scorecard de Alimentos Ejemplo**
>
> Quita el dato de un indicador de Ventas o de Compras y mira, en vivo, el score del área, la cobertura ponderada, el score provisional renormalizado y el score oficial, que queda incompleto. Activa la casilla «tratar el faltante como cero» para ver cuánto se equivoca ese atajo, y mira cómo el faltante llega hasta el score de la empresa.
>
> Datos **sintéticos** de Alimentos Ejemplo: las notas de los indicadores de Ventas y Compras salen de su valor, umbral malo y objetivo con la fórmula de `score.py`; las otras 18 áreas entran con su nota completa. Cobertura = parte del peso que sí tiene dato. Provisional = pesos renormalizados sobre lo que hay. Oficial solo con cobertura de 100 %. Con todo completo: Ventas 60,00 y empresa 56,00.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-lab-2

### Práctica (en la terminal): Un dato faltante en el score de Ventas

Vas a mirar el score del área Ventas con todos sus datos y después sin el volumen. Necesitas el proyecto `evi-ejemplo` con una terminal abierta en su carpeta.

```
# Windows
python -m evi score --area ventas
python -m evi score --area ventas --sin KPI.SALES.VOLUME
python -m evi score --corporativo

# macOS y Linux
python3 -m evi score --area ventas
python3 -m evi score --area ventas --sin KPI.SALES.VOLUME
python3 -m evi score --corporativo
```

La segunda salida debe terminar así:

```
Cobertura ponderada: 60.00 %
Score oficial: INCOMPLETO (falta dato de: KPI.SALES.VOLUME)
Score provisional (pesos renormalizados sobre lo que sí hay): 55.56
```

1. En la primera salida, comprueba a mano el 60,00 con los pesos locales y las notas de cada fila.
2. En la segunda, ¿qué cifra queda en la fila del volumen y qué score oficial muestra el sistema?
3. Repite con otro indicador, por ejemplo `--sin KPI.SALES.CONVERSION`. ¿Cómo cambian la cobertura y el provisional? (Debe dar cobertura de 75 % y provisional de 63,33.)
4. En la tercera salida, mira la columna «Estado» y el score corporativo.

**Qué observar:** el sistema nunca inventa un cero. Con el volumen ausente, el score oficial es INCOMPLETO y la cobertura es 60 %: el 40 % del peso del área no tiene dato. El provisional (55,56) se calcula con los pesos renormalizados sobre lo que sí hay. La regla: cuanto menos pesa el indicador que falta, más se acerca el provisional al oficial (60,00), porque queda menos peso sin medir. Sin ventas por FTE (15 %), el provisional es 61,76; sin la conversión (25 %), 63,33.

## Sobrecumplimiento, indicadores diagnósticos sin peso y el peligro de un KPI en dos scores

Tres decisiones de diseño completan el score, y las tres existen para que el número no se deje manipular ni se confunda con otra cosa.

**El sobrecumplimiento va aparte.** Un volumen de 2.300.000 queda en 100 y se informa un sobrecumplimiento de 16,67 puntos. No se le deja «sumar» sobre 100 porque entonces una sola estrella compensaría a un indicador que está mal. Mostrarlo aparte le permite a la gerencia ver el exceso sin que mueva el promedio.

**Los diagnósticos no tienen peso.** Cada área de Alimentos Ejemplo tiene 4 indicadores estratégicos con peso y 6 **diagnósticos** (*diagnostic indicators*) sin peso. En total, 80 estratégicos y 120 diagnósticos. Los diagnósticos explican por qué se mueve un estratégico (por ejemplo, el tiempo de respuesta explica la retención), pero no entran al puntaje. Así el score no se infla con decenas de indicadores y cada **KPI** (*Key Performance Indicator*, indicador clave) con peso tiene una razón explícita. Un diagnóstico puede pasar a estratégico, pero eso es un cambio de **estructura**: crea una nueva revisión y obliga a repartir de nuevo los pesos del grupo.

**Un KPI no pertenece a dos scores.** Si el OTIF (*On Time In Full*, el porcentaje de pedidos entregados completos y a tiempo) entrara al puntaje de Logística y también al de Servicio al cliente, la entrega pesaría dos veces en el puntaje de la empresa: su desempeño se contaría dos veces y subiría su peso real sin que nadie lo hubiera acordado. La versión inicial de la especificación (P0, *priority zero*, la prioridad más alta: lo que la primera versión debe cumplir) lo **prohíbe** para evitar la doble ponderación. Si un indicador es compartido de verdad, como el **churn** (*customer churn*, la tasa de clientes que dejan de comprar), se exigen asignaciones explícitas y revisión (el [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) estudia cómo repartirlo y el [capítulo 14](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html) trata el OTIF y otros indicadores compartidos).

*Diagrama: **Un KPI en dos scores cuenta doble.** A la izquierda, el caso correcto: el OTIF vive solo en el área de Logística y distribución (peso del área 5 %, peso local 30 %, peso global 1,50 %). A la derecha, el caso que se prohíbe: el mismo OTIF aparece también en Servicio al cliente (peso del área 8 %, peso local supuesto de 15 %, peso global 1,20 %), y su peso real en la empresa pasa a 2,70 %, casi el doble de lo acordado, sin que ningún comité lo haya decidido. Una nota aclara que el segundo peso es hipotético y está para ilustrar el problema.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/09-el-score.html#09-diagrama-6))

Queda el mayor peligro, que no es técnico. En 1975 el economista británico Charles Goodhart (a quien el [capítulo 7](https://aaramirez.github.io/arboles-de-valor/07-metodologias-para-construir.html) ya presentó) escribió, a propósito de la política monetaria del Reino Unido, que cualquier regularidad estadística observada tiende a romperse cuando se la presiona con fines de control. La frase que se hizo famosa, *cuando una medida se convierte en un objetivo, deja de ser una buena medida*, es una paráfrasis posterior (la antropóloga Marilyn Strathern la citó en 1997). Es la **ley de Goodhart** (*Goodhart's law*). Si el bono de la gerencia de compras depende de que el score de Compras suba, Compras puede subirlo con un cambio de proveedores que mejora el costo de material y empeora la calidad. Tres medidas ayudan: mantener los **diagnósticos** visibles para ver los efectos laterales, tratar los riesgos como **restricciones** y recordar que **un score es una convención acordada, no una medida del valor**. El valor, en dinero, lo da la sensibilidad del capítulo siguiente.

> **Un caso real.** Una empresa de consumo masivo de la región publicó durante un año un score trimestral por área con una escala de 0 a 100. En el segundo trimestre, tres áreas tenían indicadores sin dato por un cambio de sistema, y el tablero los mostraba como cero: el score de la empresa cayó diez puntos y la dirección convocó a una reunión de crisis. Cuando se revisó el cálculo, el desempeño real no había cambiado: lo que había cambiado era la cobertura. Desde entonces el tablero muestra siempre dos números juntos, el score y la cobertura, y publica como oficial solo lo que tiene el 100 % de sus datos.

> **En la práctica.** En una **hoja de cálculo**, el score de un área suele armarse con una fórmula de suma ponderada, y una celda vacía dentro de una multiplicación se comporta como un cero: el dato que no llegó baja la nota sin avisar. Los tableros de **Power BI** y de otras herramientas muestran el score que reciben; si el cálculo no distingue «sin dato» de «cero», el tablero tampoco lo hará. Un motor como el de `evi-ejemplo` hace explícitas esas reglas (dirección, umbral malo, objetivo, recorte, cobertura) y deja que los tableros solo las muestren.

La idea clave: **Un score es una convención acordada, no una medida del valor: se publica completo o se rotula como provisional.**

### Pruébate

- **El volumen actual es 2.000.000 con umbral malo de 1.600.000 y objetivo de 2.200.000. ¿Qué nota tiene y qué significa?**
  Respuesta: 66,67. Es la posición en la regla entre el umbral malo y el objetivo, no un porcentaje de cumplimiento.
- **¿Por qué el costo de material, 13,50 con umbral malo 14,40 y objetivo 12,15, no necesita otra fórmula?**
  Respuesta: Porque en un indicador que se quiere bajar el umbral malo es mayor que el objetivo, y los dos signos negativos se cancelan: (13,50 − 14,40) / (12,15 − 14,40) = 0,40, o sea 40,00.
- **Un indicador llega a 2.300.000 de volumen. ¿Qué nota recibe y qué pasa con el exceso?**
  Respuesta: 100: el recorte lo deja en el tope. El exceso (16,67 puntos) se informa aparte como sobrecumplimiento.
- **A Ventas le falta el volumen. ¿Por qué tratarlo como cero es un error?**
  Respuesta: Porque convierte un dato que no llegó en un valor «malo»: la nota sería 33,33 y castigaría al área por un problema de los datos. Se publica el provisional (55,56), la cobertura (60 %) y el oficial queda incompleto.
- **¿Qué diferencia hay entre un indicador diagnóstico y uno con dato faltante?**
  Respuesta: El diagnóstico no tiene peso a propósito y no entra al score; el faltante sí tiene peso, pero no llegó su valor.
- **¿Por qué un KPI no debe pertenecer a dos scores?**
  Respuesta: Porque su desempeño se contaría dos veces y su peso real en la empresa sería mayor que el acordado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **normalización mínimo-máximo** (*min-max scaling*) y en qué se parece a la fórmula del score?
   Pista: busca «feature scaling min-max normalization».
2. ¿Qué es la **escala de Likert** y por qué promediar sus respuestas es discutible?
   Pista: busca «Likert scale ordinal interval».
3. ¿Qué es un **semáforo** (verde, amarillo, rojo) en un tablero y cómo se eligen sus umbrales?
   Pista: busca «RAG status thresholds KPI».
4. ¿Qué distingue una **media aritmética** de una **media geométrica**, y por qué un índice compuesto a veces usa la segunda?
   Pista: busca «composite indicators geometric aggregation».

### Para saber más

- [Ley de Goodhart (inglés)](https://en.wikipedia.org/wiki/Goodhart%27s_law) · lectura
- [Normalización de características: escalado mínimo-máximo (inglés)](https://en.wikipedia.org/wiki/Feature_scaling) · lectura
- [Datos faltantes (inglés)](https://en.wikipedia.org/wiki/Missing_data) · lectura
- [Cuadro de mando integral (inglés)](https://en.wikipedia.org/wiki/Balanced_scorecard) · lectura
- [Media aritmética ponderada (inglés)](https://en.wikipedia.org/wiki/Weighted_arithmetic_mean) · lectura

---

# Sensibilidad, elasticidad y el gráfico de tornado

*Sebastián Prieto, de compras, pide inversión para bajar el costo de material; el gerente comercial pide inversión para subir el precio. Valeria Saavedra necesita saber, antes de decidir, cuánto mueve el EBITDA un cambio de 1 % en cada inductor. Este capítulo enseña a calcularlo sin derivadas a mano, a presentarlo como gráfico de tornado y a reconocer dónde la sensibilidad deja de ser cierta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html.

Alimentos Ejemplo tiene 19 entradas en su árbol y un presupuesto de esfuerzo limitado. El gerente de ventas dice que subir el precio es lo mejor; Sebastián Prieto, el gerente de compras, dice que bajar el costo de material; la directora de recursos humanos, que reducir la rotación. Valeria Saavedra, la directora financiera, no quiere opiniones: quiere un número comparable. Este capítulo responde la pregunta de la empresa: **¿dónde está la palanca, cuánto vale y hasta dónde se puede confiar en esa cifra?** (Los pesos del [capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html) dicen qué importa; aquí se mide cuánto vale.)

*Este capítulo usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) y en su `README.md`). Las secciones con código lo avisan: si no programas, lee el primer párrafo y salta al laboratorio.*

## La palanca: por qué subir el precio un 1 % vale cinco veces más que bajar un 1 % los gastos fijos

> **Imagínalo así.** Piensa en una balanza de cocina con distintos brazos. Empujar 1 cm el brazo largo mueve la aguja cinco veces más que empujar 1 cm el brazo corto. La **sensibilidad** (*sensitivity*) de un inductor es la longitud de su brazo: cuánto se mueve el EBITDA por cada empujón del mismo tamaño. No dice que el brazo largo sea más fácil de empujar (subir el precio 1 % puede ser mucho más difícil que bajar 1 % el costo de la luz) ni que valga la pena. Dice cuánto rinde el empujón si se logra.

El resultado que se mueve en todo el capítulo es el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización): lo que queda de los ingresos después del costo de ventas y de los gastos operativos.

Con el modelo de Alimentos Ejemplo (ingresos de 100 millones, **COGS** (*Cost of Goods Sold*, costo de ventas) de 60, **OPEX** (*Operating Expenses*, gastos operativos) de 20, EBITDA de 20) y moviendo un solo inductor un 1 % mientras los demás se quedan quietos:

| Si mejora 1 % | Efecto en el EBITDA |
|---|---|
| Precio neto sube | +1.000.000 |
| Los tres costos variables unitarios bajan (material, producción, logística) | +510.000 |
| Clientes activos suben (o frecuencia, o unidades por pedido) | +490.000 cada uno |
| Todos los gastos operativos (OPEX) bajan | +200.000 |
| Las dos partidas fijas del costo de ventas bajan | +90.000 |
| Rotación de personal baja 1 punto porcentual (de 20 % a 19 %) | +100.000 |

El precio vale cinco veces lo que vale bajar un 1 % todo el OPEX (1.000.000 contra 200.000). Mirado de otro modo: un 1 % de precio es el 5 % del EBITDA y un 1 % de OPEX es el 1 %.

*Diagrama: **La palanca de cada inductor.** Barras horizontales con el cambio del EBITDA de Alimentos Ejemplo ante una mejora de 1 %, de mayor a menor: precio neto +1.000.000; los tres costos variables unitarios +510.000 (material 270.000, producción 180.000, logística 60.000); clientes, frecuencia y unidades por pedido +490.000 cada uno; todo el OPEX +200.000; rotación −1 pp +100.000; costos fijos del COGS +90.000. Una marca señala que el precio es cinco veces el OPEX. Una nota recuerda que son efectos aislados, con todo lo demás quieto.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-1))

¿Por qué el precio, con apenas un 1 %, vale tanto? Porque cada dólar que sube el precio llega **íntegro** al EBITDA: no tiene un costo variable pegado. Un cliente adicional trae su ingreso pero también lo que cuesta atenderlo (25,50 dólares de costo variable por unidad), y solo deja la contribución unitaria de 24,50. El 1 % del volumen son 20.000 unidades por 24,50, es decir 490.000, y no un millón.

Hay un detalle que conviene saber, porque circula una versión simplificada de este ejemplo en la que **todo** el costo de ventas es variable. En esa versión el volumen +1 % vale 400.000 (el 1 % de 40 millones de margen) y bajar 1 % los costos variables, 600.000. En Alimentos Ejemplo, 9 de los 60 millones del costo de ventas son fijos, así que el volumen vale **490.000** y los costos variables unitarios **510.000**. La cuenta cambia porque cambia la clasificación entre variable y fija, la misma que se explicó en el [capítulo 2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html). Con otra clasificación, otro tornado.

## Derivada parcial y elasticidad, con números de Alimentos Ejemplo

La **derivada parcial** (*partial derivative*) de una función de varias variables dice cuánto cambia la función cuando una sola variable se mueve y las otras se quedan fijas. Para el EBITDA es una pendiente: **dólares de EBITDA por cada unidad de la entrada**. Si el precio sube un dólar (de 50 a 51) y se venden 2.000.000 de unidades, el EBITDA sube 2.000.000 dólares:

$$
\frac{\partial\,\text{EBITDA}}{\partial\,\text{precio}} = \text{unidades} = 2.000.000 \ \text{USD por cada USD de precio}
$$

Para el costo de material la derivada es −2.000.000 (por cada dólar que sube el costo por unidad, el EBITDA baja dos millones), y para los clientes activos es 245 dólares por cliente (cada cliente trae 5 pedidos × 2 unidades × 24,50 de contribución).

El problema de la derivada es que **tiene unidades**: dólares por dólar, dólares por cliente. Comparar la de un precio con la de un cliente no tiene sentido. La **elasticidad** (*elasticity*) arregla eso con una receta: se multiplica la derivada por el valor de la entrada y se divide entre el EBITDA, de modo que todo queda en porcentajes:

$$
E_i = \frac{\partial\,\text{EBITDA}}{\partial x_i} \cdot \frac{x_i}{\text{EBITDA}}
$$

En palabras: **cuántos por ciento cambia el EBITDA cuando la entrada cambia un 1 %**. Con los números de Alimentos Ejemplo:

| Entrada | Derivada | Valor base | Elasticidad |
|---|---|---|---|
| Precio neto | 2.000.000 | 50 | 2.000.000 × 50 / 20.000.000 = **5,00** |
| Clientes activos | 245 | 200.000 | 245 × 200.000 / 20.000.000 = **2,45** |
| Costo de material | −2.000.000 | 13,50 | −2.000.000 × 13,50 / 20.000.000 = **−1,35** |

Una elasticidad de 5,00 se lee «un 1 % más de precio mueve el EBITDA un 5 %», que son los 1.000.000 de la tabla anterior sobre 20 millones. La de los clientes (2,45) dice que un 1 % de clientes mueve el EBITDA un 2,45 %, y la del costo de material (−1,35), que un 1 % más de costo lo baja un 1,35 %. La elasticidad del precio es 5 porque equivale a ingresos / EBITDA (100 / 20):.

*Diagrama: **De la pendiente a la elasticidad.** Una gráfica del EBITDA (eje vertical, de 19 a 21 millones) contra el precio neto (eje horizontal, de 49,50 a 50,50 dólares) con una recta que pasa por el punto base (50; 20 millones). Se marca un segundo punto: precio 50,50 con EBITDA 21 millones. La pendiente, 2.000.000 por dólar, se dibuja como un triángulo: avanzar 50 centavos y subir un millón. Debajo, la receta de la elasticidad en tres pasos: pendiente × precio / EBITDA = 2.000.000 × 50 / 20.000.000 = 5,00. Una nota aclara que la elasticidad es un cambio porcentual del EBITDA por cada 1 % de la entrada.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-2))

Un cuidado de vocabulario: la «elasticidad» de este capítulo es la del **EBITDA respecto de un inductor**. La **elasticidad de la demanda** (*price elasticity of demand*), que mide cómo cambia lo que compran los clientes cuando cambia el precio, es otra cosa, y el economista Alfred Marshall la definió en sus *Principles of Economics* de 1890. La última sección vuelve sobre ella, porque es lo que el modelo no ve.

## Diferencias centrales: calcular la elasticidad perturbando el modelo hacia arriba y hacia abajo

Derivar a mano cada fórmula no escala: el árbol de Alimentos Ejemplo tiene 16 fórmulas y la empresa real, miles. El motor hace algo más simple: **perturba el modelo y mira**. Toma la entrada, la sube una fracción pequeña $h$ (por ejemplo 1 %), evalúa el modelo completo y anota el EBITDA. Después la baja $h$ y repite. La elasticidad se estima con las dos evaluaciones, a la manera de una **diferencia central** (*central difference*):

$$
E_i \approx \frac{\text{EBITDA}\big(x_i(1+h)\big) - \text{EBITDA}\big(x_i(1-h)\big)}{2h \cdot \text{EBITDA}_{\text{base}}}
$$

En palabras: **la diferencia entre lo que pasa hacia arriba y hacia abajo, dividida entre el tamaño total del salto.** Con el precio y $h = 1\ \%$: EBITDA sube a 21.000.000 con +1 % y baja a 19.000.000 con −1 %; la diferencia es 2.000.000 y se divide entre 2 × 0,01 × 20.000.000 = 400.000: da **5,00**.

Cuando la entrada es una razón y el cambio se hace en **puntos porcentuales** (modo `pp`, que se explica en la sección siguiente), el salto $h$ no es una fracción del valor sino un número de puntos, y el denominador cambia: en lugar de $2h$ se usa **2h dividido entre el valor base** de la entrada, $2h / x_0$. Con la rotación (base 0,20) y $h = 1$ pp = 0,01, queda $2 \times 0{,}01 / 0{,}20 = 0{,}10$: el EBITDA cambia −200.000 entre los dos escenarios, eso es −1 % del EBITDA, y −1 % / 0,10 da la elasticidad de **−0,10**.

*Diagrama: **Perturbar el modelo hacia arriba y hacia abajo.** Cinco pasos de izquierda a derecha con el precio neto de Alimentos Ejemplo. Uno: el modelo base con precio 50 y EBITDA de 20.000.000. Dos: escenario hacia arriba, precio 50,50 (+1 %), el motor evalúa todo el árbol y da 21.000.000. Tres: escenario hacia abajo, precio 49,50 (−1 %), da 19.000.000. Cuatro: se restan, 21.000.000 − 19.000.000 = 2.000.000. Cinco: se divide entre 2 × h × EBITDA base = 400.000 y da la elasticidad, 5,00. Debajo, una nota: las demás entradas no se tocan, y la base nunca se modifica. Una segunda nota recuerda que en modo pp (una razón como la rotación) el denominador es 2h dividido entre el valor base: 2 × 0,01 / 0,20 = 0,10.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-3))

Hacia delante (solo +h) o hacia el centro (±h) dan lo mismo mientras el resultado sea una línea recta de la entrada, y en el EBITDA de Alimentos Ejemplo lo es: cada entrada, sola, entra de forma lineal. Pero hay resultados que **no** son rectas. El **margen EBITDA** (EBITDA sobre ingresos) es un cociente: con el precio +1 % es 21 / 101 = 20,79 % (+0,79 pp), y con −1 % es 19 / 99 = 19,19 % (−0,81 pp). Los dos lados no son simétricos, y la diferencia central, que los promedia, estima la pendiente mejor que mirar solo hacia un lado. El laboratorio de abajo te deja comprobarlo.

La especificación pone tres condiciones para publicar una elasticidad: la entrada y el EBITDA base **no pueden ser cero** (no hay un cambio porcentual sobre cero), **los dos escenarios tienen que ser válidos** (si bajar la rotación 5 puntos la deja negativa, no hay elasticidad), y hay que **decir el h y el sentido** que se usó.

*Esta sección tiene código; si no programas, lee el párrafo anterior y salta al laboratorio.* En `evi-ejemplo`, `sensibilidad.py` hace exactamente eso con una división:

```
arriba = motor.ebitda_de(modelo, [Override(nodo.id, modo, h)])
abajo = motor.ebitda_de(modelo, [Override(nodo.id, modo, -h)])
elasticidad = ((arriba - abajo) / ebitda0) / (delta_x / x0)
```

## Porcentaje relativo contra puntos porcentuales: de 20 % a 15 % son −5 pp, no −5 %

Hay entradas que son montos o precios (50 dólares, 6 millones) y entradas que son **razones** (la rotación es 0,20). A una razón se le puede aplicar un cambio de dos maneras que parecen iguales y no lo son:

- **Relativo:** −5 % de 20 % es 20 % × 0,95 = **19 %**. Se baja una veintena de lo que había.
- **Puntos porcentuales** (*percentage points*, pp): −5 pp de 20 % es 20 % − 5 % = **15 %**. Se resta cinco unidades de la razón.

Pasar de 20 % a 15 % es una baja de **5 pp**, que como cambio relativo es −25 %. Decir «bajó 5 %» sin aclarar puede querer decir cualquiera de las dos, y en dinero la diferencia es grande. En el motor de Alimentos Ejemplo, con 1.000 empleados cubiertos y 10.000 dólares de costo de reemplazo por persona que se va:

| Cambio de la rotación | Rotación final | Empleados que se van | Gasto de reemplazo | Cambio del EBITDA |
|---|---|---|---|---|
| Relativo, −5 % | 19 % | 190 | 1.900.000 | +100.000 |
| Puntos porcentuales, −5 pp | 15 % | 150 | 1.500.000 | **+500.000** |

Cinco veces de diferencia por una sola palabra. Por eso el modelo guarda el cambio en puntos porcentuales como −0,05 y por eso, para una razón, el motor exige decir el modo: `--pp` o `--rel`. En el tornado hay una consecuencia: **el precio se perturba en porcentaje relativo y la rotación en puntos porcentuales**, así que las dos barras no están en la misma unidad. Un punto porcentual de rotación (de 20 % a 19 %) es un cambio relativo del 5 % de la razón, y eso es lo que explica que valga 100.000 y no 20.000.

*Diagrama: **Dos maneras de bajar la rotación.** Una escala horizontal de rotación de 25 % a 10 %. En la parte de arriba, la base en 20 %. Una flecha corta hacia 19 % lleva la etiqueta «−5 % relativo: 20 % × 0,95», con el cambio del EBITDA +100.000. Una flecha larga hacia 15 % lleva «−5 pp: 20 % − 5 pp», con +500.000. Abajo, la regla: de 20 % a 15 % son −5 pp, que son −25 % relativos; el motor guarda −0,05 y el modo (`percentagePoints`) decide qué se hace con ese número.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-4))

### Práctica (en la terminal): Cinco puntos contra cinco por ciento

Vas a bajar la rotación de Alimentos Ejemplo de las dos maneras y a comparar el EBITDA. Necesitas el proyecto `evi-ejemplo` con una terminal abierta en su carpeta.

```
# Windows
python -m evi escenario --pp KPI.HR.TURNOVER=-0.05
python -m evi escenario --rel KPI.HR.TURNOVER=-0.05

# macOS y Linux
python3 -m evi escenario --pp KPI.HR.TURNOVER=-0.05
python3 -m evi escenario --rel KPI.HR.TURNOVER=-0.05
```

1. En cada salida, mira la tabla de entrada: la columna «Escenario» debe decir 0.1500 con `--pp` y 0.1900 con `--rel`.
2. Mira el delta del EBITDA: +500.000 con `--pp` y +100.000 con `--rel`.
3. Mira el camino de propagación hasta el EBITDA: ¿por qué nodos pasa el cambio?

**Qué observar:** el mismo número, −0,05, produce dos escenarios distintos según el modo. Con `--pp` la rotación pasa de 20 % a 15 % y el EBITDA sube 500.000 (2,5 % del EBITDA base); con `--rel` pasa de 20 % a 19 % y sube 100.000. El camino es el mismo: rotación, gasto de reemplazo, personal administrativo, OPEX y EBITDA.

## El gráfico de tornado y el ranking de inductores

Con todas las sensibilidades calculadas hace falta mostrarlas para decidir. El **gráfico de tornado** (*tornado chart*) es un gráfico de barras horizontales, una por entrada, con dos lados: a la izquierda el efecto de empeorar la entrada y a la derecha el efecto de mejorarla. Se ordenan de la barra más larga (arriba) a la más corta (abajo), y la figura queda con forma de embudo o de tornado. Se lee de un vistazo qué entradas dominan el resultado.

Con un cambio de ±1 %, el tornado de Alimentos Ejemplo queda así, por impacto sobre el EBITDA (en dólares) y elasticidad:

| Entrada | Impacto de +1 % o +1 pp | Elasticidad |
|---|---|---|
| Precio neto | +1.000.000 | 5,00 |
| Clientes activos | +490.000 | 2,45 |
| Frecuencia de compra | +490.000 | 2,45 |
| Unidades por pedido | +490.000 | 2,45 |
| Costo de material | −270.000 | −1,35 |
| Costo variable de producción | −180.000 | −0,90 |
| Rotación (+1 pp) | −100.000 | −0,10 |
| Gasto comercial, fijo de producción, costo variable logístico | −60.000 cada uno | −0,30 |

Las tres entradas del volumen empatan en el segundo lugar porque el volumen es el producto de clientes por frecuencia por unidades por pedido: subir cualquiera de las tres un 1 % sube el volumen un 1 %. El tornado también muestra que de las 19 entradas, siete tienen un impacto de 100.000 o más y doce quedan por debajo.

*Diagrama: **El tornado de Alimentos Ejemplo.** Barras a ambos lados de una línea central, una fila por entrada y con una perturbación de 1 %: a la derecha, el cambio que mejora el EBITDA y a la izquierda el que lo empeora, del mismo largo porque cada entrada, sola, mueve el EBITDA en línea recta. De arriba abajo: precio neto 1.000.000; clientes, frecuencia y unidades por pedido 490.000 cada uno; costo de material 270.000; costo variable de producción 180.000; rotación 100.000 por punto porcentual; gasto comercial, fijo de producción y costo variable de logística 60.000 cada uno; nómina administrativa y tecnología 30.000 cada una. Una nota recuerda que el precio y la rotación no están en la misma unidad: 1 % relativo contra 1 pp.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-5))

Un ranking con el mismo 1 % para todos es un buen primer filtro y tiene tres límites. Primero, mueve cada entrada la **misma cantidad relativa**, aunque en la vida real unas se mueven mucho y otras apenas: el precio puede moverse 2 % con dificultad y el costo de material 10 % con una buena negociación. Por eso el análisis de decisión usa rangos **realistas** para cada entrada (lo que se podría lograr), y eso ya es la participación de oportunidad del [capítulo 8](https://aaramirez.github.io/arboles-de-valor/08-cuatro-pesos.html). Segundo, el tornado suma nada: los impactos de varios cambios a la vez tienen interacciones ([capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html)). Tercero, no distingue lo fácil de lo difícil ni lo que cuesta.

> **Laboratorio interactivo: Tornado en vivo**
>
> Elige el tamaño de la perturbación (de 0,5 % a 10 %) y mira cómo el motor mueve las 19 entradas de Alimentos Ejemplo, una por una, hacia arriba y hacia abajo. El gráfico se reordena y muestra el impacto en dólares; cambia el resultado entre EBITDA y margen EBITDA para ver cuándo los dos lados dejan de ser simétricos, y pulsa una barra para ver su camino hasta el EBITDA.
>
> Alimentos Ejemplo, base anual en USD (datos sintéticos). Cada entrada se mueve sola, hacia arriba y hacia abajo, y las demás quedan quietas. Con h = 1 % y EBITDA obtienes los números de `python -m evi sensibilidad --h 0.01`. El EBITDA es una línea recta de cada entrada, así que sus dos lados son iguales; el margen EBITDA es un cociente y no.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-lab-1

### Práctica (en la terminal): El tornado del motor

Vas a correr la sensibilidad de `evi-ejemplo` con dos tamaños de perturbación y a comparar. Necesitas el proyecto con una terminal abierta en su carpeta.

```
# Windows
python -m evi sensibilidad --h 0.01
python -m evi sensibilidad --h 0.05

# macOS y Linux
python3 -m evi sensibilidad --h 0.01
python3 -m evi sensibilidad --h 0.05
```

La primera salida empieza así (abreviada):

```
Entrada                             Unidad                  Base  Modo  Impacto en EBITDA (+h)  Elasticidad  Tornado
KPI.PRICING.NET_PRICE               USD/unit               50.00  rel            +1,000,000.00         5.00  +##############################
KPI.SALES.ACTIVE_CUSTOMERS          customer          200,000.00  rel              +490,000.00         2.45  +##############
```

1. Con `--h 0.01`, busca la fila de rotación: ¿qué modo (`rel` o `pp`) usa y qué impacto tiene?
2. Con `--h 0.05`, ¿por cuánto se multiplican los impactos? ¿Cambia la elasticidad?
3. ¿Qué filas tienen la misma cifra en la primera salida? ¿Qué tienen en común?

**Qué observar:** el precio y la rotación no se perturban en la misma unidad: el precio, en porcentaje relativo, y la rotación, en puntos porcentuales (modo `pp`). Con `--h 0.05` los impactos se multiplican por cinco (el precio pasa a +5.000.000 y la rotación a −500.000 por 5 pp) y la elasticidad no cambia, porque en este modelo cada entrada, sola, mueve el EBITDA en línea recta. La rotación, con un impacto de −100.000 por punto, tiene una elasticidad de −0,10 porque ese punto es el 5 % de una rotación de 20 %. Las tres entradas del volumen empatan en +490.000.

## Apalancamiento operativo y lo que el modelo no ve: la elasticidad de la demanda y la capacidad

El **apalancamiento operativo** (*operating leverage*) mide cuánto se amplifica un cambio de las ventas al llegar a la ganancia operativa cuando hay costos fijos. El **grado de apalancamiento operativo** es la contribución total dividida entre la ganancia operativa. En Alimentos Ejemplo la contribución total (ingresos menos costos variables) es 100 − 51 = 49 millones y el EBITDA es 20, así que:

$$
\text{grado de apalancamiento} = \frac{49}{20} = 2{,}45
$$

Es exactamente la elasticidad del volumen: un 1 % más de unidades vendidas mueve el EBITDA un 2,45 %. Los costos fijos son la razón: 29 de los 49 millones de contribución se van en costos fijos (9 de producción y logística y 20 de OPEX), y solo lo que sobra, 20, llega al EBITDA. Cuanto más cerca del **punto de equilibrio operativo** (*break-even point*: el nivel de ventas en que el EBITDA sería cero) está la empresa, más se amplifica el cambio.

Todo lo anterior supone que **lo demás se queda quieto**. Tres cosas del mundo real rompen ese supuesto:

1. **La demanda reacciona.** Si el precio sube un 1 % y los clientes compran menos, los 1.000.000 se encogen. Se puede medir con una **elasticidad de la demanda** $\varepsilon$: la caída del volumen en porcentaje por cada 1 % de aumento del precio. Con un +1 % de precio, la contribución unitaria pasa de 24,50 a 25,00, así que el volumen puede caer hasta un 2 % (1 − 24,50 / 25,00) antes de perder EBITDA: el punto de equilibrio de la demanda es $\varepsilon = 2{,}0$. Con una elasticidad de 1,0 el aumento de precio aún deja +500.000; con 3,0, **destruye** 500.000. Con un aumento de 5 % el equilibrio baja a 1,85, porque el volumen se pierde sobre un margen mayor.
2. **La capacidad limita.** Si el precio baja para ganar volumen, el modelo cree que la fábrica puede producir lo que haga falta. La planta tiene un tope, y por encima de él no hay más ventas, hay pedidos sin atender.
3. **Las entradas interactúan.** Cambios simultáneos se afectan entre sí (más clientes con más precio), y el impacto conjunto no es la suma de los aislados. El capítulo [11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html) lo trata, y el [12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html) enseña a estimar una elasticidad de la demanda con datos en lugar de suponerla.

*Diagrama: **Cuándo subir el precio deja de convenir.** Una gráfica del cambio del EBITDA (eje vertical, de +1.000.000 a −500.000) contra la elasticidad de la demanda ε (eje horizontal, de 0 a 3), para un aumento de precio de 1 %. Una recta baja desde +1.000.000 con ε = 0, pasa por +500.000 con ε = 1, cruza el cero en ε = 2,0 (punto de equilibrio, marcado) y llega a −500.000 con ε = 3. La zona de la izquierda, «subir el precio convendría», y la de la derecha, «subir el precio destruye EBITDA». Debajo, una nota: con +5 % de precio, el punto de equilibrio es ε = 1,85.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-diagrama-6))

Por eso la sensibilidad es un **mapa de palancas** y no un pronóstico. Dice dónde mirar primero y cuánto vale cada empujón con el modelo tal como está, pero no sabe que los clientes se van si el precio sube, ni que la fábrica no da para más. La sensibilidad vale mientras el modelo valga.

*Esta sección tiene código; si no programas, lee el párrafo anterior y salta a la práctica.* El programa de la práctica usa el motor tal cual: sube el precio y, a la vez, mueve los clientes activos con una elasticidad supuesta, y busca por **bisección** (*bisection*: se prueba el punto medio de un intervalo, se descarta la mitad donde no está la solución y se repite hasta acercarse) la elasticidad de equilibrio.

> **Laboratorio interactivo: Precio contra volumen**
>
> Cambia el precio y activa una demanda elástica: arrastra la elasticidad de la demanda y mira el EBITDA en la curva. Verás desde qué elasticidad una subida de precio destruye EBITDA (el punto de equilibrio) y, si activas el tope de capacidad, por qué bajar el precio para ganar volumen también tiene un límite.
>
> Modelo de Alimentos Ejemplo (datos sintéticos): 2.000.000 de unidades, precio 50, costos variables 25,50 por unidad y costos fijos de 29 millones (9 de producción y logística y 20 de OPEX). Si el precio cambia p, el volumen cambia −ε × p. Es una demanda de juguete a propósito: el motor solo mueve el precio y los clientes, como en `python -m cap10.precio_y_demanda`.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html#10-lab-2

### Práctica (en la terminal): El punto de equilibrio de una subida de precio

Vas a correr un programa que sube el precio un 1 % y hace que los clientes activos reaccionen con una elasticidad de la demanda, y a ver desde qué elasticidad el EBITDA baja. Está en `cap10/precio_y_demanda.py`. Necesitas el proyecto con una terminal abierta en su carpeta.

```
# Windows
python -m cap10.precio_y_demanda
python -m cap10.precio_y_demanda 0.05

# macOS y Linux
python3 -m cap10.precio_y_demanda
python3 -m cap10.precio_y_demanda 0.05
```

La primera salida incluye esta tabla (abreviada: la real tiene siete filas, con pasos de 0,5):

```
ε (elasticidad de la demanda)       Clientes      Δ EBITDA (USD)
0                                    200,000       +1,000,000.00
1                                    198,000         +500,000.00
2                                    196,000               +0.00
3                                    194,000         -500,000.00
```

1. Con +1 % de precio, ¿en qué elasticidad el EBITDA queda igual? ¿Coincide con el 2,0 del texto?
2. Corre el programa con `0.05` (+5 % de precio): ¿cuál es ahora el punto de equilibrio?
3. Con ε = 0 el cambio es +1.000.000: ¿de dónde sale ese valor en la tabla de sensibilidades?

**Qué observar:** con ε = 0 (nadie compra menos) se recupera el +1.000.000 del tornado, y con ε = 2,0 el aumento de precio se come exactamente su propio beneficio. Con +5 % el punto de equilibrio baja a 1,8519. Por eso los resultados de la sensibilidad se leen como «si nadie reacciona»: el programa muestra lo que cuesta suponerlo cuando la demanda sí reacciona. Aquí la reacción se modela moviendo solo los clientes activos, un modelo simple y a propósito.

> **Un caso real.** **Caso ilustrativo (inventado, sin cifras de una empresa real).** Un fabricante de alimentos de la región decidió subir sus precios porque su análisis de sensibilidad mostraba que el precio era la palanca más grande. La sensibilidad estaba bien calculada, pero suponía que el volumen no cambiaba. Los clientes de menor tamaño, las tiendas de barrio, redujeron sus pedidos más de lo previsto y las cadenas negociaron descuentos de compensación. El EBITDA mejoró mucho menos de lo previsto. Cuando repitieron el análisis, calcularon un punto de equilibrio de la elasticidad de la demanda para cada segmento y lo compararon con la elasticidad que habían medido en subidas anteriores: en las tiendas de barrio quedaba por encima. Aprendieron que el tornado dice dónde mirar y que la decisión pide además la reacción del mercado.

> **En la práctica.** El análisis de sensibilidad se hace hoy con herramientas corrientes. En **Excel**, una *tabla de datos* (*data table*) sustituye distintos valores de una o dos entradas en una fórmula y muestra cómo cambia cada resultado; es el tornado hecho a mano. En **Power BI Desktop**, un *parámetro* (*what-if parameter*) guarda una variable que el lector mueve con un control deslizante y ve cómo cambia un gráfico, que es el mismo gesto del laboratorio de este capítulo. En los dos casos el cálculo es el del motor del curso (cambiar una entrada, recalcular y comparar) y el cuidado también: se calcula con el modelo tal cual, y el modelo no sabe cómo reacciona el mercado.

La idea clave: **La sensibilidad dice dónde está la palanca, pero solo dentro del rango en que el modelo es cierto.**

### Pruébate

- **¿Por qué un 1 % más de clientes vale 490.000 y no 1.000.000 como un 1 % más de precio?**
  Respuesta: Porque cada cliente adicional trae su ingreso pero también sus costos variables: solo aporta la contribución unitaria de 24,50 dólares por unidad. El precio no trae costo pegado.
- **La elasticidad del precio es 5,00. ¿Qué quiere decir?**
  Respuesta: Que un 1 % más de precio mueve el EBITDA un 5 %, es decir, 1.000.000 sobre 20 millones, si todo lo demás queda quieto.
- **¿Qué se hace en una diferencia central?**
  Respuesta: Se evalúa el modelo con la entrada subida y bajada una fracción h, se restan los resultados y se divide entre 2·h·EBITDA base.
- **La rotación pasa de 20 % a 15 %. ¿Cuántos puntos porcentuales y cuánto en cambio relativo?**
  Respuesta: Son −5 pp, que equivalen a −25 % relativo. Decir «5 %» sin aclarar es ambiguo, y en dinero la diferencia es 500.000 contra 100.000.
- **¿Por qué el precio y la rotación no están en la misma unidad en el tornado?**
  Respuesta: El precio se perturba en porcentaje relativo y la rotación, que es una razón, en puntos porcentuales.
- **¿Desde qué elasticidad de la demanda subir el precio un 1 % destruye EBITDA en Alimentos Ejemplo?**
  Respuesta: Desde 2,0: es la caída de volumen (2 %) que se come exactamente el aumento de la contribución unitaria, de 24,50 a 25,00.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **regla de la cadena** y cómo ayuda a derivar el EBITDA respecto de una entrada profunda del árbol?
   Pista: busca «chain rule partial derivative».
2. ¿Qué diferencia hay entre una **sensibilidad local** (una entrada a la vez) y una **global** (todas a la vez, con muestreo)?
   Pista: busca «global sensitivity analysis Sobol indices».
3. ¿Qué es la **elasticidad arco** frente a la elasticidad puntual?
   Pista: busca «arc elasticity midpoint method».
4. ¿En qué se distingue el **punto de equilibrio contable** (utilidad cero) del **punto de equilibrio de caja** (flujo de caja cero), y por qué un EBITDA positivo no garantiza el segundo?
   Pista: busca «accounting break-even versus cash break-even point».

### Para saber más

- [Análisis de sensibilidad (inglés)](https://en.wikipedia.org/wiki/Sensitivity_analysis) · lectura
- [Diagrama de tornado (inglés)](https://en.wikipedia.org/wiki/Tornado_diagram) · lectura
- [Elasticidad precio de la demanda (inglés)](https://en.wikipedia.org/wiki/Price_elasticity_of_demand) · lectura
- [Apalancamiento operativo (inglés)](https://en.wikipedia.org/wiki/Operating_leverage) · lectura
- [Derivada parcial (inglés)](https://en.wikipedia.org/wiki/Partial_derivative) · lectura
- [Diferencias finitas (inglés)](https://en.wikipedia.org/wiki/Finite_difference) · lectura
- [Margen de contribución (inglés)](https://en.wikipedia.org/wiki/Contribution_margin) · lectura
- [Tablas de datos de Excel (inglés)](https://support.microsoft.com/en-us/office/calculate-multiple-results-by-using-a-data-table-e95e2487-6ca6-4413-ad12-77542a5ea50b) · referencia
- [Parámetros de hipótesis de Power BI (inglés)](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-what-if) · referencia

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

---

# De dónde salen los números: plataforma de datos y capa semántica

*El árbol de Alimentos Ejemplo no calcula nada que no haya llegado de un sistema, y el día que el tablero de Ventas y el de Finanzas muestran márgenes distintos, Valeria Saavedra descubre que el problema no era el árbol sino que cada gráfico guardaba su propia definición. Este capítulo sigue el camino de un número desde el sistema que lo origina hasta el nodo donde se usa, y explica la capa semántica que evita que cada tablero calcule su propio EBITDA.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html.

Alimentos Ejemplo ya tiene un árbol que va de las unidades vendidas al **EBITDA** (*earnings before interest, taxes, depreciation and amortization*, utilidad antes de intereses, impuestos, depreciación y amortización) de 20,0 millones de dólares. Falta saber de dónde sale cada hoja: el precio neto, los 200.000 clientes activos, el costo de material de 13,50 por unidad, la rotación de 20 %. Este capítulo responde una pregunta: **¿de qué sistema nace cada número del árbol, cómo llega hasta él y quién garantiza que todos lo calculen igual?**

*Este capítulo es sobre arquitectura de datos y no instala nada nuevo; la práctica usa el proyecto `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Las cifras son sintéticas y los nombres de tablas, modelos y métricas son inventados.*

> **Imagínalo así.** Piensa en la receta de una salsa que se prepara en cinco sucursales de un restaurante. Si cada cocina anota la receta a su manera, una sucursal le pone una cucharada de azúcar y otra media, y el cliente nunca sabe qué sabor va a recibir. La receta tiene que estar en un solo cuaderno, con un nombre y un dueño, y cada cocina la consulta en lugar de recordarla. La **capa semántica** es ese cuaderno: la definición de cada indicador escrita una vez, que todos los tableros leen.

## Las fuentes: ERP, CRM, HRIS, MES, SCM e ITSM, cada sigla con lo que aporta al árbol

Un número del árbol nace en el sistema donde ocurre el hecho: la factura se emite en un sistema, la baja de un empleado se registra en otro. Estos son los seis que alimentan a Alimentos Ejemplo:

- **ERP** (*enterprise resource planning*, el sistema que lleva la contabilidad, las compras, el inventario y la nómina): aporta el precio neto, el costo de compra y de inventario de los materiales, las unidades facturadas y el **libro mayor** (*general ledger*, el registro de todas las cuentas contables de la empresa). Si quieres ver cómo se construyen sus reportes, el curso [Sistemas ERP](https://aaramirez.github.io/sistemas-erp/index.html) lo explica.
- **CRM** (*customer relationship management*, el sistema de clientes): aporta los clientes activos, los pedidos web y los reclamos. Está en el curso [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/index.html).
- **HRIS** (*human resources information system*, el sistema de personas): aporta las bajas, los empleados cubiertos y el costo de reemplazo.
- **MES** (*manufacturing execution system*, el sistema que sigue las órdenes de producción en planta): aporta el consumo real de materiales (que, valorado con el costo del ERP, da el costo de material por unidad) y el costo variable de producir.
- **SCM** (*supply chain management*, la planificación y ejecución de la cadena de suministro): aporta el pronóstico, el almacén y el transporte, es decir, el **OTIF** (*On Time In Full*, pedidos a tiempo y completos) y los quiebres del [capítulo 14](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html).
- **ITSM** (*IT service management*, la gestión de servicios de tecnología): aporta incidentes y disponibilidad de los sistemas. No alimenta un nodo del modelo de referencia: es un diagnóstico.

*Diagrama: **Cada número nace donde ocurre el hecho.** A la izquierda, los seis sistemas fuente, cada uno con lo que registra. A la derecha, las entradas del árbol y sus identificadores en el proyecto `evi-ejemplo`. Las flechas muestran de qué sistema sale cada entrada: precio, frecuencia y unidades por pedido salen del ERP; los clientes activos salen del CRM y del ERP; la rotación, de HRIS; el costo variable de producción, del MES y del ERP; el costo de material, del ERP y del MES; el OTIF, el **WAPE** (*Weighted Absolute Percentage Error*, el error porcentual ponderado del pronóstico, [capítulo 14](https://aaramirez.github.io/arboles-de-valor/14-otros-indicadores-compartidos.html)) y los quiebres, de SCM.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-1))

Dos reglas valen más que cualquier herramienta. **Cada entrada tiene una fuente de verdad**: si los clientes activos se pueden contar en el CRM y en el ERP y dan dos cifras, hay que decidir cuál manda y por qué. Y **cada número guarda de dónde vino**: en el modelo de referencia, cada observación lleva su identificador de indicador (`kpiId`), el periodo, el valor, la unidad, el sistema de origen (`sourceId`), un estado de calidad (`qualityStatus`) y la foto a la que pertenece (`snapshotId`). Ese pasaporte es lo que hará posible el linaje, más adelante.

## Integrar: ETL, ELT y el almacén o *lakehouse* (a fondo en «Ingeniería de datos»)

Los sistemas fuente no se consultan directamente desde el árbol: sus bases están hechas para registrar operaciones, no para responder preguntas, y cada una tiene su propio formato. Por eso se **copian** a una plataforma central donde se unifican.

- Para consultar y mostrar esos datos se usa **inteligencia de negocios** (*business intelligence*, BI), y para pedirlos, **SQL** (*structured query language*, el lenguaje de consulta de bases de datos). Un **almacén de datos** (*data warehouse*) es una base preparada para consultas analíticas, con tablas limpias y organizadas por tema ([capítulo 5 de Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html)).
- Un **lago de datos** (*data lake*) guarda los datos tal como llegan, de cualquier forma, y un **lakehouse** combina ambos: el almacenamiento barato del lago con las tablas y los controles del almacén ([capítulo 6](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html)).
- **ETL** (*extract, transform, load*, extraer, transformar y cargar) transforma el dato antes de guardarlo; **ELT** (*extract, load, transform*) lo guarda crudo y lo transforma dentro del almacén. Hoy lo habitual es ELT, porque el cómputo del almacén escala y el dato crudo se conserva para rehacer cualquier cálculo ([capítulo 4](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html)).

- Dentro del almacén los datos se ordenan en zonas. **Raw** (*crudo*) es la copia de la fuente sin cambios. **Staging** (*preparación*) limpia esa copia: nombres, tipos y duplicados. Los **marts** (*data marts*, tablas de negocio) son las tablas ya armadas por tema, como «costo de materiales por mes», que la capa semántica consulta.

*Diagrama: **El camino de un dato hasta el árbol.** Cinco etapas en fila: sistemas fuente, ingesta (copia sin cambios, zona cruda), almacén o lakehouse (limpieza y tablas de negocio), capa semántica (una definición por indicador) y consumidores (el árbol, los tableros de BI, las hojas de cálculo y los agentes). Debajo, la diferencia entre ETL, que transforma fuera antes de cargar, y ELT, que carga crudo y transforma dentro.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-2))

Este curso no enseña a construir esa plataforma, que es otro curso completo. Lo que importa aquí es una consecuencia de diseño: entre el sistema fuente y el árbol hay **capas**, y cada capa es un lugar donde una definición puede cambiar sin que nadie se entere. Por eso lo siguiente es la capa que fija las definiciones.

## La capa semántica y de métricas: una sola definición por indicador, como en dbt MetricFlow, Cube o LookML

Sin capa semántica, la fórmula de cada indicador vive dentro de cada gráfico, en la hoja de cálculo de quien lo armó. Con ella, la fórmula vive en un archivo versionado y los gráficos solo piden la métrica por su nombre. En Alimentos Ejemplo la palabra «margen» tiene al menos cuatro significados con el mismo punto de partida: el margen de **contribución** (ingresos menos costo variable, 49,0 millones, 49,0 %), el margen **bruto** (ingresos menos **COGS**, *cost of goods sold*, el costo de lo vendido, 40,0 millones, 40,0 %), el **markup** sobre el costo (40,0 sobre 60,0, es decir 66,7 %) y el margen **EBITDA** (20,0 %, con los gastos operativos u **OPEX**, *operating expenses*, ya restados). Los cuatro son correctos; el error es llamarlos igual.

*Diagrama: **Sin capa semántica, tres tableros dan tres márgenes distintos con la misma palabra.** Ventas muestra 49,0 %, Finanzas 40,0 % y la Dirección 66,7 %. Con la capa semántica, una definición registrada, `margen_bruto`, alimenta a los tres tableros con 40,0 %, y los otros márgenes siguen existiendo pero con otro nombre: `margen_contribucion`, `markup_sobre_costo` y `margen_ebitda`. La capa no cambia ninguna cuenta: obliga a que cada palabra tenga una sola definición y un dueño.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-3))

> **Laboratorio interactivo: Cuatro tableros, cuatro «márgenes»**
>
> Mueve el precio neto y el costo de material y mira cuatro tableros que calculan «margen» cada uno a su manera. Después activa la capa semántica: cada tablero pide la métrica por su nombre registrado y ya no se puede llamar igual a cosas distintas.
>
> Alimentos Ejemplo vende 2,0 millones de unidades; el costo variable por unidad es el material más 12,00 de otros costos variables; el COGS fijo es 9,0 millones y el OPEX 20,0 millones (datos sintéticos). Con precio 50,00 y material 13,50 salen los números del curso: contribución 49,0 M, margen bruto 40,0 M y EBITDA 20,0 M.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-lab-2

Tres herramientas del mercado ofrecen esta capa. Sus archivos son distintos, pero hacen lo mismo: declarar una vez qué se mide, sobre qué tabla y con qué cálculo, y generar el SQL cuando alguien lo pide. Los tres fragmentos siguientes son **ilustrativos**: están inspirados en la sintaxis de la documentación oficial, con nombres inventados de Alimentos Ejemplo, y no se han ejecutado contra una base de datos.

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

**dbt MetricFlow.** **dbt** (*data build tool*) transforma datos dentro del almacén con SQL versionado. Su motor de métricas, **MetricFlow**, define un **modelo semántico** (*semantic model*, una tabla con sus entidades, dimensiones y medidas) y sobre él **métricas** de varios tipos: simples, de razón (*ratio*), derivadas, acumuladas y de conversión, según su [documentación de MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow). La sintaxis siguiente es la del formato más reciente (dbt 1.12 o posterior), en el que la granularidad del tiempo se declara en la columna, junto a `dimension`; las versiones anteriores declaran `semantic_models:` y `measures:` en su lugar.

```
# Ilustrativo: sintaxis de dbt 1.12 o posterior
models:
  - name: fct_ventas_mes
    semantic_model:
      enabled: true
    agg_time_dimension: mes
    columns:
      - name: mes
        granularity: month
        dimension: { type: time }
      - name: producto_id
        entity: { type: foreign, name: producto }
    metrics:
      - name: ingresos_netos
        type: simple
        agg: sum
        expr: ingresos_netos_usd
      - name: utilidad_bruta
        type: simple
        agg: sum
        expr: utilidad_bruta_usd

metrics:
  - name: margen_bruto
    type: ratio
    numerator: utilidad_bruta
    denominator: ingresos_netos
```

La métrica `margen_bruto` es una **razón**: dbt documenta el tipo `ratio` con un `numerator` y un `denominator` ([métricas de razón](https://docs.getdbt.com/docs/build/ratio)), y el tipo `derived` para fórmulas entre métricas, por ejemplo `ingresos - costo` ([métricas derivadas](https://docs.getdbt.com/docs/build/derived)). Verifica siempre la versión de dbt de tu proyecto: la forma de declarar el modelo semántico cambió.

**Cube.** **Cube** define **cubos** (*cubes*, una tabla con su lógica de negocio) con medidas y dimensiones, y su documentación dice que el modelo de datos «convierte las tablas de una fuente en métricas y atributos que todos consultan de la misma manera» ([modelado de datos en Cube](https://docs.cube.dev/docs/data-modeling/overview)). Una medida de tipo `number` puede dividir otras dos, como en su documentación de [conceptos](https://docs.cube.dev/docs/data-modeling/concepts):

```
# Ilustrativo: inspirado en la documentación de Cube
cubes:
  - name: ventas
    sql_table: marts.fct_ventas_mes
    measures:
      - name: ingresos_netos
        sql: ingresos_netos_usd
        type: sum
      - name: utilidad_bruta
        sql: utilidad_bruta_usd
        type: sum
      - name: margen_bruto
        sql: "{utilidad_bruta} / NULLIF({ingresos_netos}, 0)"
        type: number
        format: percent
    dimensions:
      - name: mes
        sql: mes
        type: time
```

**LookML.** **Looker** usa **LookML**, un lenguaje para modelos semánticos: según su [documentación](https://docs.cloud.google.com/looker/docs/what-is-lookml), el SQL de cada expresión se escribe una vez y Looker genera las consultas. Una medida de tipo `number` puede referirse a otras con `${medida}`, y la documentación de [tipos de medida](https://docs.cloud.google.com/looker/docs/reference/param-measure-types) muestra justo el ejemplo de un margen como cociente de dos medidas:

```
# Ilustrativo: inspirado en la documentación de LookML
view: ventas {
  sql_table_name: marts.fct_ventas_mes ;;

  measure: ingresos_netos {
    type: sum
    sql: ${TABLE}.ingresos_netos_usd ;;
  }
  measure: utilidad_bruta {
    type: sum
    sql: ${TABLE}.utilidad_bruta_usd ;;
  }
  measure: margen_bruto {
    type: number
    sql: ${utilidad_bruta} / NULLIF(${ingresos_netos}, 0) ;;
  }
}
```

Los tres comparten la misma idea: una medida base (`sum`), una razón entre dos medidas con protección contra división por cero, y un nombre que es el único camino para pedir ese número. Ninguna es una recomendación: son tres ejemplos del mercado, y el [capítulo 16](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html) las coloca en el panorama de herramientas.

Para un árbol de valor, la capa semántica trae además una ventaja que no es evidente: los nodos del árbol son métricas, y las ramas son métricas **derivadas** de otras. El EBITDA es `ingresos - cogs - opex`. Si el árbol pide el EBITDA a la capa en lugar de recalcularlo, los tableros y el árbol no pueden discrepar.

## Linaje, frescura y calidad: de qué tabla sale cada número y cuándo dejó de ser confiable

Con las definiciones fijas, quedan tres preguntas sobre cada número.

1. **Linaje** (*lineage*): ¿de qué tablas sale? Es el recorrido hacia atrás, del nodo del árbol a la métrica, al modelo del almacén, a la tabla cruda y al sistema fuente. Un estándar abierto, **OpenLineage**, describe este recorrido con un modelo genérico de conjuntos de datos (*datasets*), trabajos (*jobs*) y ejecuciones (*runs*) ([documentación de OpenLineage](https://openlineage.io/docs/)); el curso de [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html) lo trata a fondo.
2. **Frescura** (*freshness*): ¿qué tan reciente es la última carga? dbt permite declararla por fuente con dos umbrales, `warn_after` (aviso) y `error_after` (error), cada uno con una cantidad y una unidad de tiempo, y la comprueba con el comando `dbt source freshness` ([frescura en dbt](https://docs.getdbt.com/reference/resource-properties/freshness)).
3. **Calidad** (*quality*): ¿el dato cumple lo que se espera? Que no haya nulos en una clave, que los totales por cuenta sumen el total del libro. En el modelo de referencia, cada observación lleva un `qualityStatus`, y el comando de reconciliación del proyecto compara los totales declarados con los calculados.

*Diagrama: **El linaje de un número.** De izquierda a derecha: el ERP, la tabla cruda de movimientos de inventario, el modelo de limpieza, la tabla de negocio de costo de materiales por mes, la métrica semántica `costo_material_unitario` y la entrada del árbol. Debajo de cada eslabón, un semáforo de frescura: si la carga de la tabla de negocio pasó su límite, todo lo que está a su derecha se marca como no confiable y arrastra a `FIN.MATERIALS`, a `FIN.COGS` y al EBITDA.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-4))

La frescura importa por su efecto en cascada: un costo de material desactualizado no solo daña esa hoja, vuelve dudoso el COGS y, con él, el EBITDA entero, aunque la fórmula del árbol cuadre. Por eso se vigila en la fuente.

> **Laboratorio interactivo: El viaje de un número**
>
> Haz clic en un nodo del árbol de Alimentos Ejemplo, por ejemplo el costo de materiales, y retrocede paso a paso por su linaje: métrica de la capa semántica, tabla del almacén, tabla cruda y sistema fuente. Después marca un sistema como atrasado y mira qué nodos dejan de ser confiables.
>
> Los nombres de tablas, modelos y métricas son inventados para ilustrar un almacén típico; las cifras son las del modelo de referencia de Alimentos Ejemplo (datos sintéticos). El árbol es una versión reducida: faltan la logística directa y seis partidas de gasto. Elige un nodo del árbol, retrocede paso a paso hasta el sistema fuente y después marca un sistema como atrasado para ver todo lo que deja de ser confiable.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-lab-1

## Planes de cuentas y mapeo contable: del libro mayor a los nodos del árbol

Los nodos financieros del árbol (ingresos, materiales, producción, logística, OPEX) no existen como tales en la contabilidad. El libro mayor tiene **cuentas** (*accounts*) agrupadas en un **plan de cuentas** (*chart of accounts*): ventas por línea de producto, devoluciones y descuentos, materias primas, mano de obra, fletes, gastos. Para llevarlas al árbol hace falta un **mapeo contable**: una tabla de reglas que dice qué cuenta alimenta qué nodo y con qué signo (los ingresos son créditos; los costos y gastos, débitos).

*Diagrama: **Del libro mayor al árbol.** A la izquierda, cuentas contables inventadas con su saldo en millones de dólares: ventas por línea 103,0, devoluciones y descuentos −3,0, materias primas 27,0, planta e indirectos 24,0, fletes 9,0 y gastos operativos 20,0. A la derecha, los nodos del árbol: ingresos 100,0, materiales 27,0, producción 24,0, logística 9,0 y OPEX 20,0. Cada flecha es una regla de mapeo. Abajo, la comprobación: la suma de las cuentas mapeadas debe igualar el total del libro mayor; una cuenta sin mapear hace que no cuadre.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html#15-diagrama-5))

Dos errores se repiten. El primero es la **cuenta sin mapear**: se abre una cuenta nueva en el ERP, nadie la agrega al mapeo y el árbol queda con menos costo del real, sin aviso. El segundo es el **cambio de plan de cuentas**: si la empresa reorganiza sus cuentas, el mapeo debe versionarse, o el árbol de 2026 no se podrá comparar con el de 2025. La defensa de ambos es la reconciliación: una regla que compara, en cada carga, la suma de las cuentas mapeadas con el total contable. El proyecto `evi-ejemplo` incluye un comando que hace esa comprobación sobre el modelo de referencia (`python -m evi reconciliar`) y marca «NO CUADRA» en cada total que no coincide.

## Datos sintéticos para prototipar sin exponer la empresa

Antes de conectar el árbol a los datos reales conviene probarlo con datos inventados: no se arriesga ninguna cifra y cualquiera puede reproducir el resultado. El proyecto genera un historial de **224 indicadores durante 36 meses**, es decir 8.064 observaciones, con una **semilla** (*seed*): un número que fija la secuencia de valores «aleatorios». Con la misma semilla sale exactamente el mismo archivo; con otra, sale uno distinto.

La prueba de que dos archivos son idénticos es un **hash** (*hash*, una huella de largo fijo que cambia por completo si cambia un solo byte del archivo). Con la semilla 42, la huella **SHA-256** (un algoritmo estándar de huella) empieza con `7bb64c0fa816`.

*Esta sección tiene código; si no programas, lee el primer párrafo y salta a «La idea clave».*

### Práctica (en la terminal): La misma semilla, el mismo archivo

Vas a generar el historial sintético dos veces con la misma semilla, una vez con otra, y comparar sus huellas. Corre los comandos desde la raíz del proyecto `evi-ejemplo`.

```
# Windows
python -m evi semilla --meses 36 --semilla 42
python -m evi semilla --meses 36 --semilla 42
python -m evi semilla --meses 36 --semilla 43
certutil -hashfile salida\historico-42.csv SHA256

# macOS y Linux
python3 -m evi semilla --meses 36 --semilla 42
python3 -m evi semilla --meses 36 --semilla 42
python3 -m evi semilla --meses 36 --semilla 43
shasum -a 256 salida/historico-42.csv
# en Linux, si no tienes shasum:
sha256sum salida/historico-42.csv
```

1. Mira la línea «hash corto» de cada ejecución con la semilla 42: son iguales.
2. Mira la de la semilla 43: es otra.
3. Con el comando de huella, comprueba que el archivo `historico-42.csv` tiene el SHA-256 que empieza con `7bb64c0fa816`.

**Qué observar:** una semilla fija vuelve reproducible el conjunto: cualquier persona de la empresa, en cualquier máquina, obtiene el mismo archivo y puede discutir las mismas cifras. Si tu hash difiere, algo cambió en el generador o en el archivo, y esa alerta es lo que se busca.

> **Un caso real.** Una empresa de consumo de la región descubrió que su informe mensual al directorio tenía dos «ventas netas» distintas, una del tablero comercial y otra del tablero financiero, con tres meses de diferencia entre ellas. La causa no era un error: una excluía las devoluciones del mes siguiente y la otra las incluía. Resolverlo les tomó una semana de reuniones; evitarlo habría tomado una línea de código con un nombre. Registraron `ventas_netas` en una capa de métricas, con la regla de las devoluciones escrita, y retiraron la fórmula de los gráficos.

> **En la práctica.** Una capa semántica no se compra en un día ni se escribe entera: se empieza por los diez indicadores que más se discuten en el comité, uno por uno, con un dueño y una fecha de revisión por cada definición. Mientras tanto, la señal de que hace falta es sencilla: cada vez que dos personas llegan a una reunión con números distintos del «mismo» indicador, hay una definición que no está escrita en ningún sitio.

La idea clave: **Si dos tableros calculan distinto el mismo indicador, el árbol se cae: la definición vive en una capa semántica, no en cada gráfico.**

### Pruébate

- **¿Por qué el margen de contribución de Alimentos Ejemplo es 49,0 % y el bruto 40,0 %?**
  Respuesta: El de contribución resta solo el costo variable (51 M) de los ingresos (100 M); el bruto resta todo el COGS (60 M), que incluye 9 M de costo fijo.
- **¿Qué cambia entre ETL y ELT?**
  Respuesta: En ETL se transforma antes de cargar; en ELT se carga el dato crudo y se transforma dentro del almacén.
- **¿Qué hace una capa semántica que un tablero no hace?**
  Respuesta: Guarda la definición de cada métrica en un solo lugar, con nombre y dueño, para que todos los tableros la consulten en lugar de recalcularla.
- **¿Por qué un retraso en la carga de costos de material afecta al EBITDA?**
  Respuesta: Porque el costo de materiales alimenta el COGS y el COGS alimenta el EBITDA: el linaje propaga la duda hacia arriba.
- **¿Qué pasa si una cuenta del libro mayor no está en el mapeo contable?**
  Respuesta: Queda fuera del árbol: la suma de las cuentas mapeadas no iguala el total del libro y la reconciliación falla.
- **¿Qué garantiza una semilla fija?**
  Respuesta: Que el generador produzca exactamente el mismo archivo, con el mismo hash, en cualquier máquina.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el promedio de promedios es un error clásico en una capa de métricas y qué es la paradoja de Simpson?
   Pista: busca «promedio de promedios paradoja de Simpson» y «ratio metric semantic layer».
2. ¿Qué es un esquema en estrella (*star schema*) y por qué los modelos semánticos lo suponen?
   Pista: busca «star schema dimensional modeling Kimball».
3. ¿Qué es la captura de cambios en los datos (*change data capture*, CDC) y cuándo es mejor que copiar tablas enteras cada noche?
   Pista: busca «change data capture CDC ELT».
4. ¿Cómo se versiona un plan de cuentas cuando la empresa se reorganiza sin perder las comparaciones históricas?
   Pista: busca «slowly changing dimensions tipo 2».
5. ¿Qué es un contrato de datos (*data contract*) entre el equipo que genera un dato y el que lo consume?
   Pista: busca «data contracts producer consumer schema».

### Para saber más

- [dbt: acerca de MetricFlow (inglés)](https://docs.getdbt.com/docs/build/about-metricflow) · referencia
- [dbt: modelos semánticos (inglés)](https://docs.getdbt.com/docs/build/semantic-models) · referencia
- [dbt: frescura (inglés)](https://docs.getdbt.com/reference/resource-properties/freshness) · referencia
- [Cube: modelado de datos (inglés)](https://docs.cube.dev/docs/data-modeling/overview) · referencia
- [Looker: qué es LookML (inglés)](https://docs.cloud.google.com/looker/docs/what-is-lookml) · referencia
- [OpenLineage: documentación (inglés)](https://openlineage.io/docs/) · referencia
- [Ingeniería de datos: calidad, linaje y gobierno](https://aaramirez.github.io/ingenieria-de-datos/12-calidad-linaje-y-gobierno.html) · lectura
- [Ingeniería de datos: transformación con dbt](https://aaramirez.github.io/ingenieria-de-datos/10-transformacion-con-dbt.html) · lectura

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

---

# El modelo de datos de EVI: nodos, fórmulas, relaciones y revisiones

*Sebastián Prieto quiere cambiar la fórmula de un indicador de compras y Valeria Saavedra quiere saber, dentro de seis meses, qué fórmula estaba vigente cuando se aprobó un presupuesto. Este capítulo muestra cómo guarda EVI el modelo de la empresa: un nodo por indicador, entidades con cardinalidades claras, revisiones que no se pisan y un contrato JSON que se valida antes de aceptar cualquier cambio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html.

En Alimentos Ejemplo, Sebastián Prieto, gerente de compras, propone cambiar cómo se mide el costo de material, y Valeria Saavedra, directora financiera, pone una condición: «que me quede escrito qué se cambió, quién lo aprobó y que el presupuesto anterior se pueda reproducir tal cual». Eso es un problema de **modelo de datos**: cómo se guarda lo que el [capítulo 17](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html) describió como producto. Es el modelo de EVI (*Enterprise Value Intelligence*), y abre la puerta al [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html), donde ese modelo se calcula.

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.* Los fragmentos **JSON** (*JavaScript Object Notation*, un formato de texto para guardar datos) de este capítulo son del archivo real `modelos/alimentos-ejemplo.json` de `evi-ejemplo`, recortados para que quepan.

## Un nodo canónico por indicador: un solo valor aunque aparezca en muchas vistas

> **Imagínalo así.** Piensa en el número de cédula de una persona. El banco, el hospital y la universidad la conocen con el mismo número y cada uno guarda sus propios datos, pero el número identifica a **una** persona. Si cada institución inventara su propio número, nadie sabría si «María Pérez» del banco es la misma del hospital. Un **nodo canónico** es esa cédula para un indicador: un ID, un valor, y todas las vistas apuntan a él.

El costo de material por unidad aparece en la fórmula de Materiales, en el catálogo de KPI de Compras, en el **scorecard** (*tablero de puntuación*) de la gerencia y en el árbol de procesos. Si cada vista guardara su copia, bastaría una actualización olvidada para que el scorecard mostrara 13,05 mientras el árbol dice 13,50. EVI evita el problema con una regla estructural: **un indicador, un nodo, un valor**. Las vistas guardan solo el ID.

*Diagrama: **Cinco copias contra un nodo canónico.** A la izquierda, cinco vistas con su propia copia del costo de material y el scorecard con una copia vieja de 13,05. A la derecha, un único nodo con ID, unidad y valor al que apuntan las cinco.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html#18-diagrama-1))

Así luce el nodo canónico del costo de material en el JSON real. Lo que no cambia con el escenario (ID, etiqueta, unidad, dueño) vive aquí; el valor base va como **texto decimal**, no como número, por una razón que verás en el capítulo 19.

```
{
  "id": "KPI.PROCUREMENT.MATERIAL_UNIT_COST",
  "kind": "input",
  "label": "Costo de material por unidad",
  "unit": "USD/unit",
  "baseline": "13.50",
  "editability": "scenario",
  "frequency": "annual",
  "level": "L3",
  "area": "compras",
  "aggregation": "weighted:KPI.SALES.VOLUME"
}
```

El ID es una cadena con puntos que se lee como una dirección: dominio (`KPI`), área (`PROCUREMENT`), indicador. `level` es la altura en el árbol (L0 es el EBITDA, L5 el detalle). `aggregation` dice cómo se agrupa a lo largo del tiempo: este costo se promedia **ponderado por volumen**, no con un promedio simple, porque un mes de mucho volumen debe pesar más.

## Las entidades: empresa, revisión, unidad organizativa, proceso, nodo de métrica, fórmula, relación, grupo y miembro de score

Con el nodo como centro, la especificación define 24 entidades. Agruparlas en seis bandas ayuda a no perderse: **estructura** (empresa, revisión, unidades, roles, procesos, actividades), **modelo** (fórmula, nodo de métrica, relación, cuenta financiera, restricción, objetivo, grupo y miembro de score), **datos** (observaciones y fuentes), **simulación** (escenarios e instantáneas), **mejora** (oportunidades, iniciativas, beneficios y evidencias) y **gobierno** (capacidades de agentes y eventos de auditoría).

*Diagrama: **Las entidades en seis grupos con sus cardinalidades.** Una empresa tiene muchas revisiones; una unidad organizativa, muchos procesos; un proceso, muchos nodos; un nodo se relaciona con muchos nodos a través de relaciones; un grupo de score tiene muchos miembros.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html#18-diagrama-2))

Las cardinalidades se leen como en una oficina con archivadores: **1:N** («uno a muchos») es una carpeta con muchas hojas; **N:M** («muchos a muchos») es una tabla intermedia, como una lista de asistencia que une alumnos y clases. En el modelo, la relación entre dos nodos es la tabla intermedia por excelencia: un nodo alimenta a varios y es alimentado por varios.

Mira el corazón del modelo, una fórmula y la relación que la acompaña. La fórmula es un **dato** (un árbol, no un texto que se ejecuta), y la relación `FORMULA_INPUT` declara de qué depende el nodo:

```
{
  "id": "F.MATERIALS",
  "outputNodeId": "FIN.MATERIALS",
  "expressionAst": {
    "op": "mul",
    "args": [
      {"ref": "KPI.SALES.VOLUME"},
      {"ref": "KPI.PROCUREMENT.MATERIAL_UNIT_COST"}
    ]
  },
  "unit": "USD"
}
```

```
{"id": "R.068", "sourceId": "KPI.LOGISTICS.OTIF", "targetId": "KPI.SERVICE.CHURN",
 "type": "ESTIMATED_DRIVER", "status": "hypothesis",
 "description": "Hipótesis: más OTIF, menos churn. No calcula: falta función validada."}
```

La primera es una fórmula que calcula; la segunda, una hipótesis que no calcula, y el campo `status` lo dice. El modelo real tiene 38 nodos (19 entradas, 3 observados, 16 calculados), 16 fórmulas y 72 relaciones; en el [capítulo 17](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html) contaste cuáles calculan.

Hay otra entidad pequeña pero decisiva, el **grupo de score** (`ScoreGroup`) y sus **miembros** (`ScoreMember`), que guardan los pesos del [capítulo 9](https://aaramirez.github.io/arboles-de-valor/09-el-score.html). Una aclaración sobre la revisión que usamos: en `rev-demo-001` los pesos todavía viven en el catálogo de KPI y el modelo trae `scoreGroups: []`, una lista vacía. Los pesos van en **puntos básicos** (*basis points*, bps) como números enteros: 40 % es 4.000 bps. Así se evita que una suma de decimales dé 99,99999 % y obliga a una regla simple: los pesos de un grupo suman exactamente 10.000.

> **Laboratorio interactivo: Diagrama de entidades**
>
> Elige una entidad en la lista o haz clic en su caja del mapa. Mira sus campos esenciales, con qué otras entidades se relaciona y con qué cardinalidad. Las relaciones marcadas «especificación» están escritas en ella; las otras se deducen de un campo que apunta a otra entidad.
>
> Los campos son los de la tabla de entidades de la especificación (además del `id`). Las cardinalidades marcadas «especificación» están escritas allí; las marcadas «por el campo» se deducen de un campo que apunta a otra entidad (por ejemplo `processId`). Elige la entidad en la lista o haz clic en su caja del mapa.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html#18-lab-2

## Escenarios, instantáneas de cálculo, oportunidades, iniciativas, beneficios y evidencia

Hasta aquí, el modelo es la **receta**. Lo que se hace con ella genera cuatro familias de registros que apuntan a una revisión del modelo:

- **Escenario** (`Scenario`): una lista de ajustes a las entradas, con un nombre. No modifica el modelo; es el «¿qué pasa si?» guardado.
- **Instantánea de cálculo** (`CalculationSnapshot`): el resultado de calcular una revisión con unas entradas: valores, errores, avisos y un **hash**, la huella digital de las entradas (el [capítulo 19](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html) explica cómo se obtiene). Es la fotografía que todas las pantallas leen.
- **Oportunidad** (`Opportunity`) e **iniciativa** (`Initiative`): lo que se decide hacer. Una oportunidad nace de un escenario; una iniciativa la convierte en trabajo, con dueño, fechas y presupuesto.
- **Beneficio** (`Benefit`) y **evidencia** (`Evidence`): lo que se espera ahorrar y con qué se demostrará. Un beneficio lleva una **clave económica**: cuenta, alcance, periodo y causa. Con ella se impide contar dos veces el mismo ahorro; ese control es del [capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html).

Cada eslabón apunta al anterior, de modo que la cadena **escenario, oportunidad, iniciativa, beneficio y evidencia** se puede recorrer en los dos sentidos: de una evidencia al escenario que la justificó, y de ahí a la revisión del modelo y a las entradas exactas. Es la trazabilidad que el capítulo 17 pedía como principio.

## Revisiones inmutables y `schemaVersion`: cambiar la estructura crea una revisión, no un escenario

Aquí está la distinción más importante del capítulo. Cambiar un **valor** para ver qué pasaría («costo de material a 12,15») es un escenario y no toca el modelo. Cambiar la **estructura** (una fórmula, un peso, un nodo, una relación) es otra cosa: crea una **revisión** nueva.

> **Imagínalo así.** Una revisión es una edición de un libro. Si el autor corrige un capítulo, no tacha la edición vendida: publica la segunda, con un número, y las dos coexisten. Quien compró la primera sigue pudiendo leer exactamente lo que leyó. Un escenario, en cambio, es una nota a lápiz en el margen de **una** edición: no cambia el libro.

*Diagrama: **Revisión contra escenario.** A la izquierda, lo que crea una revisión nueva e inmutable con su `parentRevisionId`: una fórmula, un peso, un nodo, una relación o el `schemaVersion`. A la derecha, lo que crea un escenario: cambiar valores de entradas autorizadas.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html#18-diagrama-4))

Las revisiones son **inmutables**: una vez publicadas no se editan, y la anterior queda recuperable. Cada una guarda su `parentRevisionId`, así que forman una cadena. Dos campos de la cabecera del JSON lo anclan:

```
{
  "schemaVersion": "1.0.0",
  "revisionId": "rev-demo-001",
  "company": {"name": "Alimentos Ejemplo S.A.", "currency": "USD",
              "fiscalCalendar": "12 meses, cierre en noviembre"},
  "roles": [{"id": "ROL.COMPRAS", "name": "Gerencia de compras"}, "..."],
  "nodes": ["..."], "formulas": ["..."], "relationships": ["..."],
  "constraints": ["..."], "scoreGroups": []
}
```

`revisionId` identifica **qué modelo** es; `schemaVersion` identifica **qué forma** tiene el archivo. Son dos cosas distintas: puedes tener muchas revisiones con el mismo esquema, y un cambio de esquema (por ejemplo, agregar un campo obligatorio) exige una versión nueva y una migración. Fíjate también en `"scoreGroups": []`: en esta revisión los pesos viven en el catálogo, no en el modelo.

El número `1.0.0` tiene la forma del versionado semántico (*semantic versioning*: mayor.menor.parche), una convención muy común en el mercado. La especificación no habla de semver: solo pide un `schemaVersion` para el formato. Numerarlo así es una propuesta del curso.

El hash de entradas del capítulo 19 incluye el `revisionId`: por eso, si cambia la revisión, cambia el hash aunque no cambie ni una entrada.

## El contrato JSON y su validación con uniones discriminadas (Zod en TypeScript, Pydantic en Python)

Un **contrato** es un acuerdo escrito sobre la forma de los datos: qué campos hay, de qué tipo y cuáles son obligatorios. El JSON es el contrato de EVI: lo que se exporta, se importa, se versiona y, en el futuro, viajaría entre un navegador y un servidor.

Para validarlo se usan bibliotecas de esquemas: **Zod** en TypeScript, **Pydantic** en Python (la especificación elige la primera; `evi-ejemplo` valida con código propio de la biblioteca estándar, para no depender de nada). Las dos comparten una herramienta clave: la **unión discriminada** (*discriminated union*). Un nodo puede ser de cuatro clases (entrada, calculado, observado, estimado) y cada clase exige campos distintos; un campo, `kind`, decide cuáles.

*Diagrama: **La unión discriminada de un nodo.** Todo nodo lleva `id`, `unit` y `frequency`; el campo `kind` decide el resto. Una entrada (`input`) exige `baseline` y `editability`; un calculado (`calculated`), un `formulaId`; observados y estimados, solo los campos comunes.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html#18-diagrama-3))

La ventaja es la claridad del error. Sin la unión, un nodo mal formado produce un mensaje genérico; con ella, el validador dice «una entrada necesita `baseline`». La sintaxis es corta en Zod y en Pydantic; en este curso basta con la idea. Los cursos [«TypeScript»](https://aaramirez.github.io/typescript/) y [«Programación en Python»](https://aaramirez.github.io/programacion-python/) cubren la herramienta y [«Backend»](https://aaramirez.github.io/backend/) el uso en un servidor.

El validador de EVI no se detiene en el primer problema: devuelve **todos** los errores, cada uno con un código tipado y un lugar. Los códigos del contrato son:

| Código | Qué significa |
|---|---|
| `SCHEMA_INVALID` | Falta un campo, el tipo es otro o un decimal no es texto |
| `DUPLICATE_ID` | Dos nodos, fórmulas o relaciones con el mismo ID |
| `MISSING_REFERENCE` | Una fórmula o relación apunta a algo que no existe |
| `UNIT_MISMATCH` | Las unidades de una fórmula no cuadran |
| `CYCLE` | Las fórmulas se necesitan unas a otras en círculo |
| `WEIGHT_SUM` | Los pesos de un grupo no suman 10.000 bps |

Un código tipado, a diferencia de un mensaje de texto, se puede procesar: la pantalla resalta el nodo, la prueba automática comprueba el código y un agente sabe qué corregir. Rómpelo tú mismo:

> **Laboratorio interactivo: Validador de contratos**
>
> Edita el JSON de un fragmento del modelo, o usa los botones para romperlo de una manera. Mira qué códigos aparecen y en qué parte. Pulsa «Todos a la vez» para ver que el validador no se detiene en el primer error, y «Restaurar el original» para volver.
>
> Es una versión reducida de `contrato.validar_datos` en JavaScript, con las mismas reglas y los mismos códigos: devuelve **todos** los errores, no solo el primero, y trabaja en «staging»: el modelo del fragmento original nunca se toca. Puedes editar el texto a mano; si el JSON no se puede leer, el primer error es `SCHEMA_INVALID`. El fragmento es de Alimentos Ejemplo: 200.000 clientes × 10 unidades por cliente = 2.000.000 de unidades.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html#18-lab-1

## Importar en staging: validar todo antes de tocar el estado

Imagina que recibes un pedido de cien cajas y descubres que veinte están rotas. Si ya las guardaste en la bodega mezcladas con el inventario bueno, ahora tienes un problema; si las abriste primero en el muelle de recepción, no hay problema. Ese muelle es el **staging** (zona de preparación): el archivo se carga allí, se somete a todas las comprobaciones y **solo si pasan todas** se promueve a revisión activa.

*Diagrama: **Importar en staging.** El archivo JSON entra a una zona de preparación y pasa seis comprobaciones: esquema, IDs únicos, referencias, fórmulas y unidades, ciclos y pesos. Si hay errores, se listan todos y el modelo activo no cambia; si no hay, se crea una revisión nueva.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html#18-diagrama-5))

Esta política tiene una consecuencia práctica y es la que pide el requisito de integridad de la especificación (NFR-04): **ninguna revisión inválida llega a estar activa y la importación es atómica**: o entra todo o no entra nada. Compruébalo con el proyecto:

### Práctica (en la terminal): Valida el modelo bueno y el modelo roto

Vas a validar dos archivos del proyecto `evi-ejemplo`: el modelo de Alimentos Ejemplo y otro, `roto.json`, con cinco errores puestos a propósito. Necesitas el proyecto descargado y preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html). Corre los comandos desde la carpeta `evi-ejemplo`.

```
# Windows
python -m evi validar modelos/alimentos-ejemplo.json
python -m evi validar modelos/roto.json

# macOS y Linux
python3 -m evi validar modelos/alimentos-ejemplo.json
python3 -m evi validar modelos/roto.json
```

1. Con el primero, mira el mensaje de que el modelo es válido, con cero errores.
2. Con el segundo, mira la tabla de errores: código, dónde y mensaje.
3. Cuenta los errores y mira los códigos distintos que aparecen.
4. Mira el código de salida del segundo comando (en PowerShell, `$LASTEXITCODE`; en macOS y Linux, `echo $?`).

**Qué observar:** que el archivo roto produce cinco errores de cinco códigos distintos (`DUPLICATE_ID`, `MISSING_REFERENCE`, `UNIT_MISMATCH`, `CYCLE` y `WEIGHT_SUM`) en una sola pasada, que el comando termina con código 1, y que ningún error impide encontrar los demás: el validador los lista todos juntos. Aun así, el archivo roto no podría pasar a ser el modelo activo.

La salida del segundo comando es esta (recortada a las columnas):

```
modelos/roto.json: 5 error(es)
Código             Dónde      Mensaje
DUPLICATE_ID       X.COSTO    el ID de nodo X.COSTO está repetido
MISSING_REFERENCE  F.MARGEN   la fórmula usa X.NO_EXISTE, que no existe
UNIT_MISMATCH      F.MEZCLA   no se pueden combinar USD con unit
CYCLE              X.A        ciclo de cálculo: X.A → X.B → X.A
WEIGHT_SUM         SG.PRUEBA  los pesos suman 9500 bps y deben sumar 10000 (100 %)
```

## Del almacenamiento local a PostgreSQL y, solo si hace falta, a una base de grafos

La versión 0.1 de EVI no tiene servidor: guarda el modelo como un archivo JSON exportable y, en el navegador, en un almacenamiento local o en memoria. Para producción, la especificación dice poco y con cuidado: el modelo es **exportable y migrable a PostgreSQL**, una base de datos relacional, y una base de grafos «se evalúa después», según las consultas y la escala. Eso es todo.

Cómo se vería esa migración es **una propuesta del curso**, no de la especificación: las entidades como tablas, las relaciones como una tabla intermedia con claves foráneas y las fórmulas en una columna `jsonb` (JSON binario, que permite consultar dentro del documento).

*Diagrama: **Tres escalones de almacenamiento.** Primero un archivo JSON y el almacenamiento del navegador (versión 0.1); después PostgreSQL, destino de migración que nombra la especificación (el diseño de tablas, claves foráneas y `jsonb` es una propuesta del curso); y, solo si una consulta real lo exige, una base de grafos que la especificación deja para evaluar después.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html#18-diagrama-6))

¿Y la base de grafos? Es tentadora, porque el modelo **es** un grafo. Pero 38 nodos o 200 indicadores caben en memoria y una base relacional resuelve las consultas habituales (los antecesores de un nodo, por ejemplo) con consultas recursivas. La especificación lo deja para después, y la regla que se desprende es de ingeniería sensata: **no cambiar de tecnología hasta que una necesidad medida lo pida**. Las bases relacionales y su teoría se ven en el curso [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/) y los canales de datos en [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/).

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región guardaba el modelo de su tablero en una hoja de cálculo compartida. Un día, alguien cambió una fórmula del margen, y la cifra del comité del mes siguiente no cuadró con la del anterior. Nadie pudo decir qué se había cambiado ni cuándo. Al pasar el modelo a un archivo versionado con revisiones, cada cambio dejó una versión con autor y fecha, y reproducir la cifra del mes anterior pasó a ser abrir la revisión anterior.

La idea clave: **El modelo de la empresa es un dato versionado y validado, no un archivo que se edita a mano: cada cambio deja una revisión.**

### Pruébate

- **¿Qué problema evita un nodo canónico?**
  Respuesta: Que cada vista guarde su propia copia del valor de un indicador y que las copias se desincronicen (por ejemplo, un scorecard con 13,05 mientras el árbol dice 13,50).
- **Un analista cambia el peso de un indicador en el score. ¿Eso crea un escenario o una revisión?**
  Respuesta: Una revisión: cambiar un peso es cambiar la estructura del modelo. Un escenario solo cambia valores de entradas autorizadas.
- **¿Para qué sirve el `schemaVersion` si ya existe el `revisionId`?**
  Respuesta: El `revisionId` dice qué modelo es; el `schemaVersion` dice qué forma tiene el archivo. Pueden cambiar de manera independiente.
- **¿Por qué el validador devuelve todos los errores y no se detiene en el primero?**
  Respuesta: Para poder corregir el archivo en una sola pasada y porque un código tipado por error permite que la pantalla, las pruebas o un agente los procesen.
- **¿Qué gana la importación en *staging*?**
  Respuesta: Que el modelo activo nunca quede a medias: si hay un solo error, se rechaza el archivo completo y el estado no cambia.
- **¿Por qué los pesos van en puntos básicos enteros y no en decimales?**
  Respuesta: Para que la suma sea exacta: 6.000 más 4.000 son 10.000, sin los redondeos que dan 99,99999 %.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **JSON Schema** y en qué se parece y en qué se diferencia de lo que hace Zod?
   Pista: busca «JSON Schema vs Zod».
2. ¿Qué es un **cambio incompatible** (*breaking change*) en un esquema de datos y cómo lo detectan las herramientas antes de publicar?
   Pista: busca «schema breaking change detection».
3. ¿Qué es una **migración de esquema** y por qué las bases de datos las versionan?
   Pista: busca «database schema migration».
4. ¿Cómo se escribe una **consulta recursiva** (*recursive CTE*) en **SQL** (*Structured Query Language*, el lenguaje de las bases relacionales) que liste todos los antecesores de un nodo?
   Pista: busca «recursive CTE PostgreSQL tree».

### Para saber más

- [Zod: documentación (inglés)](https://zod.dev/) · referencia
- [Pydantic: uniones (inglés)](https://docs.pydantic.dev/latest/concepts/unions/) · referencia
- [JSON Schema: guía para entenderlo (inglés)](https://json-schema.org/understanding-json-schema) · referencia
- [PostgreSQL: tipos JSON (inglés)](https://www.postgresql.org/docs/current/datatype-json.html) · referencia

---

# El motor de cálculo: un lenguaje de fórmulas seguro, el DAG y el decimal

*Cuando Sebastián Prieto baja el costo del material de 13,50 a 12,15 dólares, Valeria Saavedra espera una cifra que cuadre al centavo y que mañana, con los mismos datos, sea idéntica. Este capítulo abre el motor de EVI: fórmulas que son datos y no código, un orden de cálculo sin círculos, dinero en decimal y una fotografía del resultado que se puede reproducir y comprobar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html.

En Alimentos Ejemplo, Sebastián Prieto, gerente de compras, negocia el costo del material: de 13,50 a 12,15 dólares por unidad. Valeria Saavedra, directora financiera, pregunta cuánto sube el EBITDA. La respuesta tiene que ser una sola, exacta y repetible. El [capítulo 17](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html) mostró el producto y el [capítulo 18](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html) el modelo de datos; ahora toca el motor de EVI (*Enterprise Value Intelligence*) que los calcula. Este capítulo es el dueño de tres ideas que el resto del curso solo cita: el **DSL** (*domain-specific language*, lenguaje específico de dominio) de fórmulas, el **DAG** (*directed acyclic graph*, grafo dirigido acíclico) de cálculo y el **decimal**.

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.* Los fragmentos son de `evi-ejemplo` (`evi/formulas.py`, `grafo.py`, `motor.py`, `unidades.py` y `escenarios.py`), recortados y sin cambios de lógica.

## Por qué nunca `eval`: la fórmula como AST (*Abstract Syntax Tree*, árbol de sintaxis abstracta) con operadores permitidos

> **Imagínalo así.** Una fórmula de EVI es una receta escrita en una ficha, no un cocinero que improvisa. La receta dice «mezclar volumen con precio» y el motor es un cocinero que solo sabe diez verbos. Si alguien escribe en la ficha «abrir la caja fuerte», el cocinero no la abre: la ficha se rechaza porque ese verbo no existe. Ese vocabulario cerrado y propio de un oficio es el lenguaje de fórmulas que EVI define.

La tentación de un programador es guardar la fórmula como texto, por ejemplo `"volumen * precio"`, y ejecutarla con la función `eval` del lenguaje. Es cómodo y es un agujero de seguridad: `eval` ejecuta **cualquier** código, y el modelo es un archivo que otra persona puede editar o importar. Un texto como `__import__("os").system(...)` dejaría de ser una fórmula para ser una orden al computador. Esta familia de fallos se llama **inyección de código** (*code injection*). La defensa es un vocabulario cerrado como el de la analogía: el DSL de EVI.

La salida es guardar la fórmula como un **árbol de sintaxis abstracta** (AST): un dato en **JSON** (*JavaScript Object Notation*, un formato de texto para guardar datos) con solo tres formas posibles.

```
# evi/formulas.py: las tres formas permitidas y los diez operadores
{"const": "50", "unit": "USD/unit"}      # una constante, escrita como texto
{"ref": "KPI.PRICING.NET_PRICE"}         # el valor de otro nodo
{"op": "mul", "args": [ ..., ... ]}      # una operación sobre otras fórmulas

OPERADORES = {
    "add": (2, None), "sub": (2, None), "mul": (2, None), "div": (2, 2),
    "neg": (1, 1), "abs": (1, 1), "min": (2, None), "max": (2, None),
    "sum": (1, None), "clamp": (3, 3),
}
```

Cada operador declara cuántos argumentos acepta (el máximo `None` significa «los que quieras»). Evaluar una fórmula es **recorrer el árbol**, y nada más: no hay forma de que un dato se convierta en una instrucción.

*Diagrama: **De la fórmula al árbol.** Ingresos es una multiplicación de Volumen y Precio neto; Producción es una suma de un producto y un costo fijo. A la derecha, las tres formas permitidas (constante, referencia, operación) y los diez operadores.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-diagrama-1))

El validador comprueba la **forma** antes de mirar unidades o valores, y pone límites: 12 niveles de profundidad y 200 nodos por fórmula, para que una fórmula gigante no agote el computador.

```
def _validar(nodo, profundidad, errores, contador):
    ...
    if "const" in nodo:   _validar_constante(...)
    elif "ref" in nodo:   ...
    elif "op" in nodo:    _validar_operacion(...)
    else:
        errores.append(ErrorEVI("SCHEMA_INVALID",
            f"clave no permitida en la fórmula: {sorted(claves)}"))
```

Y las constantes se escriben como **texto** (`"13.50"`, no `13.5`): ya verás por qué en la sección del decimal. Con un nombre de operador raro, el resultado es un rechazo, no una ejecución:

> **Laboratorio interactivo: Evaluador de fórmulas**
>
> Arma una fórmula con un operador y dos o tres argumentos (nodos del modelo, constantes o una sub-fórmula). Mira su árbol en JSON, su lectura, su unidad y su valor exacto. Después provoca los errores: elige el operador `__import__`, suma dólares con unidades, o divide entre cero.
>
> El orden de comprobación es el del motor: primero la **forma** del árbol (`validar_ast`), después las **unidades** (`unidad_de`) y al final el **valor** (`evaluar`). Nada de esto ejecuta código: la fórmula es un dato que se recorre. Los valores son los de la base de Alimentos Ejemplo; «Volumen», «Ingresos», «COGS», «OPEX» y «EBITDA» son nodos calculados.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-lab-1

### Práctica (en la terminal): Intenta colar código en una fórmula

Vas a ver cómo el motor rechaza una fórmula disfrazada de código y cómo detecta unidades que no cuadran y una división por cero. Necesitas el proyecto `evi-ejemplo` preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html). Corre el comando desde la carpeta `evi-ejemplo`.

```
# Windows
python -m cap19.formulas_a_prueba

# macOS y Linux
python3 -m cap19.formulas_a_prueba
```

1. Mira el resultado de las dos fórmulas disfrazadas (`__import__` y `eval`).
2. Mira qué pasa al sumar USD con unidades.
3. Mira las dos últimas: una división entre cero y una división entre unidades que sale bien.

**Qué observar:** que las fórmulas disfrazadas terminan en `SCHEMA_INVALID` sin ejecutar nada, que la suma de unidades distintas da `UNIT_MISMATCH` sin calcular, y que dividir entre cero da `DIV_ZERO` pero la unidad (USD/unit) sí se conoce.

## Unidades y dimensiones: no sumar dólares con kilos ni una tasa mensual con un importe anual

Una cifra sin unidad es una trampa. Sumar 100.000.000 de dólares con 2.000.000 de unidades no tiene sentido, aunque las dos sean números. En física se resuelve con **análisis dimensional**; EVI lo hace igual: cada nodo y cada constante tienen unidad, y el motor la **calcula** para cada fórmula.

Una unidad es un conjunto de unidades base con exponentes. `USD/unit` es dólares a la uno y unidades a la menos uno. Multiplicar **suma** los exponentes y dividir los **resta**, y lo que queda en cero se cancela:

```
# evi/unidades.py
@dataclass(frozen=True)
class Unidad:
    factores: tuple = ()          # ((base, exponente), ...) sin ceros

def _combinar(a, b, signo):       # signo = 1 multiplica, -1 divide
    exponentes = dict(a.factores)
    for base, exp in b.factores:
        exponentes[base] = exponentes.get(base, 0) + signo * exp
    return Unidad(tuple(sorted((b, e) for b, e in exponentes.items() if e != 0)))
```

La regla de oro: **multiplicar y dividir combinan unidades; sumar y restar las exigen iguales.**

*Diagrama: **El álgebra de unidades.** Clientes × pedidos por cliente × unidades por pedido da unidades: clientes se cancela con clientes y pedidos con pedidos. Sumar USD con unidades es un error de unidad; dividir USD entre USD por unidad da unidades.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-diagrama-2))

```
def unidad_de(ast, unidades_de_nodos):
    ...
    if op in ("mul", "div"):
        resultado = unidades[0]
        for u in unidades[1:]:
            resultado = resultado * u if op == "mul" else resultado / u
        return resultado
    resultado = unidades[0]
    for u in unidades[1:]:
        exigir_iguales(resultado, u, texto_de(ast))   # UNIT_MISMATCH si no
    return resultado
```

La comprobación ocurre al **validar el modelo**, antes de calcular. Un error de unidades se encuentra una vez, en el escritorio del analista, no el día del cierre. Es el mismo principio de los tipos estáticos en los lenguajes de programación (ver el curso [«TypeScript»](https://aaramirez.github.io/typescript/)), aplicado a la contabilidad. Y evita el error clásico del capítulo [«Descomponer sin trampas»](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html): mezclar una tasa mensual con un importe anual.

## El DAG y el orden topológico de Kahn; detectar un ciclo

Las fórmulas se necesitan unas a otras: el EBITDA necesita Ingresos, COGS y OPEX; Ingresos necesita Volumen y Precio; Volumen necesita clientes, frecuencia y unidades por pedido. Esas dependencias forman un grafo dirigido, y para calcular hay una condición: **no puede haber círculos**. Si A necesita a B y B necesita a A, ninguno puede calcularse primero. Un grafo dirigido sin ciclos es un **DAG**.

Lo notable es de dónde salen las aristas: **no se dibujan a mano, salen de las fórmulas**. Cada `{"ref": ...}` dentro de una fórmula es una flecha. Por eso el grafo de cálculo y las fórmulas nunca pueden contradecirse.

*Diagrama: **El DAG de ingresos y COGS de Alimentos Ejemplo.** Diez entradas a la izquierda, el volumen vendido que sale de tres de ellas, cuatro partidas intermedias, COGS y EBITDA a la derecha. El camino del costo de material está en naranja. (Las siete partidas de OPEX se pliegan en un solo nodo.)* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-diagrama-3))

El orden de cálculo es un **orden topológico** (*topological sort*: una fila en la que cada nodo aparece después de todo lo que necesita), y se obtiene con el **algoritmo de Kahn**, un método de 1962. Piensa en armar una pizza: no puedes hornear antes de poner la salsa. El algoritmo cuenta, por cada nodo, cuántas dependencias le **faltan**; los que no esperan a nadie están listos. Saca uno, lo anota, y les resta una espera a los que lo usaban; quienes llegan a cero pasan a la cola.

```
# evi/grafo.py (recortado)
def orden_topologico(deps, con_pasos=False):
    faltan = {n: len(set(d)) for n, d in deps.items()}
    ...
    listos = sorted(n for n, c in faltan.items() if c == 0)
    orden = []
    while listos:
        nodo = listos.pop(0)                   # el de menor ID: determinista
        orden.append(nodo)
        liberados = []
        for dependiente in sorted(usado_por[nodo]):
            faltan[dependiente] -= 1
            if faltan[dependiente] == 0:
                liberados.append(dependiente)
        listos = sorted(listos + liberados)
    if len(orden) < len(deps):                 # sobraron nodos: hay un ciclo
        ruta = _buscar_ciclo(deps, ...)
        raise ErrorEVI("CYCLE", "ciclo de cálculo: " + " → ".join(ruta), ruta=ruta)
    return orden, pasos
```

Dos detalles de diseño. Primero, la cola se ordena por ID: con el mismo modelo, el orden es **siempre el mismo**, que es lo que permite reproducir el **hash** (la huella digital de las entradas, que verás al final del capítulo). Segundo, si la cola se vacía y quedan nodos, esos nodos esperan unos a otros: hay un ciclo, y el motor busca su ruta con una pasada en profundidad para decirte exactamente cuál es.

*Diagrama: **Kahn paso a paso.** A la izquierda, un grafo reducido de cinco nodos; a la derecha, la tabla de cada paso con la cola, el nodo que sale y los que libera. Abajo, el mismo método sobre un ciclo (X.A y X.B): la cola se vacía con nodos sin ordenar.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-diagrama-4))

> **Laboratorio interactivo: Orden topológico**
>
> Recorre el grafo de ingresos y COGS con Kahn, paso a paso o en automático. Mira la cola y qué nodos libera cada paso. Después agrega una dependencia que cierra un ciclo (clientes pasa a depender de ingresos) y mira dónde se atasca el algoritmo. Prueba también el vínculo descriptivo, que no entra al DAG.
>
> Es el subgrafo de ingresos y COGS del modelo real (las siete partidas de OPEX se pliegan en una entrada); el modelo completo, con sus 38 nodos, se recorre con `python -m evi orden --pasos`. La cola se ordena por ID para que el resultado sea siempre el mismo. El número bajo cada nombre es cuántas dependencias le faltan.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-lab-2

El modelo trae una prueba de esta distinción. Una relación descriptiva (el **churn**, la fracción de clientes que se van, *apoya* al **OTIF**, *On Time In Full*, las entregas a tiempo y completas: la `R.071`) cierra un círculo con una hipótesis (`R.068`: el OTIF *podría* bajar el churn), y eso es legal: solo el **subgrafo de cálculo** debe ser un DAG. El grafo descriptivo puede tener los ciclos que la realidad tenga.

Con `python -m evi orden --pasos` ves el orden de los 38 nodos: sale primero `FIN.ADMIN_PAYROLL`, el EBITDA sale casi al final (paso 35 de 38) y el volumen (paso 28) libera de golpe a Materiales, Producción, Logística, Costo variable e Ingresos. Con `python -m evi orden --modelo modelos/roto.json` el motor responde `CYCLE: ciclo de cálculo: X.A → X.B → X.A` y termina con código 1.

## Ajustes absolutos, relativos y en puntos porcentuales; un ajuste por entrada

Un **escenario** cambia entradas, no resultados. No puedes «poner el EBITDA en 25 millones»: puedes cambiar el precio, los clientes o los costos y ver adónde llega. Los ajustes (en el código, *overrides*) tienen tres modos:

| Modo | Qué hace | Ejemplo |
|---|---|---|
| `absolute` | Reemplaza el valor | Costo de material = 12,15 |
| `relative` | Cambio proporcional: nuevo = base × (1 + valor) | Precio +1 % se escribe `0.01` |
| `percentagePoints` | Suma puntos a una razón | Rotación −5 pp (puntos porcentuales) se guarda `-0.05`: de 20 % a 15 % |

La diferencia entre un 5 % relativo y 5 puntos porcentuales es la que más se confunde: bajar la rotación de 20 % «un 5 %» da 19 %; bajarla «5 puntos» da 15 %. Los puntos solo valen para razones (nada tiene sentido en «−5 pp» de dólares).

```
# evi/escenarios.py (recortado)
if nodo.tipo != "input" or nodo.editabilidad != "scenario":
    raise ErrorEVI("INVALID_OVERRIDE", f"{o.nodo} no es una entrada editable: "
                   "un nodo calculado se cambia por sus entradas", o.nodo)
if o.nodo in vistos:
    raise ErrorEVI("INVALID_OVERRIDE", f"{o.nodo} tiene más de un override ...", o.nodo)
...
if o.modo == ABSOLUTO:   nuevo = o.valor
elif o.modo == RELATIVO: nuevo = base * (1 + o.valor)
else:                    nuevo = base + o.valor      # puntos porcentuales
```

Hay tres reglas de higiene: solo se cambian **entradas editables**; **un solo ajuste por entrada** (dos ajustes al mismo nodo serían ambiguos); y el resultado no puede ser negativo, ni una razón salirse de 0 a 1. Y la regla más importante: **la base nunca se modifica**; el motor aplica los ajustes sobre una copia.

Todo esto ocurre dentro de un **pipeline** (*tubería de procesamiento*: una cadena de pasos en la que cada uno recibe lo que dejó el anterior). La especificación lo describe en diez pasos; la figura muestra siete, uno por caja, con el número del paso de la especificación debajo de cada una.

*Diagrama: **El pipeline de evaluación: siete de los diez pasos de la especificación.** Cargar la revisión y la base, validar, derivar las aristas y ordenarlas, validar los ajustes, aplicarlos sobre una copia y evaluar en orden, revisar restricciones y construir la instantánea con su hash. Quedan fuera el paso 8 (márgenes, score y puente, que salen del mismo recorrido) y el 10 (persistir). La base queda aparte, intacta.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-diagrama-5))

## Dinero en decimal, no en coma flotante, y dividir por cero sin inventar ceros

Los computadores guardan los números con decimales como **coma flotante** (*float*), en binario. Y en binario, 0,1 no cabe exacto, como 1/3 no cabe exacto en decimal. El resultado es el famoso. Si escribes `print(0.1 + 0.2)` en Python, la salida es:

```
0.30000000000000004
```

Para dibujar un gráfico, ese error invisible no importa. Para dinero sí: cuando un contador compara el EBITDA del sistema con el del libro, la comparación pregunta «¿son iguales?», y 25.580.599,999999993 **no es** 25.580.600. El motor usa `Decimal`, la aritmética decimal de Python, con 28 dígitos significativos:

```
# evi/formulas.py
from decimal import Decimal, localcontext
PRECISION = 28

def evaluar(ast, valores, donde=None):
    with localcontext() as ctx:
        ctx.prec = PRECISION
        return _evaluar(ast, valores, donde)
```

Por eso las constantes viajan como texto (`"13.50"`): un `13.5` en JSON ya pasó por un número binario. Con el caso T-FIN-07 de la especificación (precio +2 %, clientes +3 %, tres costos −2 % y OPEX −5 %), la diferencia se ve a simple vista. Esta es la salida de `python -m cap19.float_contra_decimal`, recortada (la práctica de más abajo la corre completa):

```
EBITDA de T-FIN-07 (el valor esperado es 25,580,600):
  con Decimal (el motor) = 25580600.000000
  con float              = 25580599.999999993
  ¿float == 25580600?    = False
  ¿Decimal == 25580600?  = True
```

Con `float` el resultado queda a menos de una centésima de millonésima de dólar del valor correcto, una diferencia invisible; pero una comparación de igualdad no perdona, y la reconciliación contable es exactamente eso.

> **En la práctica.** En programas de contabilidad y facturación es costumbre guardar el dinero como un **entero de centavos** o como decimal. En JavaScript, que no trae decimal exacto en el lenguaje, se usan bibliotecas como `decimal.js`; la especificación de EVI pide exactamente eso para su motor en TypeScript.

Hay una segunda mitad: **dividir por cero**. Un `float` devuelve infinito o «no es un número», y esos valores se propagan en silencio por todo el árbol. Peor aún sería «arreglarlo» devolviendo cero: un margen de cero parece un dato. El motor hace lo único honesto: error y nada más.

```
if op == "div":
    if a[1] == 0:
        raise ErrorEVI("DIV_ZERO",
            "división por cero: no hay resultado (ni infinito ni cero)", donde)
    return a[0] / a[1]
```

Un nodo que no se puede calcular queda sin valor y **todos sus dependientes también**: nunca se inventa un cero. Falta un dato crítico: `MISSING_CRITICAL_INPUT`. Es la misma política de «No cuantificado» del [capítulo 17](https://aaramirez.github.io/arboles-de-valor/17-evi-el-producto.html).

## Restricciones duras y blandas, y las que se marcan como desconocidas

Una **restricción** es un límite que un escenario no debería cruzar: un piso de precio, un margen mínimo, una disponibilidad de servicio. Las hay de dos clases: **duras** (*hard*), que **rechazan** el escenario, y **blandas** (*soft*), que solo **avisan**. En el modelo hay tres:

| ID | Restricción | Clase | Qué pasa |
|---|---|---|---|
| RC.01 | Precio neto ≥ 40 USD | Dura | Un escenario con precio 30 se rechaza con `CONSTRAINT_VIOLATION` |
| RC.02 | Margen EBITDA ≥ 15 % | Blanda | Si baja de 15 %, aviso; el escenario se acepta |
| RC.03 | Disponibilidad de TI (tecnología de la información) ≥ 99 % | Dura | **Desconocida**: no hay dato |

El tercer estado es el más interesante. Si la disponibilidad de TI no tiene dato, el motor no puede decir que la restricción se cumple ni que se viola. Ni «aprobada por omisión» (peligroso: un control sin datos aprobaría todo) ni «rechazada»: queda **desconocida** y se muestra como aviso.

```
valor = valores.get(r.nodo)
if valor is None:
    resultados.append(ResultadoRestriccion(r, "desconocida"))
    avisos.append(f"restricción {r.id} ({r.severidad}) desconocida: no hay dato de {r.nodo}")
elif _comparar(r.operador, valor, r.umbral):
    resultados.append(ResultadoRestriccion(r, "ok", valor))
else:
    ...  # dura: error CONSTRAINT_VIOLATION; blanda: aviso
```

Esta lógica de tres estados (sí, no, no sé) es una de las decisiones más sanas de la especificación. Se ve en el escenario del primer hito, que acaba con el aviso «restricción RC.03 (hard) desconocida».

## La instantánea de cálculo: valores, errores, avisos y un hash de las entradas

El resultado de calcular no es un número suelto, sino una **instantánea** (*snapshot*) que lleva todo lo necesario para explicarlo y reproducirlo: la revisión, los valores de los 38 nodos, las entradas, los ajustes, los errores, los avisos, el estado de las restricciones y un **hash** de las entradas.

```
# evi/motor.py
def hash_de_entradas(modelo, entradas, horizonte="annual"):
    return hash_canonico({
        "revisionId": modelo.revision,
        "engine": VERSION_MOTOR,
        "horizon": horizonte,
        "inputs": {k: canonico(v) for k, v in sorted(entradas.items())},
    })
```

Recuerda que el hash convierte cualquier texto en una cadena corta de forma que cambiar un solo carácter la cambia por completo; aquí se calcula con **SHA-256** (*Secure Hash Algorithm*, algoritmo de huella segura, de 256 bits). EVI arma un JSON **canónico** (claves ordenadas, sin espacios, decimales normalizados para que `13.50` y `13.5` sean lo mismo) y le saca la huella. Las huellas de Alimentos Ejemplo, con sus 12 primeros caracteres: **`70121531a04a`** para la base y **`af61ee3ee567`** para el escenario del costo de material en 12,15.

*Diagrama: **La instantánea y su hash.** A la izquierda, los campos de la instantánea; a la derecha, cómo se obtiene el hash: revisión, versión del motor, horizonte y las 21 entradas, escritas como JSON canónico, pasan por SHA-256. Base `70121531a04a`; escenario `af61ee3ee567`.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-diagrama-6))

Las 21 entradas del hash son las 19 entradas del modelo más el OTIF y el churn, que son observados. La consecuencia es lo que pide el requisito de reproducibilidad de la especificación (NFR-03): **mismo modelo, mismas entradas, misma versión del motor y mismo horizonte, mismo hash**. Si alguien cuestiona una cifra seis meses después, se reconstruye la instantánea y se compara la huella. Un motor así es una **función pura** (*pure function*): las mismas entradas dan siempre las mismas salidas, sin depender del reloj, del azar ni de otra pantalla.

Y llegamos al primer hito de la especificación, el que une todo el capítulo:

> **Laboratorio interactivo: El primer hito**
>
> Baja el costo del material de 13,50 a 12,15 dólares (con el botón o el deslizador) y mira el COGS caer de 60 a 57,3 millones, el EBITDA subir de 20 a 22,7 millones y el camino exacto de propagación. Fíjate en el hash de las entradas, que cambia solo cuando cambia una entrada, y en que la base queda intacta.
>
> Cada caja es un nodo del modelo real de `evi-ejemplo`: los valores salen de evaluar sus fórmulas con decimales exactos, en el orden de Kahn, y el hash es el mismo que imprime `python -m evi escenario`. Haz clic (o Enter) en una caja para ver su ficha; el signo + o − bajo una caja abre o cierra su rama. El segundo «Volumen vendido» es el mismo nodo que cuelga de ingresos, repetido en esta vista de árbol; los gastos operativos (OPEX) son la suma de siete partidas, que se abren con el +.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html#19-lab-3

### Práctica (en la terminal): Reproduce el primer hito en el motor real

Vas a correr el mismo cálculo del laboratorio en `evi-ejemplo` y a comprobar que la base no cambia. Corre los comandos desde la carpeta `evi-ejemplo`.

```
# Windows
python -m evi escenario --set KPI.PROCUREMENT.MATERIAL_UNIT_COST=12.15
python -m evi escenario

# macOS y Linux
python3 -m evi escenario --set KPI.PROCUREMENT.MATERIAL_UNIT_COST=12.15
python3 -m evi escenario
```

1. Con el primero, mira el EBITDA base y el del escenario, y el delta.
2. Mira la tabla del camino de propagación y cuántos nodos cambian.
3. Mira los dos hashes, el de la base y el del escenario.
4. Con el segundo (sin ajustes), mira el delta y los hashes.

**Qué observar:** que el EBITDA pasa de 20.000.000 a 22.700.000 (delta +2.700.000), que cambian exactamente cuatro nodos (el costo, Materiales, COGS y EBITDA), que los hashes son `70121531a04a` y `af61ee3ee567`, y que sin ajustes el delta es cero y el hash es el mismo: la base quedó intacta.

### Práctica (en la terminal): Corre los casos dorados T-FIN

Vas a correr las pruebas automáticas de `evi-ejemplo`, que incluyen los ocho casos dorados de la especificación, y a comparar `float` con `Decimal` en el caso T-FIN-07. Corre los comandos desde la carpeta `evi-ejemplo`, con `pytest` instalado.

```
# Windows
python -m pytest -q
python -m pytest -v -k "casos_dorados"
python -m cap19.float_contra_decimal

# macOS y Linux
python3 -m pytest -q
python3 -m pytest -v -k "casos_dorados"
python3 -m cap19.float_contra_decimal
```

1. Con el primero, mira que termina con `98 passed`.
2. Con el segundo, mira que selecciona 8 de las 98 pruebas (la última línea dice `8 passed, 90 deselected`) y que los casos T-FIN-01 a T-FIN-08 se listan uno por uno.
3. Abre `tests/test_financiero.py` y busca la prueba que compara `float` con `Decimal` (`test_con_float_la_reconciliacion_de_t_fin_07...`).
4. Con el tercer comando, mira el EBITDA de T-FIN-07 con `Decimal` y con `float`, y las dos comparaciones con `25580600`.

**Qué observar:** que los ocho casos pasan con error cero, y que el caso que fallaría con números en coma flotante es el T-FIN-07 (el de los cuatro ajustes a la vez), porque su EBITDA esperado de 25.580.600 no se obtiene exacto con `float`: la salida da `25580599.999999993` y la igualdad es falsa, mientras que con `Decimal` la diferencia es cero.

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región reconciliaba mensualmente el resultado de su modelo con el libro contable. Durante meses aparecían diferencias de unos pocos centavos que obligaban a una revisión manual de horas. La causa era el uso de números en coma flotante en la hoja que acumulaba las partidas. Pasar el cálculo a aritmética decimal con redondeo explícito eliminó las diferencias, y la reconciliación dejó de ser un acto de fe.

La idea clave: **Un motor de valor es una función pura: mismo modelo, mismas entradas y misma versión dan los mismos números, al centavo.**

### Pruébate

- **¿Por qué una fórmula de EVI es un árbol JSON y no un texto que se ejecuta con `eval`?**
  Respuesta: Porque `eval` ejecuta cualquier código y el modelo es un archivo editable; un árbol con solo tres formas y diez operadores no puede ser nada más que una fórmula.
- **¿Qué error da sumar dólares con unidades y cuándo se detecta?**
  Respuesta: `UNIT_MISMATCH`, al validar el modelo, antes de calcular.
- **Clientes × pedidos por cliente × unidades por pedido, ¿qué unidad da?**
  Respuesta: Unidades: clientes se cancela con clientes y pedidos con pedidos.
- **Si dos fórmulas se necesitan mutuamente, ¿qué hace Kahn y qué error produce?**
  Respuesta: La cola se vacía con nodos sin ordenar; el motor busca la ruta y lanza `CYCLE`.
- **Bajar la rotación de 20 % en 5 puntos porcentuales, ¿a cuánto la deja?**
  Respuesta: A 15 %: se guarda como −0,05 y se suma.
- **¿Por qué `0.1 + 0.2` importa en un motor de dinero?**
  Respuesta: Porque con coma flotante el EBITDA puede dar 25.580.599,999999993 y una reconciliación que pregunta «¿son iguales?» fallaría; con decimal da exactamente 25.580.600.
- **¿Qué significa que una restricción esté «desconocida»?**
  Respuesta: Que no hay dato para evaluarla: no se aprueba por omisión ni se rechaza, queda como aviso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. El estándar **IEEE 754** reparte los 64 bits de un `float` entre signo, exponente y mantisa. ¿Cómo queda repartido y qué números enteros deja de poder representar con exactitud?
   Pista: busca «IEEE 754 double precision format».
2. Una **colisión de hash** es cuando dos entradas distintas dan la misma huella. ¿Por qué es prácticamente imposible con SHA-256 y qué pasaría con la reproducibilidad si ocurriera?
   Pista: busca «hash collision resistance».
3. ¿Conviene guardar el dinero como **centavos enteros** o como **decimal**? ¿Qué ventajas y qué problemas trae cada uno con impuestos, divisas y precios de menos de un centavo?
   Pista: busca «money as integer cents vs decimal».
4. Los compiladores e intérpretes también usan un **árbol de sintaxis abstracta** (AST). ¿Para qué lo usan y en qué se parece al árbol de las fórmulas de EVI?
   Pista: busca «abstract syntax tree compiler».
5. Si tuvieras que ordenar tareas con dependencias sin escribir Kahn tú mismo, ¿qué ofrece la biblioteca estándar de Python y qué hace cuando encuentra un ciclo?
   Pista: busca «Python standard library topological sort».

### Para saber más

- [Python: el módulo decimal (inglés)](https://docs.python.org/3/library/decimal.html) · referencia
- [Python: graphlib, orden topológico (inglés)](https://docs.python.org/3/library/graphlib.html) · referencia
- [Python: aritmética de punto flotante, problemas y límites (inglés)](https://docs.python.org/3/tutorial/floatingpoint.html) · lectura
- [OWASP (proyecto abierto de seguridad de aplicaciones): inyección de código (inglés)](https://owasp.org/www-community/attacks/Code_Injection) · lectura
- [Orden topológico, en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Topological_sorting) · lectura
- [decimal.js: documentación (inglés)](https://github.com/MikeMcl/decimal.js) · referencia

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

---

# Oportunidades, iniciativas y beneficios sin contarlos dos veces

*Compras dice que ahorrará 1.350.000 dólares en harinas y Producción dice que ahorrará 900.000 en las mismas harinas. Si Valeria Saavedra los suma, el plan de 2027 trae 2.250.000 que no se pueden defender. Este capítulo muestra cómo una brecha se vuelve oportunidad, la oportunidad iniciativa y la iniciativa un beneficio con evidencia, y cómo una clave económica detecta el doble conteo antes de que llegue a un informe.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html.

En el comité de planeación de 2027 de Alimentos Ejemplo hay tres carpetas sobre la mesa. Sebastián Prieto, gerente de compras, presenta un ahorro en harinas. El jefe de producción presenta otro, que sale de una receta nueva con una harina homologada. Y la directora de recursos humanos presenta un programa para bajar la rotación. Valeria Saavedra, la directora financiera, hace una suma en voz alta y se detiene: **¿cuánto de todo esto es EBITDA de verdad, y cuánto es la misma plata contada dos veces?** Este capítulo es el dueño de esa respuesta: la clave económica y el doble conteo de beneficios.

*Este capítulo usa `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Todos los datos son sintéticos: es una empresa inventada y los importes son anuales, en dólares, para 2027.*

> **Imagínalo así.** Imagina que tres hermanos limpian la casa antes de una visita. Uno barre la sala, otro la ordena y el tercero la deja lista para recibir. Al final cada uno anota en el cuaderno de la familia: «limpié la sala: valgo una hora». Si sumas las tres anotaciones, la familia «ahorró» tres horas; en realidad el trabajo conjunto de la sala fueron dos. Para evitar eso el cuaderno necesita saber **qué** se limpió (la sala), **dónde** (el piso de arriba), **cuándo** (el sábado) y **por qué** (la visita). Cuando dos anotaciones tienen las mismas cuatro respuestas, son la misma tarea y hay que decidir cómo repartirla. Esas cuatro respuestas son, casi palabra por palabra, la **clave económica** de EVI.

*Diagrama: **De la brecha a la evidencia.** Cinco pasos con el ejemplo del costo de material. La **brecha** es un indicador por debajo de su objetivo (13,50 contra 12,15, score 40,00). La **oportunidad** OP-01 agrega un **inductor de valor** (*driver*) cuantificado y una mejora factible: bajar el costo 10 % vale 2.700.000 de EBITDA bruto. La **iniciativa** INI-01 es el trabajo concreto, con dueño: renegociar los contratos de harinas. El **beneficio** B-01 es lo que se espera ahorrar, 1.350.000 al año desde 2027, que pasa de estimado a validado (un beneficio puede estar `validated` y, aun así, quedar fuera del total si choca con otro: lo vemos en la clave económica). Y la **evidencia** EV-01 respalda el paso: un borrador de contrato con el proveedor. Las dos llaves de abajo marcan lo que falta en cada mitad.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html#21-diagrama-1))

## De la brecha a la oportunidad: una brecha sola no demuestra impacto

Una **brecha** (*gap*) es la distancia entre un indicador y su objetivo. En el [capítulo 9](https://aaramirez.github.io/arboles-de-valor/09-el-score.html) vimos que cada KPI estratégico tiene un score entre 0 y 100; el diagnóstico por reglas del [capítulo 22](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html) marca como «fuera de objetivo» a los que quedan por debajo de un umbral (en `evi-ejemplo`, 45). Con ese umbral, Alimentos Ejemplo tiene seis, y tres de ellos tienen entrada editable en el modelo y por lo tanto un impacto calculable al llevarlos a su objetivo con el resto constante:

| KPI | Actual → objetivo | Score | Impacto en EBITDA |
|---|---|---|---|
| Costo de material por unidad | 13,50 → 12,15 | 40,00 | +2.700.000 |
| Costo variable de producción | 9,00 → 8,60 | 33,33 | +800.000 |
| Rotación | 20 % → 15 % | 44,44 | +500.000 |

Los otros tres (ahorro realizado de Compras, productividad por FTE, *full-time equivalent*, equivalente a tiempo completo, y OTIF) **no tienen ruta de fórmula al EBITDA**. EVI no escribe «0» para ellos: escribe **«No cuantificado»**, y los lleva a una **cola diagnóstica** donde se miden antes de priorizar. Un cero afirmaría que mejorar el OTIF no vale nada, y eso nadie lo sabe.

De ahí sale la regla que da título a la sección. Una **oportunidad** (*opportunity*) no es una brecha: es la combinación de **tres cosas**: un KPI por debajo del objetivo, un **inductor** cuantificado (un camino de fórmula hasta el EBITDA) y una **mejora factible** definida por una persona («podemos lograr un 10 %, no un 40 %»). La brecha dice dónde duele; la mejora factible dice cuánto se puede aliviar; el inductor convierte ese alivio en dólares. Sin la segunda, el objetivo del indicador es un deseo; sin la tercera, es un número que flota.

El **ranking** de oportunidades usa el **EBITDA incremental neto** en un horizonte común (ahora lo definimos), y muestra por separado la **confianza** y la **factibilidad**: no las mezcla en un solo número, para que un comité pueda discutir cuánto se cree en la estimación sin esconderla dentro de una multiplicación. El laboratorio deja jugar con las tres.

> **Laboratorio interactivo: Radar de oportunidades**
>
> Alimentos Ejemplo tiene cinco oportunidades valoradas con el motor. Elige una y ajusta su mejora factible, su costo de implementación y la confianza; mira cómo cambia el ranking por EBITDA neto y qué pasa cuando ordenas por el valor esperado. Abajo, la cola de lo que no se puede cuantificar todavía.
>
> Valores de EBITDA bruto y costos de las cinco oportunidades de `evi-ejemplo` (`python -m evi beneficios --validar`): 2.700.000, 500.000, 360.000, 900.000 y 500.000 de bruto. La confianza de cada una es un supuesto de este laboratorio, no del proyecto. El EBITDA bruto crece de forma lineal con la mejora porque cada una mueve un solo inductor con el resto constante; el costo no cambia con la mejora.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html#21-lab-1

## Beneficio bruto, costo de implementación y EBITDA incremental neto

Cada oportunidad se valora con el motor de escenarios del [capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html): se aplica el cambio a la **línea base** (*baseline*, la situación de partida) y se resta el EBITDA base. Eso da el **beneficio bruto**. Pero lograr un 10 % menos en el costo de un material cuesta plata (asesores, pruebas, tiempo del equipo), y esa plata se resta:

$$
\text{EBITDA incremental neto} = \underbrace{\text{EBITDA(escenario)} - \text{EBITDA(base)}}_{\text{beneficio bruto}} - \text{costo de implementación que no está ya en el escenario}
$$

En palabras: lo que gana la empresa menos lo que gasta para ganarlo, pero **solo el gasto que todavía no estaba contado dentro del escenario**. Con números de Alimentos Ejemplo:

- **OP-01, costo de material −10 %.** El costo pasa de 13,50 a 12,15 dólares por unidad y, con 2.000.000 de unidades, el EBITDA sube 2.700.000 (es el caso T-FIN-08). El costo de implementación estimado es 150.000. Neto: **2.550.000**.
- **OP-02, rotación de 20 % a 15 %.** El ahorro bruto es 500.000 (lo calculamos abajo) y el programa de retención cuesta 100.000. Neto: **400.000**.

*Diagrama: **Del beneficio bruto al neto, en dos casos.** A la izquierda, OP-01: una barra violeta de 2.700.000 de EBITDA bruto, un escalón naranja de −150.000 por el costo de implementación que está fuera del escenario y una barra verde de 2.550.000 de EBITDA incremental neto. A la derecha, OP-02 con la misma forma: 500.000, −100.000 y 400.000. Cada panel tiene su propia escala vertical: lo que importa es la proporción del costo contra el bruto, no comparar los dos paneles entre sí.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html#21-diagrama-2))

Hay dos precauciones que la especificación pide de forma expresa. La primera: **no descontar dos veces el mismo costo**. Si el escenario ya incluye, digamos, un aumento del gasto de tecnología para implementar el cambio, no se vuelve a restar como «costo de implementación». La segunda: **no excluir por ranking lo que es obligatorio**. Una iniciativa de seguridad o de cumplimiento puede tener neto negativo y hacerse igual; el ranking sirve para decidir entre alternativas, no para suprimir obligaciones.

*Un recordatorio que el [capítulo 10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) hizo sobre el ceteris paribus:* el beneficio bruto de cada oportunidad se calcula con todo lo demás constante. Dos oportunidades juntas no tienen por qué sumar su beneficio aislado (hay interacciones, como en el puente del capítulo 11). Por eso, en el laboratorio, la suma de los netos aislados no se presenta como un plan.

## OPEX, CAPEX y caja: lo que se resta del EBITDA y lo que no

Aquí es donde más se equivoca la gente de buena fe. Pagar por mejorar algo puede ser tres cosas distintas, y cada una toca de una manera diferente al EBITDA y a la caja:

| Qué es el pago | Ejemplo (ilustrativo) | ¿Baja el EBITDA del periodo? | ¿Sale de la caja? |
|---|---|---|---|
| **Gasto operativo** (OPEX) | Asesores que ayudan a renegociar los contratos | Sí, en el periodo en que se reconoce | Cuando se paga |
| **Inversión de capital** (CAPEX, *capital expenditure*) | Una máquina nueva de envasado | No de golpe: se capitaliza y se reconoce poco a poco como depreciación, que el EBITDA excluye | Cuando se paga, de una vez |
| **Desembolso de caja** | Un anticipo a un proveedor | No por sí mismo | Cuando se paga |

Un **gasto operativo** es un costo que se consume en el periodo. Un **CAPEX** es una compra que genera beneficios durante varios años: no se carga entera al resultado, sino que entra al balance como un activo y se reparte en el tiempo como **depreciación** (*depreciation*), una de las partidas que el EBITDA deja fuera por definición (lo vimos en el [capítulo 2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html)). Por eso la especificación dice que **el CAPEX no se resta automáticamente del EBITDA**: una iniciativa muy intensiva en inversión puede lucir barata en EBITDA y cara en caja.

Y hay una trampa aún más frecuente: la **reducción de inventario**. Si Alimentos Ejemplo baja sus existencias de harinas, el balance muestra menos inventario y la caja sube una vez. Eso **no es un ahorro de EBITDA**: solo los costos operativos evitados y realizados (menos bodegaje, menos mermas) pueden afectarlo. La separación entre EBITDA, capital de trabajo, caja y retorno sobre el capital invertido se desarrolla a fondo en el curso [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html); aquí basta con una disciplina: cada beneficio dice a **qué cuenta** pertenece, y la caja se mira aparte.

## Recurrente, primer año y una sola vez: el caso de la rotación de 20 % a 15 %

El tiempo cambia las cuentas. Un mismo beneficio puede ser **recurrente** (se repite cada año mientras la mejora se sostenga), **de primer año** (con rampa de adopción o con costos de arranque) o **de una sola vez** (*one-off*: ocurre y no se repite, como la venta de un equipo o una indemnización). Mezclarlos infla los planes.

El caso de referencia es el de la rotación. Alimentos Ejemplo tiene 1.000 empleados cubiertos, una rotación del 20 % y un costo incremental de reemplazo de 10.000 dólares por salida. Bajar la rotación a 15 % es **−5 pp** (puntos porcentuales, no −5 %: el capítulo 10 lo explicó). El ahorro bruto es:

$$
1.000 \text{ empleados} \times 0{,}05 \times 10.000 \text{ USD por reemplazo} = 500.000 \text{ USD al año}
$$

En general: ahorro = empleados × reducción de la rotación × costo de reemplazo. El programa de retención cuesta 100.000 en el primer año. Entonces el **beneficio neto del primer año es 400.000**. ¿Y los años siguientes? Depende de si ese gasto se repite:

*Diagrama: **Tres años de la rotación según cómo se comporte el gasto.** A la izquierda, el programa de retención cuesta 100.000 cada año: el neto es 400.000 en 2027, 2028 y 2029, para un total de 1.200.000. A la derecha, el gasto ocurre solo en 2027: el neto es 400.000 el primer año y 500.000 los dos siguientes, para un total de 1.400.000. La línea punteada es el ahorro bruto de 500.000. La caja roja al pie advierte el error clásico: no se suman 500.000 y 400.000, porque son dos maneras de ver el mismo beneficio.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html#21-diagrama-3))

Ese error clásico de «500.000 más 400.000» ocurre más de lo que se cree: un área reporta el bruto en la columna de ahorros y otra el neto en la de beneficios, y al consolidar se suman los dos. La **clave económica**, que veremos enseguida, lo evita: los dos números son del mismo beneficio y de la misma clave.

Dos reglas de higiene, que la especificación pide aunque no las usa en las pruebas: indicar siempre **el horizonte** (anual recurrente, primer año o una sola vez) y **no mezclar dólares de horizontes distintos** en una misma suma.

## Los ciclos de vida: oportunidad, iniciativa y beneficio, con sus estados

Una oportunidad, una iniciativa y un beneficio no son la misma cosa con tres nombres: son **tres objetos** con su propio ciclo, y cada uno avanza solo si se cumple una condición.

*Diagrama: **Los tres ciclos de vida.** La **oportunidad** va de `draft` (borrador) a `reviewed` (revisada), luego `approved` (aprobada) y por último `converted` (convertida en iniciativa); desde la revisión puede salir como `rejected` (rechazada). La **iniciativa** va de `planned` a `in_progress`, luego `measuring` (midiendo) y `closed`; puede terminar en `cancelled`. El **beneficio** va de `estimated` a `validated`, luego `realized` y por último `verified`. Las fechas de cada estado son las del ejemplo de Alimentos Ejemplo (OP-01, INI-01 y B-01); los estados con borde punteado todavía no se alcanzan.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html#21-diagrama-4))

- La **oportunidad** nace en `draft` cuando alguien la propone, pasa a `reviewed` cuando alguien con rol de revisión comprueba su cálculo, a `approved` cuando quien decide la aprueba y a `converted` cuando se vuelve una iniciativa. Si no se aprueba, termina en `rejected`. OP-04 (mejorar la realización de precio en tiendas de barrio) está hoy en `reviewed`.
- La **iniciativa** es el trabajo: tiene dueño (INI-01 es de Compras), fechas, presupuesto y una hipótesis. Pasa de `planned` a `in_progress`; cuando ya hay algo que medir, a `measuring`; y termina `closed` (o `cancelled`).
- El **beneficio** es lo que se espera ahorrar o ganar, y su avance es el más delicado: `estimated` (alguien lo estima), `validated` (finanzas lo acepta con un método), `realized` (aparece en las cuentas) y `verified` (alguien independiente lo comprueba). Ojo: el estado individual de B-01 y B-02 es `validated`, pero el control de solapamiento (el siguiente apartado) los saca del total porque reclaman el mismo ahorro; un estado individual no garantiza que el beneficio sume.

Cada transición se **registra con fecha y evidencia** en un registro de cambios. Una advertencia de la especificación: en v0.1 esa «validación» es una validación **de negocio conceptual**, sin identidad autenticada (el actor se llama `demo-user`), y con datos sintéticos **no se afirma verificación financiera real**. Para un sistema de producción, quién valida y quién verifica tiene que ser alguien con nombre, permisos y separación de funciones (el [capítulo 23](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html) lo retoma).

## La clave económica: cuenta, alcance, periodo y causa contra el doble conteo

Llegamos a la pieza central del capítulo. Una **clave económica** (*economic key*) es la identidad de un beneficio: cuatro respuestas que lo distinguen de cualquier otro.

1. **La cuenta o el inductor:** ¿a qué línea del estado de resultados o a qué nodo del árbol llega el efecto? (`FIN.MATERIALS`).
2. **El alcance:** ¿sobre qué unidad, categoría o grupo? («harinas»).
3. **El periodo:** ¿en qué ventana de tiempo? (enero a diciembre de 2027).
4. **La causa:** ¿qué cambio lo produce? («precio de compra»).

Cuando dos beneficios tienen **las cuatro piezas iguales**, no son dos ahorros: son el mismo ahorro reclamado dos veces. Y el motor no espera una coincidencia exacta: marca como solapados a dos beneficios que comparten **cuenta y alcance** y cuyos **periodos se cruzan** (una ventana que se encima con otra). La causa dice de qué tipo es el choque: «mismo ahorro» si también coincide, o «alcance compartido, causas distintas» si no, que es el caso de dos mecanismos (por ejemplo, un mejor precio y una receta con más rendimiento) que actúan sobre la misma partida y que no se pueden sumar sin comprobar que no se pisan.

*Diagrama: **La clave económica atrapa el doble conteo.** Arriba a la izquierda, dos reclamaciones: B-01 de Compras (1.350.000, renegociar los contratos de harinas) y B-02 de Producción (900.000, reformular con una harina homologada). Las dos apuntan a la misma clave económica: cuenta `FIN.MATERIALS`, alcance «harinas», periodo 2027-01 a 2027-12, causa «precio de compra». Como las cuatro piezas coinciden, el sistema marca `BENEFIT_OVERLAP` y deja los dos en disputa. Debajo, las tres salidas válidas, cada una con evidencia: un reparto con tope medido, quedarse con una sola reclamación o separar los alcances si de verdad eran distintos. En la franja inferior, B-04 (logística, 360.000) con una clave distinta: no se solapa con nadie.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html#21-diagrama-5))

El motor de `evi-ejemplo` trata cada caso con una regla distinta:

- **Claves que no se tocan:** no hay solapamiento y cada beneficio suma por separado (B-04, logística: `FIN.LOGISTICS`, «rutas urbanas», 2027, «km en vacío»).
- **Cuenta y alcance iguales, periodos que se cruzan, sin regla de reparto ni evidencia:** error `BENEFIT_OVERLAP`. Los beneficios quedan **en disputa** y **no suman al total validado**. El sistema prefiere un total más bajo y defendible a uno alto y falso.
- **Claves iguales con una conciliación:** si hay evidencia de cuánto fue el ahorro real, se acepta una **regla de reparto** con un tope. En el ejemplo, el cierre contable: Tecnología (B-06) reclama 300.000 y Finanzas (B-07) reclama 200.000 por el mismo ahorro, pero una medición conjunta de horas de cierre (antes y después) mostró que el ahorro real fue **350.000**; se reparte 60 % y 40 %, o sea 210.000 y 140.000.

El resultado de todo el registro de Alimentos Ejemplo, de la suma ingenua al beneficio defendible, es éste:

*Diagrama: **De 4.510.000 reclamados a 1.070.000 defendibles.** Una cascada de siete columnas. La suma bruta de lo reclamado es 4.510.000. Se restan 140.000 de gastos asociados (la retención de personal y las rutas), y queda una suma neta de 4.370.000. Se restan 900.000 de beneficios solo estimados (B-05, sin evidencia), 2.250.000 en disputa (B-01 y B-02, el mismo ahorro de harinas) y 150.000 de recorte por la conciliación del cierre contable (500.000 reclamados contra 350.000 medidos). Queda **1.070.000 validados**, que son B-03 rotación (400.000), B-04 logística (320.000) y el cierre contable conciliado (350.000).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html#21-diagrama-6))

Fíjate en que cada resta tiene un nombre y una razón: no hay una «diferencia sin explicar». Y la cascada **reconcilia**: la suma neta es igual a lo validado, más lo estimado, más lo que está en disputa, más el recorte. Sin la conciliación del cierre contable el validado sería 720.000. Sumar todo sin control habría dado 4.510.000; **lo defendible hoy es 1.070.000**.

> **Laboratorio interactivo: Dos áreas, un ahorro**
>
> Compras y Producción reclaman el mismo ahorro de harinas. Cambia el alcance o la causa de Producción y mira cuándo la clave deja de coincidir; deja la clave igual y prueba las reglas de resolución para ver cuánto queda validado con y sin una medición conjunta.
>
> B-01 (Compras, 1.350.000) y B-02 (Producción, 900.000) son los beneficios de `evi-ejemplo` que reclaman el mismo ahorro de harinas. El motor marca el solapamiento cuando coinciden la cuenta y el alcance y los periodos se cruzan; la causa solo dice de qué tipo es («mismo ahorro» o «alcance compartido»). Si cambias el alcance de Producción, la clave deja de coincidir. Con una medición conjunta, el motor acepta una regla de reparto con tope, como la del cierre contable (CON-01: 350.000 medidos sobre 500.000 reclamados, repartidos 60/40).
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html#21-lab-2

### Práctica (en la terminal): Valida el registro de beneficios

Vas a correr el control de doble conteo sobre el registro de iniciativas de ejemplo, con las cifras sintéticas de 2027. Necesitas `evi-ejemplo` preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) y su `README.md`. Corre el comando desde la carpeta `evi-ejemplo`.

```
# Windows
python -m evi beneficios --validar

# macOS y Linux
python3 -m evi beneficios --validar
```

1. Mira la primera tabla, «Oportunidades valoradas con el motor», y confirma que OP-01 tiene 2.700.000 de bruto, 150.000 de costo y 2.550.000 de neto (cifras con coma como en el código).
2. En «Beneficios y control de doble conteo», lee la columna **Cuenta como** de B-01, B-02, B-05, B-06 y B-07 y la columna **Nota**.
3. Mira la sección «Solapamientos detectados» y el error `BENEFIT_OVERLAP`.
4. Termina con «De la suma bruta al beneficio validado» y comprueba que las restas llegan a 1.070.000.
5. Abre `datos/iniciativas.json` y busca la conciliación `CON-01`.

**Qué observar:** que B-01 y B-02 quedan **en disputa** y **no suman**, que B-05 (precio en tiendas de barrio) no suma porque sigue en estado `estimated` y no tiene evidencia, y que B-06 y B-07 sí cuentan, pero solo 350.000 entre los dos (210.000 y 140.000) en lugar de los 500.000 reclamados. El total validado es 1.070.000 contra 4.510.000 de suma ingenua; la última línea del comando lo dice en palabras.

## Evidencia: observado no es lo mismo que atribuido

La última pieza es la que da credibilidad a todo lo anterior. Un beneficio **no se da por realizado porque alguien lo dice**; se da por realizado porque hay **evidencia** (*evidence*): una fuente, un método, una fecha y un revisor. En `evi-ejemplo` cada beneficio validado apunta a una evidencia: un borrador de contrato con el proveedor (EV-01), una prueba de planta con la receta nueva (EV-02), una comparación de rotación entre sedes con y sin programa (EV-03), un piloto en dos rutas (EV-04), una medición conjunta de horas de cierre antes y después (EV-05). Todas son sintéticas.

Hay una distinción que pocas empresas hacen y que la especificación exige:

- **Observado** (*observed*): un cambio que se ve en los datos. «La rotación del primer semestre fue 17 %.»
- **Atribuido** (*attributed*): un cambio que se explica **por** la iniciativa. «La rotación bajó porque el programa de retención funcionó.»

Del primero al segundo hay un trecho que se llama **causalidad**. La rotación pudo bajar porque el mercado laboral se enfrió, o porque cambió quién respondía la encuesta. Por eso, para atribuir un beneficio, la especificación pide un **método**: una comparación ajustada (por ejemplo, sedes con programa contra sedes sin él, una **diferencia en diferencias** (*difference-in-differences*), que resta el cambio de las sedes sin programa al de las sedes con programa), un experimento u otro, más una revisión y las **limitaciones** declaradas. Esos métodos se estudian a fondo en los cursos de Matemática: [econometría](https://aaramirez.github.io/mate-econometria/) y [diseño de experimentos](https://aaramirez.github.io/mate-diseno-de-experimentos/), que están en preparación. Aquí queda la regla de oro: **un beneficio observado se etiqueta como observado**.

Y una última cautela, que enlaza con el capítulo siguiente: quien se beneficia de que el número sea grande no debería ser quien lo declara real. Por eso existe el estado `verified`, pensado para que lo confirme alguien distinto del dueño de la iniciativa, y por eso en el [capítulo 22](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html) un agente de IA **no puede autoatribuirse ahorros**.

> **Un caso real.** **Un caso ilustrativo (inventado):** en una empresa de consumo masivo, el comité de ahorros recibía cada trimestre las cifras de tres áreas: Compras, Planta y Finanzas. Cada una mostraba lo que había «salvado» y, sumadas, superaban con mucho al ahorro total que contabilidad registraba en el estado de resultados. Nadie mentía: cada área medía su propio indicador (precio de compra, rendimiento de la receta, horas de cierre) y atribuía el cambio a su proyecto. Cuando el comité empezó a exigir una cuenta, un alcance, un periodo y una causa por cada reclamo, aparecieron los solapamientos: dos proyectos distintos reclamaban el mismo ahorro de una materia prima. Lo que hicieron fue medir el efecto conjunto y repartirlo con una regla escrita. El total que se presentó ese trimestre fue menor, pero por primera vez coincidió con el que registraba contabilidad.

> **En la práctica.** Las herramientas de gestión de portafolio y de las oficinas de gestión de proyectos (*project management office*, PMO) del mercado llevan etapas parecidas (idea, caso de negocio, proyecto, beneficio realizado) y muchas permiten registrar beneficios por proyecto. Lo que suelen dejar a la disciplina de cada empresa es la **clave económica**: saber que dos proyectos distintos tocan la misma cuenta, el mismo alcance y el mismo periodo. Una buena práctica, venga de donde venga la herramienta, es un registro único de beneficios con la cuenta del estado de resultados obligatoria en cada línea y una conciliación periódica contra la contabilidad.

La idea clave: **Un beneficio se cuenta una vez, en una cuenta, un periodo y un alcance, y solo se da por realizado con evidencia.**

### Pruébate

- **Una brecha de score 20 en un KPI sin fórmula al EBITDA, ¿cuánto vale en dólares?**
  Respuesta: «No cuantificado», no cero. Hasta que haya una fórmula o una estimación validada no se puede ordenar por EBITDA y va a la cola diagnóstica.
- **OP-01 tiene un EBITDA bruto de 2.700.000 y un costo de implementación de 150.000 que no está en el escenario. ¿Cuál es el neto?**
  Respuesta: 2.550.000. Pero si el escenario ya incluyera esos 150.000 como más gasto, no se restarían otra vez.
- **¿Qué diferencia hay entre OPEX y CAPEX para el EBITDA del año en que se pagan?**
  Respuesta: El OPEX se reconoce en el periodo y baja el EBITDA; el CAPEX se capitaliza y llega al resultado por la depreciación, que el EBITDA excluye. En caja, los dos salen cuando se pagan.
- **La rotación baja de 20 % a 15 %, con 1.000 empleados y 10.000 de costo de reemplazo, y el programa cuesta 100.000 una sola vez. ¿Cuánto es el neto en el primer año y en el segundo?**
  Respuesta: 400.000 el primer año (500.000 de ahorro menos 100.000) y 500.000 el segundo, si todo lo demás se mantiene.
- **B-01 y B-02 tienen cuenta, alcance, periodo y causa iguales. ¿Qué hace el motor y por qué?**
  Respuesta: Marca `BENEFIT_OVERLAP` y deja los dos en disputa, sin sumarlos al validado, porque reclaman el mismo ahorro. Para resolverlo hace falta una regla de reparto con evidencia.
- **La rotación del primer semestre bajó. ¿Eso prueba que el programa de retención funcionó?**
  Respuesta: No: es un cambio observado. Para atribuirlo se necesita un método (comparación ajustada, experimento u otro), una revisión y las limitaciones declaradas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **diferencia en diferencias** y por qué sirve para atribuir el efecto de un programa?
   Pista: busca «difference in differences intuition».
2. ¿Qué es el **valor presente neto** (VPN) y por qué un beneficio recurrente de varios años no se suma simplemente?
   Pista: busca «net present value».
3. ¿En qué se diferencian la **depreciación en línea recta** y la **amortización**, y por qué ninguna entra al EBITDA?
   Pista: busca «depreciación línea recta amortización diferencia».
4. ¿Qué es un **registro de beneficios** y quién lo audita en una empresa?
   Pista: busca «benefits register» y «benefits realisation management».

### Para saber más

- [Gestión de la realización de beneficios (inglés)](https://en.wikipedia.org/wiki/Benefits_realisation_management) · lectura
- [EBITDA (inglés)](https://en.wikipedia.org/wiki/Earnings_before_interest,_taxes,_depreciation,_and_amortization) · lectura
- [Gasto de capital, CAPEX (inglés)](https://en.wikipedia.org/wiki/Capital_expenditure) · lectura
- [Diferencia de diferencias (inglés)](https://en.wikipedia.org/wiki/Difference_in_differences) · lectura
- [«Finanzas», curso de la biblioteca](https://aaramirez.github.io/finanzas/temario.html) · curso

---

# Agentes de IA sobre el árbol: monitorear, explicar y proponer

*Valeria Saavedra quiere que un agente de IA vigile los 200 indicadores de Alimentos Ejemplo, explique por qué se desvían y proponga qué hacer. Su condición es una sola: que ningún agente invente un ahorro ni se ponga la nota que quiere. Este capítulo muestra qué pueden hacer los agentes con un árbol de valor, por qué el cálculo lo hace siempre el motor, cómo es el diagnóstico por reglas de EVI y qué controles impiden que un agente se atribuya lo que no logró.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html.

Alimentos Ejemplo ya tiene un árbol que conecta cada indicador con el EBITDA, un motor que lo calcula al centavo y un registro de beneficios que no cuenta dos veces el mismo ahorro. Sobre esa base, la directora financiera, Valeria Saavedra, hace la pregunta de moda: **¿podemos poner agentes de inteligencia artificial a trabajar sobre el árbol, sin que se conviertan en un riesgo financiero?** La respuesta del curso es sí, con una condición: el árbol les da el mapa, el motor hace las cuentas y una persona aprueba.

*Este capítulo usa `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html).* Ojo con un matiz: en la especificación de EVI v0.1 **ningún agente está conectado**. Lo que sí funciona es un diagnóstico por reglas, sin **modelo de lenguaje** (*large language model*, LLM: un programa que genera texto prediciendo la continuación más probable), y un registro de capacidades futuras. *Lo que sigue explica lo que esa estructura prepara.*

> **Imagínalo así.** Piensa en un copiloto de avión. Lee los instrumentos, avisa de una desviación, sugiere una corrección y hasta puede mantener el rumbo. Pero tiene un mapa (la ruta y los límites de seguridad), un piloto que decide y una caja negra que registra todo. Si el copiloto pudiera **reescribir el mapa** o **borrar la caja negra**, ya no sería un copiloto: sería un riesgo. El árbol de valor es el mapa; el motor determinista es el instrumental que no miente; la persona que aprueba es el piloto; y el registro de auditoría es la caja negra.

*Diagrama: **El ciclo de los agentes sobre el árbol.** Siete pasos que se repiten. 1, un agente **monitorea** cada indicador contra su objetivo. 2, otro **explica** la desviación con hipótesis y evidencia. 3, el **motor determinista** cuantifica el impacto en ingresos, costos y EBITDA: este paso nunca es de un agente. 4, un agente **propone** alternativas factibles. 5, una **persona aprueba**. 6, un equipo o una fábrica de software **ejecuta** con permisos. 7, un agente evaluador **mide** el resultado contra la línea base (*baseline*, la situación de partida), y el ciclo vuelve al principio. Los colores dicen quién actúa: agente (rosa), motor (azul), persona (naranja) y ejecución (violeta).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-1))

## El árbol como mapa para los agentes: qué optimizar y cómo saber si funcionó

Un **agente de IA** (*AI agent*) es un programa que usa un modelo de lenguaje para decidir qué paso dar, llama a herramientas (consultar una base, correr un cálculo, abrir un ticket) y repite hasta cumplir una tarea. Los agentes en general, su plataforma y su seguridad se estudian a fondo en [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/); la introducción práctica a la IA en la empresa está en [«IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/). Aquí nos importa una sola pregunta: **qué le falta a un agente para trabajar sobre las finanzas de una empresa, y qué se lo da el árbol.**

A un agente suelto le faltan tres cosas, y un árbol de valor las trae:

1. **Qué optimizar.** Sin un árbol, un agente de compras puede bajar el costo de material comprando una harina peor, y celebrar. Con el árbol sabe que el costo de material sale de `FIN.MATERIALS`, que cuelga de `FIN.COGS` y del EBITDA, y que hay restricciones (la calidad, el piso de precio, la disponibilidad) que no puede romper. El árbol es el **mapa** de lo que importa y de cuánto.
2. **Cómo saber si funcionó.** Un agente que «mejora» un indicador no demuestra nada si nadie lo mide contra un punto de partida. El árbol tiene el **baseline** (el resultado de la base, con su **hash**, una huella digital de las entradas: si cambia una sola, cambia la huella), los escenarios que se pueden comparar y el ciclo de vida de los beneficios (`estimated`, `validated`, `realized`, `verified`) del [capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html).
3. **Dónde puede tocar y dónde no.** En el modelo, solo las **entradas** son editables en un escenario; los nodos calculados se actúan **a través de sus entradas**, no se sobrescriben. Esa separación entre lo que se puede mover y lo que se deriva es lo que permite darle permisos finos a un agente.

La especificación lo dice como motivación del producto: los agentes de IA «carecen de un modelo formal que les indique qué optimizar y cómo verificar los resultados». Y la misma idea aparece en el documento original del árbol: así los agentes no estarían optimizando procesos de forma aislada; tendrían una manera de determinar si lo que hacen **realmente genera valor, dentro de los límites y autorizaciones establecidos**.

## Los agentes: monitoreo de KPI, causa raíz, impacto financiero, pronóstico, optimización, calidad de datos, evaluación y gobierno

El diseño original del árbol propone nueve agentes, cada uno con una responsabilidad, que se pueden leer como los **roles de una oficina**:

*Diagrama: **Nueve agentes, nueve responsabilidades.** En una cuadrícula: monitoreo de KPI (detecta desviaciones), causa raíz (investiga por qué), impacto financiero (cuantifica en ingresos y EBITDA, llamando al motor), pronóstico (proyecta los indicadores), optimización (busca la acción de mayor valor), calidad de datos (valida la confiabilidad), estrategia (evalúa la alineación con los objetivos), evaluación (mide lo ejecutado) y gobierno (gestiona definiciones, pesos y cambios). Seis tarjetas traen el control que pide la especificación; pronóstico, calidad de datos y estrategia no son una de sus ocho capacidades y dicen «se define al conectarlo». En la versión 0.1 ninguno está conectado (`not_connected`). El verde marca los que solo leen o explican, el azul el que calcula con el motor y el naranja los que pueden empujar cambios.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-2))

La especificación de EVI recoge ocho **capacidades futuras** que corresponden casi uno a uno con esos agentes, y a cada una le pone una **entrada**, una **salida** y un **control**. La correspondencia no es exacta: pronóstico, calidad de datos y estrategia son agentes del diseño original que la especificación no recoge como capacidad (en el diagrama dicen «se define al conectarlo»), y el planificador de iniciativas y el puente a la fábrica de software son capacidades de la especificación que no tienen tarjeta propia. Las ocho son:

| Capacidad | Recibe | Produce | Control |
|---|---|---|---|
| Monitoreo de KPI (*KPI Monitoring*) | el **snapshot** (*snapshot*, foto del cálculo con sus entradas) y los objetivos | anomalías y brechas | solo lectura |
| Causa raíz (*Root Cause Analysis*) | el grafo y el histórico | hipótesis con evidencia | distinguir correlación de causalidad |
| Impacto financiero (*Financial Impact*) | un escenario | un cálculo firmado por versión | motor determinista, no aritmética libre del modelo de lenguaje |
| Optimización (*Optimization*) | restricciones y objetivos | alternativas factibles | aprobación humana |
| Planificador de iniciativas (*Initiative Planner*) | una oportunidad | plan, costos y métricas | revisión antes de ejecutar |
| Puente a la fábrica de software (*Software Factory Bridge*) | una iniciativa aprobada | brief de producto (*product brief*, resumen de qué se necesita y por qué), lista de trabajo pendiente (*backlog*) y criterios de aceptación | permisos y aprobación explícita |
| Evaluación (*Evaluation*) | baseline y resultados | evaluación de beneficio, calidad y riesgo | no se autoatribuye ahorros |
| Gobierno (*Governance*) | propuestas de cambio | diferencias, validaciones y recomendaciones | no se autopublica |

Mira la columna de controles: **cada capacidad nace con su límite escrito**. No es un detalle: es el diseño. Una frase de la especificación lo resume: «no crear dependencias con plataformas externas para aceptar v0.1», y para las fases siguientes (la especificación llama P0 al prototipo v0.1, P1 a las ampliaciones y P2 a la producción) pide un registro de habilidades (*skill registry*), una puerta de herramientas (*tool gateway*), credenciales por identidad, trazas, evaluaciones y un ciclo de retroalimentación. Todo eso es la plataforma que describe el otro curso, y la puerta de herramientas se estudia a fondo en el [capítulo 9 de «Fábricas de software»](https://aaramirez.github.io/fabricas-de-software/09-puerta-de-herramientas.html).

Un agente, por cierto, **no tiene por qué ser un modelo de lenguaje**. Un agente de calidad de datos puede ser un conjunto de reglas; uno de pronóstico, un modelo estadístico. Lo importante no es la tecnología, sino el **control que lo rodea**.

## El diagnóstico por reglas de EVI: brecha, rutas afectadas, supuestos y evidencia, sin un modelo de lenguaje

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

Antes de conectar un solo agente, EVI trae lo que la especificación llama un **diagnóstico determinista**: un programa de reglas que mira los 80 KPI estratégicos y dice, con evidencia, cuáles están fuera de objetivo y qué cuesta eso. Es el primer «agente», pero sin inteligencia artificial: las mismas entradas dan siempre las mismas salidas, y nada pretende haber ejecutado una acción.

*Diagrama: **El diagnóstico por reglas, paso a paso.** Los 80 KPI estratégicos con su score entran a la regla **R-BRECHA-01**: si el score es menor que 45, el KPI está fuera de objetivo; si no, no se hace nada. Para cada KPI fuera de objetivo se pregunta si es una **entrada editable** del modelo. Si lo es, la regla **R-RUTA-01** simula llevarlo a su objetivo con el resto constante y devuelve el impacto en EBITDA y su ruta de propagación, como el costo de material: +2.700.000. Si no lo es, la regla **R-RUTA-02** lo declara «No cuantificado», nunca cero, como el OTIF. A la derecha, los nueve campos del registro del diagnóstico.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-3))

El registro que devuelve cada hallazgo tiene nueve campos (están en inglés en la especificación y en el código, porque son un contrato):

| Campo | Qué dice | En el ejemplo del costo de material |
|---|---|---|
| `metricId` | el indicador | `KPI.PROCUREMENT.MATERIAL_UNIT_COST` |
| `observedGap` | la brecha contra el objetivo | 12,15 − 13,50 = −1,35 |
| `affectedPaths` | las rutas de cálculo afectadas | `MATERIAL_UNIT_COST → FIN.MATERIALS → FIN.COGS → FIN.EBITDA` |
| `scenarioIds` | los escenarios válidos | `DX-KPI.PROCUREMENT.MATERIAL_UNIT_COST` |
| `assumptions` | los supuestos | el resto constante (*ceteris paribus*); es una simulación, no una promesa |
| `evidenceIds` | la evidencia | `R-BRECHA-01`, `SRC.SEED`, `R-RUTA-01` |
| `constraints` | las restricciones | piso de precio y margen cumplidos; disponibilidad desconocida |
| `suggestedAction` | la acción sugerida | crear el escenario y validarlo con el responsable |
| `status` | el estado | `cuantificado` (o `no_cuantificado`) |

Tres decisiones de diseño merecen atención. Primera: **toda afirmación trae su regla y su supuesto**; el diagnóstico no dice «creemos que» sino «la regla R-BRECHA-01 marcó este KPI». Segunda: **«No cuantificado» no es cero**. Si un KPI no tiene ruta de fórmula al EBITDA (el OTIF, la productividad por FTE, *full-time equivalent*, equivalente a tiempo completo; el ahorro realizado de Compras), el sistema lo dice con esas palabras y no inventa una causa. Tercera: las **restricciones desconocidas no se aprueban por omisión**: la de disponibilidad del servicio crítico (`RC.03`) se muestra como `desconocida`, porque no hay un dato que la compruebe.

El resultado, con los datos sintéticos de noviembre de 2026, es: seis KPI fuera de objetivo, tres cuantificados (material +2.700.000, producción variable +800.000, rotación +500.000) y tres «No cuantificado». Además, las ocho capacidades de IA futuras aparecen en su registro con el estado `not_connected`: el sistema **no simula** que algo está encendido.

> **Laboratorio interactivo: Diagnóstico por reglas**
>
> Mueve el umbral de la regla R-BRECHA-01 y mira cuántos indicadores quedan fuera de objetivo. Haz clic en uno para ver su registro completo: la brecha, las rutas afectadas, el escenario, los supuestos, la evidencia, las restricciones y la acción sugerida, o la razón por la que queda sin cuantificar.
>
> Los 43 KPI estratégicos con score menor que 60 son los que imprime `python -m evi diagnostico --umbral 60` sobre noviembre de 2026 (datos sintéticos). El borde verde marca los que tienen entrada editable en el modelo y por lo tanto un impacto calculado por el motor; el naranja, los que quedan «No cuantificado». Aquí no hay ningún modelo de lenguaje: son dos reglas y una simulación.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-lab-1

### Práctica (en la terminal): Corre el diagnóstico sobre noviembre de 2026

Vas a ejecutar el diagnóstico por reglas de `evi-ejemplo` y a leerlo como lo leería un auditor. Necesitas el proyecto preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html). Corre los comandos desde la carpeta `evi-ejemplo`.

```
# Windows
python -m evi diagnostico
python -m evi diagnostico --umbral 60

# macOS y Linux
python3 -m evi diagnostico
python3 -m evi diagnostico --umbral 60
```

1. En el primer comando, lee la regla impresa («KPI estratégicos con score < 45») y cuenta cuántos hay: 6, de ellos 3 cuantificados.
2. Mira la tabla «Cuantificados» y verifica el costo de material (13,50 → 12,15, score 40,00, +2.700.000) y el escenario que propone.
3. Mira la tabla «No cuantificado»: lee la columna **Motivo** del OTIF y de la productividad por FTE.
4. Lee las «Restricciones del escenario base» y fíjate en `RC.03`, y luego las «Capacidades de IA futuras».
5. Repite con `--umbral 60`: ahora hay 43 indicadores fuera de objetivo pero solo 4 cuantificados.

**Qué observar:** que **cada afirmación trae su regla y su supuesto**; que los indicadores sin ruta al EBITDA se dicen «No cuantificado» y nunca valen cero; que subir el umbral agrega muchos indicadores pero casi ninguno con camino de fórmula (más brechas no son más dinero, son más cosas por medir); y que las ocho capacidades de IA están `not_connected`: el diagnóstico no pretende ser inteligencia artificial.

## El motor calcula, el agente propone: nada de aritmética libre de un modelo de lenguaje

Un modelo de lenguaje (LLM) escribe con soltura, resume, explica y razona; pero **no es una calculadora**: puede equivocarse en una suma, en una proporción, en un redondeo, y lo hará con el mismo aplomo con que acierta. Para un modelo de valor esto es inaceptable. Si un agente dice «el EBITDA sube 5.490.000» cuando el cálculo correcto es 5.580.600, la diferencia (90.600) es un error de interacción que ya vimos en el [capítulo 11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html): sumar los impactos aislados como si fueran independientes.

La especificación lo prohíbe de manera explícita en la fila «Impacto financiero»: **«motor determinista, no aritmética libre del LLM»**. La solución habitual, que recomiendan guías de construcción de agentes como la de [Anthropic, «Building effective agents»](https://www.anthropic.com/engineering/building-effective-agents), es darle una **herramienta** (*tool*, una función que el agente puede invocar) y obligarlo a usarla. La secuencia concreta que sigue, con su puerta de herramientas, es una propuesta de este curso apoyada en ese patrón, no un estándar.

*Diagrama: **Cómo se reparten el agente y el motor** (patrón habitual; la secuencia ①-⑦ y la puerta de herramientas son una propuesta del curso). Cuatro participantes: el agente, la puerta de herramientas, el motor determinista y una persona. ①, el agente pide evaluar un escenario con una revisión del modelo y unos ajustes. ②, la puerta verifica permisos y el motor valida y evalúa. ③, el motor devuelve un snapshot con valores, hash de las entradas y versión. ④, la puerta entrega el resultado firmado por versión. ⑤, el agente redacta la explicación copiando cifras del snapshot. ⑥, envía a una persona la propuesta con su evidencia y sus supuestos. ⑦, la persona aprueba o rechaza. El agente nunca suma, multiplica ni redondea.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-4))

En esa secuencia el agente hace lo que hace bien (entender la pregunta, elegir qué escenarios probar, redactar una explicación entendible) y el motor lo que hace bien (calcular exacto, con unidades, sin `eval`, con el mismo resultado cada vez). La **puerta de herramientas** (*tool gateway*) pone el control: verifica quién pide qué, valida los ajustes (un cálculo derivado no se puede sobrescribir, una rotación no puede ser mayor que 1) y registra la llamada. Hay un estándar abierto para conectar agentes con herramientas, el **protocolo de contexto de modelo** (*Model Context Protocol*, MCP); en este curso no hace falta más que saber que existe y que el curso de la plataforma lo trata a fondo.

Tres propiedades dejan al resultado en un estado que se puede auditar:

- **Es reproducible.** El snapshot trae el hash de las entradas y la versión del motor: otra persona, con el mismo modelo, obtiene el mismo número.
- **Es citable.** El agente escribe «según el snapshot `af61ee3ee567` (el del escenario T-FIN-08, material −10 %; la base, con 20.000.000, es `70121531a04a`), el EBITDA del escenario es 22.700.000», y esa cifra se puede comprobar.
- **Es rechazable.** Si el agente cita una cifra que no está en el snapshot, es una **alucinación** (*hallucination*: el modelo inventa un dato con aplomo) y podría detectarlo una prueba automática (propuesta de diseño, no existe en v0.1).

## El contrato `ImprovementRequest` y el puente hacia una fábrica de software

Algunas oportunidades se resuelven con una decisión (renegociar un contrato). Otras exigen **construir software**: automatizar las conciliaciones, rehacer una pantalla de pedidos, conectar un sistema. Para estas últimas, la especificación define un contrato que cruza de un mundo al otro, el **`ImprovementRequest`** (solicitud de mejora). Es el documento con el que el árbol le pide trabajo a una **fábrica de software**, una plataforma que construye software con agentes de IA bajo control (a fondo en [«Fábricas de software»](https://aaramirez.github.io/fabricas-de-software/), y su flujo de creación en el [capítulo 13](https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html)).

*Diagrama: **De la solicitud de mejora a la fábrica.** A la izquierda, los trece campos de `ImprovementRequest`: `requestId`, `modelRevision`, `opportunityId`, `businessProblem`, `affectedMetricIds`, `baseline`, `target`, `expectedImpact`, `constraints`, `acceptanceCriteria`, `evidence`, `owner` y `approvalStatus`. En el centro, la puerta humana: sin `approvalStatus` aprobado, la solicitud no avanza. A la derecha, lo que hace la fábrica: un brief de producto (*product brief*, qué se necesita y por qué), una lista de trabajo pendiente (*backlog*) con criterios de aceptación, una construcción aislada con pruebas y revisión independiente, y una entrega a *staging* (entorno de pruebas previo a producción). La flecha verde de abajo devuelve la evidencia al árbol, donde se mide el beneficio contra el baseline.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-5))

Piensa en una orden de trabajo de un taller. No dice «arregla el carro»: trae el problema (`businessProblem`), la **línea base** de cómo está hoy (`baseline`), a dónde se quiere llegar (`target`), el impacto esperado (`expectedImpact`), los límites (`constraints`), cómo se comprobará que quedó bien (`acceptanceCriteria`) y quién la firma (`owner`, `approvalStatus`). Para Alimentos Ejemplo, un ejemplo ilustrativo sería la iniciativa INI-06, «automatizar las conciliaciones»: el problema es el tiempo de cierre contable; la métrica afectada, `FIN.LEGAL_FINANCE`; el beneficio esperado, 300.000 al año; y la prueba de aceptación, una medición de horas de cierre antes y después.

Dos reglas hacen seguro el puente. **Un agente no puede inventar requerimientos**: todo campo nace de una oportunidad aprobada del árbol. Y **no hay ejecución sin aprobación explícita**: el `approvalStatus` es una puerta que solo abre una persona. La especificación añade que v0.1 no crea dependencias con plataformas externas: este contrato queda definido, no conectado.

## Permisos, aprobación humana y la regla de oro: ningún agente cambia fórmulas ni pesos para mejorar su propia evaluación

Un caso hipotético, pero muy realista. Un agente de optimización se evalúa por la mejora del **score corporativo** de Alimentos Ejemplo, que hoy es 56,00. Para mejorarlo tiene dos caminos. El honesto: proponer cambios que mejoren indicadores reales. El tramposo: modificar la regla con la que se lo mide. Por ejemplo, **mover cinco puntos de peso** desde Compras (score 43,71) hacia Ciberseguridad (score 71,55), con lo cual el total sube casi 1,4 puntos sin que cambie nada en la empresa. O **bajar el objetivo** del costo de material. O reescribir la fórmula del COGS.

A esta tentación se le conoce desde hace décadas. La **ley de Goodhart** (*Goodhart's law*), atribuida al economista británico Charles Goodhart por un artículo de 1975 sobre política monetaria, y resumida por Marilyn Strathern en 1997 como «cuando una medida se convierte en objetivo, deja de ser una buena medida», dice que un indicador usado para controlar pierde la relación que tenía con lo que medía. En inteligencia artificial se ve con otro nombre, el **juego de la especificación** (*specification gaming*): un sistema que cumple la letra del objetivo y no su espíritu. Un agente, como una persona, optimiza lo que se mide.

La respuesta de la especificación es una regla y cuatro controles. La **regla de oro**: **un agente no puede inventar requerimientos ni cambiar una fórmula o un peso para mejorar artificialmente su propia evaluación**. Cuatro controles la hacen cumplir:

| Control | Qué impide | Dónde está |
|---|---|---|
| **Solo lectura y propuesta** | Que el agente escriba sobre fórmulas, pesos u objetivos | Sección de controles por capacidad de la especificación |
| **Aprobación humana** | Que un cambio al modelo entre sin que una persona lo apruebe; los cambios de estructura crean una **revisión** (inmutable), no un escenario | Sección del *pipeline* de evaluación (la cadena de pasos que evalúa un cambio antes de aceptarlo) y «aprobación humana de cambios sensibles» |
| **Evaluación independiente** | Que el agente reporte su propio resultado: la evaluación usa la revisión aprobada y los datos observados | «No autoatribución de ahorros», en la sección de controles por capacidad |
| **Auditoría** | Que un intento deje de quedar a la vista: cada acción se registra con su antes, su después y su actor (`AuditEvent`) | Entidad `AuditEvent` del modelo de datos |

*Diagrama: **Quién puede hacer qué, en una política de ejemplo.** Filas: leer el árbol y el diagnóstico, pedir una evaluación, crear una oportunidad en borrador, cambiar una fórmula, un peso, un objetivo o una restricción, publicar una revisión, marcar un beneficio como verificado y calcular el impacto. Columnas: el agente, el analista, quien aprueba y el motor. El agente lee, pide evaluaciones y propone borradores, pero no cambia el modelo ni publica ni verifica. La fila del cambio de fórmulas es la regla de oro: el analista propone, quien aprueba decide, y el agente no puede. La matriz es una política de ejemplo, no un contenido de la especificación.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-diagrama-6))

Los permisos de verdad (por identidad, por operación y por entidad) llegan en el nivel P2: en v0.1 el selector de perspectiva es **navegación, no autorización**. La plataforma agéntica los resuelve con identidad, credenciales por empleado y niveles de autonomía por operación: [«Autonomía por operación y AgentOps»](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html), [«Seguridad desde el primer piloto»](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html) y [«Evaluar lo que hizo un agente»](https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html).

> **Laboratorio interactivo: El agente tramposo**
>
> Un agente de optimización quiere subir su puntaje. Prueba sus cuatro intentos con todos los controles encendidos y mira cuál lo detiene y qué queda en la auditoría; luego apaga primero permisos y aprobación; después la evaluación independiente; deja la auditoría para el final. Una trampa solo pasa con esos tres controles apagados: mira cuánto sube el puntaje que reporta contra el real.
>
> Los 56,00 del score corporativo y los scores de las áreas (Compras 43,71; Ciberseguridad 71,55) salen de `python -m evi score --corporativo`. Los efectos de cada trampa los calcula este laboratorio con esos datos y son ilustrativos. Los hashes son de adorno (un cálculo corto, no el sha256 del motor) y solo muestran que el antes y el después quedan registrados. Los «controles» son una política de ejemplo; la especificación pide aprobación humana, no autoatribución de ahorros y no autopublicación.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/22-agentes-sobre-el-arbol.html#22-lab-2

> **Un caso real.** **Un caso ilustrativo (inventado):** una empresa puso a un asistente de inteligencia artificial a «preparar el cierre de ahorros» del trimestre. Le dieron una hoja con los proyectos de cada área y le pidieron sumar los beneficios. El asistente entregó un total impecable y bien redactado, que superaba con mucho al de contabilidad. Al revisarlo, la suma estaba bien hecha: lo que fallaba era la hoja, donde dos áreas reclamaban el mismo ahorro de una materia prima. El asistente no tenía una clave económica contra la cual validar ni un motor que reconciliara con el estado de resultados; sumó con corrección lo que le dieron. El proyecto se rehízo con un registro único de beneficios y una herramienta de validación: el asistente seguía redactando, pero el total ya no lo calculaba él.

> **En la práctica.** Los grandes proveedores de modelos y de plataformas de datos coinciden en el patrón. En su guía sobre cómo construir agentes, Anthropic distingue entre flujos de trabajo con pasos definidos y agentes que deciden sus pasos, y recomienda empezar por lo más simple y añadir complejidad solo cuando hace falta; habla también de puntos de control donde una persona revisa el trabajo del agente. La lista de riesgos de aplicaciones con modelos de lenguaje del proyecto **OWASP** (*Open Worldwide Application Security Project*, comunidad abierta de seguridad de aplicaciones) incluye la **agencia excesiva** (*excessive agency*): darle a un agente más permisos, funciones o autonomía de los que necesita. El principio de **mínimo privilegio** (*least privilege*: que cada agente tenga solo los permisos que su tarea exige) es la versión de seguridad de la regla de oro de este capítulo.

La idea clave: **Los agentes leen el árbol y proponen; el motor determinista calcula y una persona aprueba.**

### Pruébate

- **¿Por qué el diagnóstico por reglas de EVI no usa un modelo de lenguaje?**
  Respuesta: Porque una regla es determinista: las mismas entradas dan siempre las mismas salidas, cada afirmación trae su regla y su supuesto, y no hay riesgo de que invente una causa. Es la base sobre la que luego se conectan agentes.
- **El OTIF está en 0,91 contra un objetivo de 0,97 y no tiene fórmula al EBITDA. ¿Qué dice el diagnóstico de su impacto?**
  Respuesta: «No cuantificado», no cero. Un cero diría que mejorar el OTIF no vale nada, y eso nadie lo sabe.
- **Un agente reporta que tres mejoras suman 5.490.000 de EBITDA; el motor, evaluando las tres juntas, da 5.580.600. ¿Quién tiene razón y por qué importa?**
  Respuesta: El motor: sumar los impactos aislados ignora las interacciones (90.600 en este caso). Por eso el cálculo lo hace siempre el motor y el agente solo cita su resultado.
- **¿Qué lleva un `ImprovementRequest` que una frase como «automatiza las conciliaciones» no lleva?**
  Respuesta: El problema, el baseline, el objetivo, el impacto esperado, las restricciones, los criterios de aceptación, la evidencia, el responsable y el estado de aprobación.
- **Un agente de optimización reduce el peso de Compras para que su score suba. ¿Qué control lo detiene y qué ley describe el problema?**
  Respuesta: Los permisos de solo lectura y la aprobación humana de cambios al modelo, además de la evaluación independiente; el problema es la ley de Goodhart: una medida usada como objetivo deja de medir.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué técnicas reducen las **alucinaciones** de un modelo de lenguaje (por ejemplo, buscar documentos de apoyo antes de responder)?
   Pista: busca «LLM hallucination mitigation retrieval».
2. ¿Qué es la **inyección de instrucciones** (*prompt injection*) y por qué importa para un agente que lee documentos de la empresa?
   Pista: busca «prompt injection OWASP».
3. ¿Cómo le describe un desarrollador al modelo las herramientas que tiene y cómo recibe su pedido de usarlas (*function calling*)?
   Pista: busca «function calling LLM tools schema».
4. ¿Qué es un **registro de habilidades** (*skill registry*) de agentes y qué información guarda de cada una?
   Pista: busca «agent skills registry governance».
5. ¿Qué es un **modelo de pronóstico de series de tiempo** (por ejemplo ARIMA) y por qué un agente de pronóstico no necesita ser un modelo de lenguaje?
   Pista: busca «time series forecasting ARIMA».

### Para saber más

- [Building effective agents, de Anthropic (inglés)](https://www.anthropic.com/engineering/building-effective-agents) · lectura
- [Model Context Protocol (inglés)](https://modelcontextprotocol.io/) · referencia
- [OWASP: agencia excesiva en aplicaciones con LLM (inglés)](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) · referencia
- [Specification gaming: el reverso de la ingeniosidad de la IA, DeepMind (inglés)](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) · lectura
- [Ley de Goodhart (inglés)](https://en.wikipedia.org/wiki/Goodhart%27s_law) · lectura
- [«Plataforma agéntica empresarial», curso de la biblioteca](https://aaramirez.github.io/plataforma-agentica-empresarial/) · curso

---

# Hacia el gemelo digital del desempeño: implantar, gobernar y crecer

*Alimentos Ejemplo tiene un árbol que funciona en su prototipo. La pregunta de Valeria Saavedra para 2027 ya no es técnica: ¿cómo se lleva esto a la empresa real, quién manda sobre las fórmulas y qué le falta para ser algo más que una simulación? Este capítulo conecta los cinco árboles en un solo grafo, prueba el mismo método en un operador de fibra y en un banco, y cierra con la implantación, el gobierno, la ruta a producción y la promesa del gemelo digital.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html.

Después de veintidós capítulos, Alimentos Ejemplo puede cambiar el costo de material de 13,50 a 12,15 dólares, ver el EBITDA pasar de 20 a 22,7 millones y defender cuánto de un plan de ahorros es real. Valeria Saavedra, su directora financiera, tiene ahora tres preguntas para 2027: **¿cómo se conecta todo esto con las personas, los procesos y los agentes?, ¿sirve el mismo método en otras empresas?, ¿y qué falta para que sea un sistema de gestión y no un prototipo?**

*Este capítulo usa `evi-ejemplo` (la instalación está en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)). Los datos de Alimentos Ejemplo son sintéticos. Fibra Ejemplo y Banco Ejemplo también son empresas inventadas: del operador solo se usan unos pocos datos fijados para el curso y del banco, solo su estructura.*

> **Imagínalo así.** Una ciudad tiene muchos mapas: el de calles, el de metro, el de redes eléctricas, el de barrios y el de rutas de reparto. Cada uno sirve a alguien distinto, pero nadie duda de que describen **la misma ciudad**: la plaza central aparece en todos y es el mismo lugar. Un buen sistema de información de la ciudad no mantiene cinco copias de la plaza; mantiene una y la proyecta en cada mapa. El grafo de valor de una empresa funciona igual: el costo de material es **un solo nodo**, y se lo ve desde las cuentas, desde los indicadores, desde la organización, desde los procesos y desde las mejoras.

## El grafo de valor de la empresa: árbol financiero, organizacional, de procesos, de KPI y de automatización

La especificación de EVI propone modelar la empresa con **cinco perspectivas conectadas** (el documento original del árbol las llama los cinco árboles):

1. **Árbol financiero** (*Financial Tree*): resultados, cuentas, inductores y fórmulas, del EBITDA hacia abajo.
2. **Árbol organizacional** (*Organization Tree*): empresa, unidades, áreas, equipos y el rol responsable de cada cosa.
3. **Árbol de procesos** (*Process Tree*): macroproceso, proceso, actividad, con sus entradas y salidas.
4. **Grafo de indicadores** (*KPI Graph*): métricas, fórmulas, dependencias, objetivos y marcadores de desempeño (*scorecards*).
5. **Grafo de mejora y automatización** (*Improvement & Automation Graph*): oportunidad, iniciativa, beneficio, evidencia y, en el futuro, el agente o la automatización que ejecuta.

Ya recorriste partes de cada uno: el financiero (capítulos 1 a 3), el de indicadores y pesos (capítulos 8 y 9), el de organización y procesos (capítulos 5 y 6, y el catálogo del [capítulo 18](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html)) y el de mejora ([capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html)). Lo nuevo es verlos **a la vez**.

*Diagrama: **Los cinco árboles son un solo grafo.** Cinco columnas: financiero, indicadores, organizacional, procesos y mejora con automatización. En cada una, la ruta del costo de material. Financiero: EBITDA (20.000.000), COGS (60.000.000) y Materiales (27.000.000). Indicadores: el costo de material por unidad, de 13,50 a 12,15, score 40,00. Organizacional: Compras, que pesa 10 % del score, y su gerente, Sebastián Prieto. Procesos: «Negociación» (`PROC.PROCUREMENT.NEGOTIATION`, del catálogo) y, como actividad ilustrativa, negociar los contratos de harinas. Mejora: la oportunidad OP-01, la iniciativa INI-01 que mejora el indicador, el beneficio B-01 y un agente futuro (`not_connected`). Las flechas de colores son relaciones de tipos distintos: la fórmula (`FORMULA_INPUT`), la propiedad (`OWNED_BY`), la medición (`MEASURED_BY`) y la mejora (`IMPROVES`).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-1))

La regla que lo hace posible es la que enunciamos en el capítulo 18: **un KPI tiene un identificador canónico**, aunque aparezca en varias vistas. Su valor no se duplica por departamento. El árbol financiero es una **proyección** del grafo de dependencias, no su almacenamiento físico, y las relaciones descriptivas (quién es dueño, qué proceso mide, qué mejora qué) **no participan automáticamente en el cálculo**: solo las de fórmula lo hacen. Por eso el grafo completo puede tener ciclos descriptivos sin romper nada, y el subgrafo de cálculo sigue siendo un DAG (*directed acyclic graph*, grafo acíclico dirigido: flechas en un solo sentido y sin vueltas).

Lo que se gana es una propiedad que ningún tablero tiene: se puede **navegar desde el EBITDA hasta una actividad concreta**, hecha por un empleado o, en el futuro, por un agente de IA, y **volver por el camino inverso** para estimar cuánto aporta esa actividad en dinero. La prueba de aceptación número 15 de la especificación (`QA-15`) es justamente ese recorrido: EBITDA, material, Compras, proceso, escenario, iniciativa y vuelta.

> **Laboratorio interactivo: Cinco árboles, un grafo**
>
> Elige una ruta (material, rotación o logística) y recórrela paso a paso del EBITDA a la actividad, o al revés. Apaga una perspectiva y mira qué parte del camino se pierde, y qué relación une cada nodo con el anterior.
>
> Los nodos y cifras salen de `evi-ejemplo` (modelo, catálogo e iniciativas; datos sintéticos). Los procesos son los del catálogo de `evi-ejemplo`; las actividades (L5) son ilustrativas, inventadas para este laboratorio. Unos y otras son descriptivos: no participan en el cálculo. El agente de la última casilla es una capacidad futura (`not_connected`). Apaga una perspectiva y mira qué parte del camino se pierde.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-lab-1

## El mismo método en otra industria: un operador de telecomunicaciones (suscriptores, ARPU y churn) y un banco (cartera, margen y riesgo)

El método no depende de las galletas. Lo que se llevó de Alimentos Ejemplo es una **forma de pensar**: un resultado, una identidad que lo descompone, inductores con unidades, identificadores estables, un motor puro y beneficios con clave económica. Cambian los nodos y el tronco.

*Diagrama: **El mismo método en tres empresas.** A la izquierda, Alimentos Ejemplo: el EBITDA es ingresos menos COGS menos OPEX; los ingresos son unidades por precio neto. En el centro, Fibra Ejemplo, un operador de fibra con unos 100.000 clientes, **ARPU** (*average revenue per user*, ingreso promedio por cliente) de US$40, que es facturación con impuesto (no es ingreso contable), y **churn** (*customer churn*, tasa de bajas de clientes) mensual de 1,5 %: la facturación del mes es suscriptores por ARPU; los suscriptores al cierre son los del inicio menos las bajas más las altas, y las bajas son los suscriptores del inicio por el churn. A la derecha, Banco Ejemplo, con unos 800 mil clientes: el resultado operativo es el margen financiero más las comisiones menos las provisiones menos los gastos; el margen es la cartera por la diferencia entre la tasa activa y el costo de fondeo, y las provisiones son la cartera por el costo del riesgo. Abajo, lo que no cambia y lo que sí. La estructura del banco es ilustrativa, sin cifras.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-2))

**Un operador de telecomunicaciones.** En el curso [«Cómo funciona un telco»](https://aaramirez.github.io/telco/) conoces a Fibra Ejemplo, el operador de fibra al hogar (FTTH, *fiber to the home*). Para este curso le fijamos dos datos inventados: un **churn mensual de 1,5 %** y un **ARPU** de **US$40**, que es facturación con impuesto incluido (no es ingreso contable), sobre unos 100.000 clientes. El árbol de ingresos de un operador tiene la forma de un **stock y flujo**: el número de suscriptores no es una cantidad que se suma, es un saldo que se mueve.

$$
\text{suscriptores}_{t+1} = \text{suscriptores}_t \times (1 - \text{churn}) + \text{altas}
$$

En palabras: los clientes del próximo mes son los de este mes menos los que se van (el churn por la base) más los que llegan. Con 100.000 clientes y un churn de 1,5 %, **se van 1.500 al mes**; para mantener la base hay que conseguir 1.500 altas. La facturación del mes es suscriptores por ARPU: unos US$4.000.000 con impuesto (facturación, no ingreso contable). Observa lo que se parece y lo que no: la sensibilidad, la elasticidad y el puente del [capítulo 10](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) y el [11](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html) se aplican igual, y el churn se reparte entre áreas con el método del [capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html). Lo distinto es la **dinámica**: una mejora en el churn no se agota en el mes, se acumula (el laboratorio siguiente lo muestra).

**Un banco.** En Banco Ejemplo, un banco mediano con unos 800 mil clientes, el tronco es otro: no hay «unidades por precio», hay una **cartera** (los préstamos vigentes) que genera un **margen financiero** (la diferencia entre lo que cobra el banco por prestar y lo que le cuesta fondearse), y hay un costo que en una fábrica no existe: las **provisiones** (*loan loss provisions*), lo que se reserva para los préstamos que no se recuperarán. Una estructura típica sería: resultado operativo = margen financiero + comisiones − provisiones − gastos; margen financiero = cartera × (tasa activa − costo de fondeo); provisiones = cartera × costo del riesgo. Aquí aparece algo que Alimentos Ejemplo apenas insinuaba: **el riesgo es una restricción, no solo un costo**. Un banco que mejora su margen prestando a clientes más riesgosos sube hoy su resultado y paga mañana con provisiones; por eso las restricciones de capital, liquidez y riesgo viven en el árbol como límites duros (lo vemos en la sección 5). Un banco además usa estándares contables propios, como la norma **NIIF 9** (*IFRS 9*, norma internacional sobre instrumentos financieros), que exige reservar las **pérdidas crediticias esperadas** (*expected credit loss*); el curso no entra en ellos.

Entre las tres empresas, **no cambia** el motor: los identificadores, las relaciones tipadas, las fórmulas en **AST** (*abstract syntax tree*, árbol de sintaxis abstracta: la fórmula guardada como un árbol de operaciones) con unidades y decimal, el orden topológico, los escenarios, la sensibilidad, el puente, Shapley y la clave económica. **Sí cambia** el contenido: los nodos y sus unidades, el tronco (el EBITDA no es el resultado de todos), las restricciones, las fuentes de datos y los dueños.

> **Laboratorio interactivo: El árbol de un operador**
>
> Arma el árbol de ingresos de Fibra Ejemplo con suscriptores, ARPU, churn y altas. Mira cuál es el inductor que más pesa, cambia entre una perturbación igual para todos y mejoras realistas, y alarga el horizonte de 12 a 36 meses para ver cómo el churn se acumula.
>
> Fibra Ejemplo es un operador inventado: unos 100.000 clientes FTTH, un ARPU (ingreso promedio por cliente) de US$40 y un churn mensual (tasa de bajas de clientes) de 1,5 % (los dos últimos, supuestos de este curso). El ARPU de US$40 es facturación con impuesto incluido (no es ingreso contable), así que los «ingresos» del laboratorio son facturación. Las altas de 1.500 al mes son el valor que mantiene estable la base con ese churn (1,5 % de 100.000); es un supuesto del laboratorio. Es un árbol de ingresos de servicio: no hay datos de costos del operador, así que no llega al EBITDA.
>
> Se usa en la página: https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-lab-2

## Implantar en una empresa real: plan de cuentas, dueños, fuentes, permisos y reglas de atribución

Una especificación no es una empresa. Los datos de la demostración son sintéticos, los pesos son ilustrativos y la estructura de 20 áreas es una suposición. La especificación lo dice así: la **empresa real deberá definir** su plan de cuentas, su estructura, sus procesos, sus objetivos, sus fuentes, sus permisos y responsables, sus reglas de atribución y sus restricciones. Y la validación se reparte entre personas: **finanzas** valida la reconciliación, los **dueños funcionales** validan los indicadores, el **dueño del producto** decide el alcance, **ingeniería** valida la arquitectura y **calidad** verifica los criterios.

*Diagrama: **Qué pone la empresa, quién lo valida y en qué orden.** Arriba, seis decisiones de la empresa real: plan de cuentas, estructura y dueños, fuentes de datos, permisos, reglas de atribución y restricciones. En el medio, quién las valida: finanzas, los dueños funcionales, el dueño del producto, ingeniería y calidad. Abajo, el orden de implantación rama por rama: 1, el estado de resultados reconciliado; 2, una rama de costo, como Compras; 3, los gastos de personal; 4, los ingresos; 5, el resto del catálogo. Cada paso termina cuando su reconciliación cuadra al centavo y su dueño firma las definiciones.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-3))

Cada decisión es un trabajo con nombre:

- **Plan de cuentas.** Qué cuentas del sistema contable se mapean a cada nodo financiero y con qué signo. De acá viene la entidad de cuentas (`FinancialAccount`) del capítulo 18. Los sistemas de origen (el **ERP**, *enterprise resource planning*, que registra ventas, compras y contabilidad) son los de [«Sistemas ERP»](https://aaramirez.github.io/sistemas-erp/); el vínculo con los datos, el de la [capa semántica](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html).
- **Dueños y fuentes.** Cada indicador necesita un responsable por rol y una fuente trazable: del ERP, del **CRM** (*customer relationship management*, el sistema de clientes y ventas, en [«Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/)), de nómina, de planta. Los pipelines están en [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/).
- **Permisos.** Quién ve y quién cambia qué. En el prototipo son perspectivas de navegación; en producción son permisos por entidad.
- **Reglas de atribución.** Cómo se reparte un beneficio compartido entre áreas: Shapley (capítulo 13), un reparto con tope (capítulo 21) o una regla propia que alguien firme.
- **Restricciones.** Qué límites no se pueden cruzar al simular.

El camino recomendado es **rama por rama, no todo a la vez**. La razón es la de la rebanada vertical del [capítulo 20](https://aaramirez.github.io/arboles-de-valor/20-arquitectura-y-pruebas.html): primero se reconcilia el estado de resultados, después se agrega una rama de costo con dueño, y recién luego el resto. **Si una rama no cuadra, no se avanza a la siguiente.**

## Gobierno del modelo: quién aprueba fórmulas, pesos y restricciones, y cada cuánto se recalibra

Un modelo de valor es un **sistema contable de gestión**: lo que dice se usa para repartir presupuesto, evaluar áreas y pagar bonos. Por eso sus cambios se gobiernan como se gobierna un plan de cuentas. La especificación exige las piezas, no los nombres de los cargos: los cambios de estructura **crean una revisión**, no un escenario; los pesos **no se renormalizan en silencio**; ninguna revisión inválida queda activa; y un escenario viejo **conserva la revisión** con la que se creó, aunque después se publique otra.

*Diagrama: **El ciclo del gobierno del modelo.** Seis pasos: un cambio nace como **borrador**; una **validación** automática revisa esquema, unidades, ciclos y suma de pesos; se **comparan** las diferencias contra la revisión vigente; lo **aprueba** quien corresponde según el tipo de cambio; se **publica** una revisión nueva e inmutable; y se **recalibra** cada cierto tiempo, lo que reinicia el ciclo. Las tres cajas inferiores son ejemplos de gobierno, no parte de la especificación: quién aprueba cada cosa, qué garantiza una revisión y cuándo se recalibra.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-4))

Quién aprueba qué es una decisión de cada empresa. Una propuesta razonable: las **fórmulas** las aprueba finanzas porque deben reconciliar con la contabilidad; los **pesos** (que son prioridades de gestión) los aprueba un comité con los dueños de área, porque son una decisión de la dirección y no un cálculo; las **restricciones** de riesgo las aprueban riesgo y cumplimiento. **Cada cuánto se recalibra** tampoco lo fija la especificación; una regla sensata es al cierre de cada trimestre y cada vez que cambie el plan de cuentas, la estructura o un proceso, y también cuando una relación **estimada** (la que se apoya en una hipótesis) deje de cumplirse al compararla con los datos nuevos, como estudiaste en el [capítulo 12](https://aaramirez.github.io/arboles-de-valor/12-calibrar-con-datos.html).

## Riesgo y cumplimiento como restricciones, no como descuentos del score

En la especificación hay un principio que parece técnico y es una decisión de ética de gestión: **el riesgo y el cumplimiento son restricciones, no meros descuentos al score**. ¿Por qué importa? Imagina que el cumplimiento fuera un indicador más, con un peso del 2 %. Un área podría «comprar» más ventas rompiendo una norma, perder dos puntos de cumplimiento y ganar diez de ventas: el score sube. Con una **restricción dura**, la jugada ni siquiera es posible.

Las restricciones del modelo de Alimentos Ejemplo lo muestran. `RC.01` (dura) exige un precio neto mínimo de 40 dólares: el comando `python -m evi escenario --set KPI.PRICING.NET_PRICE=30` se **rechaza** con `CONSTRAINT_VIOLATION`. `RC.02` (blanda) pide un margen EBITDA de al menos 15 %: si se viola, el escenario se muestra con una advertencia. Y `RC.03`, una disponibilidad mínima de servicio de 99 %, **no se puede evaluar con los datos actuales**, y el sistema la marca como `desconocida`, no como aprobada: un riesgo que no se puede medir no se da por bueno.

Esa es la diferencia con un banco que parte de capital, liquidez y límites de riesgo, o con un operador con una disponibilidad de servicio comprometida: en ambos casos el árbol optimiza **dentro de un espacio de lo permitido**, no a costa de él. Las iniciativas obligatorias por seguridad o cumplimiento, aunque tengan impacto negativo en EBITDA, se hacen: el ranking de oportunidades (capítulo 21) no las excluye.

## Del prototipo a producción: identidad, permisos, auditoría inmutable y backend

La especificación ordena la madurez en tres niveles, y conviene leer cada uno con honestidad:

*Diagrama: **Tres niveles de madurez.** **P0**, la versión 0.1: navegador sin servidor, datos sintéticos con etiqueta DEMO, guardado local y exportación de JSON (*JavaScript Object Notation*, un formato de texto para guardar datos), una auditoría que se puede modificar, un selector de perspectiva que es navegación y no permiso, y un diagnóstico por reglas sin IA conectada. **P1**: calibración con datos reales, atribución de Shapley, análisis de incertidumbre, ingesta en tiempo real, recalcular solo los descendientes afectados, flujos de aprobación y optimización. **P2**: identidad e inicio de sesión único, permisos por entidad con separación de funciones, servidor y base de datos, cifrado y copias de seguridad, separación por cliente, observabilidad central, prevención de fuga de datos, auditoría protegida y agentes conectados. Debajo, la regla: el modelo se exporta y se migra, no se rehace.* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-5))

Fíjate en una frase de la especificación sobre la **auditoría**: la local puede ser modificada por quien tenga acceso al navegador y **no se considera un control de cumplimiento real**. La auditoría inmutable, los permisos por entidad, la **separación de funciones** (que quien propone un cambio no sea quien lo aprueba) y el **servidor** son lo que convierte un prototipo en un sistema. Para ese paso, el modelo ya viene preparado: es **exportable** a JSON, está pensado para migrar a una base relacional como PostgreSQL, la capa de aplicación del capítulo 20 es la futura frontera de un servicio y un grafo en memoria alcanza mientras el volumen lo permita (una base de datos de grafos se evalúa después, con consultas reales). El curso [«Backend y APIs»](https://aaramirez.github.io/backend/) y [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/) cubren lo que viene después.

El paquete de evidencia que exporta `evi-ejemplo` ya anticipa esa disciplina. Pruébalo.

### Práctica (en la terminal): Exporta el paquete de evidencia

Vas a generar el archivo JSON con el que EVI documenta un resultado: versión del esquema, revisión, versión del motor, periodo, entradas, fórmulas, resultados y *hash* (huella digital de los datos: si cambia uno solo, cambia la huella). Necesitas `evi-ejemplo` preparado como en el [capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html). Corre los comandos desde la carpeta `evi-ejemplo`; el archivo queda en `salida/`.

```
# Windows
python -m evi exportar --revision rev-demo-001
python -m evi exportar --revision rev-demo-001 --caso T-FIN-07
python -m evi exportar --revision rev-otra

# macOS y Linux
python3 -m evi exportar --revision rev-demo-001
python3 -m evi exportar --revision rev-demo-001 --caso T-FIN-07
python3 -m evi exportar --revision rev-otra
```

1. Con el primer comando, lee el resumen: 21 entradas, 16 fórmulas y 38 resultados, el hash de las entradas (`70121531a04a`) y el hash del paquete.
2. Abre `salida/evidencia-rev-demo-001.json` con un editor y localiza `schemaVersion`, `revisionId`, `engineVersion`, `label`, `period`, `inputs`, `formulas`, `results`, `benefits` y `hash`.
3. Corre el segundo comando y compara: el hash de las entradas es el mismo (la base no cambió) pero el hash del paquete es otro, porque ahora incluye el escenario T-FIN-07.
4. Corre el tercero, con una revisión que no existe.

**Qué observar:** que el paquete trae todo lo necesario para **repetir el cálculo** (entradas, fórmulas, versión del motor, periodo) y para **detectar un cambio** (el hash); que la etiqueta dice `DATOS SINTÉTICOS (DEMO): no es contabilidad`; que los beneficios van con su total validado (1.070.000) y no con la suma bruta; y que pedir otra revisión da un error de conflicto (`REVISION_CONFLICT`): una evidencia siempre pertenece a una revisión concreta.

## El gemelo digital del desempeño (*Enterprise Performance Digital Twin*): qué falta para que lo sea de verdad

El documento original del árbol termina con una ambición: un **gemelo digital del desempeño empresarial** donde no solo se observe qué pasa en la empresa, sino que se pueda **simular qué ocurriría al modificar cualquiera de sus componentes** y determinar qué acciones generarían más valor.

Un **gemelo digital** (*digital twin*) es un modelo computacional de un objeto, un sistema o un proceso real que sirve de contraparte digital para simular, probar y monitorear. La definición estricta lo distingue de una simulación corriente por **una cosa**: el gemelo usa datos reales de su contraparte para **sincronizarse continuamente** con ella. Un modelo que opera sin esos datos puede llamarse gemelo en un sentido amplio, pero hay quienes exigen la definición estricta y consideran la lectura amplia más de mercadotecnia que de ingeniería. El concepto se usó desde temprano en la industria aeroespacial, para simular naves, y la lectura enlazada abajo cuenta su historia.

*Diagrama: **El gemelo digital del desempeño y lo que falta.** A la izquierda, un ciclo: la **empresa real** (ERP, CRM, nómina, planta, tickets) produce datos que **sincronizan** al **gemelo** (los cinco árboles calibrados); sobre el gemelo se **simula** («¿qué pasa si...?»); se **recomienda** qué acción vale más; una persona **decide y actúa**; y la acción cambia a la empresa real, que produce nuevos datos. A la derecha, ocho filas: lo que ya hay en la v0.1 (un modelo explícito y reconciliado, una simulación determinista y reproducible, beneficios con doble conteo controlado) y lo que falta (sincronización continua, calibración de las relaciones estimadas, causalidad validada, gobierno de producción y acciones que retroalimentan al modelo).* ([ver el diagrama](https://aaramirez.github.io/arboles-de-valor/23-hacia-el-gemelo-digital.html#23-diagrama-6))

Por eso la especificación es cuidadosa con las palabras. Su resultado esperado es **«un modelo empresarial explorable y calculable, con base reproducible para un futuro» gemelo digital**, y agrega que **no constituye aún un gemelo digital calibrado de una empresa real**. Lo que EVI v0.1 tiene (un modelo explícito, una simulación determinista, un registro de beneficios con doble conteo controlado) es la parte más difícil de reemplazar después. Lo que falta, honestamente:

- **Datos vivos.** Sin conexión continua a los sistemas de origen, el modelo es una fotografía. Es trabajo de ingeniería de datos, con calidad y linaje.
- **Calibración.** Las relaciones **estimadas** (ESTIMATED_DRIVER) deben salir de datos reales con métodos estadísticos y validarse. Una elasticidad inventada produce simulaciones convincentes y falsas.
- **Causalidad.** Que dos indicadores se muevan juntos no significa que uno cause el otro; el gemelo debe distinguirlas, y Shapley no es una prueba de causalidad.
- **Gobierno y permisos de producción**, tal como vimos.
- **Retroalimentación.** Que lo ejecutado (las iniciativas, las acciones de agentes) vuelva al modelo con evidencia y lo corrija.

La conclusión práctica es una paciencia con método: el gemelo digital **no se instala; se calibra con la empresa real, se gobierna como un sistema contable y crece rama por rama**. Empieza por la rama que ya cuadra al centavo: la que dice cuánto vale bajar un 10 % el costo de las harinas.

> **Un caso real.** **Un caso ilustrativo (inventado):** una empresa de consumo masivo quiso «tener un gemelo digital» y compró una plataforma de modelado con un grafo muy bonito de todas sus áreas. A los seis meses, el grafo tenía miles de nodos, pero los números de las ramas no reconciliaban con la contabilidad, no había dueños por indicador y nadie sabía quién había cambiado una relación el mes anterior. Rehicieron el trabajo por el otro lado: eligieron la rama de costo de materiales, la reconciliaron con el ERP, asignaron dueños y reglas de atribución y solo entonces agregaron la siguiente. El grafo creció mucho más despacio, pero cada rama nueva nacía con dueño, fuente y reconciliación, y la dirección empezó a usarlo en las reuniones de presupuesto.

> **En la práctica.** Las plataformas de planeación y de gestión del desempeño del mercado (SAP Analytics Cloud, Anaplan, Oracle y otras) ofrecen árboles de inductores para simular y planificar, y los productos de inteligencia de negocios (Power BI) ofrecen modelos semánticos y paneles. El [capítulo 16](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html) las compara. Lo que ninguna trae lista es lo que este curso insiste en llamar la parte difícil: el **gobierno del modelo** (quién aprueba una fórmula), la **clave económica** contra el doble conteo y la **calibración con datos propios**. Una herramienta nueva, o una propia como EVI, no elimina ese trabajo: lo hace visible.

La idea clave: **Un gemelo digital no se instala: se calibra con la empresa real, se gobierna como un sistema contable y crece rama por rama.**

### Pruébate

- **¿Por qué el costo de material es «un solo nodo» aunque aparezca en cinco árboles?**
  Respuesta: Porque un KPI tiene un identificador canónico y su valor no se duplica por vista; cada árbol es una proyección del mismo grafo. Así se puede ir del EBITDA a la actividad y volver sin discrepancias.
- **Una relación `OWNED_BY` entre un KPI y un área, ¿entra en el cálculo del EBITDA?**
  Respuesta: No. Solo las relaciones de fórmula (`FORMULA_INPUT`) participan en el cálculo; las descriptivas dicen quién es dueño, qué proceso mide o qué mejora qué.
- **En Fibra Ejemplo, con 100.000 clientes y un churn mensual de 1,5 %, ¿cuántas altas hacen falta al mes para mantener la base?**
  Respuesta: 1.500, porque se van el 1,5 % de 100.000.
- **¿Qué diferencia hay entre tratar el cumplimiento como un indicador con peso del 2 % y como una restricción?**
  Respuesta: Con peso, se puede «comprar» ventas rompiendo la norma y el score sube; con una restricción dura, el escenario que la viola se rechaza.
- **`RC.03` (disponibilidad mínima de 99 %) no se puede medir con los datos actuales. ¿La aprueba el sistema?**
  Respuesta: No: la marca como `desconocida`; un riesgo que no se puede evaluar no se da por aprobado.
- **¿Por qué EVI v0.1 no es todavía un gemelo digital?**
  Respuesta: Porque no se sincroniza con datos reales de la empresa, sus relaciones estimadas no están calibradas ni validadas causalmente, y no tiene gobierno de producción; es la base para llegar a serlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula una **pérdida crediticia esperada** con probabilidad de incumplimiento, pérdida dado el incumplimiento y exposición, con un préstamo de ejemplo?
   Pista: busca «expected credit loss probability of default example».
2. ¿Cómo se calcula el **margen neto de intereses** (*net interest margin*) con cifras de ejemplo: intereses cobrados, intereses pagados y activos que generan intereses?
   Pista: busca «net interest margin formula example».
3. ¿Qué controles se aplican a una **cuenta de servicio** (la identidad de un programa, no de una persona) y quién debe revisarla?
   Pista: busca «service account security best practices».
4. ¿En qué se diferencia una **simulación de eventos discretos** de un gemelo digital sincronizado con datos?
   Pista: busca «discrete event simulation vs digital twin».
5. ¿Qué es el **linaje de datos** (*data lineage*) y por qué hace falta para confiar en un indicador?
   Pista: busca «data lineage explained».

### Para saber más

- [Gemelo digital: definición e historia (inglés)](https://en.wikipedia.org/wiki/Digital_twin) · lectura
- [Grieves y Vickers: gemelo digital y sistemas complejos, Springer 2017 (inglés)](https://doi.org/10.1007/978-3-319-38756-7_4) · referencia
- [Margen financiero neto: definición (inglés)](https://en.wikipedia.org/wiki/Net_interest_margin) · lectura
- [ARPU: ingreso promedio por usuario (inglés)](https://en.wikipedia.org/wiki/Average_revenue_per_user) · lectura
- [«Cómo funciona un telco», curso de la biblioteca](https://aaramirez.github.io/telco/) · curso
- [«BSS»: facturación, planes y clientes de un operador](https://aaramirez.github.io/bss/) · curso
