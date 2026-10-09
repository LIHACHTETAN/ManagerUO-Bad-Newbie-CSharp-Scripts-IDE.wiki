# UO.TerminateAll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita una parada de emergencia de todos los scripts Basic activos para este cliente: procedimientos individuales, scripts regulares, Autoload y ejemplos integrados. Cancela los procedimientos pendientes, incluidos aquellos que esperan preparar un archivo y reiniciar el depurador, para que no se ejecuten después de haber sido detenidos.

## Sintaxis exacta

```text
UO.TerminateAll() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin resultado. El comando solicita la cancelación de todas las ejecuciones actuales y devuelve el control al código de llamada si no se ha cancelado. Los hilos de trabajo se limpian después de que se activan sus comprobaciones de cancelación.

## Comportamiento

- La sintaxis exacta es UO.TerminateAll(), sin espacios dentro del nombre ni argumentos. UO.Terminate("all") se admite como entrada alternativa compatible.
- Detiene la ejecución de procedimientos, procedimientos pausados manualmente y con puntos de interrupción, esperas integradas y ejecuciones retrasadas registradas. Volver a llamar cuando no hay trabajo es seguro.
- Al eliminar las vistas locales y las rutas automáticas se tienen en cuenta sus propietarios. La ruta restante del script detenido se cancela en el hilo del juego; Se guarda la nueva ruta del usuario que la reemplazó. Los paquetes de mociones ya enviados no se cancelan.
- Si llama a un comando desde un SUB en ejecución, este SUB también se cancela: las líneas después de TerminateAll() no deben ejecutarse. El cliente compartido y su conexión de red siguen funcionando.
- La casilla de verificación para un inicio simultáneo no bloquea el comando. Para evitar que la clave de emergencia dependa del lanzamiento de otro SUB, utilice la acción de macro Basic Command con el texto UO.TerminateAll().
- El comando se aplica a los scripts Basic de este cliente. No desactiva los servicios individuales AutoLoot/AutoBuy/AutoSell en Bad Newbie y no afecta a ningún otro cliente en ejecución.
- Cancelar no revierte las acciones ya enviadas al servidor. El código de complemento nativo de terceros sin soporte de cancelación no se puede destruir de forma segura junto con la transmisión. Se permiten nuevos inicios explícitos después de la ejecución del comando; cuando la casilla de verificación está habilitada, esperan a que se libere espacio en el sentido de que el intento se omite en lugar de ponerse en cola hasta que se complete la limpieza.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TerminateAll

Solicita una parada de emergencia de todos los scripts Basic activos para este cliente: procedimientos individuales, scripts regulares, Autoload y ejemplos integrados. Cancela los procedimientos pendientes, incluidos aquellos que esperan preparar un archivo y reiniciar el depurador, para que no se ejecuten después de haber sido detenidos.

Formularios registrados:
```text
UO.TerminateAll() -> Unit
```

La sintaxis exacta es UO.TerminateAll(), sin espacios dentro del nombre ni argumentos. UO.Terminate("all") se admite como entrada alternativa compatible.

Fragmento probado C#:
```csharp
public void TerminateAll() => bridge.Terminate("all");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TerminateAll`.

#### 2. Terminate

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Detiene la ejecución de procedimientos, procedimientos pausados manualmente y con puntos de interrupción, esperas integradas y ejecuciones retrasadas registradas. Volver a llamar cuando no hay trabajo es seguro.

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

Unit: sin resultado. El comando solicita la cancelación de todas las ejecuciones actuales y devuelve el control al código de llamada si no se ha cancelado. Los hilos de trabajo se limpian después de que se activan sus comprobaciones de cancelación.


## Ejemplos

### Asignar una clave de emergencia general

```text
UO.TerminateAll()
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros. Pegue la línea en la macro con la acción Basic Command, asigne un método abreviado de teclado conveniente y guarde.
- Al hacer clic en él, se envía la cancelación a todos los scripts directamente. No se crea ningún SUB adicional, por lo que deshabilitar procedimientos simultáneos no interfiere con la detención.
- El mismo comando está disponible en el chat: terminateall con el prefijo estándar coma.

### Evite que todos los scripts se revisen dentro de un script en funcionamiento

