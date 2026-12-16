---
titulo: "El modelo de datos de EVI: nodos, fórmulas, relaciones y revisiones"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 18 de 23"
url: https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
