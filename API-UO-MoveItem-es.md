# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Transfiere un elemento/pila específico a lo largo de serial: captura y suelta en un contenedor o en el suelo.

## Sintaxis exacta

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## Parámetros

- `id` — Serial de un elemento/carácter específico: número, hex/cadena decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, o nombre guardado AddObject. Este no es type. El objeto debe estar cargado; Verifique Exists antes de continuar.
- `item` — Serial de un elemento/carácter específico: número, hex/cadena decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, o nombre guardado AddObject. Este no es type. El objeto debe estar cargado; Verifique Exists antes de continuar.
- `amount` — El número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. Predeterminado 0.
- `targetContainer` — Contenedor Serial o nombre de conjunto AddObject; backpack/self/my elige mochila, receiving/catchbag - SetCatchBag, y sin mochila. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos cuando se resuelven en el contenedor correcto. ground o 0 selecciona claramente el terreno; -1 es el selector de mochila anterior. Un nombre desconocido o no especificado provoca un error antes de capturar el elemento. Sin un argumento de destino, se utiliza la mochila.
- `container` — Contenedor Serial o nombre de conjunto AddObject; backpack/self/my elige mochila, receiving/catchbag - SetCatchBag, y sin mochila. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos cuando se resuelven en el contenedor correcto. ground o 0 selecciona claramente el terreno; -1 es el selector de mochila anterior. Un nombre desconocido o no especificado provoca un error antes de capturar el elemento. Sin un argumento de destino, se utiliza la mochila.
- `x` — Con un contenedor - X en gump, por defecto 65535 (automáticamente). En el terreno: mundo X, personaje predeterminado X.
- `y` — Y en un gump o mundo Y; valor predeterminado 65535 para contenedor o carácter Y para terreno.
- `z` — Altura, por defecto 0 en un contenedor o Z de un personaje en el suelo.
- `timeout` — Séptimo argumento: espera máxima en ms, valor predeterminado 1000; un valor negativo es igual a 0. Usado solo con el octavo waitConfirmation=true.
- `waitConfirmation` — El octavo argumento: true/1 incluye la expectativa de un cambio observado en el mundo; false/0 (predeterminado) devuelve el resultado del envío de una solicitud.

## Devuelve

Integer 1: el cliente aceptó la solicitud de captura y reinicio; 0: no se pudo completar la solicitud. Cuando waitConfirmation=true la unidad requiere adicionalmente un cambio observable en el contenedor/coordenadas o una disminución en la pila original. Este no es el serial de la nueva pila ni el número de items transferidos. El servidor puede negarse a funcionar.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se admiten todas las longitudes de argumentos, desde 1 hasta 8. Cuando se especifica x, puede omitir y/z: para ellos se aplican los valores predeterminados descritos.
- El nombre del destino conocido se resuelve antes de la captura. Para uso de suelo ground/0 explícitamente; un error tipográfico en el nombre no debería tirar el artículo al suelo.
- El artículo puede estar en un cofre, bolso o mochila: ground fija el destino en el suelo independientemente del contenedor original. El primer argumento especifica serial del artículo en sí, no el cofre o type. El equipo realiza el tackle por sí mismo; No es necesario agarrar primero el elemento con el mouse.
- Cuando DropCheckCoord está habilitado, se rechaza el vertido al suelo más allá de dos celdas. El servidor comprueba además la disponibilidad de espacio. X/Y: celdas del mapa, no píxeles de goma; Z — altura de la superficie seleccionada, incluido el negativo. Para un contenedor, X/Y todavía significa un lugar dentro de su goma.
- La espera de confirmación utiliza el estado del mundo del cliente: para una pila parcial - una disminución en la cantidad, para una totalidad - un contenedor, para el suelo otro X/Y/Z. Dentro del contenedor, esta expectativa no confirma la ubicación exacta del gump; La desaparición/fusión de pilas puede complicar la verificación.
- Esto no es una confirmación de transaction ID individual. Si el artículo ya estaba en el mismo contenedor, hacer coincidir el contenedor no prueba un nuevo movimiento dentro del gump.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. MoveItem

Transfiere un elemento/pila específico a lo largo de serial: captura y suelta en un contenedor o en el suelo.

Formularios registrados:
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

Se admiten todas las longitudes de argumentos, desde 1 hasta 8. Cuando se especifica x, puede omitir y/z: para ellos se aplican los valores predeterminados descritos.

Fragmento probado C#:
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `MoveItem`.

#### 2. MoveItem

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El nombre del destino conocido se resuelve antes de la captura. Para uso de suelo ground/0 explícitamente; un error tipográfico en el nombre no debería tirar el artículo al suelo.

