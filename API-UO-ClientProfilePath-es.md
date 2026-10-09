# UO.ClientProfilePath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el directorio del perfil del cliente actual.

## Sintaxis exacta

```text
UO.ClientProfilePath() -> String
```

## Parámetros

Sin parámetros.

## Devuelve

String: ruta al directorio. Esto no es Boolean, ni una matriz, ni ID. Una ruta vacía significa que el valor no está disponible; no lo use como su carpeta de trabajo actual predeterminada.

## Comportamiento

- Leer ProfileManager.ProfilePath; si el perfil aún no se ha seleccionado, se devuelve una cadena vacía. La llamada en sí no crea un perfil y no transfiere configuraciones.
- El comando solo lee la ruta, no abre, crea ni guarda nada. No se debe asumir el delimitador final; El ejemplo helper lo agrega si es necesario.
- El nombre es juego/cliente API y se escribe UO. ClientPath devuelve el directorio del cliente, ClientProfilePath devuelve el directorio del perfil activo.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Selecciona la rama ClientProfilePath y lee bridge.CurrentProfilePath.

Envuelve la ruta en InjectionValue con el valor String; no hay solicitud de red.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Leer ProfileManager.ProfilePath; si el perfil aún no se ha seleccionado, se devuelve una cadena vacía. La llamada en sí no crea un perfil y no transfiere configuraciones.


## Ejemplos

### leer el camino

```vb
# leer el camino
#
# Devuelve el directorio del perfil del cliente actual.
#
# String: ruta al directorio. Esto no es Boolean, ni una matriz, ni ID. Una ruta vacía significa
# que el valor no está disponible; no lo use como su carpeta de trabajo actual predeterminada.

SUB Main()
    # No hay argumentos. folder - cadena; un valor vacío se procesa por separado.

    # No hay argumentos. folder - cadena; un valor vacío se procesa por separado.
    VAR folder = UO.ClientProfilePath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos. folder - cadena; un valor vacío se procesa por separado.

### Comparar la carpeta del cliente con la carpeta del perfil

```vb
# Comparar la carpeta del cliente con la carpeta del perfil
#
# Devuelve el directorio del perfil del cliente actual.
#
# String: ruta al directorio. Esto no es Boolean, ni una matriz, ni ID. Una ruta vacía significa
# que el valor no está disponible; no lo use como su carpeta de trabajo actual predeterminada.

SUB Main()
    # Estas carpetas tienen diferentes propósitos. El script genera ambas líneas sin cambiar la
    # configuración o el perfil.

    # Estas carpetas tienen diferentes propósitos. El script genera ambas líneas sin cambiar la configuración o el perfil.
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Estas carpetas tienen diferentes propósitos. El script genera ambas líneas sin cambiar la configuración o el perfil.

### Función completa de construir la ruta a su archivo

```vb
# Función completa de construir la ruta a su archivo
#
# Devuelve el directorio del perfil del cliente actual.
#
# String: ruta al directorio. Esto no es Boolean, ni una matriz, ni ID. Una ruta vacía significa
# que el valor no está disponible; no lo use como su carpeta de trabajo actual predeterminada.

SUB Main()
    # ChildPath se muestra en su totalidad: folder es el directorio resultante, leaf es el nombre
    # del archivo. Esta es una concatenación de cadenas para un nombre determinado, no un
    # normalizador de ruta universal.
    # El archivo no se crea ni se lee; Primero puedes comprobar la cadena resultante.

    VAR folder = UO.ClientProfilePath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # Sólo el nombre de su propio archivo, por ejemplo sample.json.
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- ChildPath se muestra en su totalidad: folder es el directorio resultante, leaf es el nombre del archivo. Esta es una concatenación de cadenas para un nombre determinado, no un normalizador de ruta universal.
- El archivo no se crea ni se lee; Primero puedes comprobar la cadena resultante.

---

[ru](API-UO-ClientProfilePath) · [en](API-UO-ClientProfilePath-en) · [uk](API-UO-ClientProfilePath-uk) · [de](API-UO-ClientProfilePath-de) · [fr](API-UO-ClientProfilePath-fr) · [it](API-UO-ClientProfilePath-it) · [es](API-UO-ClientProfilePath-es) · [zh-tw](API-UO-ClientProfilePath-zh-tw) · [ja](API-UO-ClientProfilePath-ja) · [ko](API-UO-ClientProfilePath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
