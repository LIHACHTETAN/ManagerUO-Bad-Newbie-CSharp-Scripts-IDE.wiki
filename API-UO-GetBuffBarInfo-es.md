# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve una instantánea buff icons del carácter actual.

## Sintaxis exacta

```text
UO.GetBuffBarInfo() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Líneas Array de formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 para Timer=uint.MaxValue; de lo contrario, max(0,Timer-Time.Ticks). Sin caracteres/iconos: matriz vacía.

## Comportamiento

- Los datos se toman de Player.BuffIcons.Values, sin solicitud al servidor. El valor remainingMilliseconds se refiere al temporizador del cliente y puede estar desactualizado; -1 indica un temporizador indefinido, no un error. Text puede contener | caracteres, por lo que no se espera que tenga exactamente cuatro palabras principales.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve una instantánea buff icons del carácter actual. En esta etapa se llama `GetBuffBarInfo`. Los datos se toman de Player.BuffIcons.Values, sin solicitud al servidor. El valor remainingMilliseconds se refiere al temporizador del cliente y puede estar desactualizado; -1 indica un temporizador indefinido, no un error. Text puede contener | caracteres, por lo que no se espera que tenga exactamente cuatro palabras principales.

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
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

#### 4. GetBuffBarInfo

El método `GetBuffBarInfo` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetBuffBarInfo`.

Resultado del comando externo: líneas Array de formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 para Timer=uint.MaxValue; de lo contrario, max(0,Timer-Time.Ticks). Sin caracteres/iconos: matriz vacía.


## Ejemplos

### Mostrar instantánea buff bar

```vb
# Mostrar instantánea buff bar
#
# Devuelve una instantánea buff icons del carácter actual.
#
# Líneas Array de formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 para
# Timer=uint.MaxValue; de lo contrario, max(0,Timer-Time.Ticks). Sin caracteres/iconos: matriz
# vacía.

SUB Main()
    # Cada línea contiene type, graphic, el resto del temporizador y texto.

    # Cada línea contiene type, graphic, el resto del temporizador y texto.
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cada línea contiene type, graphic, el resto del temporizador y texto.

### Número de buffs conocidos

```vb
# Número de buffs conocidos
#
# Devuelve una instantánea buff icons del carácter actual.
#
# Líneas Array de formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 para
# Timer=uint.MaxValue; de lo contrario, max(0,Timer-Time.Ticks). Sin caracteres/iconos: matriz
# vacía.

SUB Main()
    # El tamaño refleja los iconos del cliente actual.

    # El tamaño refleja los iconos del cliente actual.
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El tamaño refleja los iconos del cliente actual.

### Tiro fresco tras un descanso

```vb
# Tiro fresco tras un descanso
#
# Devuelve una instantánea buff icons del carácter actual.
#
# Líneas Array de formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 para
# Timer=uint.MaxValue; de lo contrario, max(0,Timer-Time.Ticks). Sin caracteres/iconos: matriz
# vacía.

SUB Main()
    # La nueva llamada vuelve a leer el conjunto actual; la antigua matriz sigue siendo una
    # instantánea.

    # La nueva llamada vuelve a leer el conjunto actual; la antigua matriz sigue siendo una instantánea.
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La nueva llamada vuelve a leer el conjunto actual; la antigua matriz sigue siendo una instantánea.

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
