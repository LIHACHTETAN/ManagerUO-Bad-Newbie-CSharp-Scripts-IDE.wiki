# UO.WaitGumpEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia hasta tres campos textentry del gump actual.

## Sintaxis exacta

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```

## Parámetros

- `index` — Elemento Integer ID o índice cero, como en SetGump. Los argumentos vienen en pares: selector, value.
- `index2` — Elemento Integer ID o índice cero, como en SetGump. Los argumentos vienen en pares: selector, value.
- `index3` — Elemento Integer ID o índice cero, como en SetGump. Los argumentos vienen en pares: selector, value.
- `state` — Valor de campo vía ToString. Checkbox incluye "checked"/"true"/número distinto de cero; textentry acepta el texto.
- `text` — Valor de campo vía ToString. Checkbox incluye "checked"/"true"/número distinto de cero; textentry acepta el texto.
- `state2` — Valor de campo vía ToString. Checkbox incluye "checked"/"true"/número distinto de cero; textentry acepta el texto.
- `text2` — Valor de campo vía ToString. Checkbox incluye "checked"/"true"/número distinto de cero; textentry acepta el texto.
- `state3` — Valor de campo vía ToString. Checkbox incluye "checked"/"true"/número distinto de cero; textentry acepta el texto.
- `text3` — Valor de campo vía ToString. Checkbox incluye "checked"/"true"/número distinto de cero; textentry acepta el texto.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "textentry", selector, value) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.
- El nombre Wait no significa espera: no hay bloqueo ni cola para el futuro gump. Si falta un campo, se muestra un error. La respuesta del botón no se envía.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Cambia hasta tres campos textentry del gump actual.

ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "textentry", selector, value) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "textentry", selector, value) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.

El nombre Wait no significa espera: no hay bloqueo ni cola para el futuro gump. Si falta un campo, se muestra un error. La respuesta del botón no se envía.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

El nombre Wait no significa espera: no hay bloqueo ni cola para el futuro gump. Si falta un campo, se muestra un error. La respuesta del botón no se envía.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TrySetGumpValueUnsafe`.

El nombre Wait no significa espera: no hay bloqueo ni cola para el futuro gump. Si falta un campo, se muestra un error. La respuesta del botón no se envía.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cambia hasta tres campos textentry del gump actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia hasta tres campos textentry del gump actual.

    # Cambia hasta tres campos textentry del gump actual.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "Example")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia hasta tres campos textentry del gump actual.

### Opción explícita

```vb
# Opción explícita
#
# Cambia hasta tres campos textentry del gump actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1,
    # "textentry", selector, value). Todos los formularios registrados son argumentos 2, 4 o 6.

    # ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "textentry", selector, value) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias revisa los argumentos en pares y llama a SetGumpValue(-1, "textentry", selector, value) para cada uno. Todos los formularios registrados son argumentos 2, 4 o 6.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cambia hasta tres campos textentry del gump actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El nombre Wait no significa espera: no hay bloqueo ni cola para el futuro gump. cuando
    # En ausencia de un campo, se muestra un error. La respuesta del botón no se envía.

    # El nombre Wait no significa espera: no hay bloqueo ni cola para el futuro gump. Si falta un campo, se muestra un error. La respuesta del botón no se envía.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El nombre Wait no significa espera: no hay bloqueo ni cola para el futuro gump. Si falta un campo, se muestra un error. La respuesta del botón no se envía.

---

[ru](API-UO-WaitGumpEntry) · [en](API-UO-WaitGumpEntry-en) · [uk](API-UO-WaitGumpEntry-uk) · [de](API-UO-WaitGumpEntry-de) · [fr](API-UO-WaitGumpEntry-fr) · [it](API-UO-WaitGumpEntry-it) · [es](API-UO-WaitGumpEntry-es) · [zh-tw](API-UO-WaitGumpEntry-zh-tw) · [ja](API-UO-WaitGumpEntry-ja) · [ko](API-UO-WaitGumpEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
