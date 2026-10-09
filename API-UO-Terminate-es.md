# UO.Terminate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita una parada de emergencia para el procedimiento Basic. Sin argumentos, selecciona el último procedimiento en ejecución que aún no se ha detenido. Con nombre detiene todas las ejecuciones con este nombre; una clave exacta de la forma harvest.sc::Main selecciona un procedimiento específico de un archivo. Para detener todos los scripts en general, se proporciona un UO.TerminateAll() independiente.

## Sintaxis exacta

```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

## Parámetros

- `subrutineName` — Cadena opcional: nombre del procedimiento en ejecución, por ejemplo Harvest; o la clave exacta del directorio, por ejemplo harvest.sc::Main. El caso no es importante. "all" significa detener a todos y es equivalente a UO.TerminateAll(). Una cadena vacía, como ningún argumento, selecciona el último procedimiento en ejecución. Un nombre desconocido y no vacío no detiene nada.

## Devuelve

Unit: el comando no devuelve un número y no espera a que se complete el subproceso de trabajo. Ella inmediatamente solicita una cancelación. La ejecución se detiene en el siguiente cheque de cancelación; se interrumpen las pausas, los puntos de interrupción y las esperas integradas. Las acciones del servidor que ya se enviaron antes de la cancelación no se revierten.

## Comportamiento

- UO.Terminate() selecciona un procedimiento por orden de ejecución, no por nombre, línea del editor, hora de la última acción u orden de visualización. También se considera en ejecución un procedimiento pausado.
- Se seleccionan ejecuciones individuales. Las llamadas normales a SUB/FUNCTION anidados funcionan en la misma ejecución; Cuando se detiene, finaliza toda su cadena de llamadas. El comando no finaliza el cliente ni los procesos Windows.
- El objetivo local perteneciente a esta carrera se borra y la ruta automática restante se cancela. La cancelación de movimiento se realiza en el hilo del juego; si la ruta ya ha sido reemplazada por otro recorrido o usuario, el propietario anterior no la detiene. Los pasos enviados al servidor no se recuperan.
- Si crea un nuevo SUB StopLast() y llama a UO.Terminate() desde él, el propio StopLast puede ser la última ejecución. Para una tecla de acceso rápido de juego, utilice la acción macro "Basic Command" con el texto UO.Terminate(): dicha llamada se procesa directamente, sin ejecutar un procedimiento adicional.
- Para vincular, abra configuración → macros, cree una macro, seleccione la acción Basic Command, ingrese el comando, asigne un método abreviado de teclado y guarde. Para un procedimiento específico, ingrese UO.Terminate("Harvest").
- El comando permanece disponible cuando la configuración para un inicio simultáneo está habilitada. Un procedimiento cancelado libera espacio sólo después de que se haya borrado su subproceso de trabajo; Antes de esto, se omite el nuevo lanzamiento.
- La parada por nombre también cancela las correspondientes salidas pendientes. Los procedimientos completados no se modifican. El cliente informa la ausencia de un lanzamiento adecuado en el estado. Una llamada bloqueada a un complemento nativo de terceros que no admite la cancelación no se puede interrumpir de forma segura eliminando el hilo a la fuerza.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Terminate

Solicita una parada de emergencia para el procedimiento Basic. Sin argumentos, selecciona el último procedimiento en ejecución que aún no se ha detenido. Con nombre detiene todas las ejecuciones con este nombre; una clave exacta de la forma harvest.sc::Main selecciona un procedimiento específico de un archivo. Para detener todos los scripts en general, se proporciona un UO.TerminateAll() independiente.

Formularios registrados:
```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

UO.Terminate() selecciona un procedimiento por orden de ejecución, no por nombre, línea del editor, hora de la última acción u orden de visualización. También se considera en ejecución un procedimiento pausado.

Fragmento probado C#:
```csharp
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Terminate`.

#### 2. Terminate

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se seleccionan ejecuciones individuales. Las llamadas normales a SUB/FUNCTION anidados funcionan en la misma ejecución; Cuando se detiene, finaliza toda su cadena de llamadas. El comando no finaliza el cliente ni los procesos Windows.

