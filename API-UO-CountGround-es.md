# UO.CountGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Realiza una búsqueda y resume las unidades de los elementos encontrados.

## Sintaxis exacta

```text
UO.CountGround(type:Any) -> Integer
UO.CountGround(type:Any, color:Any) -> Integer
```

## Parámetros

- `type` — Graphic/type de un artículo (por ejemplo 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `ObjType` — Graphic/type de un artículo (por ejemplo 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `color` — artículo Hue; -1 o 0xFFFF: cualquier color. En Count(type) y CountGround(type) el valor predeterminado es -1.
- `Color` — artículo Hue; -1 o 0xFFFF: cualquier color. En Count(type) y CountGround(type) el valor predeterminado es -1.

## Devuelve

Integer: la suma de max(1, Amount) de elementos encontrados; cada Mobile suma 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

## Comportamiento

- Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluido el Mobile coincidente, pero excluyendo el self.
- Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial): solo contenido directo. Se aplican restricciones FindDistance/FindVertical a los terrenos; Ignore se aplica a objetos encontrados.
- El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para un inventario completo.
- En esto, Basic CountEx reemplaza el resultado de búsqueda general de la misma manera que Count. Esto es diferente de la ayuda de Stealth CountEx donde se restauran los campos de búsqueda. Guarde UO.GetFoundItems() antes de contar si aún se necesita la matriz ID anterior.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. CountGround

Realiza una búsqueda y resume las unidades de los elementos encontrados. Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluido el Mobile coincidente, pero excluyendo el self. Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial): solo contenido directo. Se aplican restricciones FindDistance/FindVertical a los terrenos; Ignore se aplica a los objetos encontrados. El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para un inventario completo. En esto, Basic CountEx reemplaza el resultado de búsqueda general de la misma manera que Count. Esto es diferente de la ayuda de Stealth CountEx donde se restauran los campos de búsqueda. Guarde UO.GetFoundItems() antes de contar si aún se necesita la matriz ID anterior.

```csharp
public int CountGround(InjectionValue type)
            => CountGround(type, new InjectionValue(-1));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CountGround`.

#### 2. CountGround

El método `CountGround` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Count`.

```csharp
public int CountGround(InjectionValue type, InjectionValue color)
            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CountGround`.

#### 3. Count

El método `Count` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `FindDistance` es leído o cambiado.

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Count`.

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
    # type=0x0EED, color=-1. El área es el terreno al lado del personaje.
    # Una pila de 1000 dará units=1000, no 1.

    # type=0x0EED, color=-1. El área es el terreno al lado del personaje.
    VAR units = UO.CountGround(0x0EED, -1)
    UO.Print('Units: ' + STR(units))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- type=0x0EED, color=-1. El área es el terreno al lado del personaje.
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
    VAR units = UO.CountGround(0x0EED, -1)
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
    VAR units = UO.CountGround(0x0EED, -1)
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

[ru](API-UO-CountGround) · [en](API-UO-CountGround-en) · [uk](API-UO-CountGround-uk) · [de](API-UO-CountGround-de) · [fr](API-UO-CountGround-fr) · [it](API-UO-CountGround-it) · [es](API-UO-CountGround-es) · [zh-tw](API-UO-CountGround-zh-tw) · [ja](API-UO-CountGround-ja) · [ko](API-UO-CountGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
