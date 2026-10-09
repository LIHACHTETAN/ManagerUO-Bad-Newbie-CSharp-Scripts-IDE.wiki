# UO.GetCliloc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.

## Sintaxis exacta

```text
UO.GetCliloc(ObjID:Any) -> Any
```

## Parámetros

- `ObjID` — Objeto obligatorio serial/ID, no type ni cliloc. Se permiten Integer, cadena decimal/hex, self, backpack, lasttarget, finditem o el nombre AddObject. 0 significa sin objeto.

## Devuelve

String: el nombre y el texto de las propiedades, separados por una nueva línea, o solo la parte que no está vacía. Cadena vacía si ObjID=0 o si no se reciben propiedades. Este es un texto ya preparado; numérico ID cliloc y los parámetros son devueltos por GetTooltipRec.

## Comportamiento

- Si la entrada ya existe en OPL, su texto se devuelve inmediatamente. Si no hay entrada, se envía una solicitud de propiedades y se espera una respuesta hasta 200 ms con una verificación cada 10 ms. Una pausa no garantiza una respuesta.
- Necesitamos un objeto accesible y soporte para propiedades por parte del servidor. Un resultado vacío no es prueba de la ausencia del objeto: utilice Exists solo.
- El texto puede contener marcas del servidor. No analice propiedades numéricas por posición de línea; para este uso GetTooltipRec.
- Directorio principal: 

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos. En esta etapa se llama `GetTooltip`. Si la entrada ya existe en OPL, su texto se devuelve inmediatamente. Si no hay entrada, se envía una solicitud de propiedades y se espera una respuesta hasta 200 ms con una verificación cada 10 ms. Una pausa no garantiza una respuesta. Necesitamos un objeto accesible y soporte para propiedades por parte del servidor. Un resultado vacío no es evidencia de la ausencia del objeto: use Exists solo. El texto puede contener marcas del servidor. No analice propiedades numéricas por posición de línea; para este uso GetTooltipRec. Directorio principal: 

```csharp
case "getcliloc":
                case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

El método `GetTooltip` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetTooltip(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return string.Empty;

            string ReadTooltip() => Invoke(() =>
            {
                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))
                    return null;
                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;
                if (string.IsNullOrWhiteSpace(data)) return name;
                return name + Environment.NewLine + data;
            });

            string tooltip = ReadTooltip();
            if (tooltip != null)
                return tooltip;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 200;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                tooltip = ReadTooltip();
                if (tooltip != null)
                    return tooltip;
            }

            return string.Empty;
        }
        public int[] GetTooltipClilocs(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<int>();

            int[] ReadClilocs() => Invoke(() => _world.OPL.GetClilocs(serial));
            int[] clilocs = ReadClilocs();
            if (clilocs.Length != 0)
                return clilocs;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 120;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                clilocs = ReadClilocs();
                if (clilocs.Length != 0)
                    return clilocs;
            }

            return Array.Empty<int>();
        }
        public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<(int, string[])>();

            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
            var records = ReadRecords();
            if (records.Length != 0)
                return records;

            if (Invoke(() => _world.OPL.Contains(serial)))
                return records;
            for (int waited = 0; waited < 120; waited += 10)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                _cancellationToken.WaitHandle.WaitOne(10);
                records = ReadRecords();
                if (records.Length != 0)
                    return records;
            }

            _cancellationToken.ThrowIfCancellationRequested();
            return Array.Empty<(int, string[])>();
        }

        public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetTooltip`.

Resultado del comando externo: String: el nombre y el texto de las propiedades, separados por un salto de línea, o solo la parte que no esté vacía. Cadena vacía si ObjID=0 o si no se reciben propiedades. Este es un texto ya preparado; numérico ID cliloc y los parámetros son devueltos por GetTooltipRec.


## Ejemplos

### Propiedades del artículo en la mochila.

```vb
# Propiedades del artículo en la mochila.
#
# Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.
#
# String: el nombre y el texto de las propiedades, separados por una nueva línea, o solo la
# parte que no está vacía. Cadena vacía si ObjID=0 o si no se reciben propiedades. Este es un
# texto ya preparado; numérico ID cliloc y los parámetros son devueltos por GetTooltipRec.

SUB Main()
    # FindType: oro 0x0EED, cualquier hue=-1, contenido directo de backpack. ObjID=item - encontrado
    # serial.
    # El resultado de getter es el texto, no la cantidad de oro. Para cantidad utilice
    # FindCount(item).

    # FindType: oro 0x0EED, cualquier hue=-1, contenido directo de backpack. ObjID=item - encontrado serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetCliloc(item))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindType: oro 0x0EED, cualquier hue=-1, contenido directo de backpack. ObjID=item - encontrado serial.
- El resultado de getter es el texto, no la cantidad de oro. Para cantidad utilice FindCount(item).

### No manejar respuesta

```vb
# No manejar respuesta
#
# Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.
#
# String: el nombre y el texto de las propiedades, separados por una nueva línea, o solo la
# parte que no está vacía. Cadena vacía si ObjID=0 o si no se reciben propiedades. Este es un
# texto ya preparado; numérico ID cliloc y los parámetros son devueltos por GetTooltipRec.

SUB Main()
    # ObjID=lasttarget debe apuntar al objeto deseado.
    # Una cadena vacía se procesa por separado; No es necesario repetir automáticamente la solicitud
    # en un bucle sin fin.

    # ObjID=lasttarget debe apuntar al objeto deseado.
    VAR text = UO.GetCliloc('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID=lasttarget debe apuntar al objeto deseado.
- Una cadena vacía se procesa por separado; No es necesario repetir automáticamente la solicitud en un bucle sin fin.

### Guardar texto hasta la próxima acción

```vb
# Guardar texto hasta la próxima acción
#
# Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.
#
# String: el nombre y el texto de las propiedades, separados por una nueva línea, o solo la
# parte que no está vacía. Cadena vacía si ObjID=0 o si no se reciben propiedades. Este es un
# texto ya preparado; numérico ID cliloc y los parámetros son devueltos por GetTooltipRec.

SUB Main()
    # id y saved son variables separadas: un ID único de un objeto y una instantánea de su texto.
    # saved no cambiará automáticamente si las propiedades en el servidor cambian más adelante.

    # id y saved son variables separadas: un ID único de un objeto y una instantánea de su texto.
    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetCliloc(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id y saved son variables separadas: un ID único de un objeto y una instantánea de su texto.
- saved no cambiará automáticamente si las propiedades en el servidor cambian más adelante.

---

[ru](API-UO-GetCliloc) · [en](API-UO-GetCliloc-en) · [uk](API-UO-GetCliloc-uk) · [de](API-UO-GetCliloc-de) · [fr](API-UO-GetCliloc-fr) · [it](API-UO-GetCliloc-it) · [es](API-UO-GetCliloc-es) · [zh-tw](API-UO-GetCliloc-zh-tw) · [ja](API-UO-GetCliloc-ja) · [ko](API-UO-GetCliloc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
