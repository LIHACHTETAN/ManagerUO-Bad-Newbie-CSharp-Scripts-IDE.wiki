# UO.GetPathArray3D

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Calcula una matriz del camino completo entre dos puntos del mundo con control de altura y filtros adicionales.

## Sintaxis exacta

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

## Parámetros

- `startX` — Mundo inicial X, 0..65535.
- `startY` — Mundo inicial Y, 0..65535.
- `startZ` — Altura inicial -128..127.
- `finishX` — Mundo objetivo X, 0..65535.
- `finishY` — Mundo objetivo Y, 0..65535.
- `finishZ` — Altura objetivo -128..127.
- `map` — Número del mapa actualmente cargado, por ejemplo UO.WorldNum(). El otro mapa proporciona una matriz vacía que incluye el X/Y/Z coincidente.
- `accuracyXY` — Tolerancia para X y Y en celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y exactos.
- `accuracyZ` — Tolerancia de altura: abs (Z real - Z requerido), limitada por 0..255. El cero requiere una altitud precisa; 255 prácticamente desactiva la limitación de Z.
- `run` — Bandera de carrera compatible obligatoria. La solicitud no mueve nada; de esta forma Optimized es siempre TRUE, por lo que run no cambia la secuencia de celdas ni el número de pasos.
- `maxSteps` — Un límite opcional en el número de bordes de ruta, sin un punto de partida. 0/negativo/ausente utiliza el límite general 4096. Aquí se cuentan las células, en contraste con los cambios observados en NewMoveXY.
- `maxDistance` — Un límite opcional en la distancia inicial max(abs(dx),abs(dy)) hasta el objetivo. 0/ausencia lo desactiva. Esta no es la desviación permitida durante el recorrido ni la longitud del camino encontrado.
- `avoidMobiles` — TRUE excluye los caracteres cargados X/Y, excepto self, mediante instantánea al comienzo de la llamada; La altura de este filtro no se tiene en cuenta. Predeterminado FALSE. Se sigue aplicando la verificación normal de autorización del cliente.
- `avoidStatics` — TRUE excluye una celda con cualquier entrada static, incluso una que sea transitable o esté a diferente altitud. Predeterminado FALSE. Se trata de un filtro estricto y no sólo de una prohibición de muros infranqueables.
- `allowDoors` — TRUE permite un camino tentativo a través de un mosaico de puerta encontrado, incluso si una puerta cerrada no pasa una verificación normal. El valor predeterminado es FALSE. La puerta no se abre; Se debe volver a comprobar el acceso, Z y la permeabilidad durante la ejecución.
- `allowDiagonal` — TRUE/ausence permite ocho direcciones con verificación de ángulo; FALSE: solo cuatro direcciones de avance.

## Devuelve

Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

## Comportamiento

- El equipo sólo calcula la ruta; no inicia movimiento ni abre puertas. Para la ejecución utilice NewMoveXY/MoveXYZ y verifique su propio resultado.
- La búsqueda evita obstáculos al considerar que los movimientos adyacentes tienen el mismo coste; en un mapa constante se busca el camino con el menor número de pasos. Se comprueba la permeabilidad real de cada costilla, incluida la altura y las limitaciones de las diagonales del cliente.
- No más de 4096 nodos abiertos y no más de 4096 pasos. El límite de trabajo puede dar como resultado una matriz vacía incluso si hay una ruta larga y compleja; Divida las rutas largas en secciones.
- En el cliente, el cálculo se divide en porciones de hasta nodos 32 con una verificación de presupuesto de aproximadamente 1 ms entre nodos. La cancelación se comprueba entre raciones. La lectura de la tarjeta permanece en el hilo del juego; no es una promesa de un tiempo de lectura de disco individual fijo.
- El mapa puede cambiar después de la verificación: los personajes se mueven, las puertas se cierran, el servidor corrige la situación. La matriz resultante es un plan para los datos locales disponibles, no una confirmación del servidor.
- SetBadLocation excluye celdas, SetBadObject excluye áreas alrededor de objetos mundiales cargados adecuados. Se utiliza una instantánea de sus listas runtime en el momento de la solicitud; Las prohibiciones de otro lanzamiento no se heredan. No se comprueba la posición de la celda inicial: está especificada por el código de llamada. No puede utilizar un Z arbitrario dentro de una pared como posición inicial válida.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Register

