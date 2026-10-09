# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Prepara la grabación del siguiente comando legacy UO.

## Sintaxis exacta

```text
UO.SetRec() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias borra state.RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo legacy-dispatcher, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.
- Esto no registra todas las acciones del mouse, ningún UO getters o eventos del servidor. Repite solo un comando de un legacy-dispatcher compatible. El antiguo guardado se borra inmediatamente.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.
- La grabación conserva Integer, Decimal, String, Array recursivo y Unit. Los demás Object se guardan como texto ToString; su identidad de objeto/handle no se restaura al repetir.
- RecordedAction se comparte en el perfil, pero recordNextLegacyAction/replayingLegacyAction son privados de esta instancia InjectionApiUO. Solo esta instancia graba su siguiente llamada legacy. Otro script puede borrar/repetir la grabación compartida sin consumir su indicador de espera.
- Solo está registrado SetRec() sin argumentos. Borra RecordedAction inmediatamente: remain() devuelve 0 hasta que esta instancia capture una acción legacy posterior. Preparar la grabación no crea una acción guardada. remain() lee sin consumir el indicador.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Prepara la grabación del siguiente comando legacy UO.

ExecuteLegacyManualAlias borra state.RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo legacy-dispatcher, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias borra state.RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo legacy-dispatcher, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

La grabación conserva Integer, Decimal, String, Array recursivo y Unit. Los demás Object se guardan como texto ToString; su identidad de objeto/handle no se restaura al repetir.

La grabación conserva Integer, Decimal, String, Array recursivo y Unit. Los demás Object se guardan como texto ToString; su identidad de objeto/handle no se restaura al repetir.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SerializeRecordedValue`.

#### 4. RecordedActionRemain

Solo está registrado SetRec() sin argumentos. Borra RecordedAction inmediatamente: remain() devuelve 0 hasta que esta instancia capture una acción legacy posterior. Preparar la grabación no crea una acción guardada. remain() lee sin consumir el indicador.

Solo está registrado SetRec() sin argumentos. Borra RecordedAction inmediatamente: remain() devuelve 0 hasta que esta instancia capture una acción legacy posterior. Preparar la grabación no crea una acción guardada. remain() lee sin consumir el indicador.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RecordedActionRemain`.

Esto no registra todas las acciones del mouse, ningún UO getters o eventos del servidor. Repite solo un comando de un legacy-dispatcher compatible. El antiguo guardado se borra inmediatamente.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Prepara la grabación del siguiente comando legacy UO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Prepara la grabación del siguiente comando legacy UO.

    # Prepara la grabación del siguiente comando legacy UO.
    UO.SetRec()
    UO.Light(15)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Prepara la grabación del siguiente comando legacy UO.

### Opción explícita

```vb
# Opción explícita
#
# Prepara la grabación del siguiente comando legacy UO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias borra state.RecordedAction y establece recordNextLegacyAction=true.
    # La siguiente llamada al mismo legacy-dispatcher, excepto SetRec/UseRec, serializa el nombre y los argumentos para
    # ejecuta el comando y luego borra la bandera.

    # ExecuteLegacyManualAlias borra state.RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo legacy-dispatcher, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias borra state.RecordedAction y establece recordNextLegacyAction=true. La siguiente llamada al mismo legacy-dispatcher, excepto SetRec/UseRec, serializa el nombre y los argumentos antes de ejecutar el comando y luego borra la bandera.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Prepara la grabación del siguiente comando legacy UO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Esto no registra todas las acciones del mouse, ningún UO getters o eventos del servidor. Sólo se repite
    # un comando compatible con legacy-dispatcher. El antiguo guardado se borra inmediatamente.

    # Esto no registra todas las acciones del mouse, ningún UO getters o eventos del servidor. Repite solo un comando de un legacy-dispatcher compatible. El antiguo guardado se borra inmediatamente.
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Esto no registra todas las acciones del mouse, ningún UO getters o eventos del servidor. Repite solo un comando de un legacy-dispatcher compatible. El antiguo guardado se borra inmediatamente.

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
