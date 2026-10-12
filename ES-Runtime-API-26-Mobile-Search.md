[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# Tiempo de ejecución API - Buscar caracteres

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](ES-UO-Topic-search#uo-findbynotoriety)

[Buscar](ES-UO-Topic-search)

Busca un personaje cargado por distancia y máscara de notoriedad. Devuelve serial o 0. Acepta argumentos de 2 a 32: distancia y valores de notoriedad hasta 31. La máscara también se puede pasar como una cadena o una matriz; Se aplican filtros de búsqueda generales.

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](ES-UO-Topic-search-Part-2#uo-findmobile)

Encuentra el personaje/criatura cargado más cercano usando filtros de cadena conjunta. El propio jugador queda excluido.

Las búsquedas cargaron móviles ClassicUO con filtros de estado/rango/vertical/dirección/tipo progresivamente más estrechos. La forma sin argumentos equivale a que todos los filtros estén configurados en "todos". Devuelve el mobile serial o 0 seleccionado cuando ningún mobile coincide.
