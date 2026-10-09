# UO.SetARExtParams

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elige un servidor de la lista y un personaje para una conexión posterior con la misma cuenta.

## Sintaxis exacta

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```

## Parámetros

- `ShardName` — Nombre visible opcional del servidor, no IP ni puerto. Vacío u omitido usa el ShardName actual; se recortan espacios externos.
- `CharName` — Nombre opcional de un personaje existente. Vacío u omitido usa el nombre de self si se conoce. No es posición ni serial; un nombre prevalece sobre la posición del perfil.
- `UseAtEveryConnect` — Indicador opcional: FALSE/0 por defecto para una entrada correcta; TRUE/1 u otro entero distinto de cero conserva la selección para conexiones posteriores de esta sesión.

## Devuelve

Unit: sin valor. Configura una conexión futura sin confirmar conexión ni existencia del personaje.

## Comportamiento

- En el gestor, la selección de un uso sobrevive a intentos de red fallidos y solo se consume al entrar al mundo. Después vuelve la configuración del perfil. La selección persistente dura hasta cambiarla o cerrar el propietario de sesión; no reescribe el perfil. Una selección nueva durante la conexión se conserva para la siguiente.
- En el cliente gráfico independiente, el servidor se guarda como LastServerName y el personaje usa LastCharacterManager. Al entrar también se recuerda el último personaje: un solo uso no restaura automáticamente el anterior. La selección persistente dura durante el proceso.
- No activa la reconexión ni desconecta. SetARStatus, Connect y Disconnect son independientes. Los nombres deben existir en las listas; no importa mayúsculas. Sin entrada automática de personaje en el gestor sigue siendo necesaria la selección manual. Sin conexión puede desconocerse self: indique nombres. No modifica cuenta, contraseña, IP, puerto ni Encryption; valores vacíos sin nombre actual conocido no borran selecciones anteriores.

### Funciones internas: de la llamada al resultado

Elige un servidor de la lista y un personaje para una conexión posterior con la misma cuenta.

#### 1. ExecuteClientApiCompatibility

Nombre visible opcional del servidor, no IP ni puerto. Vacío u omitido usa el ShardName actual; se recortan espacios externos. Nombre opcional de un personaje existente. Vacío u omitido usa el nombre de self si se conoce. No es posición ni serial; un nombre prevalece sobre la posición del perfil. Indicador opcional: FALSE/0 por defecto para una entrada correcta; TRUE/1 u otro entero distinto de cero conserva la selección para conexiones posteriores de esta sesión.

Unit: sin valor. Configura una conexión futura sin confirmar conexión ni existencia del personaje.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetReconnectSelection

En el gestor, la selección de un uso sobrevive a intentos de red fallidos y solo se consume al entrar al mundo. Después vuelve la configuración del perfil. La selección persistente dura hasta cambiarla o cerrar el propietario de sesión; no reescribe el perfil. Una selección nueva durante la conexión se conserva para la siguiente. En el cliente gráfico independiente, el servidor se guarda como LastServerName y el personaje usa LastCharacterManager. Al entrar también se recuerda el último personaje: un solo uso no restaura automáticamente el anterior. La selección persistente dura durante el proceso.

No activa la reconexión ni desconecta. SetARStatus, Connect y Disconnect son independientes. Los nombres deben existir en las listas; no importa mayúsculas. Sin entrada automática de personaje en el gestor sigue siendo necesaria la selección manual. Sin conexión puede desconocerse self: indique nombres. No modifica cuenta, contraseña, IP, puerto ni Encryption; valores vacíos sin nombre actual conocido no borran selecciones anteriores.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetReconnectSelection`.

#### 3. BeginAttempt

En el gestor, la selección de un uso sobrevive a intentos de red fallidos y solo se consume al entrar al mundo. Después vuelve la configuración del perfil. La selección persistente dura hasta cambiarla o cerrar el propietario de sesión; no reescribe el perfil. Una selección nueva durante la conexión se conserva para la siguiente.

Nombre opcional de un personaje existente. Vacío u omitido usa el nombre de self si se conoce. No es posición ni serial; un nombre prevalece sobre la posición del perfil.

Código del proyecto: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; función `BeginAttempt`.

#### 4. CompleteLogin

En el gestor, la selección de un uso sobrevive a intentos de red fallidos y solo se consume al entrar al mundo. Después vuelve la configuración del perfil. La selección persistente dura hasta cambiarla o cerrar el propietario de sesión; no reescribe el perfil. Una selección nueva durante la conexión se conserva para la siguiente.

