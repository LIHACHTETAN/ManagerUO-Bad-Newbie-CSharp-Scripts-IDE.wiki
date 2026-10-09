# UO.GetSurfaceZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la altura promedio de la superficie del suelo en una celda.

## Sintaxis exacta

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `Y` — Coordenada mundial Y de la celda del mapa actual.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

## Devuelve

Integer - Land.AverageZ, incluyendo altura negativa y 0. Si no hay ningún mapa/terreno o discrepancia en el mapa, se devuelve 0, por lo que este valor no distingue los datos faltantes de la altura real de 0. Este no es Boolean, el piso o la altura de la estática más cercana.

## Comportamiento

- El comando lee el mapa local y no activa movimiento ni target. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Null graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.

### Funciones internas: de la llamada al resultado

Esta es una cadena de métodos de cliente C# reales. Los nombres de los métodos internos no son comandos UO adicionales. El código a ejecutar y todos los procedimientos de soporte se muestran a continuación.

#### 1. ExecuteClientApiCompatibility

La sucursal GetSurfaceZ acepta X/Y/WorldNum.

Devuelve Integer del método bridge del mismo nombre.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetSurfaceZ

Transfiere la lectura a la transmisión del juego, verifica la tarjeta actual y busca desde Land hasta Map.GetTile.

Devuelve AverageZ de la primera tierra; cuando los datos de 0 no están disponibles. Las alturas Item/Multi/Static no se seleccionan aquí.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetSurfaceZ`.

#### 3. GetChunk2

Obtiene X/Y del bloque de mapa y la bandera load. Comprueba ambos ejes antes de calcular el índice lineal; coordenadas negativas y demasiado grandes dan null.

Devuelve el Chunk o null cargado/reutilizado. Cuando load=true puede leer un bloque de recursos; La lectura en frío no tiene una garantía de tiempo estricta.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lectura no mueve al personaje ni envía comandos al servidor. La geometría cambia entre solicitudes; la matriz resultante es el resultado de esta lectura y no una suscripción a cambios.


## Ejemplos

### Altura promedio bajo carácter

```vb
# Altura promedio bajo carácter
#
# Lee la altura promedio de la superficie del suelo en una celda.
#
# Integer - Land.AverageZ, incluyendo altura negativa y 0. Si no hay ningún mapa/terreno o
# discrepancia en el mapa, se devuelve 0, por lo que este valor no distingue los datos faltantes
# de la altura real de 0. Este no es Boolean, el piso o la altura de la estática más cercana.

SUB Main()
    # Los tres parámetros se relacionan con la celda actual del mapa. z es una altura numérica, no
    # el resultado del movimiento.

    # Los tres parámetros se relacionan con la celda actual del mapa. z es una altura numérica, no el resultado del movimiento.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR z = UO.GetSurfaceZ(x, y, map)
    UO.Print('Average land Z: ' + CStr(z))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los tres parámetros se relacionan con la celda actual del mapa. z es una altura numérica, no el resultado del movimiento.

### Consulta la disponibilidad del terreno antes de leer.

```vb
# Consulta la disponibilidad del terreno antes de leer.
#
# Lee la altura promedio de la superficie del suelo en una celda.
#
# Integer - Land.AverageZ, incluyendo altura negativa y 0. Si no hay ningún mapa/terreno o
# discrepancia en el mapa, se devuelve 0, por lo que este valor no distingue los datos faltantes
# de la altura real de 0. Este no es Boolean, el piso o la altura de la estática más cercana.

SUB Main()
    # GetMapCell es necesario para distinguir los datos faltantes de la altura de 0. El mapa aún
    # puede cambiar entre dos llamadas.

    # GetMapCell es necesario para distinguir los datos faltantes de la altura de 0. El mapa aún puede cambiar entre dos llamadas.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Average: ' + CStr(UO.GetSurfaceZ(x, y, map)))
    ELSE
        UO.Print('No land data')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetMapCell es necesario para distinguir los datos faltantes de la altura de 0. El mapa aún puede cambiar entre dos llamadas.

### Mostrar cambio en la altura promedio hacia el este

```vb
# Mostrar cambio en la altura promedio hacia el este
#
# Lee la altura promedio de la superficie del suelo en una celda.
#
# Integer - Land.AverageZ, incluyendo altura negativa y 0. Si no hay ningún mapa/terreno o
# discrepancia en el mapa, se devuelve 0, por lo que este valor no distingue los datos faltantes
# de la altura real de 0. Este no es Boolean, el piso o la altura de la estática más cercana.

SUB Main()
    # La diferencia muestra la pendiente de la tierra. Este ejemplo no mueve nada y no calcula la
    # ruta.

    # La diferencia muestra la pendiente de la tierra. Este ejemplo no mueve nada y no calcula la ruta.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR a = UO.GetMapCell(x, y, map)
    VAR b = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(a) = 3 AND GetArrayLength(b) = 3 THEN
        VAR difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map)
        UO.Print('Average difference: ' + CStr(difference))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La diferencia muestra la pendiente de la tierra. Este ejemplo no mueve nada y no calcula la ruta.

---

[ru](API-UO-GetSurfaceZ) · [en](API-UO-GetSurfaceZ-en) · [uk](API-UO-GetSurfaceZ-uk) · [de](API-UO-GetSurfaceZ-de) · [fr](API-UO-GetSurfaceZ-fr) · [it](API-UO-GetSurfaceZ-it) · [es](API-UO-GetSurfaceZ-es) · [zh-tw](API-UO-GetSurfaceZ-zh-tw) · [ja](API-UO-GetSurfaceZ-ja) · [ko](API-UO-GetSurfaceZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
