# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Activa o desactiva el filtro meteorológico del cliente.

## Sintaxis exacta

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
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

Activa o desactiva el filtro meteorológico del cliente. En esta etapa se llama `SetWeatherFilter`. El estado de `WeatherFilter` es leído o cambiado. Escribe el indicador normalizado en runtime state y lo pasa al administrador. El filtro afecta el procesamiento del cliente; los eventos del servidor y otras configuraciones de registro permanecen separados.

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

El método `SetWeatherFilter` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `SetWeatherFilter`.

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetWeatherFilter`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Habilitar sin argumento

```vb
# Habilitar sin argumento
#
# Activa o desactiva el filtro meteorológico del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Un número cero de argumentos significa incluir, no leer.

    # Un número cero de argumentos significa incluir, no leer.
    UO.FilterWeather()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un número cero de argumentos significa incluir, no leer.

### Apagar

```vb
# Apagar
#
# Activa o desactiva el filtro meteorológico del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El 0 explícito desactiva el filtro del cliente.

    # El 0 explícito desactiva el filtro del cliente.
    UO.FilterWeather(0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El 0 explícito desactiva el filtro del cliente.

### Encender y luego apagar

```vb
# Encender y luego apagar
#
# Activa o desactiva el filtro meteorológico del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El filtro se enciende y claramente vuelve al estado apagado.

    # El filtro se enciende y claramente vuelve al estado apagado.
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El filtro se enciende y claramente vuelve al estado apagado.

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
