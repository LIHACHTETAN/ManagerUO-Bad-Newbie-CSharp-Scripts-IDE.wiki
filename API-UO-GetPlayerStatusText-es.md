# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Genera un texto breve del nombre y la salud del objeto.

## Sintaxis exacta

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## Parámetros

- `ObjID` — Serial/ID de un objeto específico: Integer, cadena decimal/hex o alias establecido self, backpack, lasttarget, lastobject o nombre AddObject. Este no es graphic/type.

## Devuelve

String en el formato "nombre HP/MaxHP". Por ejemplo "Raven 75/100". Para un objeto desconocido, normalmente " 0/0" con un espacio inicial. Esto es texto, no estructura, Boolean o un mensaje de estado abierto.

## Comportamiento

- Lea GetName/GetHP/GetMaxHP sin solicitar una actualización. No analice el texto por espacios para obtener ID o HP: el nombre puede contener espacios, use comandos getter separados para los números.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Genera un texto breve del nombre y la salud del objeto. En esta etapa, se llaman `GetName`, `GetHP`, `GetMaxHP`. Lea GetName/GetHP/GetMaxHP sin solicitar una actualización. No analice el texto por espacios para obtener ID o HP: el nombre puede contener espacios, use comandos getter separados para los números.

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetName

El método `GetName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetName`.

#### 3. GetHP

El método `GetHP` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetHP`.

#### 4. GetMaxHP

El método `GetMaxHP` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetMaxHP`.

Resultado del comando externo: String en el formato "nombre HP/MaxHP". Por ejemplo "Raven 75/100". Para un objeto desconocido, normalmente " 0/0" con un espacio inicial. Esto es texto, no estructura, Boolean o un mensaje de estado abierto.


## Ejemplos

### muestra tu salud

```vb
# muestra tu salud
#
# Genera un texto breve del nombre y la salud del objeto.
#
# String en el formato "nombre HP/MaxHP". Por ejemplo "Raven 75/100". Para un objeto
# desconocido, normalmente " 0/0" con un espacio inicial. Esto es texto, no estructura, Boolean
# o un mensaje de estado abierto.

SUB Main()
    # ObjID=self - carácter actual.
    # Print muestra el texto terminado en la revista.

    # ObjID=self - carácter actual.
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID=self - carácter actual.
- Print muestra el texto terminado en la revista.

### Verifique el objetivo antes de mostrar

```vb
# Verifique el objetivo antes de mostrar
#
# Genera un texto breve del nombre y la salud del objeto.
#
# String en el formato "nombre HP/MaxHP". Por ejemplo "Raven 75/100". Para un objeto
# desconocido, normalmente " 0/0" con un espacio inicial. Esto es texto, no estructura, Boolean
# o un mensaje de estado abierto.

SUB Main()
    # ObjID=serial del último objetivo.
    # Exists evita la salida de un objeto desconocido como 0/0.

    # ObjID=serial del último objetivo.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID=serial del último objetivo.
- Exists evita la salida de un objeto desconocido como 0/0.

### guardar dos fotos

```vb
# guardar dos fotos
#
# Genera un texto breve del nombre y la salud del objeto.
#
# String en el formato "nombre HP/MaxHP". Por ejemplo "Raven 75/100". Para un objeto
# desconocido, normalmente " 0/0" con un espacio inicial. Esto es texto, no estructura, Boolean
# o un mensaje de estado abierto.

SUB Main()
    # 500: milisegundos entre lecturas.
    # Se compara el texto del nombre/HP, no todas las características del personaje.

    # 500: milisegundos entre lecturas.
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 500: milisegundos entre lecturas.
- Se compara el texto del nombre/HP, no todas las características del personaje.

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
