# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee una línea del usuario Windows registry EasyUO.

## Sintaxis exacta

```text
UO.GetEasyUO(number:Any) -> String
```

## Parámetros

- `number` — Integer/valor convertido por NumberConversions.ToInt. Forma el nombre decimal registry value.

## Devuelve

String - valor HKCU\Software\EasyUO\<number>; si no está presente, se marca el nombre *<number>. Si no hay ninguna clave/valor o está fuera de Windows, se devuelve una cadena vacía.

## Comportamiento

- La lectura no crea una clave ni accede al mundo del juego. La interfaz heredada registry es diferente de GetGlobal. El error de acceso al sistema registry puede propagarse; No hay un catch separado en bridge.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetEasyUO

Lee una línea del usuario Windows registry EasyUO. En esta etapa se llama `GetEasyUO`. La lectura no crea una clave ni accede al mundo del juego. La interfaz heredada de registry es diferente de la GetGlobal. El error de acceso al sistema registry puede extenderse; No hay un catch separado en bridge.

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetEasyUO`.

#### 2. GetEasyUO

El método `GetEasyUO` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetEasyUO`.

Resultado del comando externo: String - valor HKCU\Software\EasyUO\<number>; si no está presente, se marca el nombre *<number>. Si no hay ninguna clave/valor o está fuera de Windows, se devuelve una cadena vacía.


## Ejemplos

### Leer entrada 1

```vb
# Leer entrada 1
#
# Lee una línea del usuario Windows registry EasyUO.
#
# String - valor HKCU\Software\EasyUO\<number>; si no está presente, se marca el nombre
# *<number>. Si no hay ninguna clave/valor o está fuera de Windows, se devuelve una cadena
# vacía.

SUB Main()
    # Primero se lee el nombre 1 y luego *1.

    # Primero se lee el nombre 1 y luego *1.
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Primero se lee el nombre 1 y luego *1.

### Verificar resultado vacío

```vb
# Verificar resultado vacío
#
# Lee una línea del usuario Windows registry EasyUO.
#
# String - valor HKCU\Software\EasyUO\<number>; si no está presente, se marca el nombre
# *<number>. Si no hay ninguna clave/valor o está fuera de Windows, se devuelve una cadena
# vacía.

SUB Main()
    # Una cadena vacía puede no tener valor o contener texto vacío almacenado.

    # Una cadena vacía puede no tener valor o contener texto vacío almacenado.
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Una cadena vacía puede no tener valor o contener texto vacío almacenado.

### Número guardado

```vb
# Número guardado
#
# Lee una línea del usuario Windows registry EasyUO.
#
# String - valor HKCU\Software\EasyUO\<number>; si no está presente, se marca el nombre
# *<number>. Si no hay ninguna clave/valor o está fuera de Windows, se devuelve una cadena
# vacía.

SUB Main()
    # El número identifica registry value, no serial del objeto.

    # El número identifica registry value, no serial del objeto.
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El número identifica registry value, no serial del objeto.

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
