# UO.GetGumpSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee serial de la instancia/propietario de la ventana por índice de gump del servidor.

## Sintaxis exacta

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```

## Parámetros

- `GumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar.

## Devuelve

Integer - 32-bit serial de la instancia/propietario de la ventana. 0 es un índice no válido (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de un artículo ni un índice.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Para un par coincidente serial/GumpID, utilice un GetGumpInfo: campos info[0] y info[1].

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee serial de la instancia/propietario de la ventana por índice de gump del servidor. En esta etapa se llama `GetGumpSerial`. Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista. Para un par serial/GumpID coincidente, utilice un GetGumpInfo: campos info[0] y info[1].

```csharp
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetGumpSerial

El método `GetGumpSerial` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpSerial`.

Resultado del comando externo: Integer - 32-bit serial de la instancia/propietario de la ventana. 0 es un índice no válido (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de un artículo ni un índice.


## Ejemplos

### Mostrar ID a hex

```vb
# Mostrar ID a hex
#
# Lee serial de la instancia/propietario de la ventana por índice de gump del servidor.
#
# Integer - 32-bit serial de la instancia/propietario de la ventana. 0 es un índice no válido
# (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más
# significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de
# un artículo ni un índice.

SUB Main()
    # 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del
    # Integer negativo.

    # 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del Integer negativo.
    VAR value = UO.GetGumpSerial(0)
    UO.Print(Hex(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es el primer índice de la lista de servidores. Hex almacena la representación de bits del Integer negativo.

### Leer campo de la instantánea

```vb
# Leer campo de la instantánea
#
# Lee serial de la instancia/propietario de la ventana por índice de gump del servidor.
#
# Integer - 32-bit serial de la instancia/propietario de la ventana. 0 es un índice no válido
# (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más
# significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de
# un artículo ni un índice.

SUB Main()
    # El campo [0] contiene serial de la instancia/propietario de la ventana; la instantánea
    # contiene simultáneamente tanto ID como elementos de ventana.

    # El campo [0] contiene serial de la instancia/propietario de la ventana; la instantánea contiene simultáneamente tanto ID como elementos de ventana.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[0]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El campo [0] contiene serial de la instancia/propietario de la ventana; la instantánea contiene simultáneamente tanto ID como elementos de ventana.

### Límite de la lista de verificación

```vb
# Límite de la lista de verificación
#
# Lee serial de la instancia/propietario de la ventana por índice de gump del servidor.
#
# Integer - 32-bit serial de la instancia/propietario de la ventana. 0 es un índice no válido
# (serial=0 también puede estar presente en la propia ventana). Cuando se establece el bit más
# significativo, Integer es negativo: use Hex(value) para visualización. Este no es el type de
# un artículo ni un índice.

SUB Main()
    # Con una lista inmutable, count está después del último índice, por lo que missing=0. El último
    # índice válido es count-1.

    # Con una lista inmutable, count está después del último índice, por lo que missing=0. El último índice válido es count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpSerial(count)
    UO.Print(Hex(missing))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Con una lista inmutable, count está después del último índice, por lo que missing=0. El último índice válido es count-1.

---

[ru](API-UO-GetGumpSerial) · [en](API-UO-GetGumpSerial-en) · [uk](API-UO-GetGumpSerial-uk) · [de](API-UO-GetGumpSerial-de) · [fr](API-UO-GetGumpSerial-fr) · [it](API-UO-GetGumpSerial-it) · [es](API-UO-GetGumpSerial-es) · [zh-tw](API-UO-GetGumpSerial-zh-tw) · [ja](API-UO-GetGumpSerial-ja) · [ko](API-UO-GetGumpSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
