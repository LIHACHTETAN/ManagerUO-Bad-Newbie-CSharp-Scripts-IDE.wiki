# UO.GetClilocByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados.

## Sintaxis exacta

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```

## Parámetros

- `ClilocID` — El Integer obligatorio es el ID del mensaje localizado, no el serial del objeto ni el graphic. Por ejemplo, el número de row[0] resulta en GetTooltipRec.
- `Params` — Sustituciones obligatorias de Array<String> en orden ~1_...~, ~2_...~. Se permite un valor escalar: se convierte en una matriz de una cadena. Para una plantilla sin parámetros, puede pasar una cadena vacía. El elemento #número hace referencia a otro cliloc. Los elementos se convierten en cadenas; Es preferible pasar cadenas explícitamente.

## Devuelve

String: plantilla traducida con sustituciones de Params. Si no hay ningún cargador cliloc, se devuelve una cadena vacía. Si se desconoce ID, el ClilocLoader cargado devuelve el texto de diagnóstico MegaCliloc: missing con este número y parámetros sustituidos. No devuelve cliloc ID ni una señal de éxito.

## Comportamiento

- Lee archivos del juego y no envía una solicitud de red. Params se conectan mediante pestañas y se transmiten a ClilocLoader. La función externa DWScript tiene una forma adicional sin Params; en este registro BASIC se requieren ambos argumentos.
- Para las propiedades del objeto, primero GetTooltipRec(ObjID): el número de mensaje y el objeto son diferentes ID. Para el texto final de todas las propiedades, utilice GetTooltip(ObjID).
- Directorio principal: 

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados. En esta etapa se llama `GetClilocById`. Lee archivos del juego y no envía una solicitud de red. Params se conectan mediante pestañas y se transmiten a ClilocLoader. La función externa DWScript tiene una forma adicional sin Params; en este registro BASIC se requieren ambos argumentos. Para las propiedades del objeto, primero GetTooltipRec(ObjID): el número de mensaje y el objeto son diferentes ID. Para obtener el texto final de todas las propiedades, utilice GetTooltip(ObjID). Referencia principal: 

```csharp
case "getclilocbyid":
                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetClilocById

El método `GetClilocById` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetClilocById`.

Resultado del comando externo: String - plantilla traducida con sustituciones de Params. Si no hay ningún cargador cliloc, se devuelve una cadena vacía. Si se desconoce ID, el ClilocLoader cargado devuelve el texto de diagnóstico MegaCliloc: missing con este número y parámetros sustituidos. No devuelve cliloc ID ni una señal de éxito.


## Ejemplos

### Patrón sin comodines

```vb
# Patrón sin comodines
#
# Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados.
#
# String: plantilla traducida con sustituciones de Params. Si no hay ningún cargador cliloc, se
# devuelve una cadena vacía. Si se desconoce ID, el ClilocLoader cargado devuelve el texto de
# diagnóstico MegaCliloc: missing con este número y parámetros sustituidos. No devuelve cliloc
# ID ni una señal de éxito.

SUB Main()
    # ClilocID=1042971 - número de ejemplo; reemplázalo con lo que necesites. Params es la cadena
    # vacía pasada como único valor vacío.
    # Para un patrón sin marcadores comodín, un parámetro vacío no cambia el texto. Si la plantilla
    # espera datos, pase una matriz como en el siguiente ejemplo.

    # ClilocID=1042971 - número de ejemplo; reemplázalo con lo que necesites. Params es la cadena vacía pasada como único valor vacío.
    VAR text = UO.GetClilocByID(1042971, '')
    UO.Print(text)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ClilocID=1042971 - número de ejemplo; reemplázalo con lo que necesites. Params es la cadena vacía pasada como único valor vacío.
- Para un patrón sin marcadores comodín, un parámetro vacío no cambia el texto. Si la plantilla espera datos, pase una matriz como en el siguiente ejemplo.

### Pasar dos valores

```vb
# Pasar dos valores
#
# Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados.
#
# String: plantilla traducida con sustituciones de Params. Si no hay ningún cargador cliloc, se
# devuelve una cadena vacía. Si se desconoce ID, el ClilocLoader cargado devuelve el texto de
# diagnóstico MegaCliloc: missing con este número y parámetros sustituidos. No devuelve cliloc
# ID ni una señal de éxito.

SUB Main()
    # ClilocID=1042971 es un ejemplo de plantilla. args[0] y args[1] ocupan las posiciones del
    # primer y segundo parámetro.
    # El índice DIM[1] crea dos elementos: 0 a 1. Utilice una plantilla ID que espere los parámetros
    # adecuados.

    # ClilocID=1042971 es un ejemplo de plantilla. args[0] y args[1] ocupan las posiciones del primer y segundo parámetro.
    DIM args[1]
    args[0] = 'iron'
    args[1] = 'ingot'
    UO.Print(UO.GetClilocByID(1042971, args))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ClilocID=1042971 es un ejemplo de plantilla. args[0] y args[1] ocupan las posiciones del primer y segundo parámetro.
- El índice DIM[1] crea dos elementos: 0 a 1. Utilice una plantilla ID que espere los parámetros adecuados.

### Traducir primera propiedad inmobiliaria

```vb
# Traducir primera propiedad inmobiliaria
#
# Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados.
#
# String: plantilla traducida con sustituciones de Params. Si no hay ningún cargador cliloc, se
# devuelve una cadena vacía. Si se desconoce ID, el ClilocLoader cargado devuelve el texto de
# diagnóstico MegaCliloc: missing con este número y parámetros sustituidos. No devuelve cliloc
# ID ni una señal de éxito.

SUB Main()
    # El primer argumento es la propiedad clilocID; el segundo es su conjunto terminado Params.
    # Se comprueba la presencia de al menos un registro. Todos los parámetros se reciben del
    # servidor y se transmiten junto con su ID.

    # El primer argumento es la propiedad clilocID; el segundo es su conjunto terminado Params.
    VAR rows = UO.GetTooltipRec('lasttarget')
    IF GetArrayLength(rows) > 0 THEN
        VAR row = rows[0]
        UO.Print(UO.GetClilocByID(row[0], row[1]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer argumento es la propiedad clilocID; el segundo es su conjunto terminado Params.
- Se comprueba la presencia de al menos un registro. Todos los parámetros se reciben del servidor y se transmiten junto con su ID.

---

[ru](API-UO-GetClilocByID) · [en](API-UO-GetClilocByID-en) · [uk](API-UO-GetClilocByID-uk) · [de](API-UO-GetClilocByID-de) · [fr](API-UO-GetClilocByID-fr) · [it](API-UO-GetClilocByID-it) · [es](API-UO-GetClilocByID-es) · [zh-tw](API-UO-GetClilocByID-zh-tw) · [ja](API-UO-GetClilocByID-ja) · [ko](API-UO-GetClilocByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
