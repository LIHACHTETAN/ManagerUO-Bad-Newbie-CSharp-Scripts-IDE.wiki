[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Tiempo de ejecución API - Habilidades de armas

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](ES-UO-Topic-combat#uo-getabilityid)

[Combate](ES-UO-Topic-combat)

Resuelve el nombre de la habilidad de un arma en su número ID a través del catálogo de habilidades del cliente. Para la conversión inversa, use GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](ES-UO-Topic-combat#uo-getabilityname)

[Combate](ES-UO-Topic-combat)

Devuelve el nombre de la habilidad del arma en ID, comenzando con 1. Desconocido ID devuelve la cadena vacía.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](ES-UO-Topic-combat#uo-getactiveability)

[Combate](ES-UO-Topic-combat)

Devuelve el nombre de la habilidad de combate actualmente activa del personaje como una cadena.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](ES-UO-Topic-combat#uo-getweaponabilities)

[Combate](ES-UO-Topic-combat)

Devuelve una serie de habilidades de armas ID positivas del personaje actual. La bandera de habilidad activa se elimina de ID. Si no hay ningún personaje/habilidades, la matriz está vacía.

<a id="api-uo-useability"></a>
### [UO.UseAbility](ES-UO-Topic-combat#uo-useability)

[Combate](ES-UO-Topic-combat)

Activa una habilidad de arma por su nombre o numérico ID. CastAbility es un alias de UseAbility. Devuelve 0 si ID no es válido o no tiene carácter; Aceptar una solicitud no garantiza un acceso exitoso al servidor.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](ES-UO-Topic-combat#uo-useprimaryability)

[Combate](ES-UO-Topic-combat)

Activa la habilidad del arma principal del arma actualmente equipada.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](ES-UO-Topic-combat#uo-usesecondaryability)

[Combate](ES-UO-Topic-combat)

Activa la habilidad del arma secundaria del arma actualmente equipada.
