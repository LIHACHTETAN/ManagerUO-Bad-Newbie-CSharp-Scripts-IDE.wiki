# UO.CharacterTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el título del personaje.

## Sintaxis exacta

```text
UO.CharacterTitle() -> String
```

## Parámetros

Sin parámetros.

## Devuelve

String es un título conocido por el cliente. Una cadena vacía significa un valor vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título del juego no está traducido según el idioma IDE.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. RegisterCharacterGetterAliases

Lee el título del personaje. Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas. Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddText(Func<string> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RegisterCharacterGetterAliases`.

#### 2. Invoke

Lee el título del personaje. String es un título conocido por el cliente. Una cadena vacía significa un valor vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título del juego no está traducido según el idioma IDE.

```csharp
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Invoke`.

Resultado del equipo externo: String es un título conocido por el cliente. Una cadena vacía significa un valor vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título del juego no está traducido según el idioma IDE.


## Ejemplos

### Mostrar texto después de iniciar sesión

```vb
# Mostrar texto después de iniciar sesión
#
# Lee el título del personaje.
#
# String es un título conocido por el cliente. Una cadena vacía significa un valor
# vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título
# del juego no está traducido según el idioma IDE.

SUB Main()
    # No hay parámetros: lea self.
    # La cadena vacía se maneja explícitamente; este no es el texto "0".

    # No hay parámetros: lea self.
    VAR text = UO.CharacterTitle()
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
# Lee el título del personaje.
#
# String es un título conocido por el cliente. Una cadena vacía significa un valor
# vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título
# del juego no está traducido según el idioma IDE.

SUB Main()
    # Se lee su carácter, el valor se almacena como una línea.
    # El operador + une cadenas; STR no es necesario para este resultado.

    # Se lee su carácter, el valor se almacena como una línea.
    VAR text = UO.CharacterTitle()
    UO.Print('Player титул: ' + text)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se lee su carácter, el valor se almacena como una línea.
- El operador + une cadenas; STR no es necesario para este resultado.

### Compara dos fotos

```vb
# Compara dos fotos
#
# Lee el título del personaje.
#
# String es un título conocido por el cliente. Una cadena vacía significa un valor
# vacío/desconocido o ningún objeto. Este no es serial ni la ruta del perfil. El nombre/título
# del juego no está traducido según el idioma IDE.

SUB Main()
    # Ambas convocatorias se refieren a self; WAIT establece la pausa 1000 ms.
    # La diferencia puede significar actualizar datos o abandonar el mundo. El ejemplo no cambia el
    # nombre ni el título.

    # Ambas convocatorias se refieren a self; WAIT establece la pausa 1000 ms.
    VAR previous = UO.CharacterTitle()
    WAIT(1000)
    VAR current = UO.CharacterTitle()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas convocatorias se refieren a self; WAIT establece la pausa 1000 ms.
- La diferencia puede significar actualizar datos o abandonar el mundo. El ejemplo no cambia el nombre ni el título.

---

[ru](API-UO-CharacterTitle) · [en](API-UO-CharacterTitle-en) · [uk](API-UO-CharacterTitle-uk) · [de](API-UO-CharacterTitle-de) · [fr](API-UO-CharacterTitle-fr) · [it](API-UO-CharacterTitle-it) · [es](API-UO-CharacterTitle-es) · [zh-tw](API-UO-CharacterTitle-zh-tw) · [ja](API-UO-CharacterTitle-ja) · [ko](API-UO-CharacterTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
