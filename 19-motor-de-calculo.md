---
titulo: "El motor de cálculo: un lenguaje de fórmulas seguro, el DAG y el decimal"
curso: "Árboles de valor: del indicador al EBITDA"
posicion: "Capítulo 19 de 23"
url: https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
