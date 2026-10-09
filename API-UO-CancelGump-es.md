# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cierra el servidor seleccionado gump a través de un solucionador compatible CloseSimpleGump.

## Sintaxis exacta

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## Parámetros

- `gumpId` — Opcional Integer/valor numérico. El solucionador primero busca un server/local serial coincidente y luego el índice del servidor gump. Sin argumento, se pasa -1 y se selecciona el último gump.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Un argumento denominado gumpId no garantiza buscar solo ID. CloseGumpUnsafe para el servidor gump envía el botón 0 y luego elimina la ventana local. Si no se encuentra gump, no se realiza ninguna acción. Este no es CancelMenu, ni está borrando el WaitGump pendiente.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Cierra el servidor seleccionado gump a través de un solucionador CloseSimpleGump compatible. En esta etapa se llama `CloseSimpleGump`. Un argumento denominado gumpId no garantiza buscar solo ID. CloseGumpUnsafe para el servidor gump envía el botón 0 y luego elimina la ventana local. Si no se encuentra gump, no se realiza ninguna acción. Este no es CancelMenu, ni está borrando el WaitGump pendiente.

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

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

#### 3. ResolveGumpUnsafe

El método `ResolveGumpUnsafe` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

El método `CloseGumpUnsafe` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CloseGumpUnsafe`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Cerrar último gump

```vb
# Cerrar último gump
#
# Cierra el servidor seleccionado gump a través de un solucionador compatible CloseSimpleGump.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El formulario sin argumento selecciona el último servidor disponible gump.

    # El formulario sin argumento selecciona el último servidor disponible gump.
    UO.CancelGump()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El formulario sin argumento selecciona el último servidor disponible gump.

### Cerrar gump por conocido ID

```vb
# Cerrar gump por conocido ID
#
# Cierra el servidor seleccionado gump a través de un solucionador compatible CloseSimpleGump.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Se utiliza el ID real del primer gump; la lista puede cambiar entre llamadas.

    # Se utiliza el ID real del primer gump; la lista puede cambiar entre llamadas.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se utiliza el ID real del primer gump; la lista puede cambiar entre llamadas.

### Último índice explícito

```vb
# Último índice explícito
#
# Cierra el servidor seleccionado gump a través de un solucionador compatible CloseSimpleGump.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El valor -1 selecciona explícitamente el último gump en el solucionador.

    # El valor -1 selecciona explícitamente el último gump en el solucionador.
    UO.CancelGump(-1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor -1 selecciona explícitamente el último gump en el solucionador.

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
