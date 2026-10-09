# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve los nombres de los caracteres del shard actual conocidos por el cliente.

## Sintaxis exacta

```text
UO.GetCharsListForShard() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Líneas Array. No hay nombres conocidos y el carácter actual es una matriz vacía.

## Comportamiento

- La sesión del administrador dice SessionControl.Characters. standalone usa LastCharacterManager primero para account/server; si la lista está vacía, lea LoginScene.Characters sin nombres vacíos; entonces el actual Player.Name se utiliza como único elemento.
- Estos son nombres locales famosos; el comando no solicita una lista completa del servidor y no garantiza la actualización del caché.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve los nombres de los caracteres del shard actual conocidos por el cliente. En esta etapa se llama `GetCharactersForCurrentShard`. La sesión del administrador dice SessionControl.Characters. standalone utiliza primero LastCharacterManager para account/server; si la lista está vacía, lea LoginScene.Characters sin nombres vacíos; entonces el actual Player.Name se utiliza como único elemento. Estos son nombres locales famosos; el comando no solicita una lista completa del servidor y no garantiza la actualización del caché.

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. StringArray

El método `StringArray` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `StringArray`.

#### 3. StringArray

El método `StringArray` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `StringArray`.

#### 4. GetCharactersForCurrentShard

El método `GetCharactersForCurrentShard` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `ResolveProfileServerName`.

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetCharactersForCurrentShard`.

Resultado del comando externo: líneas Array. No hay nombres conocidos y el carácter actual es una matriz vacía.


## Ejemplos

### Imprimir nombres

```vb
# Imprimir nombres
#
# Devuelve los nombres de los caracteres del shard actual conocidos por el cliente.
#
# Líneas Array. No hay nombres conocidos y el carácter actual es una matriz vacía.

SUB Main()
    # El bucle opera sobre una serie real de nombres conocidos.

    # El bucle opera sobre una serie real de nombres conocidos.
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El bucle opera sobre una serie real de nombres conocidos.

### primer nombre conocido

```vb
# primer nombre conocido
#
# Devuelve los nombres de los caracteres del shard actual conocidos por el cliente.
#
# Líneas Array. No hay nombres conocidos y el carácter actual es una matriz vacía.

SUB Main()
    # El índice 0 se utiliza sólo para una matriz que no está vacía.

    # El índice 0 se utiliza sólo para una matriz que no está vacía.
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El índice 0 se utiliza sólo para una matriz que no está vacía.

### Número de nombres

```vb
# Número de nombres
#
# Devuelve los nombres de los caracteres del shard actual conocidos por el cliente.
#
# Líneas Array. No hay nombres conocidos y el carácter actual es una matriz vacía.

SUB Main()
    # El tamaño de la lista no indica la cantidad de espacios de cuenta en el servidor.

    # El tamaño de la lista no indica la cantidad de espacios de cuenta en el servidor.
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El tamaño de la lista no indica la cantidad de espacios de cuenta en el servidor.

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
