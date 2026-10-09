# UO.WaitTargetLast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Prepara una respuesta para el siguiente servidor de destino mediante el alias lasttarget.

## Sintaxis exacta

```text
UO.WaitTargetLast() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

## Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitTargetLast

Prepara una respuesta para el siguiente servidor de destino mediante el alias lasttarget.

Formularios registrados:
```text
UO.WaitTargetLast() -> Unit
```

El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.

Fragmento probado C#:
```csharp
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetLast`.

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Prepara el objetivo

```vb
# Prepara el objetivo
#
# Prepara una respuesta para el siguiente servidor de destino mediante el alias lasttarget.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # No hay argumentos; Se utiliza lasttarget.
    # El comando no abre la mira ni realiza la acción en sí.

    UO.WaitTargetLast()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; Se utiliza lasttarget.
- El comando no abre la mira ni realiza la acción en sí.

### Comprobar la presencia del objeto seleccionado.

```vb
# Comprobar la presencia del objeto seleccionado.
#
# Prepara una respuesta para el siguiente servidor de destino mediante el alias lasttarget.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # lasttarget debe resolverse con el personaje cargado para esta habilidad.
    # La verificación Exists elimina el objeto desconocido; Seleccionar el tipo de objeto y la validez de la habilidad.
    # siguen siendo condiciones de guión.

    IF UO.Exists('lasttarget') THEN
        UO.CancelWaitTarget()
        UO.WaitTargetLast()
        UO.UseSkill('Anatomy')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lasttarget debe resolverse con el personaje cargado para esta habilidad.
- La verificación Exists elimina el objeto desconocido; la elección del tipo de objeto y la validez de la habilidad siguen siendo condiciones del guión.

### Cancelar un objetivo preparado

```vb
# Cancelar un objetivo preparado
#
# Prepara una respuesta para el siguiente servidor de destino mediante el alias lasttarget.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # IsWaitTargetActive comprueba la cola de respuestas.
    # CancelWaitTarget elimina la preparación sin cerrar el alcance personalizado ya abierto.

    UO.WaitTargetLast()
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- IsWaitTargetActive comprueba la cola de respuestas.
- CancelWaitTarget elimina la preparación sin cerrar el alcance personalizado ya abierto.

---

[ru](API-UO-WaitTargetLast) · [en](API-UO-WaitTargetLast-en) · [uk](API-UO-WaitTargetLast-uk) · [de](API-UO-WaitTargetLast-de) · [fr](API-UO-WaitTargetLast-fr) · [it](API-UO-WaitTargetLast-it) · [es](API-UO-WaitTargetLast-es) · [zh-tw](API-UO-WaitTargetLast-zh-tw) · [ja](API-UO-WaitTargetLast-ja) · [ko](API-UO-WaitTargetLast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
