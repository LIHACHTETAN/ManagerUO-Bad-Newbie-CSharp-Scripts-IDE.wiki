# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Restablece un elemento previamente tomado exitosamente por Drag/DragItem en el mismo runtime.

## Sintaxis exacta

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## Parámetros

- `MoveIntoID` — destino Serial, backpack o establecer nombre AddObject. El número 0 significa tierra. Utilice backpack en lugar de self: este argumento de bajo nivel resuelve self en un carácter serial.
- `X` — Para un contenedor: un lugar dentro del gump (-1/65535 automáticamente); para la tierra - mundo X.
- `Y` — Para un contenedor: un lugar dentro del gump (-1/65535 automáticamente); para la tierra - mundo Y.
- `Z` — Altura de caída; en el contenedor suele ser 0, en el suelo el punto real es Z.

## Devuelve

Integer 1: se ha enviado el reinicio y el cursor está marcado como Dropped; 0: no hubo ningún DragItem exitoso, el cursor cambió/no está disponible o la asignación no es válida. Los metadatos de compatibilidad de Any no cambian este resultado. Esto no es una cantidad o serial.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Los cuatro argumentos son necesarios. Esta opción no retoma el artículo; Drop y MoveItem realizan una transferencia completa sobre serial.
- Se comprueba que es el objeto memorizado por este runtime el que se está reteniendo. Un artículo tomado por otra persona o tomado con la mano no debe caer accidentalmente.
- Después del envío, la memoria de captura se borra. La configuración de GrabDelay agrega una pausa al flujo del script. Es posible que el servidor falle después del regreso.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Restablece un elemento previamente tomado exitosamente por Drag/DragItem en el mismo runtime. En esta etapa se llama `DropDraggedItem`. Los cuatro argumentos son necesarios. Esta opción no retoma el artículo; Drop y MoveItem realizan una transferencia completa sobre serial. Se comprueba que es el objeto memorizado por este runtime el que se está reteniendo. Un artículo tomado por otra persona o tomado con la mano no debe caer accidentalmente. Después del envío, la memoria de captura se borra. El GrabDelay instalado agrega una pausa en el flujo del script. Es posible que el servidor falle después del regreso.

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

El método `DropDraggedItem` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`. El estado de `GrabDelay` es leído o cambiado.

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `DropDraggedItem`.

Resultado del comando externo: Integer 1 - se envía el reinicio y el cursor está marcado como Dropped; 0: no hubo ningún DragItem exitoso, el cursor cambió/no está disponible o la asignación no es válida. Los metadatos de compatibilidad de Any no cambian este resultado. Esto no es una cantidad o serial.


## Ejemplos

### Lugar automático en la mochila.

```vb
# Lugar automático en la mochila.
#
# Restablece un elemento previamente tomado exitosamente por Drag/DragItem en el mismo runtime.
#
# Integer 1: se ha enviado el reinicio y el cursor está marcado como Dropped; 0: no hubo ningún
# DragItem exitoso, el cursor cambió/no está disponible o la asignación no es válida. Los
# metadatos de compatibilidad de Any no cambian este resultado. Esto no es una cantidad o
# serial.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # La captura exitosa se verifica antes del lanzamiento.

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- La captura exitosa se verifica antes del lanzamiento.

### Espacio dentro del cofre

```vb
# Espacio dentro del cofre
#
# Restablece un elemento previamente tomado exitosamente por Drag/DragItem en el mismo runtime.
#
# Integer 1: se ha enviado el reinicio y el cursor está marcado como Dropped; 0: no hubo ningún
# DragItem exitoso, el cursor cambió/no está disponible o la asignación no es válida. Los
# metadatos de compatibilidad de Any no cambian este resultado. Esto no es una cantidad o
# serial.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # chest se especifica a través de AddObject. X=60/Y=70 - coordenadas en su gump.
    # amount=10 se refiere a Drag, DropItem no tiene su propia cantidad.

    # chest se especifica a través de AddObject. X=60/Y=70 - coordenadas en su gump.
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- chest se especifica a través de AddObject. X=60/Y=70 - coordenadas en su gump.
- amount=10 se refiere a Drag, DropItem no tiene su propia cantidad.

### Colóquelo en el suelo debajo del personaje.

```vb
# Colóquelo en el suelo debajo del personaje.
#
# Restablece un elemento previamente tomado exitosamente por Drag/DragItem en el mismo runtime.
#
# Integer 1: se ha enviado el reinicio y el cursor está marcado como Dropped; 0: no hubo ningún
# DragItem exitoso, el cursor cambió/no está disponible o la asignación no es válida. Los
# metadatos de compatibilidad de Any no cambian este resultado. Esto no es una cantidad o
# serial.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # MoveIntoID=0 elige claramente el terreno.
    # X/Y/Z es un punto mundial, no coordenadas de contenedor.

    # MoveIntoID=0 elige claramente el terreno.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- MoveIntoID=0 elige claramente el terreno.
- X/Y/Z es un punto mundial, no coordenadas de contenedor.

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
