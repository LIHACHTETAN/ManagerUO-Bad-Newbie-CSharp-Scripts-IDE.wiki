# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo, color, contenedor, distancia y filtros adicionales. El resultado es la cadena hex serial del objeto seleccionado; una cadena vacía significa que no hay coincidencia. El equipo en sí no abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.

## Sintaxis exacta

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## Parámetros

- `type` — Un graphic de un elemento o body de un carácter: un número entero o una cadena numérica. 0x0EED - oro; 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. Un type 0x0190 no incluye 0x0191. Para obtener una lista de personajes de ambos géneros, use GetMobiles con body="0x0190|0x0191"; la máscara no se pasa a este único argumento FindType. Un valor negativo o 0xFFFF elimina el filtro de tipo.
- `color` — Hue/color: entero o cadena numérica. -1 o 0xFFFF significa cualquier color; 0 - específicamente hue 0. Característica de la forma de dos argumentos: las líneas "ground", "backpack", "my" en la segunda posición seleccionan el área de búsqueda en lugar del color. "my" permite omitir subcontenedores cargados.
- `container` — Área de búsqueda: "ground" - el mundo, "backpack" - el nivel superior de su mochila, "my" - una mochila con subcontenedores cargados en formato corto; También puede pasar serial del contenedor o el nombre del objeto guardado. Los contenedores no se abren automáticamente. Las formas extendidas 7–14 de los argumentos se iteran directamente sobre el contenido del contenedor dado y no tienen el indicador recursive.
- `range` — El cuarto argumento de la forma de cuatro argumentos: distancia en celdas. Un valor negativo utiliza la configuración general FindDistance; 0 solo deja coincidencias en la misma celda. Para un artículo en un contenedor, se tiene en cuenta la posición del contenedor en el mundo.
- `distance` — Distancia en celdas en la posición 4 en forma de cinco argumentos. -1 utiliza FindDistance; el número 0 y superior establece un límite explícito. Este es el radio de búsqueda, no la longitud de la ruta.
- `recursive` — SÓLO el quinto argumento en forma de cinco argumentos: 1/TRUE - también busca en subcontenedores cargados, 0/FALSE - sólo el nivel superior. Esto no es notoriety. Cambiar a la forma de seis argumentos cambia el significado de la posición 5.
- `notoriety` — Coloque 5 en las formas de argumento 6–14. Reputación del personaje: 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. Puede pasar un número, una cadena "3|6" o una matriz de valores. -1, 0xFFFF o "any" desactiva el filtro. Cuando el filtro está activo, se excluyen los artículos: no tienen notoriety.
- `nearest` — Posición 6: 1/TRUE: elija el carácter adecuado más cercano y, en la forma extendida, 7–14, el candidato más cercano de cualquier tipo permitido; si la distancia es igual, se utiliza serial. 0/FALSE conserva el orden de búsqueda. En la forma de seis argumentos, se utiliza el orden de búsqueda de elementos normal al proceder a buscar elementos.
- `maxZ` — Posición 7: máxima diferencia de altura absoluta de Z con carácter propio. 0 - la misma altura; -1 toma FindVertical. Para artículos dentro de un contenedor, se verifica la altura del contenedor. Este no es un número de piso.
- `mobileOnly` — Posición 8: 1/TRUE - deja solo personajes y mobs; 0/FALSE: también permite elementos. Si no hay argumento, FALSE.
- `itemOnly` — Posición 9: 1/TRUE - dejar solo artículos; 0/FALSE: también permite caracteres. Si falta, FALSE. mobileOnly=TRUE y itemOnly=TRUE simultáneos dan un resultado vacío.
- `includeIgnored` — Posición 10: 1/TRUE - permitir objetos de IgnoreList; 0/FALSE: exclúyalos. Predeterminado FALSE. El comando IgnoreList en sí no cambia.
- `includeSelf` — Posición 11: 1/TRUE: permite que tu propio personaje entre los candidatos a mobile; 0/FALSE - eliminar. Predeterminado FALSE. No afecta los artículos.
- `aliveOnly` — Posición 12: 1/TRUE - excluir caracteres muertos; 0/FALSE: permite ambos estados. Predeterminado FALSE. Este filtro no verifica el estado del artículo.
- `visibleOnly` — Posición 13: 1/TRUE: requiere una verificación positiva de IsVisible; 0/FALSE - no lo utilices. Predeterminado FALSE. El comando todavía solo funciona con objetos conocidos por el cliente.
- `nameMask` — Posición 14: parte de texto del nombre, sin distinguir entre mayúsculas y minúsculas. La cadena "orc|troll" permite cualquiera de las dos coincidencias; los delimitadores también pueden ser comas y punto y coma. Una cadena vacía, "any" o "-1" elimina el filtro. Esta es una búsqueda de subcadenas, no una expresión regular o una máscara con *. Si falta el argumento, el filtro está deshabilitado.

