# UO.FilterSpeech

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Habilita o deshabilita el filtro de voz del cliente.

## Sintaxis exacta

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
```

## Parámetros

- `enabled` — Valor opcional: sin argumento, el filtro está habilitado; 0 se apaga, Integer distinto de cero se enciende.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Escribe el indicador normalizado en runtime state y lo pasa al administrador. El filtro afecta el procesamiento del cliente; los eventos del servidor y otras configuraciones de registro permanecen separados.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Habilita o deshabilita el filtro de voz del cliente. En esta etapa se llama `SetSpeechFilter`. El estado de `SpeechFilter` es leído o cambiado. Escribe el indicador normalizado en runtime state y lo pasa al administrador. El filtro afecta el procesamiento del cliente; los eventos del servidor y otras configuraciones de registro permanecen separados.

```csharp
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SetSpeechFilter

El método `SetSpeechFilter` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `SetSpeechFilter`.

```csharp
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetSpeechFilter`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Habilitar sin argumento

```vb
# Habilitar sin argumento
#
# Habilita o deshabilita el filtro de voz del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Un número cero de argumentos significa incluir, no leer.

    # Un número cero de argumentos significa incluir, no leer.
    UO.FilterSpeech()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un número cero de argumentos significa incluir, no leer.

### Apagar

```vb
# Apagar
#
# Habilita o deshabilita el filtro de voz del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El 0 explícito desactiva el filtro del cliente.

    # El 0 explícito desactiva el filtro del cliente.
    UO.FilterSpeech(0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El 0 explícito desactiva el filtro del cliente.

### Encender y luego apagar

```vb
# Encender y luego apagar
#
# Habilita o deshabilita el filtro de voz del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El filtro se enciende y claramente vuelve al estado apagado.

    # El filtro se enciende y claramente vuelve al estado apagado.
    UO.FilterSpeech(1)
    UO.FilterSpeech(0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El filtro se enciende y claramente vuelve al estado apagado.

---

[ru](API-UO-FilterSpeech) · [en](API-UO-FilterSpeech-en) · [uk](API-UO-FilterSpeech-uk) · [de](API-UO-FilterSpeech-de) · [fr](API-UO-FilterSpeech-fr) · [it](API-UO-FilterSpeech-it) · [es](API-UO-FilterSpeech-es) · [zh-tw](API-UO-FilterSpeech-zh-tw) · [ja](API-UO-FilterSpeech-ja) · [ko](API-UO-FilterSpeech-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
