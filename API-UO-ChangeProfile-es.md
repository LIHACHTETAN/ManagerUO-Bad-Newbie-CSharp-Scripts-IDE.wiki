# UO.ChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta la sesión.

## Sintaxis exacta

```text
UO.ChangeProfile(Name:Any) -> Any
```

## Parámetros

- `ProfileName` — El nombre del perfil/personaje guardado resuelto por TryResolveProfileCharacter para el shard seleccionado. Un nombre vacío/desconocido da como resultado -4.
- `Name` — El nombre del perfil/personaje guardado resuelto por TryResolveProfileCharacter para el shard seleccionado. Un nombre vacío/desconocido da como resultado -4.

## Devuelve

Integer: 0 - la elección está preparada; -2: la sesión del administrador o la conexión/mundo del juego está activa; -3: se ejecuta más de un script; -4: el nombre de perfil/shard no está permitido.

## Comportamiento

- ChangeProfile transmite shard/character vacío; ExtChangeProfile permite shard y character explícitos. En la sesión del administrador, debe seleccionar otra sesión en ClassicUO Manager; la sesión en ejecución guarda su perfil.
- Si tiene éxito, guarda y descarga el perfil actual, cambia LastServerName, guarda la configuración y asigna el siguiente character. La conexión en sí no se inicia; Connect se llama por separado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta la sesión. En esta etapa se llama `ChangeProfileSelection`. ChangeProfile transmite shard/character vacío; ExtChangeProfile permite shard y character explícitos. En la sesión del administrador, debe seleccionar otra sesión en ClassicUO Manager; la sesión en ejecución guarda su perfil. Si tiene éxito, guarda y descarga el perfil actual, cambia LastServerName, guarda la configuración y asigna el siguiente character. La conexión en sí no se inicia; Connect se pide por separado.

```csharp
case "changeprofile":
                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

El método `ChangeProfileSelection` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int ChangeProfileSelection(string profileName, string shardName, string characterName) => Invoke(() =>
        {
            if (_world.SessionControl != null)
            {
                ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.");
                return -2;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame)
                return -2;
            if (_manager.RunningScriptCount > 1)
                return -3;
            if (string.IsNullOrWhiteSpace(profileName))
                return -4;

            string targetShard = !string.IsNullOrWhiteSpace(shardName)
                ? shardName.Trim()
                : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName)
                    ? ProfileManager.CurrentProfile.ServerName
                    : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_"
                        ? _world.ServerName
                        : Settings.GlobalSettings.LastServerName;
            if (string.IsNullOrWhiteSpace(targetShard))
                return -4;

            if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter))
                return -4;

            string targetCharacter = !string.IsNullOrWhiteSpace(characterName)
                ? characterName.Trim()
                : storedCharacter;

            ProfileManager.SaveCurrentProfile();
            ProfileManager.UnLoadProfile();
            Settings.GlobalSettings.LastServerName = targetShard;
            Settings.GlobalSettings.Save();
            if (!string.IsNullOrWhiteSpace(targetCharacter))
                LastCharacterManager.OverrideLastCharacter(targetCharacter, false);
            return 0;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ChangeProfileSelection`.

Resultado del comando externo: Integer: 0 - la elección está preparada; -2: la sesión del administrador o la conexión/mundo del juego está activa; -3: se ejecuta más de un script; -4: el nombre de perfil/shard no está permitido.


## Ejemplos

### Verifique el código de falla

```vb
# Verifique el código de falla
#
# Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta
# la sesión.
#
# Integer: 0 - la elección está preparada; -2: la sesión del administrador o la conexión/mundo
# del juego está activa; -3: se ejecuta más de un script; -4: el nombre de perfil/shard no está
# permitido.

SUB Main()
    # Utilice el nombre del perfil guardado real; un código negativo describe una falla.

    # Utilice el nombre del perfil guardado real; un código negativo describe una falla.
    VAR status = UO.ChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Utilice el nombre del perfil guardado real; un código negativo describe una falla.

### nombre vacío

```vb
# nombre vacío
#
# Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta
# la sesión.
#
# Integer: 0 - la elección está preparada; -2: la sesión del administrador o la conexión/mundo
# del juego está activa; -3: se ejecuta más de un script; -4: el nombre de perfil/shard no está
# permitido.

SUB Main()
    # Un cliente standalone deshabilitado sin ninguna otra infracción devuelve -4 para un nombre
    # vacío.

    # Un cliente standalone deshabilitado sin ninguna otra infracción devuelve -4 para un nombre vacío.
    VAR status = UO.ChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un cliente standalone deshabilitado sin ninguna otra infracción devuelve -4 para un nombre vacío.

### Conexión después de una selección exitosa

```vb
# Conexión después de una selección exitosa
#
# Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta
# la sesión.
#
# Integer: 0 - la elección está preparada; -2: la sesión del administrador o la conexión/mundo
# del juego está activa; -3: se ejecuta más de un script; -4: el nombre de perfil/shard no está
# permitido.

SUB Main()
    # Connect se llama sólo después del código 0; La respuesta del servidor aún no ha sido
    # confirmada.

    # Connect se llama sólo después del código 0; La respuesta del servidor aún no ha sido confirmada.
    VAR status = UO.ChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Connect se llama sólo después del código 0; La respuesta del servidor aún no ha sido confirmada.

---

[ru](API-UO-ChangeProfile) · [en](API-UO-ChangeProfile-en) · [uk](API-UO-ChangeProfile-uk) · [de](API-UO-ChangeProfile-de) · [fr](API-UO-ChangeProfile-fr) · [it](API-UO-ChangeProfile-it) · [es](API-UO-ChangeProfile-es) · [zh-tw](API-UO-ChangeProfile-zh-tw) · [ja](API-UO-ChangeProfile-ja) · [ko](API-UO-ChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
