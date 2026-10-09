# UO.CharName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el nombre del personaje.

## Sintaxis exacta

```text
UO.CharName() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String es un nombre conocido por el cliente. Una cadena vacía significa un valor vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título del juego no está traducido según el idioma IDE.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el nombre del personaje. En esta etapa se llama `GetName`. Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas. Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

```csharp
case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetName

El método `GetName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetName`.

Resultado del comando externo: String es un nombre conocido por el cliente. Una cadena vacía significa un valor vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título del juego no está traducido según el idioma IDE.


## Ejemplos

### Mostrar texto después de iniciar sesión

```vb
# Mostrar texto después de iniciar sesión
#
# Lee el nombre del personaje.
#
# String es un nombre conocido por el cliente. Una cadena vacía significa un valor
# vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título
# del juego no está traducido según el idioma IDE.

SUB Main()
    # No hay parámetros: lea self.
    # La cadena vacía se maneja explícitamente; este no es el texto "0".

    # No hay parámetros: lea self.
    VAR text = UO.CharName()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros: lea self.
- La cadena vacía se maneja explícitamente; este no es el texto "0".

### Agregar texto al mensaje de registro

```vb
# Agregar texto al mensaje de registro
#
# Lee el nombre del personaje.
#
# String es un nombre conocido por el cliente. Una cadena vacía significa un valor
# vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título
# del juego no está traducido según el idioma IDE.

SUB Main()
    # Se lee su carácter, el valor se almacena como una línea.
    # El operador + une cadenas; STR no es necesario para este resultado.

    # Se lee su carácter, el valor se almacena como una línea.
    VAR text = UO.CharName()
    UO.Print('Player имя: ' + text)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se lee su carácter, el valor se almacena como una línea.
- El operador + une cadenas; STR no es necesario para este resultado.

### Compara dos fotos

```vb
# Compara dos fotos
#
# Lee el nombre del personaje.
#
# String es un nombre conocido por el cliente. Una cadena vacía significa un valor
# vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título
# del juego no está traducido según el idioma IDE.

SUB Main()
    # Ambas convocatorias se refieren a self; WAIT establece la pausa 1000 ms.
    # La diferencia puede significar actualizar datos o abandonar el mundo. El ejemplo no cambia el
    # nombre ni el título.

    # Ambas convocatorias se refieren a self; WAIT establece la pausa 1000 ms.
    VAR previous = UO.CharName()
    WAIT(1000)
    VAR current = UO.CharName()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas convocatorias se refieren a self; WAIT establece la pausa 1000 ms.
- La diferencia puede significar actualizar datos o abandonar el mundo. El ejemplo no cambia el nombre ni el título.

---

[ru](API-UO-CharName) · [en](API-UO-CharName-en) · [uk](API-UO-CharName-uk) · [de](API-UO-CharName-de) · [fr](API-UO-CharName-fr) · [it](API-UO-CharName-it) · [es](API-UO-CharName-es) · [zh-tw](API-UO-CharName-zh-tw) · [ja](API-UO-CharName-ja) · [ko](API-UO-CharName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
