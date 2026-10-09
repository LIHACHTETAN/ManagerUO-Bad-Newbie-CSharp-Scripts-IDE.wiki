# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve cuatro campos de la configuración de conexión del cliente actual.

## Sintaxis exacta

```text
UO.ExtendedInfo() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## Comportamiento

- El orden de los campos es fijo. ClientPath y CurrentProfilePath son rutas de cliente. GameServerAddress y GameServerPort leen Settings.GlobalSettings.IP/Port global: esta es una dirección configurada, no verifica la sesión real del administrador peer. La lista no contiene una contraseña y no solicita información al servidor. Son posibles valores en blanco antes de seleccionar un perfil/conexión.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve cuatro campos de la configuración de conexión del cliente actual. El orden de los campos es fijo. ClientPath y CurrentProfilePath son rutas de cliente. GameServerAddress y GameServerPort leen Settings.GlobalSettings.IP/Port global: esta es una dirección configurada, no verifica la sesión real del administrador peer. La lista no contiene una contraseña y no solicita información al servidor. Son posibles valores en blanco antes de seleccionar un perfil/conexión.

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].


## Ejemplos

### Campos de salida

```vb
# Campos de salida
#
# Devuelve cuatro campos de la configuración de conexión del cliente actual.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # La matriz contiene tipos mixtos, por lo que se utiliza CStr.

    # La matriz contiene tipos mixtos, por lo que se utiliza CStr.
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La matriz contiene tipos mixtos, por lo que se utiliza CStr.

### Imprimir dirección y puerto

```vb
# Imprimir dirección y puerto
#
# Devuelve cuatro campos de la configuración de conexión del cliente actual.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Índices 2 y 3: dirección y puerto.

    # Índices 2 y 3: dirección y puerto.
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Índices 2 y 3: dirección y puerto.

### Leer ruta del perfil

```vb
# Leer ruta del perfil
#
# Devuelve cuatro campos de la configuración de conexión del cliente actual.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # El índice 1 es CurrentProfilePath, no ClientPath.

    # El índice 1 es CurrentProfilePath, no ClientPath.
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El índice 1 es CurrentProfilePath, no ClientPath.

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
