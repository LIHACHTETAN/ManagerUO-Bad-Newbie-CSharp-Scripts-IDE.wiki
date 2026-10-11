[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Quêtes et vertus

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Demandes générales des clients pour les quêtes et les vertus. Les missions du serveur Age of Power sont décrites dans une section distincte du Wiki.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| QuestRequest | [UO.QuestRequest](FR-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](FR-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](FR-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](FR-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Quêtes / Vertus

[UO.QuestRequest](FR-API-UO-QuestRequest) · [UO.GetQuestArrow](FR-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](FR-API-UO-ReqVirtuesGump) · [UO.UseVirtue](FR-API-UO-UseVirtue)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetQuestArrow

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Paramètres, résultat et tous les scénarios](FR-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
