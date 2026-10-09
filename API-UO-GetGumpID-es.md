# UO.GetGumpID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el identificador de tipo de ventana GumpID del índice de gump del servidor.

## Sintaxis exacta

```text
UO.GetGumpID(GumpIndex:Any) -> Integer
```

## Parámetros

- `GumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar.

## Devuelve

Integer: identificador de bits 32 del tipo de ventana GumpID. 0 es un índice no válido (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de un artículo ni un índice.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Para un par coincidente serial/GumpID, utilice un GetGumpInfo: campos info[0] y info[1].

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el identificador de tipo de ventana GumpID del índice de gump del servidor. En esta etapa se llama `GetGumpId`. Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista. Para un par serial/GumpID coincidente, utilice un GetGumpInfo: campos info[0] y info[1].

```csharp
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetGumpId

El método `GetGumpId` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpId`.

Resultado del comando externo: Integer - Identificador de bits 32 del tipo de ventana GumpID. 0 es un índice no válido (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de un artículo ni un índice.


## Ejemplos

### Mostrar ID a hex

```vb
# Mostrar ID a hex
#
# Lee el identificador de tipo de ventana GumpID del índice de gump del servidor.
#
# Integer: identificador de bits 32 del tipo de ventana GumpID. 0 es un índice no válido
# (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más
# significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de
# un artículo ni un índice.

SUB Main()
    # 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del
    # Integer negativo.

    # 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del Integer negativo.
    VAR value = UO.GetGumpID(0)
    UO.Print(Hex(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del Integer negativo.

### Leer campo de la instantánea

```vb
# Leer campo de la instantánea
#
# Lee el identificador de tipo de ventana GumpID del índice de gump del servidor.
#
# Integer: identificador de bits 32 del tipo de ventana GumpID. 0 es un índice no válido
# (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más
# significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de
# un artículo ni un índice.

SUB Main()
    # El campo [1] contiene el identificador del tipo de ventana GumpID; la instantánea contiene
    # simultáneamente tanto ID como elementos de ventana.

    # El campo [1] contiene el identificador del tipo de ventana GumpID; la instantánea contiene simultáneamente tanto ID como elementos de ventana.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[1]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El campo [1] contiene el identificador del tipo de ventana GumpID; la instantánea contiene simultáneamente tanto ID como elementos de ventana.

### Límite de la lista de verificación

```vb
# Límite de la lista de verificación
#
# Lee el identificador de tipo de ventana GumpID del índice de gump del servidor.
#
# Integer: identificador de bits 32 del tipo de ventana GumpID. 0 es un índice no válido
# (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más
# significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de
# un artículo ni un índice.

SUB Main()
    # Con una lista inmutable, count está después del último índice, por lo que missing=0. El último
    # índice válido es count-1.

    # Con una lista inmutable, count está después del último índice, por lo que missing=0. El último índice válido es count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpID(count)
    UO.Print(Hex(missing))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Con una lista inmutable, count está después del último índice, por lo que missing=0. El último índice válido es count-1.

---

[ru](API-UO-GetGumpID) · [en](API-UO-GetGumpID-en) · [uk](API-UO-GetGumpID-uk) · [de](API-UO-GetGumpID-de) · [fr](API-UO-GetGumpID-fr) · [it](API-UO-GetGumpID-it) · [es](API-UO-GetGumpID-es) · [zh-tw](API-UO-GetGumpID-zh-tw) · [ja](API-UO-GetGumpID-ja) · [ko](API-UO-GetGumpID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