Calcula una matriz del camino completo entre dos puntos del mundo con control de altura y filtros adicionales. El equipo sólo calcula la ruta; no inicia movimiento ni abre puertas. Para la ejecución utilice NewMoveXY/MoveXYZ y verifique su propio resultado. La búsqueda evita obstáculos al considerar que los movimientos adyacentes tienen el mismo coste; en un mapa constante se busca el camino con el menor número de pasos. Se comprueba la permeabilidad real de cada costilla, incluida la altura y las limitaciones de las diagonales del cliente. No más de 4096 nodos abiertos y no más de 4096 pasos. El límite de trabajo puede dar como resultado una matriz vacía incluso si hay una ruta larga y compleja; Divida las rutas largas en secciones. En el cliente, el cálculo se divide en porciones de hasta nodos 32 con una verificación de presupuesto de aproximadamente 1 ms entre nodos. La cancelación se comprueba entre raciones. La lectura de la tarjeta permanece en el hilo del juego; no es una promesa de un tiempo de lectura de disco individual fijo. El mapa puede cambiar después de la verificación: los personajes se mueven, las puertas se cierran, el servidor corrige la situación. La matriz resultante es un plan para los datos locales disponibles, no una confirmación del servidor. SetBadLocation excluye celdas, SetBadObject excluye áreas alrededor de objetos mundiales cargados adecuados. Se utiliza una instantánea de sus listas runtime en el momento de la solicitud; Las prohibiciones de otro lanzamiento no se heredan. No se comprueba la posición de la celda inicial: está especificada por el código de llamada. No puede utilizar un Z arbitrario dentro de una pared como posición inicial válida.

```csharp
                string[] names = { "startX", "startY", "startZ", "finishX", "finishY", "finishZ", "map", "accuracyXY", "accuracyZ", "run", "maxSteps", "maxDistance", "avoidMobiles", "avoidStatics", "allowDoors", "allowDiagonal" };
                metadata.Add(new NativeSubrutineDefinition("UO.GetPathArray3D", capturedArity,
                    values => CompactGetPathArray3D(values),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactGetPathArray3D", names, capturedArity,
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

El resultado del comando externo es Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.


## Ejemplos

### Camino a la misma altura con tolerancia precisa.

```vb
# Camino a la misma altura con tolerancia precisa.
#
# Calcula una matriz del camino completo entre dos puntos del mundo con control de altura y
# filtros adicionales.
#
# Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el
# punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El
# número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una
# matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa
# inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se
# devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

SUB Main()
    # Los primeros tres valores son los originales X/Y/Z; los siguientes tres son el propósito.
    # map=WorldNum(), accuracyXY=0, accuracyZ=0 requieren una posición precisa. run=FALSE no activa
    # la marcha.

    # Los primeros tres valores son los originales X/Y/Z; los siguientes tres son el propósito.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los primeros tres valores son los originales X/Y/Z; los siguientes tres son el propósito.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 requieren una posición precisa. run=FALSE no activa la marcha.

### Todos los parámetros con filtros.

```vb
# Todos los parámetros con filtros.
#
# Calcula una matriz del camino completo entre dos puntos del mundo con control de altura y
# filtros adicionales.
#
# Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el
# punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El
# número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una
# matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa
# inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se
# devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

SUB Main()
    # Objetivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE sigue siendo un indicador de
    # compatibilidad.
    # maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE,
    # allowDiagonal=FALSE. La matriz puede estar vacía.
    # El espacio libre de las puertas es una suposición de planificación; no hay garantía de
    # apertura y paso.

    # Objetivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE sigue siendo un indicador de compatibilidad.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, TRUE, 80, 30, TRUE, FALSE, TRUE, FALSE)
    UO.Print('Points: ' + STR(GetArrayLength(path)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Objetivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE sigue siendo un indicador de compatibilidad.
- maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE, allowDiagonal=FALSE. La matriz puede estar vacía.
- El espacio libre de las puertas es una suposición de planificación; no hay garantía de apertura y paso.

### Leer último punto alcanzado

```vb
# Leer último punto alcanzado
#
# Calcula una matriz del camino completo entre dos puntos del mundo con control de altura y
# filtros adicionales.
#
# Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el
# punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El
# número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una
# matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa
# inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se
# devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

SUB Main()
    # accuracyXY=2/accuracyZ=5 resuelve el punto adecuado más cercano; maxSteps=100.
    # last es la última entrada del plan, no la posición actual del personaje. El equipo no lo
    # mueve.

    # accuracyXY=2/accuracyZ=5 resuelve el punto adecuado más cercano; maxSteps=100.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, FALSE, 100)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        VAR last = path[count - 1]
        UO.Print('X=' + STR(last[0]) + ' Y=' + STR(last[1]) + ' Z=' + STR(last[2]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- accuracyXY=2/accuracyZ=5 resuelve el punto adecuado más cercano; maxSteps=100.
- last es la última entrada del plan, no la posición actual del personaje. El equipo no lo mueve.

---

[ru](API-UO-GetPathArray3D) · [en](API-UO-GetPathArray3D-en) · [uk](API-UO-GetPathArray3D-uk) · [de](API-UO-GetPathArray3D-de) · [fr](API-UO-GetPathArray3D-fr) · [it](API-UO-GetPathArray3D-it) · [es](API-UO-GetPathArray3D-es) · [zh-tw](API-UO-GetPathArray3D-zh-tw) · [ja](API-UO-GetPathArray3D-ja) · [ko](API-UO-GetPathArray3D-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
