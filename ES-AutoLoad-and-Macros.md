[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad y administrador

Los guiones de trabajo tienen la extensión `.csx`.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

En el cliente completo independiente, el AutoLoad seleccionado se guarda en el perfil del personaje. En el administrador, la lista de Scripts se almacena en un perfil específico. Agregar un archivo al editor no lo escribe en el siguiente conjunto de ejecución.

El script se ejecuta en la sesión a la que pertenece el perfil. Cerrar la vista del juego o IDE no debería mezclar el estado de los diferentes personajes.

<a name="autoload-launch-rules"></a>
## Reglas de inicio de AutoLoad

La ejecución normal y AutoLoad pueden reutilizar un script compilado y verificado si su código y sus dependencias siguen iguales. Guarda el archivo después de editarlo para que el próximo inicio desde el disco use el código nuevo.

Las tres casillas del perfil de Manager y de las opciones de C# Scripts IDE del cliente Full controlan los inicios de AutoLoad para el personaje seleccionado. Los inicios normales del panel de scripts y del botón Run del editor usan su propia configuración de ejecución.

- **Una sola función de AutoLoad a la vez.** Mientras una función de AutoLoad del personaje se prepara, se ejecuta, está en pausa o se detiene, se omiten los nuevos inicios de AutoLoad.
- **Una sola función de AutoLoad con nombre por archivo.** Mientras una función con nombre de un archivo se prepara, se ejecuta, está en pausa o se detiene, se omite otro inicio de AutoLoad con nombre de ese archivo. Las funciones de archivos distintos pueden ejecutarse a la vez si la primera casilla está desactivada.
- **Omitir los inicios repetidos del mismo procedimiento.** Esta casilla está activada de forma predeterminada. Omite solicitudes repetidas del mismo archivo y función durante la preparación. Un segundo inicio simultáneo de una función que se ejecuta, está en pausa o se detiene se omite en ambos estados de esta casilla.

Con las dos primeras casillas desactivadas, distintas funciones con nombre del mismo archivo pueden ejecutarse a la vez. Las solicitudes omitidas se descartan al instante. Vuelve a pulsar la tecla o el botón cuando la función o el archivo quede libre. Para detener una función, usa Stop o [`UO.Terminate`](ES-UO-Commands-24#entry-api-uo-terminate).

## Ejemplo AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

El guión termina después de la última declaración. Para guardar la ejecución en segundo plano, escriba un bucle con condiciones de espera y terminación. Detener un perfil y Stop cancelan su ejecución.

## Guardar y recargar

Guardar no reinicia un script activo. El siguiente inicio del archivo desde Manager y los comandos del AutoLoad seleccionado leen el código guardado en disco. Run en el editor usa el texto actual del documento.

Reload detiene solo las ejecuciones anteriores del AutoLoad seleccionado y espera a que termine su limpieza. La ventana del juego y Manager siguen respondiendo. Otro clic indica que la operación sigue en curso. Los demás archivos y perfiles continúan.

Si el código anterior no termina en 15 segundos, un error sustituye a Loading. Pasa Cancellation a las esperas asíncronas, deja terminar la limpieza y reintenta Reload. La nueva ejecución no se solapa con la anterior. Los errores de compilación incluyen diagnósticos; tras corregirlos, guarda y reintenta Reload.

```csharp
await Task.Delay(100, Cancellation);
```
