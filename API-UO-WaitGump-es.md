# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Registra una secuencia ordenada de respuestas únicas a botones. El script continúa inmediatamente; una ventana ausente no lo bloquea durante 30 segundos.

## Sintaxis exacta

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## Parámetros

- `triggerId` — Integer ButtonID o String numérica. Una cadena puede contener una secuencia separada por | o comas. Las formas con 2..16 argumentos también admiten matrices y secuencias anidadas. Todos los ID se analizan antes de registrar. Una secuencia vacía, más de 256 botones pendientes en el cliente o más de 32 niveles causan un error sin registro parcial.
- `Value` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger1` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger2` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger3` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger4` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger5` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger6` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger7` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger8` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger9` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger10` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger11` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger12` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger13` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger14` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger15` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.
- `trigger16` — Elemento de secuencia: Integer ButtonID, String numérica, cadena separada por |/comas o Array de esos elementos. De izquierda a derecha con los límites de triggerId. Value nombra el único parámetro Any, que también admite una matriz.

## Devuelve

Unit — no devuelve ningún valor: ni éxito, ni valor nuevo, ni confirmación del servidor.

## Comportamiento

- Exige un botón Activate real con el ButtonID solicitado; ignora cambios de página y ventanas ajenas. Los ID posteriores no adelantan al primero pendiente. Como máximo una respuesta por ventana y recepción de diseño. Un diseño reconstruido puede reutilizar el mismo objeto ventana.
- Otro WaitGump del mismo script amplía su secuencia pendiente. No filtra por GumpID: use NumGumpButton o SendGumpSelect para elegir con precisión. ButtonID=0 requiere un botón Activate real con ID 0; no cierra cualquier ventana.
- El final normal de una rutina conserva sus acciones. Cancelar su propietario o Terminate con su nombre las elimina; TerminateAll elimina todas, incluidas las de rutinas terminadas. Cambiar de mundo vacía la cola. No se guardan en el perfil.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitGump

Registra una secuencia de respuestas únicas a los botones. El script continúa ejecutándose inmediatamente; la ausencia de una ventana no provoca un retraso de 30 segundos.

Formularios registrados:
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

Busca un botón real Activate con el ButtonID deseado; Se omiten los botones para cambiar de página y ventana sin el botón requerido. Los ID posteriores no pasan por alto el primero en espera. Para una entrega de marcado, no más de una respuesta en una ventana. El marcado actualizado puede utilizar el mismo objeto de ventana.

Fragmento probado C#:
```csharp
public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                    .Select(value => new InjectionValue(value.Trim())).ToArray();
                CompactWaitGump(chain);
                return;
            }
            WaitGump(NumberConversions.ToInt(triggerId));
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitGump`.

#### 2. WaitGump

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El siguiente WaitGump del mismo script completa su secuencia pendiente. La búsqueda no se limita a GumpID: para una selección precisa utilice NumGumpButton o SendGumpSelect. ButtonID=0 solo funcionará con un botón existente Activate con ID 0; Este no es un cierre universal.

Fragmento probado C#:
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitGump`.

#### 3. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La finalización normal del procedimiento ahorra la espera. Cancelar al propietario o Terminate con su nombre elimina sus expectativas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

Fragmento probado C#:
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 4. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La finalización normal del procedimiento ahorra la espera. Cancelar al propietario o Terminate con su nombre elimina sus expectativas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

Fragmento probado C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 5. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La finalización normal del procedimiento ahorra la espera. Cancelar al propietario o Terminate con su nombre elimina sus expectativas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

Fragmento probado C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 6. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La finalización normal del procedimiento ahorra la espera. Cancelar al propietario o Terminate con su nombre elimina sus expectativas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

Fragmento probado C#:
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 7. CompactWaitGump

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La finalización normal del procedimiento ahorra la espera. Cancelar al propietario o Terminate con su nombre elimina sus expectativas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

Fragmento probado C#:
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CompactWaitGump`.

#### 8. WaitGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La finalización normal del procedimiento ahorra la espera. Cancelar al propietario o Terminate con su nombre elimina sus expectativas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

Fragmento probado C#:
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitGumpSelect`.

Unit: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.


## Ejemplos

### Una respuesta

```vb
# Una respuesta
#
# Registra una secuencia ordenada de respuestas únicas a botones. El script continúa
# inmediatamente; una ventana ausente no lo bloquea durante 30 segundos.
#
# Unit — no devuelve ningún valor: ni éxito, ni valor nuevo, ni confirmación del servidor.

SUB Main()
    # 100 es el ButtonID de respuesta. WaitGump lo registra antes de UseObject; continuar el script
    # no demuestra confirmación del servidor.

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 100 es el ButtonID de respuesta. WaitGump lo registra antes de UseObject; continuar el script no demuestra confirmación del servidor.

### Varios pasos

```vb
# Varios pasos
#
# Registra una secuencia ordenada de respuestas únicas a botones. El script continúa
# inmediatamente; una ventana ausente no lo bloquea durante 30 segundos.
#
# Unit — no devuelve ningún valor: ni éxito, ni valor nuevo, ni confirmación del servidor.

SUB Main()
    # 7, 22 y 1 son ButtonID de formularios sucesivos, comprobados en ese orden. El número de
    # argumentos no es un retardo; se registra toda la secuencia.

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 7, 22 y 1 son ButtonID de formularios sucesivos, comprobados en ese orden. El número de argumentos no es un retardo; se registra toda la secuencia.

### Cancelar esperas

```vb
# Cancelar esperas
#
# Registra una secuencia ordenada de respuestas únicas a botones. El script continúa
# inmediatamente; una ventana ausente no lo bloquea durante 30 segundos.
#
# Unit — no devuelve ningún valor: ni éxito, ni valor nuevo, ni confirmación del servidor.

SUB Main()
    # La cadena 7|22|1 describe la misma secuencia. TerminateAll borra todas las acciones gump
    # pendientes y detiene todas las rutinas; su efecto es global.

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La cadena 7|22|1 describe la misma secuencia. TerminateAll borra todas las acciones gump pendientes y detiene todas las rutinas; su efecto es global.

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