Fragmento probado C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `MoveItem`.

#### 3. MoveItem

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El artículo puede estar en un cofre, bolso o mochila: ground fija el destino en el suelo independientemente del contenedor original. El primer argumento especifica serial del artículo en sí, no el cofre o type. El equipo realiza el tackle por sí mismo; No es necesario agarrar primero el elemento con el mouse.

Fragmento probado C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `MoveItem`.

#### 4. MoveItem

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Cuando se activa DropCheckCoord, se rechaza el vertido al suelo más allá de dos celdas. El servidor comprueba además la disponibilidad de espacio. X/Y: celdas del mapa, no píxeles de goma; Z — altura de la superficie seleccionada, incluido el negativo. Para un contenedor, X/Y todavía significa un lugar dentro de su goma.

Fragmento probado C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `MoveItem`.

#### 5. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La espera de confirmación utiliza el estado del mundo del cliente: para una pila parcial - una disminución en la cantidad, para una totalidad - un contenedor, para el suelo otro X/Y/Z. Dentro del contenedor, esta expectativa no confirma la ubicación exacta del gump; La desaparición/fusión de pilas puede complicar la verificación.

Fragmento probado C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 6. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Esto no es una confirmación de transaction ID individual. Si el artículo ya estaba en el mismo contenedor, hacer coincidir el contenedor no prueba un nuevo movimiento dentro del gump.

Fragmento probado C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 7. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Esto no es una confirmación de transaction ID individual. Si el artículo ya estaba en el mismo contenedor, hacer coincidir el contenedor no prueba un nuevo movimiento dentro del gump.

Fragmento probado C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 8. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Esto no es una confirmación de transaction ID individual. Si el artículo ya estaba en el mismo contenedor, hacer coincidir el contenedor no prueba un nuevo movimiento dentro del gump.

Fragmento probado C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 9. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Esto no es una confirmación de transaction ID individual. Si el artículo ya estaba en el mismo contenedor, hacer coincidir el contenedor no prueba un nuevo movimiento dentro del gump.

Fragmento probado C#:
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

Integer 1: el cliente aceptó la solicitud de captura y reinicio; 0: no se pudo completar la solicitud. Cuando waitConfirmation=true la unidad requiere adicionalmente un cambio observable en el contenedor/coordenadas o una disminución en la pila original. Este no es el serial de la nueva pila ni el número de items transferidos. El servidor puede negarse a funcionar.


## Ejemplos

### Todo el artículo en la mochila.

```vb
# Todo el artículo en la mochila.
#
# Transfiere un elemento/pila específico a lo largo de serial: captura y suelta en un contenedor o en el suelo.
#
# Integer 1: el cliente aceptó la solicitud de captura y reinicio; 0: no se pudo completar la solicitud. cuando
# La unidad waitConfirmation=true requiere adicionalmente un cambio observable
# contenedor/coordenadas o reduciendo la pila original. Este no es serial de la nueva pila ni un número
# transferido items. El servidor puede negarse a funcionar.

SUB Main()
    # loot - nombre AddObject; amount está ausente y es igual a 0, propósito: mochila.
    # Se transfiere un elemento/pila, no todos los elementos de un tipo determinado.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- loot - nombre AddObject; amount está ausente y es igual a 0, propósito: mochila.
- Se transfiere un elemento/pila, no todos los elementos de un tipo determinado.

### Parte de la pila a una ubicación específica del cofre.

```vb
# Parte de la pila a una ubicación específica del cofre.
#
# Transfiere un elemento/pila específico a lo largo de serial: captura y suelta en un contenedor o en el suelo.
#
# Integer 1: el cliente aceptó la solicitud de captura y reinicio; 0: no se pudo completar la solicitud. cuando
# La unidad waitConfirmation=true requiere adicionalmente un cambio observable
# contenedor/coordenadas o reduciendo la pila original. Este no es serial de la nueva pila ni un número
# transferido items. El servidor puede negarse a funcionar.

SUB Main()
    # amount=10 unidades de una pila, chest - nombre del contenedor, x/y=60/70 dentro de un gump, z=0.
    # La cantidad no tiene el valor de “diez pilas” adoptado por MassMove.

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- amount=10 unidades de una pila, chest - nombre del contenedor, x/y=60/70 dentro de un gump, z=0.
- La cantidad no tiene el valor de “diez pilas” adoptado por MassMove.

### El suelo bajo el personaje.

