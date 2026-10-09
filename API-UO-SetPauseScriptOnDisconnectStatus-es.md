# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia la regla para que los scripts se detengan cuando se pierde la conexión.

## Sintaxis exacta

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## Parámetros

- `Value` — 0 se apaga; cualquier número entero distinto de cero incluye.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- SetPauseScriptOnDisconnectStatus establece _manager.PauseScriptsOnDisconnect = enabled != 0. Los scripts que ya se están ejecutando no reciben el comando PauseResumeScript aquí.
- Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Cambia la regla para que los scripts se detengan cuando se pierde la conexión.

SetPauseScriptOnDisconnectStatus establece _manager.PauseScriptsOnDisconnect = enabled != 0. Los scripts que ya se están ejecutando no reciben el comando PauseResumeScript aquí.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus establece _manager.PauseScriptsOnDisconnect = enabled != 0. Los scripts que ya se están ejecutando no reciben el comando PauseResumeScript aquí.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetPauseScriptOnDisconnectStatus`.

Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cambia la regla para que los scripts se detengan cuando se pierde la conexión.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia la regla para que los scripts se detengan cuando se pierde la conexión.

    # Cambia la regla para que los scripts se detengan cuando se pierde la conexión.
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia la regla para que los scripts se detengan cuando se pierde la conexión.

### Opción explícita

```vb
# Opción explícita
#
# Cambia la regla para que los scripts se detengan cuando se pierde la conexión.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # SetPauseScriptOnDisconnectStatus establece _manager.PauseScriptsOnDisconnect = enabled != 0. Ya
    # Los scripts en ejecución no reciben el comando PauseResumeScript aquí.

    # SetPauseScriptOnDisconnectStatus establece _manager.PauseScriptsOnDisconnect = enabled != 0. Los scripts que ya se están ejecutando no reciben el comando PauseResumeScript aquí.
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- SetPauseScriptOnDisconnectStatus establece _manager.PauseScriptsOnDisconnect = enabled != 0. Los scripts que ya se están ejecutando no reciben el comando PauseResumeScript aquí.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cambia la regla para que los scripts se detengan cuando se pierde la conexión.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no es
    # confirma el procesamiento por parte del servidor.

    # Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode se pasa como un argumento separado
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
