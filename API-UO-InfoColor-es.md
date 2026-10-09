# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime el objeto conocido hue.

## Sintaxis exacta

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## Parámetros

- `object` — Opcional serial/alias. Sin argumento: bridge.LastTarget, no self.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias lee bridge.GetColor, formatea 0x desde X4 y genera a través de SystemMessage. Para el valor Integer utilice GetColor; el resultado de este comando no devuelve hue.
- El color local es legible; un objeto desconocido da el valor GetColor según las reglas bridge (normalmente 0). El cero hue por sí solo no prueba la ausencia de un objeto.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Imprime el objeto conocido hue.

ExecuteLegacyManualAlias lee bridge.GetColor, formatea 0x desde X4 y genera a través de SystemMessage. Para el valor Integer utilice GetColor; el resultado de este comando no devuelve hue.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias lee bridge.GetColor, formatea 0x desde X4 y genera a través de SystemMessage. Para el valor Integer utilice GetColor; el resultado de este comando no devuelve hue.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetColor`.

El color local es legible; un objeto desconocido da el valor GetColor según las reglas bridge (normalmente 0). El cero hue por sí solo no prueba la ausencia de un objeto.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Imprime el objeto conocido hue.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Imprime el objeto conocido hue.

    # Imprime el objeto conocido hue.
    UO.InfoColor()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Imprime el objeto conocido hue.

### Opción explícita

```vb
# Opción explícita
#
# Imprime el objeto conocido hue.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias lee bridge.GetColor, formatea 0x desde X4 y emite a través de
    # SystemMessage. Para el valor Integer utilice GetColor; este comando no devuelve el resultado
    # hue.

    # ExecuteLegacyManualAlias lee bridge.GetColor, formatea 0x desde X4 y genera a través de SystemMessage. Para el valor Integer utilice GetColor; el resultado de este comando no devuelve hue.
    UO.InfoColor("self")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias lee bridge.GetColor, formatea 0x desde X4 y genera a través de SystemMessage. Para el valor Integer utilice GetColor; el resultado de este comando no devuelve hue.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Imprime el objeto conocido hue.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El color local es legible; un objeto desconocido da el valor GetColor según las reglas bridge (normalmente
    # 0). El cero hue por sí solo no prueba la ausencia de un objeto.

    # El color local es legible; un objeto desconocido da el valor GetColor según las reglas bridge (normalmente 0). El cero hue por sí solo no prueba la ausencia de un objeto.
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El color local es legible; un objeto desconocido da el valor GetColor según las reglas bridge (normalmente 0). El cero hue por sí solo no prueba la ausencia de un objeto.

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