```vb
# Evite que todos los scripts se revisen dentro de un script en funcionamiento
#
# Solicita una parada de emergencia de todos los scripts Basic activos de este cliente: individual
# procedimientos, scripts regulares, Autoload y ejemplos integrados. Cancela lanzamientos pendientes
# rutinas, incluidas aquellas que esperan para preparar el archivo y reiniciar el depurador para que no
# comenzó después de detenerse.
#
# Unit: sin resultado. El comando solicita la cancelación de todas las ejecuciones actuales y devuelve el control.
# al código de llamada, a menos que éste haya sido cancelado. Los hilos de trabajo se limpian después
# activando sus cheques de cancelación.

SUB Main()
    # TerminateAll no tiene parámetros. La condición UO.Dead() comprueba la muerte del personaje antes del siguiente.
    # iteración.
    # Cuando se cumple la condición, se cancelan tanto el Main actual como las ejecuciones restantes de Basic. Mensaje Print
    # ubicado antes de la parada, porque después de ella se detiene el código para este procedimiento.
    # WAIT(250) especifica la pausa 250 milisegundos entre comprobaciones en este ejemplo. El comando de parada no es
    # cambia la duración de las pausas normales del guión.

    VAR cycle
    FOR cycle = 1 TO 10
        IF UO.Dead() THEN
            UO.Print('Character is dead: stopping all Basic scripts')
            UO.TerminateAll()
        END IF
        # Aquí es donde se realiza una iteración segura de su trabajo.
        WAIT(250)
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- TerminateAll no tiene parámetros. La condición UO.Dead() comprueba la muerte del personaje antes de la siguiente iteración.
- Cuando se cumple la condición, se cancelan tanto el Main actual como las ejecuciones restantes de Basic. El mensaje Print se ubica antes de la parada, ya que después de ella se detiene el código de este procedimiento.
- WAIT(250) especifica la pausa 250 milisegundos entre comprobaciones en este ejemplo. El comando de parada no cambia la duración de las pausas normales del script.

### Forma compatible con all

```vb
# Forma compatible con all
#
# Solicita una parada de emergencia de todos los scripts Basic activos de este cliente: individual
# procedimientos, scripts regulares, Autoload y ejemplos integrados. Cancela lanzamientos pendientes
# rutinas, incluidas aquellas que esperan para preparar el archivo y reiniciar el depurador para que no
# comenzó después de detenerse.
#
# Unit: sin resultado. El comando solicita la cancelación de todas las ejecuciones actuales y devuelve el control.
# al código de llamada, a menos que éste haya sido cancelado. Los hilos de trabajo se limpian después
# activando sus cheques de cancelación.

# Esta notación alternativa utiliza UO.Terminate con un parámetro subrutineName="all".
# Este es el equivalente de UO.TerminateAll().
# La cadena all es un valor especial, no el nombre del procedimiento que debe declararse. Cancelado
# y EmergencyStop.
# Para la clave del juego de emergencia, use el comando de una línea del primer ejemplo: separar
# El propio procedimiento EmergencyStop está sujeto a la prohibición de ejecuciones paralelas.

SUB EmergencyStop()
    UO.Print('Stopping all Basic scripts')
    UO.Terminate('all')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Esta notación alternativa utiliza UO.Terminate con un parámetro subrutineName="all". Este es el equivalente de UO.TerminateAll().
- La cadena all es un valor especial, no el nombre del procedimiento que debe declararse. EmergencyStop también queda cancelado.
- Para la clave del juego de emergencia, utilice el comando de una línea del primer ejemplo: el procedimiento separado EmergencyStop está sujeto a la prohibición de ejecuciones paralelas.

### Detener la operación general si un objeto requerido deja de estar disponible

```vb
# Detener la operación general si un objeto requerido deja de estar disponible
#
# Solicita una parada de emergencia de todos los scripts Basic activos de este cliente: individual
# procedimientos, scripts regulares, Autoload y ejemplos integrados. Cancela lanzamientos pendientes
# rutinas, incluidas aquellas que esperan para preparar el archivo y reiniciar el depurador para que no
# comenzó después de detenerse.
#
# Unit: sin resultado. El comando solicita la cancelación de todas las ejecuciones actuales y devuelve el control.
# al código de llamada, a menos que éste haya sido cancelado. Los hilos de trabajo se limpian después
# activando sus cheques de cancelación.

# GetSerial guarda serial del objeto requerido, aquí su propia mochila. Exists=0
# significa que este objeto es actualmente desconocido para el cliente.
# TerminateAll se llama sin argumentos solo cuando se viola la condición seleccionada. Esta política
# detiene todos los procedimientos, no solo el trabajo con esta mochila.
# En primer lugar, se muestra el motivo de la parada. Una vez realizada una solicitud de cancelación, también se da por terminado el procedimiento actual;
# No se puede contar con la siguiente acción.

SUB GuardBackpack()
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) = 0 THEN
        UO.Print('Required backpack is unavailable: stopping all scripts')
        UO.TerminateAll()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetSerial guarda serial del objeto requerido, aquí su propia mochila. Exists=0 significa que este objeto es actualmente desconocido para el cliente.
- TerminateAll se llama sin argumentos solo cuando se viola la condición seleccionada. Esta política detiene todos los procedimientos, no solo el trabajo en una mochila determinada.
- En primer lugar, se muestra el motivo de la parada. Una vez realizada una solicitud de cancelación, también se da por terminado el procedimiento actual; No se puede contar con la siguiente acción.

---

[ru](API-UO-TerminateAll) · [en](API-UO-TerminateAll-en) · [uk](API-UO-TerminateAll-uk) · [de](API-UO-TerminateAll-de) · [fr](API-UO-TerminateAll-fr) · [it](API-UO-TerminateAll-it) · [es](API-UO-TerminateAll-es) · [zh-tw](API-UO-TerminateAll-zh-tw) · [ja](API-UO-TerminateAll-ja) · [ko](API-UO-TerminateAll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
