[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API - Combate y habilidades

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-attack"></a>
### [UO.Attack](ES-UO-Topic-combat#uo-attack)

[Combate](ES-UO-Topic-combat)

Ataca un teléfono móvil con el ObjID especificado.

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](ES-UO-Topic-combat#uo-attacknearest)

[Combate](ES-UO-Topic-combat)

Selecciona un personaje por notoriedad y filtros adicionales de distancia, body, maxZ, más cercano, color, classMask, aliveOnly, visibleOnly, luego envía una solicitud de ataque. classMask selecciona reglas personalizadas para equipos equipados y su prioridad; las reglas se crean a través de UO.SetClassMask. Valor de retorno distinto de cero: seleccionado serial; 0 - no hay un objetivo adecuado. Admite argumentos 1–9.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](ES-UO-Topic-combat#uo-iswarmode)

[Combate](ES-UO-Topic-combat)

true, si el personaje o criatura seleccionada está en modo combate; en caso contrario false.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](ES-UO-Topic-combat#uo-lastattack)

[Combate](ES-UO-Topic-combat)

Devuelve el número de serie (ID) del último móvil que atacó el personaje.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](ES-UO-Topic-combat#uo-setwarmode)

[Combate](ES-UO-Topic-combat)

Activa o desactiva el modo de guerra del personaje (postura de combate).

<a id="api-uo-warmode"></a>
### [UO.WarMode](ES-UO-Topic-combat#uo-warmode)

[Combate](ES-UO-Topic-combat)

Activa 1, desactiva 0 o alterna el modo de combate por volteo.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](ES-UO-Topic-combat#uo-wartargetid)

[Combate](ES-UO-Topic-combat)

Devuelve el serial (ID) del objetivo de combate actual (el móvil que está siendo atacado actualmente).
