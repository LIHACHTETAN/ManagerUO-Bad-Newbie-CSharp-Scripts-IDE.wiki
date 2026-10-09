# UO.GetGumpsCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el número de gumps activos del servidor.

## Sintaxis exacta

```text
UO.GetGumpsCount() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer >= 0: el número de ventanas, no el índice de la última ventana. 0: la lista está vacía.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve el número de gumps activos del servidor. En esta etapa se llama `GetGumpCount`. Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

```csharp
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

El método `GetGumpCount` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpCount`.

Resultado del comando externo: Integer >= 0: el número de ventanas, no el índice de la última ventana. 0: la lista está vacía.


## Ejemplos

### comprobar si hay ventanas

```vb
# comprobar si hay ventanas
#
# Devuelve el número de gumps activos del servidor.
#
# Integer >= 0: el número de ventanas, no el índice de la última ventana. 0: la lista está
# vacía.

SUB Main()
    # No hay argumentos. count=0 significa que no hay ventanas de servidor en la lista actual.

    # No hay argumentos. count=0 significa que no hay ventanas de servidor en la lista actual.
    VAR count = UO.GetGumpsCount()
    IF count = 0 THEN
        UO.Print('No server gumps')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos. count=0 significa que no hay ventanas de servidor en la lista actual.

### Lista ID

```vb
# Lista ID
#
# Devuelve el número de gumps activos del servidor.
#
# Integer >= 0: el número de ventanas, no el índice de la última ventana. 0: la lista está
# vacía.

SUB Main()
    # i es un índice con 0. El ID resultante identifica los tipos de ventanas, no las posiciones en
    # la lista.
    # Si las ventanas cambian durante la caminata, es necesario volver a leer la lista; count no
    # bloquea la interfaz.

    # i es un índice con 0. El ID resultante identifica los tipos de ventanas, no las posiciones en la lista.
    VAR count = UO.GetGumpsCount()
    VAR i = 0
    WHILE i < count
        UO.Print(Hex(UO.GetGumpID(i)))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- i es un índice con 0. El ID resultante identifica los tipos de ventanas, no las posiciones en la lista.
- Si las ventanas cambian durante la caminata, es necesario volver a leer la lista; count no bloquea la interfaz.

### Leer el último elemento de la lista.

```vb
# Leer el último elemento de la lista.
#
# Devuelve el número de gumps activos del servidor.
#
# Integer >= 0: el número de ventanas, no el índice de la última ventana. 0: la lista está
# vacía.

SUB Main()
    # count-1 es el último índice de la lista actual, no es una garantía de la ventana más nueva.
    # info está vacío si la ventana desapareció antes de la lectura.

    # count-1 es el último índice de la lista actual, no es una garantía de la ventana más nueva. info está vacío si la ventana desapareció antes de la lectura.
    VAR count = UO.GetGumpsCount()
    IF count > 0 THEN
        VAR info = UO.GetGumpInfo(count - 1)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- count-1 es el último índice de la lista actual, no es una garantía de la ventana más nueva. info está vacío si la ventana desapareció antes de la lectura.

---

[ru](API-UO-GetGumpsCount) · [en](API-UO-GetGumpsCount-en) · [uk](API-UO-GetGumpsCount-uk) · [de](API-UO-GetGumpsCount-de) · [fr](API-UO-GetGumpsCount-fr) · [it](API-UO-GetGumpsCount-it) · [es](API-UO-GetGumpsCount-es) · [zh-tw](API-UO-GetGumpsCount-zh-tw) · [ja](API-UO-GetGumpsCount-ja) · [ko](API-UO-GetGumpsCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