Fragmento probado C#:
```csharp
public void Terminate() => bridge.Terminate(string.Empty);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Terminate`.

#### 3. Terminate

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El objetivo local perteneciente a esta carrera se borra y la ruta automática restante se cancela. La cancelación de movimiento se realiza en el hilo del juego; si la ruta ya ha sido reemplazada por otro recorrido o usuario, el propietario anterior no la detiene. Los pasos enviados al servidor no se recuperan.

Fragmento probado C#:
```csharp
public void Terminate(string subrutineName)
        {
            // Control operations must not wait on the game thread or a paused worker.
            _manager.TerminateProcedures(subrutineName);
            _cancellationToken.ThrowIfCancellationRequested();
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Terminate`.

Unit: el comando no devuelve un número y no espera a que se complete el subproceso de trabajo. Ella inmediatamente solicita una cancelación. La ejecución se detiene en el siguiente cheque de cancelación; se interrumpen las pausas, los puntos de interrupción y las esperas integradas. Las acciones del servidor que ya se enviaron antes de la cancelación no se revierten.


## Ejemplos

### Tecla de acceso rápido para el último procedimiento en ejecución

```text
UO.Terminate()
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos: se utilizan paréntesis vacíos. Pegue esta línea en la acción macro Basic Command y luego asigne una clave.
- Si se inicia primero Harvest y luego Heal, la primera pulsación cancelará Heal. La siguiente pulsación puede cancelar Harvest. Al presionar nuevamente no se reanuda una ejecución detenida.
- Este ejemplo es el texto del comando para una macro. No lo envuelva en un SUB StopLast() separado si necesita detener un script que se estaba ejecutando anteriormente.

### Detener la cosecha por su nombre, dejando otros procedimientos.

```vb
# Detener la cosecha por su nombre, dejando otros procedimientos.
#
# Solicita una parada de emergencia para el procedimiento Basic. Sin argumentos, selecciona el último en ejecución.
# un procedimiento que aún no se ha detenido. Con nombre detiene todas las ejecuciones con este nombre;
# una clave exacta de la forma harvest.sc::Main selecciona un procedimiento específico de un archivo. parar por completo
# Todos los scripts tienen un UO.TerminateAll() independiente.
#
# Unit: el comando no devuelve un número y no espera a que se complete el subproceso de trabajo. ella inmediatamente
# solicita cancelación. La ejecución se detiene en el siguiente cheque de cancelación; pausas, puntos
# las paradas y las esperas incorporadas se interrumpen. Las acciones del servidor ya enviadas antes de la cancelación no son
# retroceder.

# El único parámetro subrutineName recibe el valor procedureName, es decir, la cadena Harvest.
# Todos los procedimientos que se ejecutan simultáneamente con el nombre Harvest reciben cancelación, incluso desde diferentes
# archivos. Se continúa ejecutando un procedimiento con un nombre diferente, como Heal.
# Print indica que se ha enviado una solicitud de cancelación, en lugar de confirmar que se han completado todos los hilos. Este
# el servicio SUB debe poder iniciarse; cuando la prohibición paralela está habilitada
# procedimientos, utilice el mismo UO.Terminate("Harvest") directamente en la macro de comando.

SUB StopHarvest()
    VAR procedureName = 'Harvest'
    UO.Terminate(procedureName)
    UO.Print('Cancellation requested for Harvest')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El único parámetro subrutineName recibe el valor procedureName, es decir, la cadena Harvest.
- Todos los procedimientos que se ejecutan simultáneamente con el nombre Harvest reciben cancelación, incluso desde diferentes archivos. Se continúa ejecutando un procedimiento con un nombre diferente, como Heal.
- Print indica que se ha enviado una solicitud de cancelación, en lugar de confirmar que se han completado todos los hilos. Esta utilidad SUB debe poder iniciarse; cuando la prohibición de procedimientos paralelos esté habilitada, use el mismo UO.Terminate("Harvest") directamente en la macro de comando.

### Seleccione Main solo desde un archivo específico

