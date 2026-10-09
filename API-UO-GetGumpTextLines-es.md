# UO.GetGumpTextLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de conmutadores gump del servidor.

## Sintaxis exacta

```text
UO.GetGumpTextLines(GumpIndex:Any) -> Array
```

## Parámetros

- `GumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar.

## Devuelve

Array<String>: textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de botones de opción. [] - índice no válido o elementos no coincidentes. El índice de fila comienza con 0; no es control ID.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Sólo texto; ButtonID, dimensiones y estructura no están incluidas. No imprime nada extra.
- GetGumpTextLines no abre una ventana de texto.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de conmutadores gump del servidor. En esta etapa se llama `GetGumpTextLines`. Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista. Sólo texto; ButtonID, dimensiones y estructura no están incluidas. No imprime nada extra. GetGumpTextLines no abre una ventana de texto.

```csharp
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. StringArray

El método `StringArray` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `StringArray`.

#### 3. StringArray

El método `StringArray` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `StringArray`.

#### 4. GetGumpTextLines

El método `GetGumpTextLines` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpTextLines`.

Resultado del comando externo: Array<String> - textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de interruptor. [] - índice no válido o elementos no coincidentes. El índice de fila comienza con 0; no es control ID.


## Ejemplos

### Leer primera línea

```vb
# Leer primera línea
#
# Devuelve textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de conmutadores
# gump del servidor.
#
# Array<String>: textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de botones
# de opción. [] - índice no válido o elementos no coincidentes. El índice de fila comienza con
# 0; no es control ID.

SUB Main()
    # 0: índice de ventana. GetArrayLength comprueba la presencia de la cadena antes de llamar a
    # lines[0].

    # 0: índice de ventana. GetArrayLength comprueba la presencia de la cadena antes de llamar a lines[0].
    VAR lines = UO.GetGumpTextLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0: índice de ventana. GetArrayLength comprueba la presencia de la cadena antes de llamar a lines[0].

### Recorre todas las líneas sin ventana automática.

```vb
# Recorre todas las líneas sin ventana automática.
#
# Devuelve textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de conmutadores
# gump del servidor.
#
# Array<String>: textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de botones
# de opción. [] - índice no válido o elementos no coincidentes. El índice de fila comienza con
# 0; no es control ID.

SUB Main()
    # SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo
    # todavía genera cadenas.
    # i — índice de matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

    # SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera cadenas.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpTextLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera cadenas.
- i — índice de matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

### Lea los mismos datos en una instantánea

```vb
# Lea los mismos datos en una instantánea
#
# Devuelve textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de conmutadores
# gump del servidor.
#
# Array<String>: textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de botones
# de opción. [] - índice no válido o elementos no coincidentes. El índice de fila comienza con
# 0; no es control ID.

SUB Main()
    # GetGumpInfo devuelve el ID coincidente y tres matrices. El campo [4] contiene descripciones
    # completas; [2] - textos, [3] - botones.

    # GetGumpInfo devuelve el ID coincidente y tres matrices. El campo [4] contiene descripciones completas; [2] - textos, [3] - botones.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetGumpInfo devuelve el ID coincidente y tres matrices. El campo [4] contiene descripciones completas; [2] - textos, [3] - botones.

---

[ru](API-UO-GetGumpTextLines) · [en](API-UO-GetGumpTextLines-en) · [uk](API-UO-GetGumpTextLines-uk) · [de](API-UO-GetGumpTextLines-de) · [fr](API-UO-GetGumpTextLines-fr) · [it](API-UO-GetGumpTextLines-it) · [es](API-UO-GetGumpTextLines-es) · [zh-tw](API-UO-GetGumpTextLines-zh-tw) · [ja](API-UO-GetGumpTextLines-ja) · [ko](API-UO-GetGumpTextLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
