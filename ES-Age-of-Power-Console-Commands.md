# Age of Power — comandos de consola del jugador

<!-- LOCALIZED-NAVIGATION:START -->
**Navegación:**
- [Guía](Manual-ES)
- [Instalación](ES-Installation)
- [Bad Newbie](ES-Bad-Newbie)
- [Runtime e IDE de Basic](ES-Basic)
- [AutoLoad y macros](ES-AutoLoad)
- [Manual de API](ES-API-Manual)
- [Runtime API completa](Runtime-API-Manual)
- [Compilación y pruebas](ES-Build-and-Testing)
- [Solución de problemas](ES-Troubleshooting)
- [Idiomas](Languages)

**Age of Power:**
- [Descripción](ES-Age-of-Power)
- [Comandos del servidor](ES-Age-of-Power-Console-Commands)
- [Misiones](ES-Age-of-Power-Quests)
- [Fabricación](ES-Age-of-Power-Crafting)
- [Recursos](ES-Age-of-Power-Resources)
- [Catálogo de objetos](ES-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## Qué son estos comandos

Los comandos de Age of Power son frases que pronuncia el personaje dentro del juego. ClassicUO las envía al servidor como paquetes de habla normales, y el servidor decide si una cadena es un comando o habla normal. No forman parte de la API de Basic IDE Runtime y no deben añadirse al [manual de la API de Basic](EU-API-Manual).

Usa el apóstrofo ASCII normal `'` como prefijo para poder copiar los comandos sin problemas.

### Introducción manual

Abre la línea de entrada del juego, escribe el comando completo y pulsa `Enter`:

```text
'pc status
```

### Llamar a un comando desde un script de Basic

Usa `UO.Say` para enviar la cadena al servidor como habla:

```basic
SUB Main()
    UO.Say("'pc status")
END SUB
```

No uses la llamada local `UO.Exec(...)` para un comando del servidor; está destinada a los comandos de Basic Runtime.

## Comandos principales

| Comando o frase | Función |
| --- | --- |
| `bank` | Abre la caja bancaria personal del personaje cuando se usa cerca de un banquero. |
| `guards` | Llama a un guardia contra un Murderer o Criminal dentro de la Guard Zone de una ciudad. |

## Vendedores

Sustituye `<name>` por el nombre exacto del vendedor NPC.

| Comando o frase | Función y condiciones |
| --- | --- |
| `<name> buy` | Abre la lista de mercancías del NPC cercano. |
| `<name> sell` | Muestra los objetos de la mochila que el NPC está dispuesto a comprar. |
| `<name> balance` | Muestra el saldo de tu propio vendedor. |
| `<name> gold` | Recoge el oro ganado por tu propio vendedor. |
| `<name> deed` | Retira a tu propio vendedor; requiere 40 000 de oro en la cuenta bancaria y los objetos no vendidos se trasladan al banco. |
| `'pc allprice` | Fija un precio para todas las mercancías de la bolsa. |

## Comandos generales

| Comando | Función |
| --- | --- |
| `'time` | Muestra la hora actual. |
| `'name` | Muestra el nombre. |
| `'where` | Muestra las coordenadas actuales del personaje. |
| `'changepack` | Cambia la mochila principal; la nueva mochila debe estar dentro de la actual. |
| `'rstats <radius>` | Muestra el número de objetos dentro del radio indicado. |
| `'allnames` | No hay descripción. |
| `'resend` | Actualiza la pantalla; se recomienda cuando las texturas se muestran de forma incorrecta. |

## Comunicación

| Comando o prefijo | Función |
| --- | --- |
| `! <text>` | Grita. Alcance: `SumStat / 10` pasos. |
| `; <text>` | Susurra. Alcance: varios pasos o `SumStat / 100`. |
| `'asay <text>` | Envía un mensaje a todos los miembros de los gremios aliados. |
| `'gsay <text>` | Envía un mensaje a los miembros conectados de tu gremio. |
| `'rsay <text>` | Envía un mensaje a los miembros de tu raza: hobbits, elfos, enanos, drow, vampiros y orcos. |

## Fabricación

| Comando | Función |
| --- | --- |
| `'pc craft <number>` | Después de un intento satisfactorio, repite la fabricación del objeto seleccionado el número de veces indicado. |
| `'craftcreate 0` | Destruye los objetos creados como modo de entrenamiento que ahorra recursos. |
| `'craftcreate 1` | Vuelve a conservar los objetos creados. |
| `'pc craft pack` | Selecciona la bolsa para los objetos fabricados. Límite: 241 objetos por bolsa. |

## Personaje y habilidades

| Comando | Función |
| --- | --- |
| `'pc heal self` | Usa vendas sobre ti mismo. |
| `'pc heal lt` | Usa vendas sobre el último objetivo. |
| `'pc quaf <type>` | Bebe el tipo de poción indicado: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana` o `lsd`. Las grafías admitidas incluyen `quaf` y `posion`. |
| `'pc follow start` | Selecciona un objetivo al que seguir; al volver a llamarlo se deja de seguir. |
| `'pc recharge on` / `'pc recharge off` | Activa o desactiva la recarga de runas durante Mark. Probabilidad: 30%. |
| `'pc repeat on` / `'pc repeat off` | Activa o desactiva la repetición automática de la recolección de recursos. |
| `'pc autoarm on` / `'pc autoarm off` | Activa o desactiva el reequipamiento automático del arma después de `pc heal` y `pc quaf`. |
| `'pc mine <direction>` | Extrae mineral en la dirección seleccionada respecto al personaje: `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`. |
| `'pc <skill>` | Usa una habilidad por su nombre completo o una de las abreviaturas de la tabla siguiente. |

### Nombres y abreviaturas de habilidades

| Habilidad | Formas admitidas |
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
| Item Identification | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Taste Identification | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Cárcel y estadísticas

| Comando o frase | Función |
| --- | --- |
| `jail time left` | Muestra el tiempo de cárcel restante en segundos mientras el personaje está encarcelado. |
| `i want to be weakened` | Reduce Strength en uno cerca de un NPC humanoide azul. |
| `i want to be slower` | Reduce Dexterity en uno cerca del NPC correspondiente. |
| `i want to be stupid` | Reduce Intelligence en uno cerca del NPC correspondiente. |
| `i want to lock my <str\|dex\|int>` | Bloquea el aumento de la estadística seleccionada. |
| `i want to unlock my <str\|dex\|int>` | Desbloquea el aumento de la estadística seleccionada. |

El servidor puede procesar con retraso varios comandos repetidos de reducción de estadísticas. No repitas uno a ciegas: cinco repeticiones pueden reducir la estadística en cinco puntos.

## Control de mascotas

Sustituye `<name>` por el nombre de la mascota.

| Frase | Función |
| --- | --- |
| `<name> come` | Llama a la mascota para que se acerque. |
| `<name> kill` | Ordena a la mascota que ataque al objetivo seleccionado. |
| `<name> follow` | Ordena a la mascota que siga a su dueño. |
| `<name> stop` | Detiene a la mascota. |
| `<name> release` | Libera a la mascota. |
| `<name> transfer` | Transfiere la mascota a otro dueño mediante un cursor de objetivo. |

## Control de casas

Pronuncia estas frases dentro de tu casa y selecciona el objeto deseado con el cursor de objetivo que aparece.

| Frase | Función |
| --- | --- |
| `I wish to lock this down` | Fija un objeto en la casa. |
| `I wish to secure this` | Hace que un contenedor solo sea accesible para el dueño y sus amigos. |
| `I wish to release this` | Libera un objeto fijado o protegido. |
| `I wish to remove this` | Retira el objeto seleccionado de la casa según las reglas del servidor. |

## Control de barcos

| Frase | Función |
| --- | --- |
| `Forward` | Empieza a avanzar. |
| `Backward` | Empieza a retroceder. |
| `Turn left` | Gira a la izquierda. |
| `Turn right` | Gira a la derecha. |
| `Turn around` | Hace girar el barco 180 grados. |
| `One left` | Se desplaza una casilla a la izquierda. |
| `One right` | Se desplaza una casilla a la derecha. |
| `Drop anchor` | Echa el ancla y detiene el barco. |
| `Raise anchor` | Leva el ancla. |
| `Convert to deed` | Vuelve a convertir el barco en una escritura. |

## Cuenta bancaria

Estos comandos funcionan cerca de un banquero.

| Comando | Función y condiciones |
| --- | --- |
| `'bank add` | Selecciona oro y lo deposita en la cuenta bancaria; la comisión es del 1%. |
| `'bank withdraw` | Retira oro de la cuenta; la comisión es del 4%. |
| `'bank balance` | Muestra el saldo de la cuenta. |
| `'bank bill <number>` | Crea un cheque por la cantidad indicada; cuesta 250 de oro. |

## Gremio

Estos comandos funcionan cerca de la guild stone.

| Comando | Función y condiciones |
| --- | --- |
| `'guild cloak 1` | Compra una capa de gremio estándar; el precio es de 1 000 de oro y el 50% se ingresa en la tesorería. |
| `'guild cloak 2` | Compra una capa con `+5` de defensa física y `+5` a todas las resistencias mágicas; el precio es de 10 000 de oro y el 50% se ingresa en la tesorería. |
| `'guild cloak 3` | Tiene las mismas propiedades y el mismo precio que la variante 2. |
| `'guild cloak 4` | Compra una capa con `+9` de defensa física y `+9` a todas las resistencias mágicas; el precio es de 100 000 de oro y el 50% se ingresa en la tesorería. |
| `'guild cloak 5` | Tiene las mismas propiedades y el mismo precio que la variante 2. |
| `'guild pay` | Paga el impuesto del gremio. |
| `'guild pay 0` | Paga todo el saldo pendiente. |
| `'guild pay <number>` | Paga la cantidad indicada. |
| `'guild balance` | Muestra el saldo de la tesorería del gremio. |

### Gremio Master only

| Comando | Función y condiciones |
| --- | --- |
| `'guild tax` | Recauda de todos los miembros el impuesto configurado. |
| `'guild tax <number>` | Fija el impuesto para todos los miembros. |
| `'guild tax <number> <serial>` | Fija el impuesto para un personaje. |
| `'guild showtax` | Muestra la tabla de saldos pendientes. |
| `'guild withdraw <number>` | Retira dinero de la tesorería mediante un cheque. Mínimo: 1 000 de oro; coste del cheque: 250 de oro. |

## Otros comandos del personaje

| Comando | Función |
| --- | --- |
| `'pc status` | Muestra karma, fama, muertes, saciedad y resistencias mágicas. |
| `'pc net` | Abre la configuración de visualización de mensajes y objetos del servidor. |
| `'pc net all on` / `'pc net all off` | Activa o desactiva todos los mensajes del sistema. |
| `'pc norrobe on` / `'pc norrobe off` | Activa o desactiva la resurrección con una resurrection robe. La grafía `norrobe` se mantiene sin corregir. |
| `'pc lock <password>` | Bloquea el acceso bancario del personaje. No incluyas ni guardes nunca la contraseña en la Wiki ni en un script. |
| `'pc unlock <password>` | Desbloquea el acceso bancario. No incluyas ni guardes nunca la contraseña en la Wiki ni en un script. |

Véase también: [Age of Power](ES-Age-of-Power), [misiones](ES-Age-of-Power-Quests), [fabricación y recursos](ES-Age-of-Power-Crafting), [manual en inglés](Manual-EU).

<!-- LOCALIZED-NAVIGATION:START -->
**Navegación:**
- [Guía](Manual-ES)
- [Instalación](ES-Installation)
- [Bad Newbie](ES-Bad-Newbie)
- [Runtime e IDE de Basic](ES-Basic)
- [AutoLoad y macros](ES-AutoLoad)
- [Manual de API](ES-API-Manual)
- [Runtime API completa](Runtime-API-Manual)
- [Compilación y pruebas](ES-Build-and-Testing)
- [Solución de problemas](ES-Troubleshooting)
- [Idiomas](Languages)

**Age of Power:**
- [Descripción](ES-Age-of-Power)
- [Comandos del servidor](ES-Age-of-Power-Console-Commands)
- [Misiones](ES-Age-of-Power-Quests)
- [Fabricación](ES-Age-of-Power-Crafting)
- [Recursos](ES-Age-of-Power-Resources)
- [Catálogo de objetos](ES-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
