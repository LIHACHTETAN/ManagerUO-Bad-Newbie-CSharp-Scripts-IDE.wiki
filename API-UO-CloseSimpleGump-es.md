# UO.CloseSimpleGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cierra localmente un servidor gump que puede cerrarse mediante un índice estricto.

## Sintaxis exacta

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```

## Parámetros

- `GumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar.

## Devuelve

Unit: no devuelve nada. El resultado no puede interpretarse como confirmación del servidor o de Boolean.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Un índice no válido y NoClose no cambian nada. El comando no envía la respuesta del botón al servidor. Para esta respuesta, utilice SendGumpSelect.
- El cierre modifica la lista y los índices. Para un cierre masivo, recorra la lista desde el último índice hasta el primero.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Cierra localmente un servidor gump que puede cerrarse mediante un índice estricto. En esta etapa se llama `CloseSimpleGump`. Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista. Un índice no válido y NoClose no cambian nada. El comando no envía la respuesta del botón al servidor. Para esta respuesta, utilice SendGumpSelect. El cierre modifica la lista y los índices. Para un cierre masivo, recorra la lista desde el último índice hasta el primero.

```csharp
case "closesimplegump":
                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));
                    else bridge.CloseSimpleGump(Arg(0));
                    return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. CloseSimpleGump

El método `CloseSimpleGump` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CloseSimpleGump`.

Resultado del comando externo: Unit - no devuelve nada. El resultado no puede interpretarse como confirmación del servidor o de Boolean.


## Ejemplos

### Cerrar la primera ventana

```vb
# Cerrar la primera ventana
#
# Cierra localmente un servidor gump que puede cerrarse mediante un índice estricto.
#
# Unit: no devuelve nada. El resultado no puede interpretarse como confirmación del servidor o
# de Boolean.

SUB Main()
    # 0 es un índice, no ID. Si la ventana prohíbe cerrarse, permanece abierta.

    # 0 es un índice, no ID. Si la ventana prohíbe cerrarse, permanece abierta.
    UO.CloseSimpleGump(0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es un índice, no ID. Si la ventana prohíbe cerrarse, permanece abierta.

### Cerrar todas las ventanas habilitadas

```vb
# Cerrar todas las ventanas habilitadas
#
# Cierra localmente un servidor gump que puede cerrarse mediante un índice estricto.
#
# Unit: no devuelve nada. El resultado no puede interpretarse como confirmación del servidor o
# de Boolean.

SUB Main()
    # El recorrido inverso reduce el impacto de los cambios de índice posteriores al cierre. Al
    # abrir nuevas ventanas en paralelo, consulte la lista nuevamente.

    # El recorrido inverso reduce el impacto de los cambios de índice posteriores al cierre. Al abrir nuevas ventanas en paralelo, consulte la lista nuevamente.
    VAR i = UO.GetGumpsCount() - 1
    WHILE i >= 0
        UO.CloseSimpleGump(i)
        i = i - 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El recorrido inverso reduce el impacto de los cambios de índice posteriores al cierre. Al abrir nuevas ventanas en paralelo, consulte la lista nuevamente.

### Guardar información antes de cerrar

```vb
# Guardar información antes de cerrar
#
# Cierra localmente un servidor gump que puede cerrarse mediante un índice estricto.
#
# Unit: no devuelve nada. El resultado no puede interpretarse como confirmación del servidor o
# de Boolean.

SUB Main()
    # info[1] - GumpID guardado. La acción no devuelve nada, por lo que el resultado no se asigna a
    # la variable.

    # info[1] - GumpID guardado. La acción no devuelve nada, por lo que el resultado no se asigna a la variable.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.CloseSimpleGump(0)
        UO.Print(Hex(info[1]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- info[1] - GumpID guardado. La acción no devuelve nada, por lo que el resultado no se asigna a la variable.

---

[ru](API-UO-CloseSimpleGump) · [en](API-UO-CloseSimpleGump-en) · [uk](API-UO-CloseSimpleGump-uk) · [de](API-UO-CloseSimpleGump-de) · [fr](API-UO-CloseSimpleGump-fr) · [it](API-UO-CloseSimpleGump-it) · [es](API-UO-CloseSimpleGump-es) · [zh-tw](API-UO-CloseSimpleGump-zh-tw) · [ja](API-UO-CloseSimpleGump-ja) · [ko](API-UO-CloseSimpleGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
