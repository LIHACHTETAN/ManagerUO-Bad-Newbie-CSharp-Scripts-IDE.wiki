# UO.GetTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.

## Sintaxis exacta

```text
UO.GetTitle(ObjID:Any) -> Any
```

## Parámetros

- `ObjID` — Objeto obligatorio serial/ID, no type ni cliloc. Se permiten Integer, cadena decimal/hex, self, backpack, lasttarget, finditem o el nombre AddObject. 0 significa sin objeto.

## Devuelve

String: texto del campo Title de Mobile. Cadena vacía si se desconoce el título, el objeto no es un carácter o falta ID. No es serial, ni un nombre completo, ni un conjunto de propiedades. GetAltName utiliza el mismo campo que GetTitle.

## Comportamiento

- La llamada en sí lee datos locales, no espera al servidor y no envía un solo clic. Para solicitar un nombre/título, utilice ClickOnObject por separado; la respuesta llega de forma asincrónica.
- También se acepta una cadena vacía para un carácter existente. La verificación Exists responde a otra pregunta: si el objeto está cargado.
- Directorio principal:  En esta implementación, el nombre alternativo se asigna al campo Title del personaje.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.

Formularios registrados:
```text
UO.GetTitle(ObjID:Any) -> Any
```

La llamada en sí lee datos locales, no espera al servidor y no envía un solo clic. Para solicitar un nombre/título, utilice ClickOnObject por separado; la respuesta llega de forma asincrónica.

Fragmento probado C#:
```csharp
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetTitle

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

También se acepta una cadena vacía para un carácter existente. La verificación Exists responde a otra pregunta: si el objeto está cargado.

Fragmento probado C#:
```csharp
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetTitle`.

String: texto del campo Title de Mobile. Cadena vacía si se desconoce el título, el objeto no es un carácter o falta ID. No es serial, ni un nombre completo, ni un conjunto de propiedades. GetAltName utiliza el mismo campo que GetTitle.


## Ejemplos

### El título de tu personaje.

```vb
# El título de tu personaje.
#
# Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.
#
# String: texto del campo Title de Mobile. Cadena vacía si el título es desconocido, el objeto no lo es
# Falta el carácter o ID. No es serial, ni es un nombre completo, ni es un conjunto de propiedades. GetAltName
# utiliza el mismo campo que GetTitle.

SUB Main()
    # ObjID=self es el personaje del cliente actual.
    # title contiene sólo el título; un campo vacío no significa un error de script.

    VAR title = UO.GetTitle('self')
    UO.Print(title)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID=self es el personaje del cliente actual.
- title contiene sólo el título; un campo vacío no significa un error de script.

### Comprueba el personaje seleccionado

```vb
# Comprueba el personaje seleccionado
#
# Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.
#
# String: texto del campo Title de Mobile. Cadena vacía si el título es desconocido, el objeto no lo es
# Falta el carácter o ID. No es serial, ni es un nombre completo, ni es un conjunto de propiedades. GetAltName
# utiliza el mismo campo que GetTitle.

SUB Main()
    # ObjID=id — serial del último objetivo. GetName y el título se leen por separado.
    # El objetivo del elemento no tiene un campo Title y proporcionará una cadena vacía.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetTitle(id)
        IF title <> '' THEN
            UO.Print(UO.GetName(id) + ' ' + title)
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID=id — serial del último objetivo. GetName y el título se leen por separado.
- El objetivo del elemento no tiene un campo Title y proporcionará una cadena vacía.

### Solicitar nombre antes de leer

```vb
# Solicitar nombre antes de leer
#
# Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.
#
# String: texto del campo Title de Mobile. Cadena vacía si el título es desconocido, el objeto no lo es
# Falta el carácter o ID. No es serial, ni es un nombre completo, ni es un conjunto de propiedades. GetAltName
# utiliza el mismo campo que GetTitle.

SUB Main()
    # 350: ejemplo de una pausa en milisegundos después de un solo clic; este no es el parámetro getter.
    # El servidor puede responder más tarde o no transferir el título. Preservar el manejo de cadenas vacías.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetTitle(id))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 350: ejemplo de una pausa en milisegundos después de un solo clic; este no es el parámetro getter.
- El servidor puede responder más tarde o no transferir el título. Preservar el manejo de cadenas vacías.

---

[ru](API-UO-GetTitle) · [en](API-UO-GetTitle-en) · [uk](API-UO-GetTitle-uk) · [de](API-UO-GetTitle-de) · [fr](API-UO-GetTitle-fr) · [it](API-UO-GetTitle-it) · [es](API-UO-GetTitle-es) · [zh-tw](API-UO-GetTitle-zh-tw) · [ja](API-UO-GetTitle-ja) · [ko](API-UO-GetTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
