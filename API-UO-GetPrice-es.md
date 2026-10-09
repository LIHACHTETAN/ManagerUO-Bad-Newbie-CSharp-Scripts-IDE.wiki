# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el Item.Price conocido del cliente para el elemento serial.

## Sintaxis exacta

```text
UO.GetPrice(ObjID:Any) -> Any
```

## Parámetros

- `ObjID` — Objeto Serial o nombre admitido self/backpack/lasttarget/objeto guardado; runtime permite cadenas numéricas y cadenas 0x.

## Devuelve

Integer - Conversión unchecked de uint Item.Price a int. El elemento faltante indica 0; los precios superiores a 2147483647 se muestran como int negativos.

## Comportamiento

- El equipo no solicita una propuesta de proveedor. El valor depende de los datos recibidos previamente por el cliente. Cero puede indicar un precio desconocido/cero o la ausencia de un artículo; para comprobar el objeto utilice Exists.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el Item.Price conocido del cliente para el elemento serial. En esta etapa se llama `GetPrice`. El equipo no solicita una propuesta de proveedor. El valor depende de los datos recibidos previamente por el cliente. Cero puede indicar un precio desconocido/cero o la ausencia de un artículo; para comprobar el objeto utilice Exists.

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetPrice

El método `GetPrice` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetPrice`.

Resultado del comando externo: Integer - unchecked-conversión de uint Item.Price a int. El elemento faltante indica 0; los precios superiores a 2147483647 se muestran como int negativos.


## Ejemplos

### Precio del artículo seleccionado

```vb
# Precio del artículo seleccionado
#
# Lee el Item.Price conocido del cliente para el elemento serial.
#
# Integer - Conversión unchecked de uint Item.Price a int. El elemento faltante indica 0; los
# precios superiores a 2147483647 se muestran como int negativos.

SUB Main()
    # El resultado se almacena en caché Item.Price.

    # El resultado se almacena en caché Item.Price.
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El resultado se almacena en caché Item.Price.

### Cero serial

```vb
# Cero serial
#
# Lee el Item.Price conocido del cliente para el elemento serial.
#
# Integer - Conversión unchecked de uint Item.Price a int. El elemento faltante indica 0; los
# precios superiores a 2147483647 se muestran como int negativos.

SUB Main()
    # El elemento que falta es 0.

    # El elemento que falta es 0.
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El elemento que falta es 0.

### Instantánea de precios

```vb
# Instantánea de precios
#
# Lee el Item.Price conocido del cliente para el elemento serial.
#
# Integer - Conversión unchecked de uint Item.Price a int. El elemento faltante indica 0; los
# precios superiores a 2147483647 se muestran como int negativos.

SUB Main()
    # Sólo una nueva llamada relee el modelo; la pausa en sí no exige un precio.

    # Sólo una nueva llamada relee el modelo; la pausa en sí no exige un precio.
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo una nueva llamada relee el modelo; la pausa en sí no exige un precio.

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