## Devuelve

String: por ejemplo "0x40001234". Si no se encuentra nada: "". Verifique el resultado comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la cantidad de pasos hasta ellos.

## Comportamiento

- Hay formularios con argumentos 1–14, pero esta no es una firma larga con parámetros omitidos arbitrariamente. Seleccione la línea de sintaxis exacta; Los argumentos se pasan posicionalmente.
- Los formularios 1–5 utilizan la búsqueda normal y actualizan FindItem/FindCount/lista de resultados. Para los formularios 6–14, utilice la cadena devuelta directamente: el filtrado de caracteres se realiza de forma independiente y no promete actualizar estos valores compartidos.
- Para formularios cortos, por defecto la búsqueda es en el mundo, cualquier color, distancia FindDistance, sin recursividad. La línea "my" es una forma corta especial para una mochila con subcontenedores.
- La forma de seis argumentos primero busca un carácter coincidente; En ausencia del filtro notoriety y de un carácter adecuado, es posible buscar objetos. Los formularios 7–14 combinan los candidatos permitidos y aplican filtros adicionales.
- El cambio de cinco a seis argumentos es particularmente importante: recursive se convierte en notoriety y nearest se convierte en el sexto argumento. El valor 1 en la posición 5 significa entonces innocent, no un recorrido recursivo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. FindType

Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo, color, contenedor, distancia y filtros adicionales. El resultado es la cadena hex serial del objeto seleccionado; una cadena vacía significa que no hay coincidencia. El equipo en sí no abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado. Hay formularios con argumentos 1–14, pero esta no es una firma larga con parámetros omitidos aleatoriamente. Seleccione la línea de sintaxis exacta; Los argumentos se pasan posicionalmente. Los formularios 1–5 utilizan la búsqueda normal y actualizan FindItem/FindCount/lista de resultados. Para los formularios 6–14, utilice la cadena devuelta directamente: el filtrado de caracteres se realiza de forma independiente y no promete actualizar estos valores compartidos. Para formularios cortos, por defecto la búsqueda es en el mundo, cualquier color, distancia FindDistance, sin recursividad. La línea "my" es una forma corta especial para una mochila con subcontenedores. La forma de seis argumentos primero busca un carácter coincidente; En ausencia del filtro notoriety y de un carácter adecuado, es posible buscar objetos. Los formularios 7–14 combinan los candidatos permitidos y aplican filtros adicionales. El cambio en el número de argumentos de cinco a seis es particularmente importante: recursive se reemplaza por notoriety y nearest se convierte en el sexto argumento. El valor 1 en la posición 5 significa innocent, no un recorrido recursivo.

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 2. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 3. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 4. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `FindType`.

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 5. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 6. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 7. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 8. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 9. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `FindType`.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 10. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `FindType`.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 11. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 12. FindType

