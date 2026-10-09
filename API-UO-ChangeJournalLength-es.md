# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia el límite del historial de registro del cliente que se conserva.

## Sintaxis exacta

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## Parámetros

- `newLength` — Número de registros para convertir a Integer. Runtime limita desde abajo hasta 1; Límites JournalManager desde arriba Constants.MAX_JOURNAL_HISTORY_COUNT.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Guarda state.JournalLength y luego llama a SetJournalLength. JournalManager reduce el historial existente eliminando las entradas más antiguas hasta el nuevo límite. Las entradas filtradas y la visualización de registros son mecanismos separados.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Cambia el límite del historial de registro del cliente que se conserva. En esta etapa se llama `SetJournalLength`. El estado de `JournalLength` es leído o cambiado. Guarda state.JournalLength, luego llama a SetJournalLength. JournalManager reduce el historial existente eliminando las entradas más antiguas hasta el nuevo límite. Las entradas filtradas y la visualización de registros son mecanismos separados.

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

El método `SetJournalLength` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `SetJournalLength`.

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetJournalLength`.

#### 3. SetYokoHistoryLimit

El método `SetYokoHistoryLimit` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; función `SetYokoHistoryLimit`.

#### 4. SetJournalLength

El método `SetJournalLength` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `SetJournalLength`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Historial en registros 100

```vb
# Historial en registros 100
#
# Cambia el límite del historial de registro del cliente que se conserva.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El nuevo límite limita la cantidad de registros guardados.

    # El nuevo límite limita la cantidad de registros guardados.
    UO.ChangeJournalLength(100)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El nuevo límite limita la cantidad de registros guardados.

### Historia mínima

```vb
# Historia mínima
#
# Cambia el límite del historial de registro del cliente que se conserva.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Cuando se reduce el límite, se eliminan las entradas antiguas.

    # Cuando se reduce el límite, se eliminan las entradas antiguas.
    UO.ChangeJournalLength(1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cuando se reduce el límite, se eliminan las entradas antiguas.

### Entrada cero

```vb
# Entrada cero
#
# Cambia el límite del historial de registro del cliente que se conserva.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El cero se normaliza a 1 en lugar de borrar el registro.

    # El cero se normaliza a 1 en lugar de borrar el registro.
    UO.ChangeJournalLength(0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El cero se normaliza a 1 en lugar de borrar el registro.

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