```vb
# El suelo bajo el personaje.
#
# Transfiere un elemento/pila específico a lo largo de serial: captura y suelta en un contenedor o en el suelo.
#
# Integer 1: el cliente aceptó la solicitud de captura y reinicio; 0: no se pudo completar la solicitud. cuando
# La unidad waitConfirmation=true requiere adicionalmente un cambio observable
# contenedor/coordenadas o reduciendo la pila original. Este no es serial de la nueva pila ni un número
# transferido items. El servidor puede negarse a funcionar.

SUB Main()
    # ground elige claramente la tierra; Los X/Y/Z que faltan se toman del personaje.
    # Para otro punto, pase sus coordenadas mundiales, teniendo en cuenta el rango y DropCheckCoord.

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ground elige claramente la tierra; Los X/Y/Z que faltan se toman del personaje.
- Para otro punto, pase sus coordenadas mundiales, teniendo en cuenta el rango y DropCheckCoord.

### Del cofre al suelo junto al personaje.

```vb
# Del cofre al suelo junto al personaje.
#
# Transfiere un elemento/pila específico a lo largo de serial: captura y suelta en un contenedor o en el suelo.
#
# Integer 1: el cliente aceptó la solicitud de captura y reinicio; 0: no se pudo completar la solicitud. cuando
# La unidad waitConfirmation=true requiere adicionalmente un cambio observable
# contenedor/coordenadas o reduciendo la pila original. Este no es serial de la nueva pila ni un número
# transferido items. El servidor puede negarse a funcionar.

SUB Main()
    # ground_item: serial guardado del artículo seleccionado en un cofre abierto. Cofre original
    # no se pasa como un parámetro separado. amount=0 toma toda la pila; por ejemplo, 10 tardará hasta diez
    # unidades de esta pila.
    # ground elige claramente el terreno. x/y: coordenadas absolutas de celda por celda a lo largo de X desde
    # personaje; z se toma del carácter y es adecuado si la superficie adyacente está a la misma altura. encendido
    # escaleras, mesa u otro piso, configure el Z real de la superficie deseada.
    # sent=1 significa enviar una solicitud por parte del cliente; sin el octavo parámetro, la confirmación del servidor no es posible
    # esperado. El valor 0 significa que la solicitud falló. Esta es una verificación de 1/0, por lo que
    # válido sent = TRUE y sent = FALSE.
    # Para restablecer directamente bajo tus pies, UO.MoveItem('ground_item', 0, 'ground') es suficiente: todos
    # Se tomarán tres coordenadas del personaje. Para colocar dentro de un cofre, en lugar de ground, especifique
    # serial/nombre del cofre y coordenadas de gump.

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ground_item: serial guardado del artículo seleccionado en un cofre abierto. El cofre original no se pasa como un parámetro separado. amount=0 toma toda la pila; por ejemplo, 10 ocupará hasta diez unidades de esta pila.
- ground elige claramente el terreno. x/y: la celda absoluta coordina una celda a lo largo de X del carácter; z se toma del carácter y es adecuado si la superficie adyacente está a la misma altura. En una escalera, mesa u otro piso, coloque el Z real de la superficie deseada.
- sent=1 significa enviar una solicitud por parte del cliente; sin el octavo parámetro, no se espera la confirmación del servidor. El valor 0 significa que la solicitud falló. Esta es una verificación de 1/0, por lo que sent = TRUE y sent = FALSE son válidos.
- Para caer directamente a tus pies, basta con UO.MoveItem('ground_item', 0, 'ground'): las tres coordenadas se tomarán del personaje. Para colocarlo dentro de un cofre, en lugar de ground, especifique serial/el nombre del cofre y las coordenadas de su gump.

### Solicitar confirmación observable

```vb
# Solicitar confirmación observable
#
# Transfiere un elemento/pila específico a lo largo de serial: captura y suelta en un contenedor o en el suelo.
#
# Integer 1: el cliente aceptó la solicitud de captura y reinicio; 0: no se pudo completar la solicitud. cuando
# La unidad waitConfirmation=true requiere adicionalmente un cambio observable
# contenedor/coordenadas o reduciendo la pila original. Este no es serial de la nueva pila ni un número
# transferido items. El servidor puede negarse a funcionar.

SUB Main()
    # timeout=1500 ms se utiliza porque waitConfirmation=TRUE. x/y=-1 - lugar automático.
    # 0 podría significar que se agotó el tiempo de espera de una solicitud que ya se envió. No repita la transferencia a ciegas; primero
    # comprobar el estado actual del artículo.

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- timeout=1500 ms se utiliza porque waitConfirmation=TRUE. x/y=-1 - lugar automático.
- 0 podría significar que se agotó el tiempo de espera de una solicitud que ya se envió. No repita la transferencia a ciegas; Primero verifique el estado actual del artículo.

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