El método `FindType` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `FindType`.

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindType`.

#### 13. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 14. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 15. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 16. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 17. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 18. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 19. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 20. FindType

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

Resultado del comando externo: String: por ejemplo, "0x40001234". Si no se encuentra nada: "". Verifique el resultado comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la cantidad de pasos hasta ellos.


## Ejemplos

### Encuentra oro en el nivel superior de la mochila y procesa la falta de resultado.

```vb
# Encuentra oro en el nivel superior de la mochila y procesa la falta de resultado.
#
# Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo,
# color, contenedor, distancia y filtros adicionales. El resultado es la cadena hex serial del
# objeto seleccionado; una cadena vacía significa que no hay coincidencia. El equipo en sí no
# abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.
#
# String: por ejemplo "0x40001234". Si no se encuentra nada: "". Verifique el resultado
# comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la
# cantidad de pasos hasta ellos.

SUB Main()
    # 1: type=0x0EED - buscando oro.
    # 2: color=-1 - cualquier hue.
    # 3: container="backpack" - sólo el contenido directo de tu mochila.
    # gold recibe la cadena serial. La verificación gold="" separa la ausencia de un objeto del
    # objeto encontrado. Info(gold) muestra información; el oro no se mueve.

    # 1: type=0x0EED - buscando oro.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1: type=0x0EED - buscando oro.
- 2: color=-1 - cualquier hue.
- 3: container="backpack" - sólo el contenido directo de tu mochila.
- gold recibe la cadena serial. La verificación gold="" separa la ausencia de un objeto del objeto encontrado. Info(gold) muestra información; el oro no se mueve.

### Busque recursivamente un artículo en mochilas cargadas

```vb
# Busque recursivamente un artículo en mochilas cargadas
#
# Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo,
# color, contenedor, distancia y filtros adicionales. El resultado es la cadena hex serial del
# objeto seleccionado; una cadena vacía significa que no hay coincidencia. El equipo en sí no
# abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.
#
# String: por ejemplo "0x40001234". Si no se encuentra nada: "". Verifique el resultado
# comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la
# cantidad de pasos hasta ellos.

SUB Main()
    # 1: wantedType contiene graphic 0x0EED.
    # 2: -1 elimina el filtro de color.
    # 3: "backpack" selecciona el contenedor raíz.
    # 4: -1 utiliza el FindDistance actual.
    # 5: recursive=1 habilita el recorrido del subcontenedor; esta es una forma de cinco argumentos.
    # El contenido de una bolsa cerrada que el servidor aún no ha enviado no se carga de esta forma.
    # AddObject guarda el serial encontrado con el nombre found_gold solo después de verificar el
    # resultado.

    # 1: wantedType contiene graphic 0x0EED.
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1: wantedType contiene graphic 0x0EED.
- 2: -1 elimina el filtro de color.
- 3: "backpack" selecciona el contenedor raíz.
- 4: -1 utiliza el FindDistance actual.
- 5: recursive=1 habilita el recorrido del subcontenedor; esta es una forma de cinco argumentos. El contenido de una bolsa cerrada que el servidor aún no ha enviado no se carga de esta forma.
- AddObject guarda el serial encontrado con el nombre found_gold solo después de verificar el resultado.

### Encuentra el personaje más cercano con una de dos reputaciones.

```vb
# Encuentra el personaje más cercano con una de dos reputaciones.
#
# Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo,
# color, contenedor, distancia y filtros adicionales. El resultado es la cadena hex serial del
# objeto seleccionado; una cadena vacía significa que no hay coincidencia. El equipo en sí no
# abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.
#
# String: por ejemplo "0x40001234". Si no se encuentra nada: "". Verifique el resultado
# comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la
# cantidad de pasos hasta ellos.

SUB Main()
    # 1: body=-1 permite cualquier body.
    # 2: color=-1 permite cualquier color.
    # 3: "ground" significa objetos del mundo cargados.
    # 4: radius=10 limita la distancia a diez celdas.
    # 5: reputation="3|6" - attackable o murderer. Este es notoriety, no recursive.
    # 6: nearest=1 te pide que elijas el más cercano. El filtro de reputación excluye elementos. El
    # ejemplo solo muestra información y no ataca al objetivo.

    # 1: body=-1 permite cualquier body.
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1: body=-1 permite cualquier body.
- 2: color=-1 permite cualquier color.
- 3: "ground" significa objetos del mundo cargados.
- 4: radius=10 limita la distancia a diez celdas.
- 5: reputation="3|6" - attackable o murderer. Este es notoriety, no recursive.
- 6: nearest=1 te pide que elijas el más cercano. El filtro de reputación excluye elementos. El ejemplo solo muestra información y no ataca al objetivo.

