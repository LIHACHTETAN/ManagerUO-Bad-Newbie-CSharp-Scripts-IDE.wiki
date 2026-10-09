# UO.SetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Activa o desactiva la reconexión automática.

## Sintaxis exacta

```text
UO.SetARStatus(Value:Any) -> Unit
```

## Parámetros

- `Value` — 0 se apaga; cualquier número entero distinto de cero incluye.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como enabled != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.
- Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Activa o desactiva la reconexión automática.

Bridge.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como enabled != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetAutoReconnect

Bridge.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como enabled != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetAutoReconnect`.

Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Activa o desactiva la reconexión automática.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Activa o desactiva la reconexión automática.

    # Activa o desactiva la reconexión automática.
    UO.SetARStatus(1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Activa o desactiva la reconexión automática.

### Opción explícita

```vb
# Opción explícita
#
# Activa o desactiva la reconexión automática.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.SetAutoReconnect cambia la configuración de reconexión automática. El significado se interpreta.
    # como enabled != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.

    # Bridge.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como enabled != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.
    UO.SetARStatus(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como enabled != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Activa o desactiva la reconexión automática.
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
    UO.SetARStatus(mode)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.

---

[ru](API-UO-SetARStatus) · [en](API-UO-SetARStatus-en) · [uk](API-UO-SetARStatus-uk) · [de](API-UO-SetARStatus-de) · [fr](API-UO-SetARStatus-fr) · [it](API-UO-SetARStatus-it) · [es](API-UO-SetARStatus-es) · [zh-tw](API-UO-SetARStatus-zh-tw) · [ja](API-UO-SetARStatus-ja) · [ko](API-UO-SetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
