[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Tiempo de ejecución API: indicadores de estado

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-alive"></a>
### [UO.Alive](ES-UO-Topic-character#uo-alive)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-dead"></a>
### [UO.Dead](ES-UO-Topic-character#uo-dead)

[Personaje](ES-UO-Topic-character)

Devuelve true si el personaje está muerto, false en caso contrario.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](ES-UO-Topic-character#uo-getalive)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getdead"></a>
### [UO.GetDead](ES-UO-Topic-character#uo-getdead)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](ES-UO-Topic-character-Part-2#uo-gethidden)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](ES-UO-Topic-character-Part-2#uo-getpoisoned)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-hidden"></a>
### [UO.Hidden](ES-UO-Topic-character-Part-3#uo-hidden)

[Personaje](ES-UO-Topic-character)

El móvil está oculto, utiliza IsHidden.

<a id="api-uo-isalive"></a>
### [UO.IsAlive](ES-UO-Topic-character-Part-3#uo-isalive)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-isdead"></a>
### [UO.IsDead](ES-UO-Topic-character-Part-3#uo-isdead)

[Personaje](ES-UO-Topic-character)

el móvil está muerto, false en caso contrario.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](ES-UO-Topic-character-Part-3#uo-ishidden)

[Personaje](ES-UO-Topic-character)

el móvil está oculto (invisible), false en caso contrario.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](ES-UO-Topic-character-Part-3#uo-ispoisoned)

[Personaje](ES-UO-Topic-character)

el móvil está envenenado, false en caso contrario.

<a id="api-uo-poison"></a>
### [UO.Poison](ES-UO-Topic-character-Part-4#uo-poison)

[Personaje](ES-UO-Topic-character)

Aplica envenenamiento de habilidad a la botella de veneno y al objeto.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](ES-UO-Topic-character-Part-4#uo-poisoned)

[Personaje](ES-UO-Topic-character)

Devuelve true si el propio personaje está actualmente envenenado; en caso contrario, false.

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](ES-UO-Topic-character-Part-4#uo-ticksdead)

[Personaje](ES-UO-Topic-character)

En la primera lectura en estado de muerte, almacena UO.Timer y devuelve esa etiqueta. Son décimas de segundo, no la duración desde el momento de la muerte; la ausencia de una muerte registrada da 0.
