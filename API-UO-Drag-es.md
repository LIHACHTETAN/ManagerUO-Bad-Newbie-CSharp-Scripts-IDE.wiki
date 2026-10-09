# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra el mouse en la ventana Windows.

## Sintaxis exacta

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## Parámetros

- `id` — Serial de un elemento/carácter específico: número, hex/cadena decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, o nombre guardado AddObject. Este no es type. El objeto debe estar cargado; Verifique Exists antes de continuar.
- `amount` — El número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. Si está ausente, igual a 0.
- `timeout` — Tercer argumento opcional: espere hasta que se observe Picking hasta el número especificado de milisegundos; predeterminado 0. Un valor negativo es igual a 0.
- `fromX` — Sólo la forma de cuatro Integer: el X inicial del mouse en los píxeles de la ventana del cliente.
- `fromY` — Ratón inicial Y en los píxeles de la ventana del cliente.
- `toX` — El X final del ratón en píxeles.
- `toY` — El Y final del ratón en píxeles.

## Devuelve

Con argumentos 1..3 Integer: 1 - la solicitud de elevación fue aceptada por el cliente (con timeout>0 también se observó un cursor ocupado); 0: elevación rechazada o tiempo de espera vencido. Con cuatro argumentos Unit: sin valor de retorno. Este no es un artículo ID.

## Comportamiento

- Para la transferencia de juegos, la forma preferida es id[,amount[,timeout]] y el siguiente DropItem o un único MoveItem.
- El formulario fromX/fromY/toX/toY utiliza los eventos del mouse Windows: mover, presionar, mover, soltar. No tiene confirmación del servidor y depende del contenido/enfoque real de la ventana.
- Un cursor ocupado no equivale a una transferencia exitosa al destino. La captura y la liberación son acciones separadas.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Drag

Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra el mouse en la ventana Windows. Para la transferencia de juegos, la forma preferida es id[,amount[,timeout]] y el siguiente DropItem o un único MoveItem. El formulario fromX/fromY/toX/toY utiliza los eventos del mouse Windows: mover, presionar, mover, soltar. No tiene confirmación del servidor y depende del contenido/enfoque real de la ventana. Un cursor ocupado no equivale a una transferencia exitosa al destino. La captura y la liberación son acciones separadas.

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Drag`.

#### 2. Drag

El método `Drag` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Drag`.

#### 3. Drag

El método `Drag` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `DragItem`, `Picking`, `Wait`.

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Drag`.

#### 4. Drag

El método `Drag` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Drag`.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Drag`.

#### 5. DragItem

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

#### 6. Picking

El método `Picking` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Picking`.

#### 7. Wait

El método `Wait` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Wait`.

#### 8. Drag

El método `Drag` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Drag`.

Resultado del comando externo: Con argumentos 1..3 Integer: 1 - la solicitud de elevación fue aceptada por el cliente (con timeout>0 también se observó un cursor ocupado); 0: elevación rechazada o tiempo de espera vencido. Con cuatro argumentos Unit: sin valor de retorno. Este no es un artículo ID.


## Ejemplos

### Recoge toda la pila y ponla en tu mochila.

```vb
# Recoge toda la pila y ponla en tu mochila.
#
# Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra
# el mouse en la ventana Windows.
#
# Con argumentos 1..3 Integer: 1 - la solicitud de elevación fue aceptada por el cliente (con
# timeout>0 también se observó un cursor ocupado); 0: elevación rechazada o tiempo de espera
# vencido. Con cuatro argumentos Unit: sin valor de retorno. Este no es un artículo ID.

SUB Main()
    # loot - serial vía AddObject. amount=0 significa la pila completa; -1/-1 establece un lugar
    # automático en el gump.
    # DropItem completa la captura del mismo runtime. Uno significa que se envió la solicitud, no la
    # confirmación del servidor.

    # loot - serial vía AddObject. amount=0 significa la pila completa; -1/-1 establece un lugar automático en el gump.
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- loot - serial vía AddObject. amount=0 significa la pila completa; -1/-1 establece un lugar automático en el gump.
- DropItem completa la captura del mismo runtime. Uno significa que se envió la solicitud, no la confirmación del servidor.

### Forma parte del stack con espera limitada

```vb
# Forma parte del stack con espera limitada
#
# Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra
# el mouse en la ventana Windows.
#
# Con argumentos 1..3 Integer: 1 - la solicitud de elevación fue aceptada por el cliente (con
# timeout>0 también se observó un cursor ocupado); 0: elevación rechazada o tiempo de espera
# vencido. Con cuatro argumentos Unit: sin valor de retorno. Este no es un artículo ID.

SUB Main()
    # amount=10 - hasta diez unidades de una pila; timeout=500 ms.
    # 44/55: coordenadas dentro de la mochila, no un mapa. Si el artículo no se puede tomar, no se
    # llama a DropItem.

    # amount=10 - hasta diez unidades de una pila; timeout=500 ms.
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- amount=10 - hasta diez unidades de una pila; timeout=500 ms.
- 44/55: coordenadas dentro de la mochila, no un mapa. Si el artículo no se puede tomar, no se llama a DropItem.

### Compruebe las manos ocupadas antes de agarrar

```vb
# Compruebe las manos ocupadas antes de agarrar
#
# Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra
# el mouse en la ventana Windows.
#
# Con argumentos 1..3 Integer: 1 - la solicitud de elevación fue aceptada por el cliente (con
# timeout>0 también se observó un cursor ocupado); 0: elevación rechazada o tiempo de espera
# vencido. Con cuatro argumentos Unit: sin valor de retorno. Este no es un artículo ID.

SUB Main()
    # Un argumento Drag significa toda la pila y timeout=0.
    # Picking comprueba el cursor compartido del cliente. No ejecute dos migraciones independientes
    # al mismo tiempo.

    # Un argumento Drag significa toda la pila y timeout=0.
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

### Cuatro coordenadas del ratón

```vb
# Cuatro coordenadas del ratón
#
# Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra
# el mouse en la ventana Windows.
#
# Con argumentos 1..3 Integer: 1 - la solicitud de elevación fue aceptada por el cliente (con
# timeout>0 también se observó un cursor ocupado); 0: elevación rechazada o tiempo de espera
# vencido. Con cuatro argumentos Unit: sin valor de retorno. Este no es un artículo ID.

SUB Main()
    # Estos son los píxeles de la ventana: inicio (100,120), final (260,180). No hay serial, amount
    # o timeout.
    # Úselo sólo cuando los elementos requeridos se encuentren en estos lugares; Para artículos, el
    # direccionamiento por serial es más confiable.

    # Estos son los píxeles de la ventana: inicio (100,120), final (260,180). No hay serial, amount o timeout.
    UO.Drag(100, 120, 260, 180)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Estos son los píxeles de la ventana: inicio (100,120), final (260,180). No hay serial, amount o timeout.
- Úselo sólo cuando los elementos requeridos se encuentren en estos lugares; Para artículos, el direccionamiento por serial es más confiable.

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
