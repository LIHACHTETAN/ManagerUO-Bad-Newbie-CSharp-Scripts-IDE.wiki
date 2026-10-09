# UO.Drop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Realiza una transferencia completa del elemento especificado, por defecto al suelo debajo del personaje.

## Sintaxis exacta

```text
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
```

## Parámetros

- `object` — Serial de un elemento/carácter específico: número, hex/cadena decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, o nombre guardado AddObject. Este no es type. El objeto debe estar cargado; Verifique Exists antes de continuar.
- `ObjID` — Serial de un elemento/carácter específico: número, hex/cadena decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, o nombre guardado AddObject. Este no es type. El objeto debe estar cargado; Verifique Exists antes de continuar.
- `count` — El número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. En forma abreviada sin count es igual a 0.
- `Count` — El número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. En forma abreviada sin count es igual a 0.
- `destination` — Sólo en el formulario con tres argumentos: contenedor Serial o nombre de conjunto AddObject; backpack/self/my elige mochila, receiving/catchbag - SetCatchBag, y sin mochila. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos cuando se resuelven en el contenedor correcto. ground o 0 selecciona claramente el terreno; -1 es el selector de mochila anterior. Un nombre desconocido o no especificado provoca un error antes de capturar el elemento. Sin un argumento de destino, se utiliza la mochila.
- `X` — Sólo en forma de cinco argumentos: mundo X destino en la tierra.
- `Y` — Mundo Y para forma de cinco argumentos.
- `Z` — Altura mundial para la forma de cinco argumentos.

## Devuelve

Integer 1: el cliente aceptó la solicitud de transferencia completa; 0: falló. El formulario compatible con cinco argumentos tiene metadatos de Any, pero en realidad también devuelve Integer 1/0. Esto no es un restablecimiento del DragItem tomado anteriormente: use DropItem para ello.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Formularios registrados con argumentos 1, 2, 3 y 5. No existe ningún formulario con cuatro argumentos.
- Drop(item) transfiere toda la pila al suelo debajo de ella; Drop(item,count) especifica unidades; Drop(item,count,destination) permite contenedor.
- Drop(item,count,X,Y,Z) siempre significa tierra. Para un contenedor con coordenadas gump, utilice MoveItem.
- Se aplican restricciones de levantamiento, DropCheckCoord y controles del servidor. El equipo no espera una confirmación de entrega por separado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Realiza una transferencia completa del elemento especificado, por defecto al suelo debajo del personaje. Formularios registrados con argumentos 1, 2, 3 y 5. No existe ningún formulario con cuatro argumentos. Drop(item) transfiere toda la pila al suelo debajo de ella; Drop(item,count) especifica unidades; Drop(item,count,destination) permite contenedor. Drop(item,count,X,Y,Z) siempre significa tierra. Para un contenedor con coordenadas gump, utilice MoveItem. Se aplican restricciones de levantamiento, DropCheckCoord y controles del servidor. El equipo no espera una confirmación de entrega por separado.

```csharp
case "drop":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. ExecuteClientApiCompatibility

El método `ExecuteClientApiCompatibility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 3. MoveItemChecked

El método `MoveItemChecked` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `GetX`, `GetY`, `MoveItem`. El estado de `DropCheckCoord` es leído o cambiado.

```csharp
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)
        {
            if (id == 0)
                return false;
            if (targetContainer == 0 && state.DropCheckCoord != 0)
            {
                int playerX = bridge.GetX(bridge.Self);
                int playerY = bridge.GetY(bridge.Self);
                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)
                {
                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");
                    return false;
                }
            }

            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `MoveItemChecked`.

#### 4. GetX

El método `GetX` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 5. GetY

El método `GetY` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

#### 6. MoveItem

El método `MoveItem` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return MoveItem(id, amount, destination);
        }
        public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MoveItem`.

#### 7. MoveItem

El método `MoveItem` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `GrabDelay` es leído o cambiado.

```csharp
public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            });
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MoveItem`.

#### 8. MoveItem

El método `MoveItem` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `GrabDelay` es leído o cambiado.

```csharp
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)
        {
            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MoveItem`.

Resultado del comando externo: Integer 1: el cliente aceptó la solicitud de transferencia completa; 0: falló. El formulario compatible con cinco argumentos tiene metadatos de Any, pero en realidad también devuelve Integer 1/0. Esto no es un restablecimiento del DragItem tomado anteriormente: use DropItem para ello.


## Ejemplos

### Toda la pila está bajo tus pies.

```vb
# Toda la pila está bajo tus pies.
#
# Realiza una transferencia completa del elemento especificado, por defecto al suelo debajo del
# personaje.
#
# Integer 1: el cliente aceptó la solicitud de transferencia completa; 0: falló. El formulario
# compatible con cinco argumentos tiene metadatos de Any, pero en realidad también devuelve
# Integer 1/0. Esto no es un restablecimiento del DragItem tomado anteriormente: use DropItem
# para ello.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # object=loot a través de AddObject, count=0 de forma predeterminada.
    # Destino: el punto actual del personaje en el terreno.

    # object=loot a través de AddObject, count=0 de forma predeterminada.
    VAR ok = UO.Drop('loot')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- object=loot a través de AddObject, count=0 de forma predeterminada.
- Destino: el punto actual del personaje en el terreno.

### Cinco unidades en una mochila

```vb
# Cinco unidades en una mochila
#
# Realiza una transferencia completa del elemento especificado, por defecto al suelo debajo del
# personaje.
#
# Integer 1: el cliente aceptó la solicitud de transferencia completa; 0: falló. El formulario
# compatible con cinco argumentos tiene metadatos de Any, pero en realidad también devuelve
# Integer 1/0. Esto no es un restablecimiento del DragItem tomado anteriormente: use DropItem
# para ello.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # count=5 unidades de una pila; destination=backpack.
    # El tercer argumento aquí es un contenedor, no X.

    # count=5 unidades de una pila; destination=backpack.
    VAR ok = UO.Drop('loot', 5, 'backpack')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- count=5 unidades de una pila; destination=backpack.
- El tercer argumento aquí es un contenedor, no X.

### Un punto claro sobre el terreno

```vb
# Un punto claro sobre el terreno
#
# Realiza una transferencia completa del elemento especificado, por defecto al suelo debajo del
# personaje.
#
# Integer 1: el cliente aceptó la solicitud de transferencia completa; 0: falló. El formulario
# compatible con cinco argumentos tiene metadatos de Any, pero en realidad también devuelve
# Integer 1/0. Esto no es un restablecimiento del DragItem tomado anteriormente: use DropItem
# para ello.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # Reemplace ObjID con su serial; Count=0 pila completa; X/Y/Z=1445/1690/0.
    # Para este formulario, el tercer valor es X. No se necesita ningún Drag preliminar.

    # Reemplace ObjID con su serial; Count=0 pila completa; X/Y/Z=1445/1690/0.
    VAR ok = UO.Drop(0x40001234, 0, 1445, 1690, 0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Reemplace ObjID con su serial; Count=0 pila completa; X/Y/Z=1445/1690/0.
- Para este formulario, el tercer valor es X. No se necesita ningún Drag preliminar.

---

[ru](API-UO-Drop) · [en](API-UO-Drop-en) · [uk](API-UO-Drop-uk) · [de](API-UO-Drop-de) · [fr](API-UO-Drop-fr) · [it](API-UO-Drop-it) · [es](API-UO-Drop-es) · [zh-tw](API-UO-Drop-zh-tw) · [ja](API-UO-Drop-ja) · [ko](API-UO-Drop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
