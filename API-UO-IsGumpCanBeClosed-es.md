# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.

## Sintaxis exacta

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## Parámetros

- `GumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar.

## Devuelve

Integer — 1, si la ventana existe y CanCloseWithRightClick está habilitado; de lo contrario 0. Esto no se debe al cierre o a la presencia del botón Cancel.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- NoClose prohíbe CloseSimpleGump; la capacidad de enviar ButtonID al servidor es una acción separada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.

Formularios registrados:
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

NoClose prohíbe CloseSimpleGump; la capacidad de enviar ButtonID al servidor es una acción separada.

Fragmento probado C#:
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsGumpCanBeClosed`.

Integer — 1, si la ventana existe y CanCloseWithRightClick está habilitado; de lo contrario 0. Esto no se debe al cierre o a la presencia del botón Cancel.


## Ejemplos

### Cierre condicional

```vb
# Cierre condicional
#
# Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.
#
# Integer — 1, si la ventana existe y CanCloseWithRightClick está habilitado; de lo contrario 0. Este no es el resultado
# cierre y falta de presencia del botón Cancel.

SUB Main()
    # 0: índice de ventana. La verificación y el cierre son desafíos diferentes; el índice puede cambiar entre ellos.

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0: índice de ventana. La verificación y el cierre son desafíos diferentes; el índice puede cambiar entre ellos.

### Mostrar prohibición de cierre

```vb
# Mostrar prohibición de cierre
#
# Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.
#
# Integer — 1, si la ventana existe y CanCloseWithRightClick está habilitado; de lo contrario 0. Este no es el resultado
# cierre y falta de presencia del botón Cancel.

SUB Main()
    # closable=0 para una ventana existente significa que está prohibido el cierre, no la ausencia de una ventana.

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- closable=0 para una ventana existente significa que está prohibido el cierre, no la ausencia de una ventana.

### índice no válido

```vb
# índice no válido
#
# Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.
#
# Integer — 1, si la ventana existe y CanCloseWithRightClick está habilitado; de lo contrario 0. Este no es el resultado
# cierre y falta de presencia del botón Cancel.

SUB Main()
    # -1 no es válido para este comando de índice y produce 0; Esta no es la última selección de ventana.

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- -1 no es válido para este comando de índice y produce 0; Esta no es la última selección de ventana.

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
