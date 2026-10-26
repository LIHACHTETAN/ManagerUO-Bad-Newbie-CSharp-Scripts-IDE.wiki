[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# Catálogos: qué se puede especificar en los parámetros

[Inicio](ES-Home) · [API por tarea](ES-UO-API-by-Topic) · [Todos los comandos A–Z](ES-Runtime-API-Alphabetical-Index)

Elige lo que quieres hacer. El catálogo contiene nombres y significados reales; siga el enlace al comando: su sintaxis, parámetros, resultados y ejemplos completos.

| Tarea | donde ir | ¿Qué encontrarás? |
| --- | --- | --- |
| Lanzar hechizo | [Todos los hechizos](ES-Spell-Catalog) | 182 registros de ocho escuelas, nombres exactos, ID global, palabras, reactivos y convocatoria Cast |
| Elige una escuela de magia | [Magia](ES-Spells-Magery) · [Nigromancia](ES-Spells-Necromancy) · [Caballería](ES-Spells-Chivalry) · [Bushido](ES-Spells-Bushido) · [Ninjitsu](ES-Spells-Ninjitsu) · [Tejido de hechizos](ES-Spells-Spellweaving) · [Misticismo](ES-Spells-Mysticism) · [Maestría](ES-Spells-Mastery) | Lista separada de escuelas seleccionadas |
| Usar o probar habilidad | [Habilidades](ES-Skill-Catalog) | Todos los nombres del diccionario UseSkill, diferencias de activación y lectura, índices y ejemplos |
| Comprar o vender productos | [Listados de tiendas](ES-Shop-Lists) | Cómo configurar reglas, abrir una tienda y procesar una oferta; ¿En qué se diferencian las reglas de GetShopList? |
| Seleccionar artículo o contenedor | [Objetos](ES-UO-Topic-items) · [Objetivos](ES-UO-Topic-targeting) | Serial, type, contenedores y acciones de focalización |
| Comprender constante o capa | [Constantes y valores especiales](ES-Constants-and-Special-Values) | Capas de equipos, nombres de objetos, direcciones y valores especiales |

## Situaciones a menudo incomprensibles

- **Quiero esconderme:** [UseSkill("Ocultar")](ES-UO-Topic-skills#uouseskill-1). Para ello no agregues self, distancia o notoriedad.
- **Quiero dirigir la habilidad a un personaje:** [UseSkill](ES-UO-Topic-skills#uouseskill-1) toma un nombre; el objetivo prepara WaitTargetObject por separado.
- **Quiero usar un hechizo de movimiento:** [Cast](ES-UO-Topic-magic#uocast-1) toma el nombre de [catálogo de hechizos](ES-Spell-Catalog); Para la runa, configure [objetivo](ES-UO-Topic-targeting#uowaittargetobject-1) por separado.
- **Quiero verificar el vuelo:** [Flying](ES-UO-Topic-character#uoflying) lee el estado; [ToggleFly](ES-UO-Topic-character-Part-4#uotogglefly) solicita el cambio.
- **Quiero varias notoriedad al mismo tiempo:** [FindNotoriety](ES-UO-Topic-search-Part-2#uofindnotoriety) explica la máscara 5|6; Cast no acepta este tipo de filtros.


[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [API](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes)
