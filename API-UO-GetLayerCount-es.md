# UO.GetLayerCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cuenta registros de geometría no terrestre en una celda.

## Sintaxis exacta

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `Y` — Coordenada mundial Y de la celda del mapa actual.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

## Devuelve

Integer: el número de tripletes graphic/Z/hue recibidos por GetStaticTiles. En el cliente actual, se tienen en cuenta Static, Multi y Item: varios registros de la misma altura se cuentan por separado. Un cuadrado vacío/otra carta da 0. Este no es el número de la capa de equipamiento, ni el número de pisos, ni el número de alturas únicas, ni Boolean.

## Comportamiento

- El comando lee el mapa local y no activa movimiento ni target. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Null graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.
- La composición corresponde a ReadStaticsXY, no a GetLayer ni a ObjAtLayer. Este cliente incluye artículos y piezas dinámicas Multi; El libro de referencia original Stealth describe el contador estático.

### Funciones internas: de la llamada al resultado

Esta es una cadena de métodos de cliente C# reales. Los nombres de los métodos internos no son comandos UO adicionales. El código a ejecutar y todos los procedimientos de soporte se muestran a continuación.

#### 1. ExecuteClientApiCompatibility

La rama GetLayerCount pasa de X/Y/WorldNum a GetStaticTiles.

Divide la longitud del plano int[] por 3 y devuelve Integer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Obtiene X/Y/map en el hilo del juego, luego recorre en iteración la lista de objetos de celda a través de Map.GetTile.

Devuelve los triples planos graphic/Z/hue para Static, Multi y Item. Esta es una extensión del cliente actual: la muestra incluye partes cargadas de casas y elementos en el suelo, pero no Land ni Mobile. Una discrepancia en el mapa da como resultado una matriz vacía.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

#### 3. GetChunk2

Obtiene X/Y del bloque de mapa y la bandera load. Comprueba ambos ejes antes de calcular el índice lineal; coordenadas negativas y demasiado grandes dan null.

Devuelve el Chunk o null cargado/reutilizado. Cuando load=true puede leer un bloque de recursos; La lectura en frío no tiene una garantía de tiempo estricta.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lectura no mueve al personaje ni envía comandos al servidor. La geometría cambia entre solicitudes; la matriz resultante es el resultado de esta lectura y no una suscripción a cambios.


## Ejemplos

### Contar registros bajo carácter

```vb
# Contar registros bajo carácter
#
# Cuenta registros de geometría no terrestre en una celda.
#
# Integer: el número de tripletes graphic/Z/hue recibidos por GetStaticTiles. En el cliente
# actual, se tienen en cuenta Static, Multi y Item: varios registros de la misma altura se
# cuentan por separado. Un cuadrado vacío/otra carta da 0. Este no es el número de la capa de
# equipamiento, ni el número de pisos, ni el número de alturas únicas, ni Boolean.

SUB Main()
    # count — número de registros de celda; 1 significa una entrada, no un éxito lógico.

    # count — número de registros de celda; 1 significa una entrada, no un éxito lógico.
    VAR count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- count — número de registros de celda; 1 significa una entrada, no un éxito lógico.

### Leer trillizos y contar a partir de una imagen.

```vb
# Leer trillizos y contar a partir de una imagen.
#
# Cuenta registros de geometría no terrestre en una celda.
#
# Integer: el número de tripletes graphic/Z/hue recibidos por GetStaticTiles. En el cliente
# actual, se tienen en cuenta Static, Multi y Item: varios registros de la misma altura se
# cuentan por separado. Un cuadrado vacío/otra carta da 0. Este no es el número de la capa de
# equipamiento, ni el número de pisos, ni el número de alturas únicas, ni Boolean.

SUB Main()
    # ReadStaticsXY devuelve un Array plano: graphic, Z, hue, luego los tres siguientes.
    # Al dividir la longitud por 3 se cuentan los registros de una instantánea. Un GetLayerCount
    # separado puede dar más adelante un número diferente si el mundo ha cambiado.

    # ReadStaticsXY devuelve un Array plano: graphic, Z, hue, luego los tres siguientes.
    VAR tiles = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = CInt(GetArrayLength(tiles) / 3)
    UO.Print('Records in this snapshot: ' + CStr(count))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ReadStaticsXY devuelve un Array plano: graphic, Z, hue, luego los tres siguientes.
- Al dividir la longitud por 3 se cuentan los registros de una instantánea. Un GetLayerCount separado puede dar más adelante un número diferente si el mundo ha cambiado.

### Verificar celda adyacente

```vb
# Verificar celda adyacente
#
# Cuenta registros de geometría no terrestre en una celda.
#
# Integer: el número de tripletes graphic/Z/hue recibidos por GetStaticTiles. En el cliente
# actual, se tienen en cuenta Static, Multi y Item: varios registros de la misma altura se
# cuentan por separado. Un cuadrado vacío/otra carta da 0. Este no es el número de la capa de
# equipamiento, ni el número de pisos, ni el número de alturas únicas, ni Boolean.

SUB Main()
    # La ausencia de registros no prueba el paso de tierra. La presencia de una grabación tampoco
    # prueba que se trate de una pared.

    # La ausencia de registros no prueba el paso de tierra. La presencia de una grabación tampoco prueba que se trate de una pared.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR count = UO.GetLayerCount(x, y, UO.WorldNum())
    IF count > 0 THEN
        UO.Print('Non-land geometry exists: ' + CStr(count))
    ELSE
        UO.Print('No loaded non-land records')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La ausencia de registros no prueba el paso de tierra. La presencia de una grabación tampoco prueba que se trate de una pared.

---

[ru](API-UO-GetLayerCount) · [en](API-UO-GetLayerCount-en) · [uk](API-UO-GetLayerCount-uk) · [de](API-UO-GetLayerCount-de) · [fr](API-UO-GetLayerCount-fr) · [it](API-UO-GetLayerCount-it) · [es](API-UO-GetLayerCount-es) · [zh-tw](API-UO-GetLayerCount-zh-tw) · [ja](API-UO-GetLayerCount-ja) · [ko](API-UO-GetLayerCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
