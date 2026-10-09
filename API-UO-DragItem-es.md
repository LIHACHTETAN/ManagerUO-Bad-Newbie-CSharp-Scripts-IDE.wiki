# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Recoge un artículo específico y lo recuerda para DropItem este runtime.

## Sintaxis exacta

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## Parámetros

- `ObjID` — Serial de un elemento/carácter específico: número, hex/cadena decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, o nombre guardado AddObject. Este no es type. El objeto debe estar cargado; Verifique Exists antes de continuar.
- `Count` — El número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove.

## Devuelve

Integer 1 — el cliente aceptó el aumento; 0: elemento no encontrado o error en PickUp. Los metadatos de compatibilidad Any no significan un tipo de resultado arbitrario. Esto no es serial.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Ambos argumentos son necesarios. No hay una espera incorporada para la confirmación; la forma Drag(id,amount,timeout) agrega la expectativa de un Picking local.
- Después de una captura exitosa, completa la acción DropItem. Un elemento recogido manualmente con el mouse no configura la memoria DragItem del runtime dado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Recoge un elemento específico y lo recuerda para DropItem este runtime. En esta etapa se llama `DragItem`. Ambos argumentos son necesarios. No hay una espera incorporada para la confirmación; la forma Drag(id,amount,timeout) agrega la expectativa de un Picking local. Después de una captura exitosa, completa la acción DropItem. Un elemento recogido manualmente con el mouse no configura la memoria DragItem del runtime determinado.

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. DragItem

El método `DragItem` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `DragItem`.

Resultado del comando externo: Integer 1 - el cliente aceptó el ascenso; 0: elemento no encontrado o error en PickUp. Los metadatos de compatibilidad Any no significan un tipo de resultado arbitrario. Esto no es serial.


## Ejemplos

### Levanta toda la pila

```vb
# Levanta toda la pila
#
# Recoge un artículo específico y lo recuerda para DropItem este runtime.
#
# Integer 1 — el cliente aceptó el aumento; 0: elemento no encontrado o error en PickUp. Los
# metadatos de compatibilidad Any no significan un tipo de resultado arbitrario. Esto no es
# serial.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # ObjID=loot hasta AddObject, Count=0: toda la pila.
    # El segundo equipo deja caer el mismo objeto recogido.

    # ObjID=loot hasta AddObject, Count=0: toda la pila.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID=loot hasta AddObject, Count=0: toda la pila.
- El segundo equipo deja caer el mismo objeto recogido.

### Sube cinco unidades

```vb
# Sube cinco unidades
#
# Recoge un artículo específico y lo recuerda para DropItem este runtime.
#
# Integer 1 — el cliente aceptó el aumento; 0: elemento no encontrado o error en PickUp. Los
# metadatos de compatibilidad Any no significan un tipo de resultado arbitrario. Esto no es
# serial.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # Reemplace ObjID con su serial. Count=5 se refiere a unidades de la misma pila.
    # La ubicación 44/55 está dentro del gump de la mochila.

    # Reemplace ObjID con su serial. Count=5 se refiere a unidades de la misma pila.
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Reemplace ObjID con su serial. Count=5 se refiere a unidades de la misma pila.
- La ubicación 44/55 está dentro del gump de la mochila.

### Mostrar captura fallida

```vb
# Mostrar captura fallida
#
# Recoge un artículo específico y lo recuerda para DropItem este runtime.
#
# Integer 1 — el cliente aceptó el aumento; 0: elemento no encontrado o error en PickUp. Los
# metadatos de compatibilidad Any no significan un tipo de resultado arbitrario. Esto no es
# serial.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # picked — Integer 1/0.
    # No llame a DropItem después de una captura fallida: el cursor puede pertenecer a otra
    # actividad.

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- picked — Integer 1/0.
- No llame a DropItem después de una captura fallida: el cursor puede pertenecer a otra actividad.

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
