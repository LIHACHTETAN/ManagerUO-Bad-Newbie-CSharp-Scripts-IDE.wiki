# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Pide la aplicación de la virtud.

## Sintaxis exacta

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## Parámetros

- `VirtueName` — El nombre honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality no distingue entre mayúsculas y minúsculas, se eliminan los espacios exteriores o el texto decimal ID 1..8.

## Devuelve

Integer Boolean: 1 - ID válido 1..8 enviado vía Send_InvokeVirtueRequest; 0: nombre desconocido/ID no válido. Esto no es una confirmación del efecto del servidor.

## Comportamiento

- Los nombres corresponden a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Esta función utiliza int.TryParse, no conversión 0x.
- El equipo en sí no establece una meta de seguimiento ni verifica los puntos de virtud/disponibilidad; esto lo determina el servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Pide la aplicación de la virtud.

Los nombres corresponden a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Esta función utiliza int.TryParse, no conversión 0x.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

Los nombres corresponden a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Esta función utiliza int.TryParse, no conversión 0x.

Integer Boolean: 1 - ID válido 1..8 enviado vía Send_InvokeVirtueRequest; 0: nombre desconocido/ID no válido. Esto no es una confirmación del efecto del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseVirtue`.

El equipo en sí no establece una meta de seguimiento ni verifica los puntos de virtud/disponibilidad; esto lo determina el servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Pide la aplicación de la virtud.
#
# Integer Boolean: 1 - ID válido 1..8 enviado vía Send_InvokeVirtueRequest; 0—
# nombre desconocido/ID no válido. Esto no es una confirmación del efecto del servidor.

Sub Main()
    # Pide la aplicación de la virtud.

    # Pide la aplicación de la virtud.
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Pide la aplicación de la virtud.

### Opción explícita

```vb
# Opción explícita
#
# Pide la aplicación de la virtud.
#
# Integer Boolean: 1 - ID válido 1..8 enviado vía Send_InvokeVirtueRequest; 0—
# nombre desconocido/ID no válido. Esto no es una confirmación del efecto del servidor.

Sub Main()
    # Los nombres corresponden a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7, Spirituality=8. Numeric parsing esta función usa int.TryParse, no
    # Conversión 0x.

    # Los nombres corresponden a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Esta función utiliza int.TryParse, no conversión 0x.
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Los nombres corresponden a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Esta función utiliza int.TryParse, no conversión 0x.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Pide la aplicación de la virtud.
#
# Integer Boolean: 1 - ID válido 1..8 enviado vía Send_InvokeVirtueRequest; 0—
# nombre desconocido/ID no válido. Esto no es una confirmación del efecto del servidor.

Sub Main()
    # El equipo en sí no establece una meta de seguimiento ni verifica los puntos de virtud/disponibilidad; esto es
    # define el servidor.

    # El equipo en sí no establece una meta de seguimiento ni verifica los puntos de virtud/disponibilidad; esto lo determina el servidor.
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El equipo en sí no establece una meta de seguimiento ni verifica los puntos de virtud/disponibilidad; esto lo determina el servidor.

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
