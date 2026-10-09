# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina el servidor local gump cuyo ServerSerial coincide con el ID pasado.

## Sintaxis exacta

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## Parámetros

- `ID` — Integer/ID numérico gump en comparación con ServerSerial. Este no es un índice de lista, ni tampoco es local serial.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Itera a través de ServerGumpsUnsafe, toma una instantánea de todas las coincidencias y llama a Dispose. No envía el botón 0 ni el resultado del formulario al servidor. Si no hay coincidencias, nada cambia.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina el servidor local gump cuyo ServerSerial coincide con el ID pasado. En esta etapa se llama `CloseClientGump`. Itera a través de ServerGumpsUnsafe, toma una instantánea de todas las coincidencias y llama a Dispose. No envía el botón 0 ni el resultado del formulario al servidor. Si no hay coincidencias, nada cambia.

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

El método `CloseClientGump` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CloseClientGump`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Cierra el primer gump por ID

```vb
# Cierra el primer gump por ID
#
# Elimina el servidor local gump cuyo ServerSerial coincide con el ID pasado.
#
# Unit: no hay valor de retorno.

SUB Main()
    # GetGumpID proporciona server ID; CloseClientGump elimina las ventanas locales coincidentes.

    # GetGumpID proporciona server ID; CloseClientGump elimina las ventanas locales coincidentes.
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetGumpID proporciona server ID; CloseClientGump elimina las ventanas locales coincidentes.

### ID de variable

```vb
# ID de variable
#
# Elimina el servidor local gump cuyo ServerSerial coincide con el ID pasado.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Especifique ID del servidor deseado gump; no se aceptan coincidencias.

    # Especifique ID del servidor deseado gump; no se aceptan coincidencias.
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Especifique ID del servidor deseado gump; no se aceptan coincidencias.

### Volver a cerrar

```vb
# Volver a cerrar
#
# Elimina el servidor local gump cuyo ServerSerial coincide con el ID pasado.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Después del primer Dispose, el segundo cierre normalmente ya no encuentra la ventana.

    # Después del primer Dispose, el segundo cierre normalmente ya no encuentra la ventana.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después del primer Dispose, el segundo cierre normalmente ya no encuentra la ventana.

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
