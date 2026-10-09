# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Repite el comando legacy guardado UO.

## Sintaxis exacta

```text
UO.UseRec() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- TryDeserializeRecordedLegacyAction comprueba el prefijo YOKOREC1 y los argumentos typed. Entrada no válida/no válida: mensaje local, ninguna acción. Una entrada válida llama a ExecuteLegacyManualAlias con el nombre y los argumentos guardados.
- El indicador replayingLegacyAction protege la repetición de la escritura y es borrado por finally, incluso en caso de error. La entrada no se borra después de repetirla: se puede volver a llamar a UseRec. Los nombres/serial se resuelven según los tipos guardados y el mundo actual.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.
- La grabación conserva Integer, Decimal, String, Array recursivo y Unit. Los demás Object se guardan como texto ToString; su identidad de objeto/handle no se restaura al repetir.
- RecordedAction se comparte en el perfil, pero recordNextLegacyAction/replayingLegacyAction son privados de esta instancia InjectionApiUO. Solo esta instancia graba su siguiente llamada legacy. Otro script puede borrar/repetir la grabación compartida sin consumir su indicador de espera.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Repite el comando legacy guardado UO.

TryDeserializeRecordedLegacyAction comprueba el prefijo YOKOREC1 y los argumentos typed. Entrada no válida/no válida: mensaje local, ninguna acción. Una entrada válida llama a ExecuteLegacyManualAlias con el nombre y los argumentos guardados.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction comprueba el prefijo YOKOREC1 y los argumentos typed. Entrada no válida/no válida: mensaje local, ninguna acción. Una entrada válida llama a ExecuteLegacyManualAlias con el nombre y los argumentos guardados.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

La grabación conserva Integer, Decimal, String, Array recursivo y Unit. Los demás Object se guardan como texto ToString; su identidad de objeto/handle no se restaura al repetir.

La grabación conserva Integer, Decimal, String, Array recursivo y Unit. Los demás Object se guardan como texto ToString; su identidad de objeto/handle no se restaura al repetir.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SerializeRecordedValue`.

El indicador replayingLegacyAction protege la repetición de la escritura y es borrado por finally, incluso en caso de error. La entrada no se borra después de repetirla: se puede volver a llamar a UseRec. Los nombres/serial se resuelven según los tipos guardados y el mundo actual.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Repite el comando legacy guardado UO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Repite el comando legacy guardado UO.

    # Repite el comando legacy guardado UO.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Repite el comando legacy guardado UO.

### Opción explícita

```vb
# Opción explícita
#
# Repite el comando legacy guardado UO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # TryDeserializeRecordedLegacyAction comprueba el prefijo YOKOREC1 y los argumentos typed. No/incorrecto
    # entrada: mensaje local, ninguna acción. Una entrada válida llama
    # ExecuteLegacyManualAlias con nombre y argumentos guardados.

    # TryDeserializeRecordedLegacyAction comprueba el prefijo YOKOREC1 y los argumentos typed. Entrada no válida/no válida: mensaje local, ninguna acción. Una entrada válida llama a ExecuteLegacyManualAlias con el nombre y los argumentos guardados.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- TryDeserializeRecordedLegacyAction comprueba el prefijo YOKOREC1 y los argumentos typed. Entrada no válida/no válida: mensaje local, ninguna acción. Una entrada válida llama a ExecuteLegacyManualAlias con el nombre y los argumentos guardados.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Repite el comando legacy guardado UO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El indicador replayingLegacyAction protege la repetición contra escritura y es borrado por finally, incluso
    # en caso de error. La entrada no se borra después de repetirla: se puede volver a llamar a UseRec. Nombres/serial
    # se resuelven según los tipos guardados y el mundo actual.

    # El indicador replayingLegacyAction protege la repetición de la escritura y es borrado por finally, incluso en caso de error. La entrada no se borra después de repetirla: se puede volver a llamar a UseRec. Los nombres/serial se resuelven según los tipos guardados y el mundo actual.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El indicador replayingLegacyAction protege la repetición de la escritura y es borrado por finally, incluso en caso de error. La entrada no se borra después de repetirla: se puede volver a llamar a UseRec. Los nombres/serial se resuelven según los tipos guardados y el mundo actual.

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
