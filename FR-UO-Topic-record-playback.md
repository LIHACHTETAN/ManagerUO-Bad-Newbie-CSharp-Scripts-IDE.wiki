[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# Enregistrement / Lecture

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Enregistrez et répétez les actions prises en charge. La composition des restrictions d'enregistrement et de lecture est déterminée par la mise en œuvre des commandes.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| SetRec | [UO.SetRec](FR-API-UO-SetRec) |
| UseRec | [UO.UseRec](FR-API-UO-UseRec) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Enregistrement

[UO.SetRec](FR-API-UO-SetRec) · [UO.UseRec](FR-API-UO-UseRec)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.SetRec

[Paramètres, résultat et tous les scénarios](FR-API-UO-SetRec)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[Paramètres, résultat et tous les scénarios](FR-API-UO-UseRec)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```
