[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Tiempo de ejecución API: transmitir comandos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-cast"></a>
### [UO.Cast](ES-UO-Topic-magic#uo-cast)

[Magia](ES-UO-Topic-magic)

Solicita el uso de un hechizo por su nombre. Exactamente un parámetro: spellName, por ejemplo UO.Cast("Heal"). El objetivo se selecciona por separado: con el mouse usando la mira que aparece o mediante WaitTargetObject antes de Cast. Aceptar una solicitud no confirma un efecto exitoso.


<a id="api-uo-castability"></a>
### [UO.CastAbility](ES-UO-Topic-magic#uo-castability)

[Magia](ES-UO-Topic-magic)

Alterna la habilidad actualmente seleccionada del arma actual a través de UseAbility: al llamar nuevamente a una habilidad ya seleccionada se anula su selección.


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](ES-UO-Topic-magic#uo-casttoobject)

[Magia](ES-UO-Topic-magic)

Coloca un objetivo de objeto en espera y envía un hechizo por nombre o numérico ID.


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](ES-UO-Topic-magic#uo-isactivespellability)

[Magia](ES-UO-Topic-magic)

Comprueba si el servidor ha informado del estado activo de la habilidad/hechizo seleccionado. Útil antes de reactivar una habilidad canalizada. No enciende nada, no lanza ni selecciona un objetivo.


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](ES-UO-Topic-magic#uo-ticksspell)

[Magia](ES-UO-Topic-magic)

Lee la marca guardada TicksSpell.
