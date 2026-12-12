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
- Tres métodos, los mismos datos: reparte una baja de 0,4 pp de churn entre red, atención y precio con descomposición, SHAP y Shapley y compara cuánto le da cada método a cada área

**Prácticas**

- Corre `python -m evi churn --curva` con la cartera sintética y abre el CSV de la curva de supervivencia por segmento. Qué observar: en qué meses de antigüedad se concentran las bajas y qué área es dueña de ese momento
- Corre `python -m evi churn --shapley --areas red,atencion,precio`. Qué observar: que las contribuciones suman la reducción total y en qué se diferencian de la importancia SHAP del modelo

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
- Dos tableros, dos EBITDA: define el margen de dos maneras y mira cómo una capa semántica obliga a elegir una sola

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
- Criterios de elección: reconciliación, versiones, escenarios, gobierno, integración, costo y dependencia del proveedor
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
