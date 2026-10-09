# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda el nombre alias serial en el estado runtime.

## Sintaxis exacta

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## Parámetros

- `name` — El nombre alias como texto, mayúsculas y minúsculas es procesado por el diccionario Objects.
- `object` — Serial/alias vía Arg/GetObject. Nombre y serial van en ese orden.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a state.Objects.Set(Text(0),Arg(1)). No hay opción interactiva; no se verifica la existencia de serial.
- Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones en defaults. En llamadas posteriores, alias se vuelve a habilitar.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Guarda el nombre alias serial en el estado runtime.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones en defaults. En llamadas posteriores, alias se vuelve a habilitar.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Guarda el nombre alias serial en el estado runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Guarda el nombre alias serial en el estado runtime.

    # Guarda el nombre alias serial en el estado runtime.
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda el nombre alias serial en el estado runtime.

### Opción explícita

```vb
# Opción explícita
#
# Guarda el nombre alias serial en el estado runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias llama a state.Objects.Set(Text(0),Arg(1)). Selección interactiva
    # no; no se comprueba la existencia de serial.

    # ExecuteLegacyManualAlias llama a state.Objects.Set(Text(0),Arg(1)). No hay opción interactiva; no se verifica la existencia de serial.
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias llama a state.Objects.Set(Text(0),Arg(1)). No hay opción interactiva; no se verifica la existencia de serial.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Guarda el nombre alias serial en el estado runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones en defaults. cuando
    # Las llamadas posteriores a alias se habilitan nuevamente.

    # Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones en defaults. En llamadas posteriores, alias se vuelve a habilitar.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones en defaults. En llamadas posteriores, alias se vuelve a habilitar.

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
