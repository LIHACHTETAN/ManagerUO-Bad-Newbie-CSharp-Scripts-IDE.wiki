# UO.SetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Designa un contenedor de destino para transferencias posteriores a través de Grab cuando no se especifica ningún otro contenedor en la transferencia misma. Esta es la configuración del Basic runtime actual. El equipo no recoge nada por sí mismo y no se inscribe en la transferencia automática de ningún artículo recibido.

## Sintaxis exacta

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

## Parámetros

- `container` — Contenedor Serial, su nombre guardado, "backpack" o "my". 0 cancela la asignación. Sin argumentos, se utiliza lastobject: el último objeto aplicado, no restablecido. Si el nombre no se resuelve en serial positivo, se elimina la asignación. La instalación en sí no verifica la disponibilidad del servidor ni la idoneidad del objeto para la migración.

## Devuelve

Unit: Sin valor de retorno. No puede utilizar VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) ni esperar el número 1 como confirmación. El movimiento real se realiza mediante un comando independiente, por ejemplo Grab.

## Comportamiento

- UO.SetCatchBag() y UO.SetReceivingContainer() tienen diferentes valores de formulario sin argumentos: el primero toma lastobject, el segundo restablece el contenedor.
- Restablecimiento explícito: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() o UO.SetCatchBag(0). Después del reinicio, Grab usa su mochila sin un propósito específico.
- Tener instalado serial no significa que el servidor permitirá colocar el elemento allí. La distancia, existencia y disponibilidad se comprueban durante el propio traslado.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Designa un contenedor de destino para transferencias posteriores a través de Grab cuando no se especifica ningún otro contenedor en la transferencia misma. Esta es la configuración del Basic runtime actual. El equipo no recoge nada por sí mismo y no se inscribe en la transferencia automática de ningún artículo recibido.

Formularios registrados:
```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

UO.SetCatchBag() y UO.SetReceivingContainer() tienen diferentes valores de formulario sin argumentos: el primero toma lastobject, el segundo restablece el contenedor.

Fragmento probado C#:
```csharp
case "setcatchbag":
                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Unit: Sin valor de retorno. No puede utilizar VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) ni esperar el número 1 como confirmación. El movimiento real se realiza mediante un comando independiente, por ejemplo Grab.


## Ejemplos

### Asigna explícitamente tu mochila

```vb
# Asigna explícitamente tu mochila
#
# Asigna un contenedor de destino para transferencias posteriores vía Grab cuando no hay transferencia en la transferencia misma
# Se especifica otro contenedor. Esta es la configuración del Basic runtime actual. El equipo en sí no plantea nada.
# y no se suscribe a la transferencia automática de ningún artículo recibido.
#
# Unit: Sin valor de retorno. No puedes usar VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) o esperar el número 1 como confirmación. movimiento real
# ejecutado por un comando separado, por ejemplo Grab.

SUB Main()
    # El parámetro único container recibe la cadena "backpack". Runtime lo resuelve en serial
    # tu mochila.
    # La llamada se escribe en una línea separada sin VAR result porque devuelve Unit. Mensaje Print
    # describe la configuración en lugar de confirmar la transferencia del artículo.

    VAR destination = 'backpack'
    UO.SetCatchBag(destination)
    UO.Print('Receiving container: own backpack')
    # Luego puede llamar a Grab para obtener los elementos necesarios.
    # Esta configuración en sí no mueve elementos.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El parámetro único container recibe la cadena "backpack". Runtime lo permite en serial de su mochila.
- La llamada se escribe en una línea separada sin VAR result porque devuelve Unit. El mensaje Print describe la configuración y no confirma la transferencia del artículo.

### Seleccione el último contenedor usado

```vb
# Seleccione el último contenedor usado
#
# Asigna un contenedor de destino para transferencias posteriores vía Grab cuando no hay transferencia en la transferencia misma
# Se especifica otro contenedor. Esta es la configuración del Basic runtime actual. El equipo en sí no plantea nada.
# y no se suscribe a la transferencia automática de ningún artículo recibido.
#
# Unit: Sin valor de retorno. No puedes usar VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) o esperar el número 1 como confirmación. movimiento real
# ejecutado por un comando separado, por ejemplo Grab.

SUB Main()
    # Esta sobrecarga no tiene parámetros: internamente el nombre es lastobject.
    # Los paréntesis vacíos no significan restablecer. Preseleccione un contenedor adecuado con un doble regular.
    # Haga clic en La disponibilidad de bolsas para su transporte real depende del estado actual del juego.

    # Antes de comenzar, haz doble clic en la bolsa deseada en el juego.
    # El último objeto utilizado debería ser esta bolsa.
    UO.SetCatchBag()
    UO.Print('Destination taken from lastobject')
    # Los Grab posteriores utilizan esta asignación.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Esta sobrecarga no tiene parámetros: internamente el nombre es lastobject.
- Los paréntesis vacíos no significan restablecer. Preseleccione el contenedor apropiado simplemente haciendo doble clic. La disponibilidad de bolsas para su transporte real depende del estado actual del juego.

### Establezca serial específico y luego devuelva la asignación estándar

```vb
# Establezca serial específico y luego devuelva la asignación estándar
#
# Asigna un contenedor de destino para transferencias posteriores vía Grab cuando no hay transferencia en la transferencia misma
# Se especifica otro contenedor. Esta es la configuración del Basic runtime actual. El equipo en sí no plantea nada.
# y no se suscribe a la transferencia automática de ningún artículo recibido.
#
# Unit: Sin valor de retorno. No puedes usar VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) o esperar el número 1 como confirmación. movimiento real
# ejecutado por un comando separado, por ejemplo Grab.

SUB Main()
    # En la primera llamada, container=bag contiene la cadena hex serial. 0x40001234 - ejemplo, es obligatorio
    # reemplácelo con su propio valor.
    # En segunda convocatoria, container=0 desasigna. El siguiente Grab sin un contenedor explícito
    # usa una mochila.
    # El reinicio se encuentra después del bloque de acarreo previsto. La instalación y el reinicio no regresan.
    # resultado y no mueva los objetos por sí solo.

    # Reemplaza el aproximado serial por serial de tu bolsa disponible.
    VAR bag = '0x40001234'
    UO.SetCatchBag(bag)
    UO.Print('Configured destination: ' + bag)
    # Aquí es donde van tus comandos de transferencia.
    UO.SetCatchBag(0)
    UO.Print('Destination reset to the normal backpack fallback')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- En la primera llamada, container=bag contiene la cadena hex serial. 0x40001234 es un ejemplo; necesitas reemplazarlo con tu propio valor.
- En segunda convocatoria, container=0 desasigna. El siguiente Grab sin un contenedor explícito usa una mochila.
- El reinicio se encuentra después del bloque de acarreo previsto. Configurar y restablecer no devuelven ningún resultado y no mueven elementos por sí solos.

---

[ru](API-UO-SetCatchBag) · [en](API-UO-SetCatchBag-en) · [uk](API-UO-SetCatchBag-uk) · [de](API-UO-SetCatchBag-de) · [fr](API-UO-SetCatchBag-fr) · [it](API-UO-SetCatchBag-it) · [es](API-UO-SetCatchBag-es) · [zh-tw](API-UO-SetCatchBag-zh-tw) · [ja](API-UO-SetCatchBag-ja) · [ko](API-UO-SetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
