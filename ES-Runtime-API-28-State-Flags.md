[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Tiempo de ejecución API: indicadores de estado

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-alive"></a>
### [UO.Alive](ES-API-UO-Alive)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-dead"></a>
### [UO.Dead](ES-API-UO-Dead)

[Personaje](ES-UO-Topic-character)

Devuelve true si el personaje está muerto, false en caso contrario.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](ES-API-UO-GetAlive)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getdead"></a>
### [UO.GetDead](ES-API-UO-GetDead)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](ES-API-UO-GetHidden)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](ES-API-UO-GetPoisoned)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-hidden"></a>
### [UO.Hidden](ES-API-UO-Hidden)

[Personaje](ES-UO-Topic-character)

El móvil está oculto, utiliza IsHidden.

<a id="api-uo-isalive"></a>
### [UO.IsAlive](ES-API-UO-IsAlive)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-isdead"></a>
### [UO.IsDead](ES-API-UO-IsDead)

[Personaje](ES-UO-Topic-character)

el móvil está muerto, false en caso contrario.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](ES-API-UO-IsHidden)

[Personaje](ES-UO-Topic-character)

el móvil está oculto (invisible), false en caso contrario.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](ES-API-UO-IsPoisoned)

[Personaje](ES-UO-Topic-character)

el móvil está envenenado, false en caso contrario.

<a id="api-uo-poison"></a>
### [UO.Poison](ES-API-UO-Poison)

[Personaje](ES-UO-Topic-character)

Aplica envenenamiento de habilidad a la botella de veneno y al objeto.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](ES-API-UO-Poisoned)

[Personaje](ES-UO-Topic-character)

Devuelve true si el propio personaje está actualmente envenenado; en caso contrario, false.

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](ES-API-UO-TicksDead)

[Personaje](ES-UO-Topic-character)

En la primera lectura en estado de muerte, almacena UO.Timer y devuelve esa etiqueta. Son décimas de segundo, no la duración desde el momento de la muerte; la ausencia de una muerte registrada da 0.