```vb
# Seleccione Main solo desde un archivo específico
#
# Solicita una parada de emergencia para el procedimiento Basic. Sin argumentos, selecciona el último en ejecución.
# un procedimiento que aún no se ha detenido. Con nombre detiene todas las ejecuciones con este nombre;
# una clave exacta de la forma harvest.sc::Main selecciona un procedimiento específico de un archivo. parar por completo
# Todos los scripts tienen un UO.TerminateAll() independiente.
#
# Unit: el comando no devuelve un número y no espera a que se complete el subproceso de trabajo. ella inmediatamente
# solicita cancelación. La ejecución se detiene en el siguiente cheque de cancelación; pausas, puntos
# las paradas y las esperas incorporadas se interrumpen. Las acciones del servidor ya enviadas antes de la cancelación no son
# retroceder.

# El parámetro subrutineName obtiene la clave completa harvest.sc::Main: nombre de archivo relativo a Autoload,
# dos dos puntos y el nombre del procedimiento.
# Reemplace la clave de ejemplo con la clave exacta de su procedimiento. Para el segundo anuncio del mismo nombre.
# el directorio puede contener el sufijo #2.
# Esta clave no coincide con heal.sc::Main: el otro archivo sigue ejecutándose. Si no se encuentra la clave,
# no se selecciona ningún procedimiento aleatorio.

SUB StopOneFile()
    VAR procedureKey = 'harvest.sc::Main'
    UO.Terminate(procedureKey)
    UO.Print('Cancellation requested: ' + procedureKey)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El parámetro subrutineName recibe la clave completa harvest.sc::Main: el nombre del archivo relativo a Autoload, dos dos puntos y el nombre del procedimiento.
- Reemplace la clave de ejemplo con la clave exacta de su procedimiento. Para el segundo anuncio con el mismo nombre, el directorio puede contener el sufijo #2.
- Esta clave no coincide con heal.sc::Main: el otro archivo sigue ejecutándose. Si no se encuentra la clave, no se selecciona ningún procedimiento aleatorio.

### Formulario de consola compatible a través de Exec

```vb
# Formulario de consola compatible a través de Exec
#
# Solicita una parada de emergencia para el procedimiento Basic. Sin argumentos, selecciona el último en ejecución.
# un procedimiento que aún no se ha detenido. Con nombre detiene todas las ejecuciones con este nombre;
# una clave exacta de la forma harvest.sc::Main selecciona un procedimiento específico de un archivo. parar por completo
# Todos los scripts tienen un UO.TerminateAll() independiente.
#
# Unit: el comando no devuelve un número y no espera a que se complete el subproceso de trabajo. ella inmediatamente
# solicita cancelación. La ejecución se detiene en el siguiente cheque de cancelación; pausas, puntos
# las paradas y las esperas incorporadas se interrumpen. Las acciones del servidor ya enviadas antes de la cancelación no son
# retroceder.

# UO.Exec recibe un parámetro de cadena command. Dentro de la línea terminate hay un comando, y Harvest
# — su único argumento con el nombre del procedimiento.
# Esta es la misma solicitud de detención que UO.Terminate("Harvest"). Chat en el juego con estándar.
# el prefijo es terminate Harvest.
# No agregue el nombre del archivo en lugar del nombre del procedimiento sin ::; separador. para una selección precisa
# Utilice la forma del ejemplo anterior.

SUB StopGathering()
    VAR command = 'terminate Harvest'
    UO.Exec(command)
    UO.Print('Stop command sent')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- UO.Exec recibe un parámetro de cadena command. Dentro de la línea terminate hay un comando y Harvest es su único argumento con el nombre del procedimiento.
- Esta es la misma solicitud de detención que UO.Terminate("Harvest"). En el chat del juego, el prefijo estándar es terminate Harvest.
- No agregue el nombre del archivo en lugar del nombre del procedimiento sin ::; separador. Para una selección precisa, utilice el formulario del ejemplo anterior.

---

[ru](API-UO-Terminate) · [en](API-UO-Terminate-en) · [uk](API-UO-Terminate-uk) · [de](API-UO-Terminate-de) · [fr](API-UO-Terminate-fr) · [it](API-UO-Terminate-it) · [es](API-UO-Terminate-es) · [zh-tw](API-UO-Terminate-zh-tw) · [ja](API-UO-Terminate-ja) · [ko](API-UO-Terminate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
