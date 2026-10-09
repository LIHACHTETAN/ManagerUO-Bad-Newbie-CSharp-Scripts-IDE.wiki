# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Siempre rechaza un intento de cerrar Windows desde el script.

## Sintaxis exacta

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## Parámetros

- `state` — El argumento Legacy se almacena en la firma, pero no se utiliza: se bloquea cualquier llamada.

## Devuelve

Sin resultado normal: NativeSubrutineException con mensaje "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Comportamiento

- ExecuteLegacyManualAlias inmediatamente genera una excepción. No se realiza ningún apagado, reinicio o inicio de un proceso externo.
- Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. No pueden utilizarse como condición para un cierre exitoso.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Siempre rechaza un intento de cerrar Windows desde el script.

Sin resultado normal: NativeSubrutineException con mensaje "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. No pueden utilizarse como condición para un cierre exitoso.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Siempre rechaza un intento de cerrar Windows desde el script.
#
# No hay ningún resultado normal: NativeSubrutineException con el mensaje "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Siempre rechaza un intento de cerrar Windows desde el script.

    # Siempre rechaza un intento de cerrar Windows desde el script.
    UO.ShutdownWindows(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Siempre rechaza un intento de cerrar Windows desde el script.

### Opción explícita

```vb
# Opción explícita
#
# Siempre rechaza un intento de cerrar Windows desde el script.
#
# No hay ningún resultado normal: NativeSubrutineException con el mensaje "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias inmediatamente genera una excepción. Sin apagado, sin reinicio, sin inicio
    # no se está ejecutando ningún proceso externo.

    # ExecuteLegacyManualAlias inmediatamente genera una excepción. No se realiza ningún apagado, reinicio o inicio de un proceso externo.
    UO.ShutdownWindows(1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias inmediatamente genera una excepción. No se realiza ningún apagado, reinicio o inicio de un proceso externo.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Siempre rechaza un intento de cerrar Windows desde el script.
#
# No hay ningún resultado normal: NativeSubrutineException con el mensaje "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. Su
    # no se puede utilizar como condición para un apagado exitoso.

    # Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. No pueden utilizarse como condición para un cierre exitoso.
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. No pueden utilizarse como condición para un cierre exitoso.

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
