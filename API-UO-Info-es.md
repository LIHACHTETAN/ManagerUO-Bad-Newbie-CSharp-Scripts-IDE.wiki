# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Muestra información sobre el elemento o personaje cargado: serial, graphic/type, color, coordenadas y propiedades del objeto.

## Sintaxis exacta

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## Parámetros

- `object` — Serial de un elemento/carácter específico: número, hex/cadena decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, o nombre guardado AddObject. Este no es type. El objeto debe estar cargado; Verifique Exists antes de continuar. En forma sin argumentos, el procedimiento normal utiliza lasttarget; El comando interactivo le solicita que seleccione un objeto con el mouse.

## Devuelve

Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

## Comportamiento

- En la línea de comando/macro de comando, info abre la mira sin un argumento, luego la ventana y el mensaje Basic Object Information. info serial abre inmediatamente una ventana y muestra información sin vista.
- En SUB/FUNCTION normal, incluido AutoLoad, Info envía texto al registro y no crea una ventana ni una vista manual. Para leer valores individuales mediante programación, utilice GetSerial/GetGraphic/GetX/GetQuantity y otros getters.
- El tipo de objeto determina campos adicionales: el objeto tiene Container, Layer, Amount; el personaje tiene HP/Mana/Stamina, notoriety y otros estados. Un objeto inaccesible da un mensaje, no información sobre otro objeto.
- Info se refiere a objetos; InfoGump/InfoGumps - a Windows del servidor, InfoTile - a tierra/estático.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Muestra información sobre el elemento o personaje cargado: serial, graphic/type, color, coordenadas y propiedades del objeto.

Formularios registrados:
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

En la línea de comando/macro de comando, info abre la mira sin argumentos, luego la ventana Basic Object Information y el mensaje. info serial abre inmediatamente una ventana y muestra información sin vista.

Fragmento probado C#:
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

En SUB/FUNCTION normal, incluido AutoLoad, Info envía texto al registro y no crea una ventana ni una vista manual. Para leer valores individuales mediante programación, utilice GetSerial/GetGraphic/GetX/GetQuantity y otros getters.

Fragmento probado C#:
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El tipo de objeto determina campos adicionales: el objeto tiene Container, Layer, Amount; el personaje tiene HP/Mana/Stamina, notoriety y otros estados. Un objeto inaccesible da un mensaje, no información sobre otro objeto.

Fragmento probado C#:
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetObjectInfoText`.

Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.


## Ejemplos

### Información sobre usted del guión.

```vb
# Información sobre usted del guión.
#
# Muestra información sobre el elemento o personaje cargado: serial, graphic/type, color,
# coordenadas y propiedades del objeto.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # object=self - personaje propio.
    # El texto se envía a la revista. Info no tiene una cadena de retorno.

    UO.Info('self')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- object=self - personaje propio.
- El texto se envía a la revista. Info no tiene una cadena de retorno.

### Verificar un objeto con nombre

```vb
# Verificar un objeto con nombre
#
# Muestra información sobre el elemento o personaje cargado: serial, graphic/type, color,
# coordenadas y propiedades del objeto.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # chest debe especificarse mediante AddObject; este es serial del cofre.
    # Exists evita solicitar información sobre un objeto perdido.

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- chest debe especificarse mediante AddObject; este es serial del cofre.
- Exists evita solicitar información sobre un objeto perdido.

### Último objetivo y lectura separada type

```vb
# Último objetivo y lectura separada type
#
# Muestra información sobre el elemento o personaje cargado: serial, graphic/type, color,
# coordenadas y propiedades del objeto.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # Info() en este procedimiento selecciona lasttarget.
    # GetGraphic devuelve por separado el valor numérico graphic/type. El propio Info no devuelve nada.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Info() en este procedimiento selecciona lasttarget.
- GetGraphic devuelve por separado el valor numérico graphic/type. El propio Info no devuelve nada.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