### Los catorce parámetros: una mafia viva y visible con un nombre adecuado

```vb
# Los catorce parámetros: una mafia viva y visible con un nombre adecuado
#
# Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo,
# color, contenedor, distancia y filtros adicionales. El resultado es la cadena hex serial del
# objeto seleccionado; una cadena vacía significa que no hay coincidencia. El equipo en sí no
# abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.
#
# String: por ejemplo "0x40001234". Si no se encuentra nada: "". Verifique el resultado
# comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la
# cantidad de pasos hasta ellos.

SUB Main()
    # 1 body=-1 y 2 hue=-1 no limitan el tipo ni el color.
    # 3 scope="ground" - búsqueda en el mundo; 4 radius=5: no más de cinco celdas.
    # 5 reputation=-1 permite cualquier notoriety; 6 nearest=1 elige el más cercano.
    # 7 maxZ=16 permite una diferencia de altura absoluta de hasta unidades 16.
    # 8 mobileOnly=1 excluye artículos; 9 itemOnly=0 no prohíbe mobs.
    # 10 includeIgnored=0 conserva el efecto de IgnoreList.
    # 11 includeSelf=0 excluye su personaje.
    # 12 aliveOnly=1 y 13 visibleOnly=1 dejan con vida a los candidatos visibles.
    # 14 names="orc|troll" requiere la subcadena orc o troll en un nombre que ya conoce el cliente.
    # Todos los filtros deben ejecutarse simultáneamente.

    # 1 body=-1 y 2 hue=-1 no limitan el tipo ni el color.
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1 body=-1 y 2 hue=-1 no limitan el tipo ni el color.
- 3 scope="ground" - búsqueda en el mundo; 4 radius=5: no más de cinco celdas.
- 5 reputation=-1 permite cualquier notoriety; 6 nearest=1 elige el más cercano.
- 7 maxZ=16 permite una diferencia de altura absoluta de hasta unidades 16.
- 8 mobileOnly=1 excluye artículos; 9 itemOnly=0 no prohíbe mobs.
- 10 includeIgnored=0 conserva el efecto de IgnoreList.
- 11 includeSelf=0 excluye su personaje.
- 12 aliveOnly=1 y 13 visibleOnly=1 dejan con vida a los candidatos visibles.
- 14 names="orc|troll" requiere la subcadena orc o troll en un nombre que ya conoce el cliente. Todos los filtros deben ejecutarse simultáneamente.

### Forma corta de búsqueda de mochila.

```vb
# Forma corta de búsqueda de mochila.
#
# Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo,
# color, contenedor, distancia y filtros adicionales. El resultado es la cadena hex serial del
# objeto seleccionado; una cadena vacía significa que no hay coincidencia. El equipo en sí no
# abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.
#
# String: por ejemplo "0x40001234". Si no se encuentra nada: "". Verifique el resultado
# comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la
# cantidad de pasos hasta ellos.

SUB Main()
    # 1 wantedType=0x0EED - oro.
    # 2 "my" es una cadena especial con forma de dos argumentos: selecciona una mochila, permite la
    # recursividad y cualquier color. Aquí el segundo argumento no es hue.
    # Para el nivel superior, pase "backpack" en lugar de "my"; para el mundo - "ground". El número
    # en la segunda posición, por el contrario, será un filtro de color.

    # 1 wantedType=0x0EED - oro.
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1 wantedType=0x0EED - oro.
- 2 "my" es una cadena especial con forma de dos argumentos: selecciona una mochila, permite la recursividad y cualquier color. Aquí el segundo argumento no es hue.
- Para el nivel superior, pase "backpack" en lugar de "my"; para el mundo - "ground". El número en la segunda posición, por el contrario, será un filtro de color.

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
