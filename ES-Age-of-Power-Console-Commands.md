[Українська](Age-of-Power-Console-Commands) · [Русский](RU-Age-of-Power-Console-Commands) · [English](EN-Age-of-Power-Console-Commands) · [Deutsch](DE-Age-of-Power-Console-Commands) · [Français](FR-Age-of-Power-Console-Commands) · [Italiano](IT-Age-of-Power-Console-Commands) · [Español](ES-Age-of-Power-Console-Commands) · [繁體中文](ZH-TW-Age-of-Power-Console-Commands) · [日本語](JA-Age-of-Power-Console-Commands) · [한국어](KO-Age-of-Power-Console-Commands)

# Age of Power: equipos de jugadores de consola

[Age of Power](ES-Age-of-Power) · [Fuentes](ES-Age-of-Power-Sources)

[Cuáles son estos comandos](#cuáles-son-estos-comandos) · [Comandos básicos](#comandos-básicos) · [Comerciantes](#comerciantes) · [Comandos generales](#comandos-generales) · [Comunicación](#comunicación) · [Elaboración](#artesanía) · [Carácter y habilidades](#carácter-y-habilidades) · [Prisión y estadísticas](#prisión-y-estadísticas) · [Gestión de animales](#manejo-de-animales) · [Gestión de la casa](#gestión-del-hogar) · [Gestión de barcos](#control-de-buques) · [Cuenta bancaria](#cuenta-bancaria) · [Gremio](#gremio) · [Personaje de otros comandos](#otros-comandos-de-personajes)


> La lista está normalizada para copia y no describe la implementación interna del servidor.

## ¿Cuáles son estos comandos?

Los comandos Age of Power son frases que dice el personaje en el juego. ClassicUO los envía al servidor como un paquete de voz normal y el servidor decide si la línea es un comando o una voz normal. No están incluidos en Runtime API C# Scripts IDE y no deben agregarse al [Manual de Runtime API](ES-Runtime-API-Manual).

En la lista original, el carácter tipográfico `‘` se utiliza como prefijo. Para copiar, aquí se utiliza el habitual ASCII-apóstrofo `'`.

### Entrada manual

Abra la línea de entrada del juego, escriba el comando completo y presione `Enter`:

```text
'pc status
```


Utilice `UO.Say` para asegurarse de que la línea se envíe al servidor como voz:




## Comandos básicos

| Comando/frase | Destino |
| --- | --- |
| `bank` | Cerca del banquero abre una caja fuerte personal. |
| `guards` | En la ciudad Zona de Guardia llama a un guardia contra Asesino y Criminal. |

## Comerciantes

Reemplace `<имя>` con el nombre exacto del comerciante NPC.

| Comando/frase | Objeto y condiciones |
| --- | --- |
| `<имя> buy` | Abra una lista de productos NPC cercanos. |
| `<имя> sell` | Muestre los artículos de backpack que NPC están listos para comprar. |
| `<имя> balance` | Descubra la situación financiera de su propio comerciante. |
| `<имя> gold` | Toma el oro ganado de tu propio comerciante. |
| `<имя> deed` | Retire su propio comerciante; el requisito 40 000 de oro se especifica en la cuenta bancaria y los artículos no vendidos se trasladan al banco. |
| `'pc allprice` | Establece un precio para todos los artículos de la bolsa. |

## Comandos generales

| Equipo | Destino |
| --- | --- |
| `'time` | Mostrar la hora actual. |
| `'name` | Mostrar nombre. |
| `'where` | Muestra las coordenadas actuales del personaje. |
| `'changepack` | Cambiar principal backpack; el nuevo backpack debe estar en el actual. |
| `'rstats <radius>` | Muestra el número de cosas en un radio determinado. |
| `'allnames` | El comando está presente en la lista, pero allí no se indica su descripción. |
| `'resend` | Actualizar pantalla; en la ayuda se recomienda para errores de visualización de texturas. |

## Comunicación

| Comando/prefijo | Destino |
| --- | --- |
| `! <текст>` | Gritar: gritar. Rango: pasos `SumStat / 10`. |
| `; <текст>` | Susurro: susurro. Rango: varios pasos o `SumStat / 100`. |
| `'asay <текст>` | Mensaje a todos los miembros de los gremios aliados. |
| `'gsay <текст>` | Envía mensajes a los miembros de tu gremio que están en línea. |
| `'rsay <текст>` | Un mensaje a los miembros de la propia raza; Se enumeran hobbits, elfos, enanos, drows, vampiros y orcos. |

## Artesanía

| Equipo | Destino |
| --- | --- |
| `'pc craft <число>` | Después de un intento exitoso, repita la producción del artículo seleccionado la cantidad especificada de veces. |
| `'craftcreate 0` | Destruir las cosas creadas; la descripción define esto como un modo de ahorro de recursos durante el entrenamiento. |
| `'craftcreate 1` | Dejar las cosas creadas nuevamente. |
| `'pc craft pack` | Seleccione una bolsa para guardar los artículos creados. Límite: 241 artículo por bolsa. |

## Carácter y habilidades

| Equipo | Destino |
| --- | --- |
| `'pc heal self` | Date un capricho con vendas. |
| `'pc heal lt` | Trate con vendajes del último objetivo. |
| `'pc quaf <тип>` | Bebe el tipo de poción indicado. Tipos disponibles: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana`, `lsd`. El comando se ingresa exactamente como `quaf` y el tipo de veneno se ingresa como `posion`. |
| `'pc follow start` | Elija una meta a seguir; una llamada repetida deja de seguir. |
| `'pc recharge on` / `'pc recharge off` | Activa o desactiva el modo de recarga de runas para Mark. la probabilidad indicada es 30%. |
| `'pc repeat on` / `'pc repeat off` | Habilite o deshabilite la extracción de recursos con repetición automática. |
| `'pc autoarm on` / `'pc autoarm off` | Habilite o deshabilite el equipamiento automático de armas después de `pc heal` y `pc quaf`. |
| `'pc mine <направление>` | Extrae mineral en la dirección seleccionada en relación con el personaje. La lista se escribe como `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`; repetir `ne` se conserva porque no se especifica la opción `nw`. |
| `'pc <skill>` | Utilice la habilidad por su nombre completo o abreviatura especificada de la siguiente tabla. |

### Nombres y abreviaturas de habilidades

| Habilidad | Opciones válidas |
| --- | --- |
| Anatomy | `ANATOMY`, `ANAT` |
| Animal Lore | `ANIMALLORE`, `ANLORE`, `ANL` |
| Animal Taming | `TAMING`, `TAME` |
| Arms Lore | `ARMSLORE`, `ARLORE`, `ARL` |
| Begging | `BEGGING`, `BEG` |
| Blacksmithing | `BLACKSMITHING`, `BLACKSMITH`, `BS` |
| Cartography | `CARTOGRAPHY`, `CT`, `CART` |
| Detecting Hidden | `DETECTINGHIDDEN`, `DETECTH`, `DH` |
| Enticement | `ENTICEMENT`, `ENT` |
| Evaluating Intelligence | `EVALUATINGINTEL`, `EVALINT`, `EI` |
| Forensic Evaluation | `FORENSICS`, `FR` |
| Hiding | `HIDING`, `HIDE` |
| Inscription | `INSCRIPTION`, `INSCRIPT`, `INSCR` |
| Identificación del artículo | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Identificación del gusto | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Prisión y estadísticas

| Comando/frase | Destino |
| --- | --- |
| `jail time left` | Mientras esté en prisión, muestre el tiempo restante en segundos. |
| `i want to be weakened` | Disminuye Strength en uno cerca del humanoide azul NPC. **Importante:** la página imprime la opción `weaked`, y en la descripción - `weakened`; La versión exacta aceptada por el servidor debe comprobarse en el juego. |
| `i want to be slower` | Disminuya Dexterity en uno cerca del NPC apropiado. |
| `i want to be stupid` | Disminuya Intelligence en uno cerca del NPC apropiado. |
| `i want to lock my <str\|dex\|int>` | Bloquea el crecimiento de la estadística seleccionada. |
| `i want to unlock my <str\|dex\|int>` | Desbloquea el crecimiento de la estadística seleccionada. |

El servidor puede procesar varios reintentos del comando de degradación con un retraso. No lo repitas a ciegas: hay una advertencia de que cinco repeticiones pueden reducir la estadística en cinco unidades.

## Manejo de animales

Reemplace `<имя>` con el nombre de su mascota.

| frase | Destino |
| --- | --- |
| `<имя> come` | Llama a tu mascota. |
| `<имя> kill` | Ordena un ataque al objetivo seleccionado. |
| `<имя> follow` | Orden para seguir al dueño. |
| `<имя> stop` | Detén a la mascota. |
| `<имя> release` | Libera a la mascota. |
| `<имя> transfer` | Transfiera su mascota a otro dueño a través de Target. |

## Gestión del hogar

Di frases dentro de tu casa y selecciona el objeto deseado del objetivo que aparece.

| frase | Destino |
| --- | --- |
| `I wish to lock this down` | Asegure el artículo en la casa. |
| `I wish to secure this` | Haga que el contenedor sea accesible sólo para el propietario y sus amigos. |
| `I wish to release this` | Desanclar o asegurar. |
| `I wish to remove this` | Elimina el elemento seleccionado en la casa de acuerdo con las reglas del servidor. |

## control de buques

| frase | Destino |
| --- | --- |
| `Forward` | Empiece a avanzar. |
| `Backward` | Empiece a moverse hacia atrás. |
| `Turn left` | Gire a la izquierda. |
| `Turn right` | Gire a la derecha. |
| `Turn around` | Gira 180 grados. |
| `One left` | Mueve una celda hacia la izquierda. |
| `One right` | Mueve una celda hacia la derecha. |
| `Drop anchor` | Eche el ancla y deténgase. |
| `Raise anchor` | Levantar el ancla. |
| `Convert to deed` | Hacer rodar el barco. |

## Cuenta bancaria

Estos equipos trabajan cerca del banquero.

| Equipo | Objeto y condiciones |
| --- | --- |
| `'bank add` | Elija oro y deposítelo en su cuenta bancaria; la tarifa indicada es 1%. |
| `'bank withdraw` | Retirar oro de la cuenta; la tarifa indicada es 4%. |
| `'bank balance` | Mostrar saldo de cuenta. |
| `'bank bill <число>` | Cree un cheque por el monto especificado; El precio indicado es 250 oro. |

## Gremio

Los equipos trabajan cerca de la piedra del gremio.

| Equipo | Objeto y condiciones |
| --- | --- |
| `'guild cloak 1` | Compra una capa de gremio normal; el precio indicado es 1 000 oro, 50% - al tesoro. |
| `'guild cloak 2` | Compra capa con `+5` defensa física y `+5` para toda resistencia mágica; el precio indicado es 10 000 oro, 50% - al tesoro. |
| `'guild cloak 3` | Tiene las mismas propiedades y precio que la opción 2. |
| `'guild cloak 4` | Compra capa con `+9` defensa física y `+9` para toda resistencia mágica; el precio indicado es 100 000 oro, 50% - al tesoro. |
| `'guild cloak 5` | Tiene las mismas propiedades y precio que la opción 2. |
| `'guild pay` | Paga el impuesto del gremio. |
| `'guild pay 0` | Pagar todas las deudas. |
| `'guild pay <число>` | Pague la cantidad especificada. |
| `'guild balance` | Muestra el estado de la tesorería del gremio. |

### Sólo para maestro de gremio

| Equipo | Objeto y condiciones |
| --- | --- |
| `'guild tax` | Retirar el impuesto establecido a todos los participantes. |
| `'guild tax <число>` | Establecer un impuesto para todos los participantes. |
| `'guild tax <число> <serial>` | Establece un impuesto para un personaje específico. |
| `'guild showtax` | Mostrar tabla de deuda. |
| `'guild withdraw <число>` | Retirar dinero del tesoro mediante cheque. Mínimo - 1 000 oro; el costo del cheque es 250 oro. |

## Otros comandos de personajes

| Equipo | Destino |
| --- | --- |
| `'pc status` | Muestra karma, fama, asesinatos, saciedad y resistencia mágica. |
| `'pc net` | Abra un conjunto de configuraciones para mostrar mensajes y objetos del servidor. |
| `'pc net all on` / `'pc net all off` | Activa o desactiva todos los mensajes del sistema. |
| `'pc norrobe on` / `'pc norrobe off` | Habilite o deshabilite la resurrección en la túnica de resurrección. La ortografía `norrobe` se mantuvo sin corrección. |
| `'pc lock <пароль>` | Bloquea el acceso de un personaje al banco. La contraseña no se puede publicar ni almacenar en el Wiki/script. |
| `'pc unlock <пароль>` | Desbloquear el acceso al banco. La contraseña no se puede publicar ni almacenar en el Wiki/script. |

Ver también: [Age of Power](ES-Age-of-Power), [misiones](ES-Age-of-Power-Quests), [elaboración y recursos](ES-Age-of-Power-Crafting), [seguridad y reglas](ES-Security-and-Server-Rules).

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [API](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes)
