# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.

## Sintaxis exacta

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `type` — Graphic/type del segundo artículo, Integer/hex/denominado type.
- `color` — Opcional hue segundo tema; -1 es cualquiera de forma predeterminada.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Permite el primer serial hasta GetObject; el segundo busca FindType(type,color,1,-1,false). Si ambos son positivos, llama a bridge.WaitTargetObject(first,second). Se mantiene el orden de los objetivos.
- Si falta al menos un objetivo o no es positivo (mensaje y CancelNextTarget), ambos objetivos no se establecen. La sucursal no actualiza TicksTarget y no utiliza el artículo.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitTargetObjectType

Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.

Permite el primer serial hasta GetObject; el segundo busca FindType(type,color,1,-1,false). Si ambos son positivos, llama a bridge.WaitTargetObject(first,second). Se mantiene el orden de los objetivos.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObjectType`.

#### 2. FindType

Permite el primer serial hasta GetObject; el segundo busca FindType(type,color,1,-1,false). Si ambos son positivos, llama a bridge.WaitTargetObject(first,second). Se mantiene el orden de los objetivos.

Si falta al menos un objetivo o no es positivo (mensaje y CancelNextTarget), ambos objetivos no se establecen. La sucursal no actualiza TicksTarget y no utiliza el artículo.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `FindType`.

#### 3. WaitTargetObject

Si falta al menos un objetivo o no es positivo (mensaje y CancelNextTarget), ambos objetivos no se establecen. La sucursal no actualiza TicksTarget y no utiliza el artículo.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

Si falta al menos un objetivo o no es positivo (mensaje y CancelNextTarget), ambos objetivos no se establecen. La sucursal no actualiza TicksTarget y no utiliza el artículo.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.

    # Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.

### Opción explícita

```vb
# Opción explícita
#
# Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Permite el primer serial hasta GetObject; el segundo busca FindType(type,color,1,-1,false). si ambos
    # positivo, causa bridge.WaitTargetObject(first,second). Se mantiene el orden de los objetivos.

    # Permite el primer serial hasta GetObject; el segundo busca FindType(type,color,1,-1,false). Si ambos son positivos, llama a bridge.WaitTargetObject(first,second). Se mantiene el orden de los objetivos.
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Permite el primer serial hasta GetObject; el segundo busca FindType(type,color,1,-1,false). Si ambos son positivos, llama a bridge.WaitTargetObject(first,second). Se mantiene el orden de los objetivos.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Si falta al menos un objetivo o no es positivo: mensaje y CancelNextTarget, ambos objetivos no son
    # están colocados. La sucursal no actualiza TicksTarget y no utiliza el artículo.

    # Si falta al menos un objetivo o no es positivo (mensaje y CancelNextTarget), ambos objetivos no se establecen. La sucursal no actualiza TicksTarget y no utiliza el artículo.
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Si falta al menos un objetivo o no es positivo (mensaje y CancelNextTarget), ambos objetivos no se establecen. La sucursal no actualiza TicksTarget y no utiliza el artículo.

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
