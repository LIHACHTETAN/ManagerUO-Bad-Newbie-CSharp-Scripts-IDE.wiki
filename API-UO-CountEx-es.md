# UO.CountEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Realiza una búsqueda y resume las unidades de los elementos encontrados.

## Sintaxis exacta

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
```

## Parámetros

- `type` — Graphic/type de un artículo (por ejemplo 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `ObjType` — Graphic/type de un artículo (por ejemplo 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `color` — artículo Hue; -1 o 0xFFFF: cualquier color. En Count(type) y CountGround(type) el valor predeterminado es -1.
- `Color` — artículo Hue; -1 o 0xFFFF: cualquier color. En Count(type) y CountGround(type) el valor predeterminado es -1.
- `container` — En Count(type,color,container): my o -1 numérico: todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial: el contenido del contenedor especificado es recursivo; UO.Ground(), 0/"0" explícito, ground o 1 - artículos y Mobile en el suelo. En CountEx, los números -1 y 0xFFFFFFFF también significan el terreno, y el serial específico solo significa el contenido directo. CountEx acepta backpack y denomina AddObject; El nombre desconocido provoca un error en el script. Verifique el serial recibido antes de llamar: un nulo explícito selecciona el terreno, no el contenedor que falta.
- `Container` — En Count(type,color,container): my o -1 numérico: todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial: el contenido del contenedor especificado es recursivo; UO.Ground(), 0/"0" explícito, ground o 1 - artículos y Mobile en el suelo. En CountEx, los números -1 y 0xFFFFFFFF también significan el terreno, y el serial específico solo significa el contenido directo. CountEx acepta backpack y denomina AddObject; El nombre desconocido provoca un error en el script. Verifique el serial recibido antes de llamar: un nulo explícito selecciona el terreno, no el contenedor que falta.

## Devuelve

Integer: la suma de max(1, Amount) de elementos encontrados; cada Mobile suma 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

## Comportamiento

- Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluido el Mobile coincidente, pero excluyendo el self.
- Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial): solo contenido directo. Se aplican restricciones FindDistance/FindVertical a los terrenos; Ignore se aplica a objetos encontrados.
- El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para un inventario completo.
- En esto, Basic CountEx reemplaza el resultado de búsqueda general de la misma manera que Count. Esto es diferente de la ayuda de Stealth CountEx donde se restauran los campos de búsqueda. Guarde UO.GetFoundItems() antes de contar si aún se necesita la matriz ID anterior.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Realiza una búsqueda y resume las unidades de los elementos encontrados. En esta etapa, se llama a `FindType`, `FindFullQuantity`. Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluido el Mobile coincidente, pero excluyendo el self. Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial): solo contenido directo. Los límites FindDistance/FindVertical se aplican al terreno; Ignore se aplica a los objetos encontrados. El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para un inventario completo. En este Basic, CountEx reemplaza el resultado de búsqueda general de la misma manera que Count. Esto es diferente de la ayuda de Stealth CountEx donde se restauran los campos de búsqueda. Guarde UO.GetFoundItems() antes de contar si aún se necesita la matriz ID anterior.

```csharp
case "countex":
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ResolveType

El método `ResolveType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ResolveType`.

#### 3. ResolveType

El método `ResolveType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `Types` es leído o cambiado.

```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ResolveType`.

#### 4. ResolveType

El método `ResolveType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `IsTargeting`, `GetWaitTargetQueue`, `CancelTarget`.

```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ResolveType`.

#### 5. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `IgnoreTypeLists`, `SelectedIgnoreList` es leído o modificado.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `FindType`.

#### 6. FindFullQuantity

El método `FindFullQuantity` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `FindFullQuantity`.

#### 7. IsTargeting

El método `IsTargeting` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsTargeting`.

#### 8. GetWaitTargetQueue

El método `GetWaitTargetQueue` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetPendingTargetSerials`.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetWaitTargetQueue`.

#### 9. CancelTarget

El método `CancelTarget` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CancelTarget`.

Resultado del comando externo: Integer: la suma de max(1, Amount) de los elementos encontrados; cada Mobile suma 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.


## Ejemplos

### Contar unidades de oro.

```vb
# Contar unidades de oro.
#
# Realiza una búsqueda y resume las unidades de los elementos encontrados.
#
# Integer: la suma de max(1, Amount) de elementos encontrados; cada Mobile suma 1. 0 no hay
# coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount,
# FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

SUB Main()
    # type=0x0EED, color=-1. Área - mochila; tenga en cuenta la diferencia en recursividad
    # Count/CountEx.
    # Una pila de 1000 dará units=1000, no 1.

    # type=0x0EED, color=-1. Área - mochila; tenga en cuenta la diferencia en recursividad Count/CountEx.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- type=0x0EED, color=-1. Área - mochila; tenga en cuenta la diferencia en recursividad Count/CountEx.
- Una pila de 1000 dará units=1000, no 1.

### Mostrar unidades y número de objetos por separado.

```vb
# Mostrar unidades y número de objetos por separado.
#
# Realiza una búsqueda y resume las unidades de los elementos encontrados.
#
# Integer: la suma de max(1, Amount) de elementos encontrados; cada Mobile suma 1. 0 no hay
# coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount,
# FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

SUB Main()
    # FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
    # Dos pilas de 50 producen 2 items y 100 units.

    # FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
- Dos pilas de 50 producen 2 items y 100 units.

### Continuar solo si hay cantidad suficiente.

```vb
# Continuar solo si hay cantidad suficiente.
#
# Realiza una búsqueda y resume las unidades de los elementos encontrados.
#
# Integer: la suma de max(1, Amount) de elementos encontrados; cada Mobile suma 1. 0 no hay
# coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount,
# FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

SUB Main()
    # 100 es el umbral de unidades en este ejemplo.
    # Esta es una verificación instantánea, no una reserva de artículos. Las cantidades pueden
    # cambiar entre revisión y transferencia.

    # 100 es el umbral de unidades en este ejemplo.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 100 es el umbral de unidades en este ejemplo.
- Esta es una verificación instantánea, no una reserva de artículos. Las cantidades pueden cambiar entre revisión y transferencia.

---

[ru](API-UO-CountEx) · [en](API-UO-CountEx-en) · [uk](API-UO-CountEx-uk) · [de](API-UO-CountEx-de) · [fr](API-UO-CountEx-fr) · [it](API-UO-CountEx-it) · [es](API-UO-CountEx-es) · [zh-tw](API-UO-CountEx-zh-tw) · [ja](API-UO-CountEx-ja) · [ko](API-UO-CountEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
