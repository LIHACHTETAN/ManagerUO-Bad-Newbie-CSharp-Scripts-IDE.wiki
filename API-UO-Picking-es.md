# UO.Picking

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba si el cursor del cliente está ocupado por un elemento recogido.

## Sintaxis exacta

```text
UO.Picking() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 1 — ItemHold.Enabled instalado; 0 - no instalado. Este es el estado del cliente, no ID ni la confirmación de entrega del servidor. Se tiene en cuenta un objeto recogido por un ratón u otro script.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- La lectura no recoge ni deja caer un objeto.
- Para su propia transferencia, verifique también el resultado Drag/DragItem; El cursor ocupado de otra persona no significa que el elemento deseado se haya tomado con éxito.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Picking

Comprueba si el cursor del cliente está ocupado por un elemento recogido.

Formularios registrados:
```text
UO.Picking() -> Integer
```

La lectura no recoge ni deja caer un objeto.

Fragmento probado C#:
```csharp
public int Picking() => bridge.Picking();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Picking`.

#### 2. Picking

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para su propia transferencia, verifique también el resultado Drag/DragItem; El cursor ocupado de otra persona no significa que el elemento deseado se haya tomado con éxito.

Fragmento probado C#:
```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Picking`.

Integer 1 — ItemHold.Enabled instalado; 0 - no instalado. Este es el estado del cliente, no ID ni la confirmación de entrega del servidor. Se tiene en cuenta un objeto recogido por un ratón u otro script.


## Ejemplos

### Mostrar estado

```vb
# Mostrar estado
#
# Comprueba si el cursor del cliente está ocupado por un elemento recogido.
#
# Integer 1 — ItemHold.Enabled instalado; 0 - no instalado. Este es el estado del cliente, no ID y no
# confirmación de entrega del servidor. Se tiene en cuenta un objeto recogido por un ratón u otro script.

SUB Main()
    # No hay argumentos.
    # Salidas 1 o 0.

    UO.Print(STR(UO.Picking()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos.
- Salidas 1 o 0.

### Compruebe las manos ocupadas antes de agarrar

```vb
# Compruebe las manos ocupadas antes de agarrar
#
# Comprueba si el cursor del cliente está ocupado por un elemento recogido.
#
# Integer 1 — ItemHold.Enabled instalado; 0 - no instalado. Este es el estado del cliente, no ID y no
# confirmación de entrega del servidor. Se tiene en cuenta un objeto recogido por un ratón u otro script.

SUB Main()
    # Un argumento Drag significa toda la pila y timeout=0.
    # Picking comprueba el cursor compartido del cliente. No ejecute dos migraciones independientes al mismo tiempo.

    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un argumento Drag significa toda la pila y timeout=0.
- Picking comprueba el cursor compartido del cliente. No ejecute dos migraciones independientes al mismo tiempo.

### Espere a que el cursor esté libre con límite

```vb
# Espere a que el cursor esté libre con límite
#
# Comprueba si el cursor del cliente está ocupado por un elemento recogido.
#
# Integer 1 — ItemHold.Enabled instalado; 0 - no instalado. Este es el estado del cliente, no ID y no
# confirmación de entrega del servidor. Se tiene en cuenta un objeto recogido por un ratón u otro script.

SUB Main()
    # La comprobación se repite hasta veinte veces con pausas de 50 ms.
    # El comando no suelta el cursor ni cancela el movimiento de otra persona.

    VAR tries = 0
    WHILE UO.Picking() AND tries < 20
        WAIT(50)
        tries = tries + 1
    WEND
    IF UO.Picking() THEN
        UO.Print('Cursor is still occupied')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La comprobación se repite hasta veinte veces con pausas de 50 ms.
- El comando no suelta el cursor ni cancela el movimiento de otra persona.

---

[ru](API-UO-Picking) · [en](API-UO-Picking-en) · [uk](API-UO-Picking-uk) · [de](API-UO-Picking-de) · [fr](API-UO-Picking-fr) · [it](API-UO-Picking-it) · [es](API-UO-Picking-es) · [zh-tw](API-UO-Picking-zh-tw) · [ja](API-UO-Picking-ja) · [ko](API-UO-Picking-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
