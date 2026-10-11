[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Tiempo de ejecución API: transmitir comandos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-cast"></a>
### [UO.Cast](ES-UO-Topic-magic#uo-cast)

[Magia](ES-UO-Topic-magic)

Envía una solicitud para usar un hechizo/habilidad. El formato de cadena con un argumento devuelve 1 si el cliente acepta la solicitud y 0 si el nombre es desconocido o rechazado. Esto no es una confirmación de un efecto exitoso en el servidor. El formulario con objetivo primero pone en cola el objetivo y luego envía la acción. Formularios compactos con target=0/-1 buscan un personaje usando filtros; serial explícito se utiliza directamente. El último indicador UO.Wait/waitTarget permite esperar a que se consuma la cola de destino hasta 1000 ms; cuando se agota el tiempo de espera, se devuelve 0 y se borra la cola. La bandera no es una duración en milisegundos.

<a id="api-uo-castability"></a>
### [UO.CastAbility](ES-UO-Topic-magic#uo-castability)

[Magia](ES-UO-Topic-magic)

Activa una habilidad de arma por su nombre o numérico ID. CastAbility es un alias de UseAbility. Devuelve 0 si ID no es válido o no tiene carácter; Aceptar una solicitud no garantiza un acceso exitoso al servidor.

<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](ES-UO-Topic-magic#uo-casttoobject)

[Magia](ES-UO-Topic-magic)

Queues/sets the object target and submits the spell through the ClassicUO cast bridge. The target UO.Wait is cancelled when the cast request itself is rejected so a failed `CastToObject` does not leave a stale target trap behind.

<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](ES-UO-Topic-magic#uo-isactivespellability)

[Magia](ES-UO-Topic-magic)

Devuelve true si el hechizo o habilidad especificado está actualmente activo en el personaje; en caso contrario, false.

<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](ES-UO-Topic-magic#uo-ticksspell)

[Magia](ES-UO-Topic-magic)

Devuelve el valor almacenado de UO.Timer en el momento en que se aceptó la solicitud de transmisión. La unidad es una décima de segundo; no confirma el resultado del hechizo.
