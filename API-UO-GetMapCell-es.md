# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee graphic, altura y banderas de tierra en una celda del mapa.

## Sintaxis exacta

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `Y` — Coordenada mundial Y de la celda del mapa actual.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

## Devuelve

Array de tres Integer: [0] tierras graphic/type, [1] bases mundiales Z land, [2] bits de bandera menores 32 tiledata. Una celda inaccesible u otra tarjeta da un Array vacío. Este no es serial, Boolean o Pascal record; no utilice campos .Tile/.Z. Para conocer el número de campos, llame a GetArrayLength(cell).

## Comportamiento

- El comando lee el mapa local y no activa movimiento ni target. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Null graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.

### Funciones internas: de la llamada al resultado

Esta es una cadena de métodos de cliente C# reales. Los nombres de los métodos internos no son comandos UO adicionales. El código a ejecutar y todos los procedimientos de soporte se muestran a continuación.

#### 1. ExecuteClientApiCompatibility

La rama GetMapCell toma tres argumentos X/Y/WorldNum y los convierte a Integer.

Copia int[] de bridge.GetLandscapeTile a los valores de script Array, conservando el orden de los tres campos.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

Recibe X/Y/tarjeta a través de Invoke en la transmisión del juego. Si el mapa no coincide, devuelve un int[] vacío; de lo contrario, busca Land en la lista de celdas.

Devuelve [graphic, Z, flags32] o una matriz vacía. Z es la base de land, flags32 es el 32 de orden inferior del bit tiledata. GetSurfaceZ lee AverageZ por separado.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

Obtiene X/Y del bloque de mapa y la bandera load. Comprueba ambos ejes antes de calcular el índice lineal; coordenadas negativas y demasiado grandes dan null.

Devuelve el Chunk o null cargado/reutilizado. Cuando load=true puede leer un bloque de recursos; La lectura en frío no tiene una garantía de tiempo estricta.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lectura no mueve al personaje ni envía comandos al servidor. La geometría cambia entre solicitudes; la matriz resultante es el resultado de esta lectura y no una suscripción a cambios.


## Ejemplos

### Leer el terreno debajo del personaje.

```vb
# Leer el terreno debajo del personaje.
#
# Lee graphic, altura y banderas de tierra en una celda del mapa.
#
# Array de tres Integer: [0] tierras graphic/type, [1] bases mundiales Z land, [2] bits de
# bandera menores 32 tiledata. Una celda inaccesible u otra tarjeta da un Array vacío. Este no
# es serial, Boolean o Pascal record; no utilice campos .Tile/.Z. Para conocer el número de
# campos, llame a GetArrayLength(cell).

SUB Main()
    # X/Y se toman de self, WorldNum es la tarjeta actual. cell guarda todos los campos de una
    # llamada.
    # Los índices comienzan con 0. cell[1] es una altura, no un signo de una búsqueda exitosa; Se
    # verifica una matriz vacía antes de la indexación.

    # X/Y se toman de self, WorldNum es la tarjeta actual. cell guarda todos los campos de una llamada.
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- X/Y se toman de self, WorldNum es la tarjeta actual. cell guarda todos los campos de una llamada.
- Los índices comienzan con 0. cell[1] es una altura, no un signo de una búsqueda exitosa; Se verifica una matriz vacía antes de la indexación.

### Compara dos celdas adyacentes

```vb
# Compara dos celdas adyacentes
#
# Lee graphic, altura y banderas de tierra en una celda del mapa.
#
# Array de tres Integer: [0] tierras graphic/type, [1] bases mundiales Z land, [2] bits de
# bandera menores 32 tiledata. Una celda inaccesible u otra tarjeta da un Array vacío. Este no
# es serial, Boolean o Pascal record; no utilice campos .Tile/.Z. Para conocer el número de
# campos, llame a GetArrayLength(cell).

SUB Main()
    # La segunda llamada lee el cuadrado del este, ambos usando la misma tarjeta.
    # La diferencia de altura del terreno no demuestra la transitabilidad: las paredes, la estática
    # y otros objetos se controlan por separado.

    # La segunda llamada lee el cuadrado del este, ambos usando la misma tarjeta.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La segunda llamada lee el cuadrado del este, ambos usando la misma tarjeta.
- La diferencia de altura del terreno no demuestra la transitabilidad: las paredes, la estática y otros objetos se controlan por separado.

### Compara la base de la tierra con la superficie promedio.

```vb
# Compara la base de la tierra con la superficie promedio.
#
# Lee graphic, altura y banderas de tierra en una celda del mapa.
#
# Array de tres Integer: [0] tierras graphic/type, [1] bases mundiales Z land, [2] bits de
# bandera menores 32 tiledata. Una celda inaccesible u otra tarjeta da un Array vacío. Este no
# es serial, Boolean o Pascal record; no utilice campos .Tile/.Z. Para conocer el número de
# campos, llame a GetArrayLength(cell).

SUB Main()
    # GetMapCell lee Land.Z; GetSurfaceZ lee Land.AverageZ.
    # Ambos valores son altura. En terrenos inclinados pueden variar; Esta no es la altura del piso
    # de la casa.

    # GetMapCell lee Land.Z; GetSurfaceZ lee Land.AverageZ.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetMapCell lee Land.Z; GetSurfaceZ lee Land.AverageZ.
- Ambos valores son altura. En terrenos inclinados pueden variar; Esta no es la altura del piso de la casa.

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
