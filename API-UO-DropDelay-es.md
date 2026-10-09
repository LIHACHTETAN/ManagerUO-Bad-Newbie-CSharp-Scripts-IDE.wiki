# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o cambia el retraso GrabDelay runtime utilizado por las transferencias de artículos.

## Sintaxis exacta

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## Parámetros

- `value` — Retraso opcional en milisegundos; bridge limita a 50..10000.

## Devuelve

Sin argumento Integer con GrabDelay actual. El formulario de entrada devuelve Unit, aunque los metadatos de ambos formularios contienen Any.

## Comportamiento

- SetDropDelay y GetDropDelay utilizan State.GrabDelay. La configuración especifica el retraso de las transferencias por parte del cliente, en lugar de la confirmación de su finalización por parte del servidor.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee o cambia el retraso GrabDelay runtime utilizado por las transferencias de artículos. En esta etapa, se llama a `SetDropDelay`, `GetDropDelay`. SetDropDelay y GetDropDelay utilizan State.GrabDelay. La configuración especifica el retraso de las transferencias por parte del cliente, en lugar de la confirmación de su finalización por parte del servidor.

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

El método `SetDropDelay` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `GrabDelay` es leído o cambiado.

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetDropDelay`.

#### 3. GetDropDelay

El método `GetDropDelay` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `GrabDelay` es leído o cambiado.

```csharp
public int GetDropDelay() => State.GrabDelay;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetDropDelay`.

Resultado del comando externo: Sin argumento Integer con GrabDelay actual. El formulario de entrada devuelve Unit, aunque los metadatos de ambos formularios contienen Any.


## Ejemplos

### Retraso de lectura

```vb
# Retraso de lectura
#
# Lee o cambia el retraso GrabDelay runtime utilizado por las transferencias de artículos.
#
# Sin argumento Integer con GrabDelay actual. El formulario de entrada devuelve Unit, aunque los
# metadatos de ambos formularios contienen Any.

SUB Main()
    # La lectura devuelve milisegundos.

    # La lectura devuelve milisegundos.
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La lectura devuelve milisegundos.

### Establecer retraso

```vb
# Establecer retraso
#
# Lee o cambia el retraso GrabDelay runtime utilizado por las transferencias de artículos.
#
# Sin argumento Integer con GrabDelay actual. El formulario de entrada devuelve Unit, aunque los
# metadatos de ambos formularios contienen Any.

SUB Main()
    # La entrada establece 250 ms.

    # La entrada establece 250 ms.
    UO.DropDelay(250)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La entrada establece 250 ms.

### Borde inferior

```vb
# Borde inferior
#
# Lee o cambia el retraso GrabDelay runtime utilizado por las transferencias de artículos.
#
# Sin argumento Integer con GrabDelay actual. El formulario de entrada devuelve Unit, aunque los
# metadatos de ambos formularios contienen Any.

SUB Main()
    # El cero se limita a 50 ms, después del cual se restaura el valor anterior.

    # El cero se limita a 50 ms, después del cual se restaura el valor anterior.
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El cero se limita a 50 ms, después del cual se restaura el valor anterior.

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
