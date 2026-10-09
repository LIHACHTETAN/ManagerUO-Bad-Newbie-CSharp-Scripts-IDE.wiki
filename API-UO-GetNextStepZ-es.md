# UO.GetNextStepZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Calcula la altura estimada del siguiente paso en la dirección especificada.

## Sintaxis exacta

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```

## Parámetros

- `CurrX` — Mundo inicial X, normalmente UO.GetX().
- `CurrY` — Mundo inicial Y, normalmente UO.GetY().
- `DestX` — Destino X. Para verificar un paso específico, pase una celda adyacente.
- `DestY` — destino Y; junto con DestX especifica la dirección de un paso, en lugar de una ruta completa.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.
- `CurrZ` — Altura inicial Z, generalmente UO.GetZ(); El cálculo geométrico utiliza el rango -128..127.

## Devuelve

Integer — calculado Z del siguiente paso; 0 y los números negativos son alturas válidas. Cuando un personaje u otra tarjeta 0 está deshabilitada. El método devuelve el componente de verificación Z incluso si no es aceptable; el número en sí no es una confirmación de paso. Para bandera y altura juntos use IsWorldCellPassable y lea [0]/[1].

## Comportamiento

- El comando lee el mapa local y no activa movimiento ni target. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Null graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.
- El cálculo no da un paso y no abre la puerta. Comprueba la geometría local; el servidor puede rechazar el movimiento real. Si bridge no devuelve Z, se utiliza CurrZ.

### Funciones internas: de la llamada al resultado

Esta es una cadena de métodos de cliente C# reales. Los nombres de los métodos internos no son comandos UO adicionales. El código a ejecutar y todos los procedimientos de soporte se muestran a continuación.

#### 1. ExecuteClientApiCompatibility

La rama GetNextStepZ analiza seis argumentos; si no hay conexión u otra tarjeta devuelve 0.

Transfiere CurrX/CurrY/CurrZ/DestX/DestY/WorldNum a CheckWorldStep. Selecciona [1], no [0]; si el resultado es corto, devuelve CurrZ.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CheckWorldStep

En la transmisión del juego, verifica el mapa/Pathfinder, determina la dirección según los signos de la diferencia de coordenadas y limita el Z original al rango sbyte.

CanWalkForQuery calcula la celda vecina y Z; devuelve [passable, z]. La tarjeta faltante/Pathfinder da [0,CurrZ], coincidiendo con X/Y - [1,CurrZ].

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CheckWorldStep`.

#### 3. CanWalkForQuery

Prueba una única transición con respecto a las reglas de geometría locales sin ejecutar una ruta automática.

Devuelve la transitabilidad y cambia X/Y/Z por referencia. La verificación no hereda el filtro de ruta de script activo de otra persona.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalkForQuery`.

#### 4. GetChunk2

Obtiene X/Y del bloque de mapa y la bandera load. Comprueba ambos ejes antes de calcular el índice lineal; coordenadas negativas y demasiado grandes dan null.

Devuelve el Chunk o null cargado/reutilizado. Cuando load=true puede leer un bloque de recursos; La lectura en frío no tiene una garantía de tiempo estricta.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lectura no mueve al personaje ni envía comandos al servidor. La geometría cambia entre solicitudes; la matriz resultante es el resultado de esta lectura y no una suscripción a cambios.


## Ejemplos

### Descubra la altura estimada del escalón oriental.

```vb
# Descubra la altura estimada del escalón oriental.
#
# Calcula la altura estimada del siguiente paso en la dirección especificada.
#
# Integer — calculado Z del siguiente paso; 0 y los números negativos son alturas válidas.
# Cuando un personaje u otra tarjeta 0 está deshabilitada. El método devuelve el componente de
# verificación Z incluso si no es aceptable; el número en sí no es una confirmación de paso.
# Para bandera y altura juntos use IsWorldCellPassable y lea [0]/[1].

SUB Main()
    # Seis parámetros: X/Y original, X/Y vecino, mapa y Z original. nextZ - altura, no TRUE/FALSE.

    # Seis parámetros: X/Y original, X/Y vecino, mapa y Z original. nextZ - altura, no TRUE/FALSE.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z)
    UO.Print('Candidate Z: ' + CStr(nextZ))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Seis parámetros: X/Y original, X/Y vecino, mapa y Z original. nextZ - altura, no TRUE/FALSE.

### Junta la bandera del terreno y la altitud.

```vb
# Junta la bandera del terreno y la altitud.
#
# Calcula la altura estimada del siguiente paso en la dirección especificada.
#
# Integer — calculado Z del siguiente paso; 0 y los números negativos son alturas válidas.
# Cuando un personaje u otra tarjeta 0 está deshabilitada. El método devuelve el componente de
# verificación Z incluso si no es aceptable; el número en sí no es una confirmación de paso.
# Para bandera y altura juntos use IsWorldCellPassable y lea [0]/[1].

SUB Main()
    # IsWorldCellPassable tiene un orden diferente de siete argumentos:
    # CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    # 1/0 lógico: solo stepResult[0]. stepResult[1] y el resultado GetNextStepZ siguen siendo la
    # altura.

    # IsWorldCellPassable tiene un orden diferente de siete argumentos: CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR stepResult = UO.IsWorldCellPassable(x, y, z, x + 1, y, z, UO.WorldNum())
    IF GetArrayLength(stepResult) = 2 THEN
        IF stepResult[0] = TRUE THEN
            UO.Print('Passable, Z: ' + CStr(stepResult[1]))
        ELSE
            UO.Print('Blocked')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- IsWorldCellPassable tiene un orden diferente de siete argumentos: CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
- 1/0 lógico: solo stepResult[0]. stepResult[1] y el resultado GetNextStepZ siguen siendo la altura.

### Apagado separado de la altitud real 0

```vb
# Apagado separado de la altitud real 0
#
# Calcula la altura estimada del siguiente paso en la dirección especificada.
#
# Integer — calculado Z del siguiente paso; 0 y los números negativos son alturas válidas.
# Cuando un personaje u otra tarjeta 0 está deshabilitada. El método devuelve el componente de
# verificación Z incluso si no es aceptable; el número en sí no es una confirmación de paso.
# Para bandera y altura juntos use IsWorldCellPassable y lea [0]/[1].

SUB Main()
    # La llamada se realiza sólo cuando existe una conexión conocida. Entre la verificación y la
    # lectura, es posible que se pierda la conexión; Z=0 todavía no es un código de éxito.

    # La llamada se realiza sólo cuando existe una conexión conocida. Entre la verificación y la lectura, es posible que se pierda la conexión; Z=0 todavía no es un código de éxito.
    IF UO.Connected() = TRUE THEN
        VAR x = UO.GetX()
        VAR y = UO.GetY()
        VAR z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ())
        UO.Print('South candidate Z: ' + CStr(z))
    ELSE
        UO.Print('Character disconnected')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada se realiza sólo cuando existe una conexión conocida. Entre la verificación y la lectura, es posible que se pierda la conexión; Z=0 todavía no es un código de éxito.

---

[ru](API-UO-GetNextStepZ) · [en](API-UO-GetNextStepZ-en) · [uk](API-UO-GetNextStepZ-uk) · [de](API-UO-GetNextStepZ-de) · [fr](API-UO-GetNextStepZ-fr) · [it](API-UO-GetNextStepZ-it) · [es](API-UO-GetNextStepZ-es) · [zh-tw](API-UO-GetNextStepZ-zh-tw) · [ja](API-UO-GetNextStepZ-ja) · [ko](API-UO-GetNextStepZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
