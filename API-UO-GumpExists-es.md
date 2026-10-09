# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la presencia de gump del servidor usando un selector o el par exacto serial/GumpID.

## Sintaxis exacta

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## Parámetros

- `id` — Forma de un argumento: numérico serial, GumpID o índice con 0. -1 no selecciona el último gump aquí.
- `firstId` — Forma de dos argumentos: 32 numérico-bit serial, incluido el Integer negativo con el bit más significativo.
- `secondId` — Forma de dos argumentos: 32 exacto-bit GumpID. 0 es el número exacto, no wildcard. Solo -1 vuelve a verificar un solo argumento firstId como serial/GumpID/index.

## Devuelve

Integer — 1, si la ventana correspondiente existe ahora; 0 en caso contrario. No devuelve índice, serial ni número de coincidencias.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El cheque no selecciona una ventana y no la reserva. El par ID se comprueba en su conjunto; ID con el bit más significativo no desactiva el filtro.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GumpExists

Comprueba la presencia de gump del servidor utilizando un selector o el par exacto serial/GumpID.

Formularios registrados:
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GumpExists`.

#### 2. GumpExists

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El cheque no selecciona una ventana y no la reserva. El par ID se comprueba en su conjunto; ID con el bit más significativo no desactiva el filtro.

Fragmento probado C#:
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GumpExists`.

#### 3. GumpExists

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El cheque no selecciona una ventana y no la reserva. El par ID se comprueba en su conjunto; ID con el bit más significativo no desactiva el filtro.

Fragmento probado C#:
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GumpExists`.

Integer — 1, si la ventana correspondiente existe ahora; 0 en caso contrario. No devuelve índice, serial ni número de coincidencias.


## Ejemplos

### Comprobar ID conocido

```vb
# Comprobar ID conocido
#
# Comprueba la presencia de gump del servidor usando un selector o el par exacto serial/GumpID.
#
# Integer — 1, si la ventana correspondiente existe ahora; 0 en caso contrario. No devuelve índice
# serial o número de coincidencias.

SUB Main()
    # 0x87654321: el GumpID o serial deseado. Un argumento no distingue entre estos espacios ID.

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x87654321: el GumpID o serial deseado. Un argumento no distingue entre estos espacios ID.

### Comprueba el par exacto

```vb
# Comprueba el par exacto
#
# Comprueba la presencia de gump del servidor usando un selector o el par exacto serial/GumpID.
#
# Integer — 1, si la ventana correspondiente existe ahora; 0 en caso contrario. No devuelve índice
# serial o número de coincidencias.

SUB Main()
    # El primer número es serial, el segundo es GumpID. Ambos son negativos en el Integer firmado, pero la comparación
    # guarda todos los bits 32.

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer número es serial, el segundo es GumpID. Ambos son negativos en Integer con signo, pero la comparación conserva todos los bits 32.

### Verifique las identificaciones guardadas

```vb
# Verifique las identificaciones guardadas
#
# Comprueba la presencia de gump del servidor usando un selector o el par exacto serial/GumpID.
#
# Integer — 1, si la ventana correspondiente existe ahora; 0 en caso contrario. No devuelve índice
# serial o número de coincidencias.

SUB Main()
    # info[0]/info[1] pertenecen a la misma imagen. exists=1 significa que el par ya está disponible; otra vez
    # una ventana abierta con el mismo par no se diferencia de la anterior.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- info[0]/info[1] pertenecen a la misma imagen. exists=1 significa que el par ya está disponible; una ventana reabierta con el mismo par no es diferente de la anterior.

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
