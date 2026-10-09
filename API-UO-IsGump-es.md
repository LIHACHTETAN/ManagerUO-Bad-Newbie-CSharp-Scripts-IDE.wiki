# UO.IsGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba si hay al menos un servidor activo.

## Sintaxis exacta

```text
UO.IsGump() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer — 1, si la lista no está vacía; 0 si está vacío. Esta es una señal de disponibilidad, no del número de ventanas.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba si hay al menos un servidor activo.

Formularios registrados:
```text
UO.IsGump() -> Integer
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpCount`.

Integer — 1, si la lista no está vacía; 0 si está vacío. Esta es una señal de disponibilidad, no del número de ventanas.


## Ejemplos

### lectura condicional

```vb
# lectura condicional
#
# Comprueba si hay al menos un servidor activo.
#
# Integer — 1, si la lista no está vacía; 0 si está vacío. Esta es una señal de disponibilidad, no del número de ventanas.

SUB Main()
    # No hay argumentos. GetGumpInfo(0) lee el primer elemento y puede devolver una matriz vacía si la ventana
    # ya cerrado.

    IF UO.IsGump() THEN
        VAR info = UO.GetGumpInfo(0)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos. GetGumpInfo(0) lee el primer elemento y puede devolver una matriz vacía si la ventana ya se ha cerrado.

### Distinguir entre cantidad y disponibilidad

```vb
# Distinguir entre cantidad y disponibilidad
#
# Comprueba si hay al menos un servidor activo.
#
# Integer — 1, si la lista no está vacía; 0 si está vacío. Esta es una señal de disponibilidad, no del número de ventanas.

SUB Main()
    # Con tres ventanas estables present=1, count=3.

    VAR present = UO.IsGump()
    VAR count = UO.GetGumpsCount()
    UO.Print(STR(present) + '/' + STR(count))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Con tres ventanas estables present=1, count=3.

### Espera limitada

```vb
# Espera limitada
#
# Comprueba si hay al menos un servidor activo.
#
# Integer — 1, si la lista no está vacía; 0 si está vacío. Esta es una señal de disponibilidad, no del número de ventanas.

SUB Main()
    # No espere más de aproximadamente 3000 ms, verifique cada 50 ms. Los shows finales de present
    # estado después de esperar.

    VAR started = Now()
    WHILE UO.IsGump() = 0 AND Now() - started < 3000
        WAIT(50)
    WEND
    VAR present = UO.IsGump()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No espere más de aproximadamente 3000 ms, verifique cada 50 ms. El present final muestra el estado después de la espera.

---

[ru](API-UO-IsGump) · [en](API-UO-IsGump-en) · [uk](API-UO-IsGump-uk) · [de](API-UO-IsGump-de) · [fr](API-UO-IsGump-fr) · [it](API-UO-IsGump-it) · [es](API-UO-IsGump-es) · [zh-tw](API-UO-IsGump-zh-tw) · [ja](API-UO-IsGump-ja) · [ko](API-UO-IsGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
