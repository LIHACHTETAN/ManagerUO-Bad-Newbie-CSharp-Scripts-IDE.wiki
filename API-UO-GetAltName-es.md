# UO.GetAltName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.

## Sintaxis exacta

```text
UO.GetAltName(ObjID:Any) -> Any
```

## Parámetros

- `ObjID` — Objeto obligatorio serial/ID, no type ni cliloc. Se permiten Integer, cadena decimal/hex, self, backpack, lasttarget, finditem o el nombre AddObject. 0 significa sin objeto.

## Devuelve

String: texto del campo Title de Mobile. Cadena vacía si se desconoce el título, el objeto no es un carácter o falta ID. No es serial, ni un nombre completo, ni un conjunto de propiedades. GetAltName utiliza el mismo campo que GetTitle.

## Comportamiento

- La llamada en sí lee datos locales, no espera al servidor y no envía un solo clic. Para solicitar un nombre/título, utilice ClickOnObject por separado; la respuesta llega de forma asincrónica.
- También se acepta una cadena vacía para un carácter existente. La verificación Exists responde a otra pregunta: si el objeto está cargado.
- Directorio principal:  En esta implementación, el nombre alternativo se asigna al campo Title del personaje.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre. En esta etapa se llama `GetAltName`. La llamada en sí lee datos locales, no espera al servidor y no envía un solo clic. Para solicitar un nombre/título, utilice ClickOnObject por separado; la respuesta llega de forma asincrónica. También se acepta una cadena vacía para un carácter existente. La verificación Exists responde a otra pregunta: si el objeto está cargado. Directorio principal:  En esta implementación, el nombre alternativo se asigna al campo Title del personaje.

```csharp
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetAltName

El método `GetAltName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetAltName(int id) => GetTitle(id);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetAltName`.

Resultado del comando externo: String - texto del campo Title de Mobile. Cadena vacía si se desconoce el título, el objeto no es un carácter o falta ID. No es serial, ni un nombre completo, ni un conjunto de propiedades. GetAltName utiliza el mismo campo que GetTitle.


## Ejemplos

### El título de tu personaje.

```vb
# El título de tu personaje.
#
# Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después
# del nombre.
#
# String: texto del campo Title de Mobile. Cadena vacía si se desconoce el título, el objeto no
# es un carácter o falta ID. No es serial, ni un nombre completo, ni un conjunto de propiedades.
# GetAltName utiliza el mismo campo que GetTitle.

SUB Main()
    # ObjID=self es el personaje del cliente actual.
    # title contiene sólo el título; un campo vacío no significa un error de script.

    # ObjID=self es el personaje del cliente actual.
    VAR title = UO.GetAltName('self')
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
# Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después
# del nombre.
#
# String: texto del campo Title de Mobile. Cadena vacía si se desconoce el título, el objeto no
# es un carácter o falta ID. No es serial, ni un nombre completo, ni un conjunto de propiedades.
# GetAltName utiliza el mismo campo que GetTitle.

SUB Main()
    # ObjID=id — serial del último objetivo. GetName y el título se leen por separado.
    # El objetivo del elemento no tiene un campo Title y proporcionará una cadena vacía.

    # ObjID=id — serial del último objetivo. GetName y el título se leen por separado.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetAltName(id)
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
# Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después
# del nombre.
#
# String: texto del campo Title de Mobile. Cadena vacía si se desconoce el título, el objeto no
# es un carácter o falta ID. No es serial, ni un nombre completo, ni un conjunto de propiedades.
# GetAltName utiliza el mismo campo que GetTitle.

SUB Main()
    # 350: ejemplo de una pausa en milisegundos después de un solo clic; este no es el parámetro
    # getter.
    # El servidor puede responder más tarde o no transferir el título. Preservar el manejo de
    # cadenas vacías.

    # 350: ejemplo de una pausa en milisegundos después de un solo clic; este no es el parámetro getter.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetAltName(id))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 350: ejemplo de una pausa en milisegundos después de un solo clic; este no es el parámetro getter.
- El servidor puede responder más tarde o no transferir el título. Preservar el manejo de cadenas vacías.

---

[ru](API-UO-GetAltName) · [en](API-UO-GetAltName-en) · [uk](API-UO-GetAltName-uk) · [de](API-UO-GetAltName-de) · [fr](API-UO-GetAltName-fr) · [it](API-UO-GetAltName-it) · [es](API-UO-GetAltName-es) · [zh-tw](API-UO-GetAltName-zh-tw) · [ja](API-UO-GetAltName-ja) · [ko](API-UO-GetAltName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
