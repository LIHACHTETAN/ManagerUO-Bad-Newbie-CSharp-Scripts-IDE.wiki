# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el nombre de un elemento o personaje conocido por el cliente.

## Sintaxis exacta

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## Parámetros

- `id` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.

## Devuelve

String es el nombre del objeto. Un objeto desconocido o un nombre que aún no se ha obtenido da como resultado la cadena vacía "". Esto no es serial, ni type, ni una lista completa de propiedades de tooltip.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetName

Lee el nombre de un elemento o personaje conocido por el cliente. En esta etapa, se llaman `GetName`, `GetGraphics`, `GetColor`, `GetLayer`, `ContainerOf`. Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor. Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción en particular.

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

        public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetName`.

#### 2. GetName

El método `GetName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetName() => GetName("self");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetName`.

#### 3. GetName

El método `GetName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetName`.

#### 4. GetName

El método `GetName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetName`.

```csharp
public string GetName(int id) => bridge.GetName(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetName`.

#### 5. ExecuteClientApiCompatibility

El método `ExecuteClientApiCompatibility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetName`.

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 6. GetName

El método `GetName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetName`.

#### 7. GetGraphics

El método `GetGraphics` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGraphics`.

#### 8. GetColor

El método `GetColor` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetColor`.

#### 9. GetLayer

El método `GetLayer` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLayer`.

#### 10. ContainerOf

El método `ContainerOf` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ContainerOf`.

Resultado del comando externo: String - nombre del objeto. Un objeto desconocido o un nombre que aún no se ha obtenido da como resultado la cadena vacía "". Esto no es serial, ni type, ni una lista completa de propiedades de tooltip.


## Ejemplos

### Imprimir nombre del personaje

```vb
# Imprimir nombre del personaje
#
# Lee el nombre de un elemento o personaje conocido por el cliente.
#
# String es el nombre del objeto. Un objeto desconocido o un nombre que aún no se ha obtenido da
# como resultado la cadena vacía "". Esto no es serial, ni type, ni una lista completa de
# propiedades de tooltip.

SUB Main()
    # Sin argumento, se utiliza self.
    # El resultado es el texto del nombre, se puede mostrar directamente.

    # Sin argumento, se utiliza self.
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumento, se utiliza self.
- El resultado es el texto del nombre, se puede mostrar directamente.

### Procesar nombre de destino desconocido

```vb
# Procesar nombre de destino desconocido
#
# Lee el nombre de un elemento o personaje conocido por el cliente.
#
# String es el nombre del objeto. Un objeto desconocido o un nombre que aún no se ha obtenido da
# como resultado la cadena vacía "". Esto no es serial, ni type, ni una lista completa de
# propiedades de tooltip.

SUB Main()
    # lasttarget: alias de objeto. GetName no abre un nuevo target.
    # Un nombre vacío no prueba la ausencia de un objeto: en primer lugar, la información sobre
    # serial podría haber llegado sin nombre.

    # lasttarget: alias de objeto. GetName no abre un nuevo target.
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lasttarget: alias de objeto. GetName no abre un nuevo target.
- Un nombre vacío no prueba la ausencia de un objeto: en primer lugar, la información sobre serial podría haber llegado sin nombre.

### Comparar nombre sin distinguir entre mayúsculas y minúsculas

```vb
# Comparar nombre sin distinguir entre mayúsculas y minúsculas
#
# Lee el nombre de un elemento o personaje conocido por el cliente.
#
# String es el nombre del objeto. Un objeto desconocido o un nombre que aún no se ha obtenido da
# como resultado la cadena vacía "". Esto no es serial, ni type, ni una lista completa de
# propiedades de tooltip.

SUB Main()
    # LCASE convierte la cadena a minúsculas para comparar.
    # El nombre lo establece el servidor y se puede localizar. Para seleccionar por tipo de gráfico,
    # utilice FindType/GetGraphic.

    # LCASE convierte la cadena a minúsculas para comparar.
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- LCASE convierte la cadena a minúsculas para comparar.
- El nombre lo establece el servidor y se puede localizar. Para seleccionar por tipo de gráfico, utilice FindType/GetGraphic.

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