Unit: sin valor. Configura una conexión futura sin confirmar conexión ni existencia del personaje.

Código del proyecto: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; función `CompleteLogin`.

No activa la reconexión ni desconecta. SetARStatus, Connect y Disconnect son independientes. Los nombres deben existir en las listas; no importa mayúsculas. Sin entrada automática de personaje en el gestor sigue siendo necesaria la selección manual. Sin conexión puede desconocerse self: indique nombres. No modifica cuenta, contraseña, IP, puerto ni Encryption; valores vacíos sin nombre actual conocido no borran selecciones anteriores.


## Ejemplos

### SetARExtParams — 1

```vb
# SetARExtParams — 1
#
# Elige un servidor de la lista y un personaje para una conexión posterior con la misma cuenta.
#
# Unit: sin valor. Configura una conexión futura sin confirmar conexión ni existencia del
# personaje.

SUB Main()
    # Ejemplo 1 solo en línea: cadenas vacías toman nombres actuales; TRUE los conserva y
    # SetARStatus(TRUE) activa reconexión sin conectar de inmediato.

    If Not UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("", "", TRUE)
    UO.SetARStatus(TRUE)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ejemplo 1 solo en línea: cadenas vacías toman nombres actuales; TRUE los conserva y SetARStatus(TRUE) activa reconexión sin conectar de inmediato.

### SetARExtParams — 2

```vb
# SetARExtParams — 2
#
# Elige un servidor de la lista y un personaje para una conexión posterior con la misma cuenta.
#
# Unit: sin valor. Configura una conexión futura sin confirmar conexión ni existencia del
# personaje.

SUB Main()
    # Ejemplo 2 busca Example Character en GetCharsListForShard. Índices desde 0; LCase ignora
    # mayúsculas. FALSE sirve para una entrada correcta; después se activa reconexión y se llama
    # Disconnect. Cambie el nombre. Si falta, se mantiene la conexión. La pausa automática puede
    # retrasar RETURN hasta reconectar.

    If Not UO.Connected() Then
        Return
    End If
    Dim wanted = "Example Character"
    Dim names = UO.GetCharsListForShard()
    Dim i = 0
    While i < GetArrayLength(names)
        If LCase(names[i]) = LCase(wanted) Then
            UO.SetARExtParams("", names[i], FALSE)
            UO.SetARStatus(TRUE)
            UO.Disconnect()
            Return
        End If
        i += 1
    Wend
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ejemplo 2 busca Example Character en GetCharsListForShard. Índices desde 0; LCase ignora mayúsculas. FALSE sirve para una entrada correcta; después se activa reconexión y se llama Disconnect. Cambie el nombre. Si falta, se mantiene la conexión. La pausa automática puede retrasar RETURN hasta reconectar.

### SetARExtParams — 3

```vb
# SetARExtParams — 3
#
# Elige un servidor de la lista y un personaje para una conexión posterior con la misma cuenta.
#
# Unit: sin valor. Configura una conexión futura sin confirmar conexión ni existencia del
# personaje.

SUB Main()
    # Ejemplo 3 en un script sin conexión que esté ejecutándose. Cambie Example Shard y Example
    # Character. TRUE conserva la elección, SetARStatus(FALSE) desactiva reintentos, Connect
    # solicita una entrada con credenciales guardadas sin esperar al mundo. Un script en pausa
    # automática debe reanudarse antes.

    If UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("Example Shard", "Example Character", TRUE)
    UO.SetARStatus(FALSE)
    UO.Connect()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ejemplo 3 en un script sin conexión que esté ejecutándose. Cambie Example Shard y Example Character. TRUE conserva la elección, SetARStatus(FALSE) desactiva reintentos, Connect solicita una entrada con credenciales guardadas sin esperar al mundo. Un script en pausa automática debe reanudarse antes.

---

[ru](API-UO-SetARExtParams) · [en](API-UO-SetARExtParams-en) · [uk](API-UO-SetARExtParams-uk) · [de](API-UO-SetARExtParams-de) · [fr](API-UO-SetARExtParams-fr) · [it](API-UO-SetARExtParams-it) · [es](API-UO-SetARExtParams-es) · [zh-tw](API-UO-SetARExtParams-zh-tw) · [ja](API-UO-SetARExtParams-ja) · [ko](API-UO-SetARExtParams-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
