# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Activa un botón de activación del servidor existente mediante un índice de ventana estricto y un ButtonID exacto.

## Sintaxis exacta

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## Parámetros

- `GumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar.
- `Value` — Integer - ButtonID de la descripción de un botón normal. Ni el número de línea, ni el botón graphic, ni el GumpID.

## Devuelve

Integer (Boolean) - 1, si se encuentran la ventana y el botón y se realiza la acción local; 0 si no hay ventana/botón. Al cambiar la página también se devuelve 1. Esto no es una confirmación del procesamiento del servidor.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El botón SwitchPage cambia la página localmente. El botón Activate provoca una respuesta enérgica; la ventana normalmente se cierra. A diferencia de SendGumpSelect, este comando requiere un ButtonID existente en el árbol de control.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Activa un botón de activación del servidor existente mediante un índice de ventana estricto y un ButtonID exacto.

Formularios registrados:
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El botón SwitchPage cambia la página localmente. El botón Activate provoca una respuesta enérgica; la ventana normalmente se cierra. A diferencia de SendGumpSelect, este comando requiere un ButtonID existente en el árbol de control.

Fragmento probado C#:
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ActivateGumpButton`.

Integer (Boolean) - 1, si se encuentran la ventana y el botón y se realiza la acción local; 0 si no hay ventana/botón. Al cambiar la página también se devuelve 1. Esto no es una confirmación del procesamiento del servidor.


## Ejemplos

### Pulsa un botón conocido

```vb
# Pulsa un botón conocido
#
# Activa un botón de activación del servidor existente mediante un índice de ventana estricto y un ButtonID exacto.
#
# Integer (Boolean) - 1, si se encuentran la ventana y el botón y se realiza la acción local; 0 si no
# ventanas/botones. Al cambiar la página también se devuelve 1. Esto no es una confirmación del procesamiento del servidor.

SUB Main()
    # 0 es el índice de la ventana, 77 es un ejemplo de ButtonID del inspector. Para tu formulario necesitas su ID real.

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es el índice de la ventana, 77 es un ejemplo de ButtonID del inspector. Para tu formulario necesitas su ID real.

### Primero verifique el tipo de ventana

```vb
# Primero verifique el tipo de ventana
#
# Activa un botón de activación del servidor existente mediante un índice de ventana estricto y un ButtonID exacto.
#
# Integer (Boolean) - 1, si se encuentran la ventana y el botón y se realiza la acción local; 0 si no
# ventanas/botones. Al cambiar la página también se devuelve 1. Esto no es una confirmación del procesamiento del servidor.

SUB Main()
    # 0x12345678 - esperado GumpID, 100 - ButtonID. Estos dos números pertenecen a espacios diferentes.
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x12345678 - esperado GumpID, 100 - ButtonID. Estos dos números pertenecen a espacios diferentes ID.

### Cambiar la casilla de verificación antes de un botón

```vb
# Cambiar la casilla de verificación antes de un botón
#
# Activa un botón de activación del servidor existente mediante un índice de ventana estricto y un ButtonID exacto.
#
# Integer (Boolean) - 1, si se encuentran la ventana y el botón y se realiza la acción local; 0 si no
# ventanas/botones. Al cambiar la página también se devuelve 1. Esto no es una confirmación del procesamiento del servidor.

SUB Main()
    # Casilla de verificación 33 - ID, 1 - habilitar, botón 100 - ID. El Estado del pabellón se incluirá en la respuesta sólo para
    # botones Activate.

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Casilla de verificación 33 - ID, 1 - habilitar, botón 100 - ID. El estado de la casilla de verificación se incluirá en la respuesta solo para el botón Activate.

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
