[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Missioni e virtù

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Richieste generali dei clienti per missioni e virtù. Le missioni del server Age of Power sono descritte in una sezione separata del Wiki.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| QuestRequest | [UO.QuestRequest](IT-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](IT-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](IT-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](IT-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Missioni/virtù

[UO.QuestRequest](IT-API-UO-QuestRequest) · [UO.GetQuestArrow](IT-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](IT-API-UO-ReqVirtuesGump) · [UO.UseVirtue](IT-API-UO-UseVirtue)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetQuestArrow

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Parametri, risultato e tutti gli scenari](IT-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
