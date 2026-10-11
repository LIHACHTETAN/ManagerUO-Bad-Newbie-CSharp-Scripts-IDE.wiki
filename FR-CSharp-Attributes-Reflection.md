[Українська](CSharp-Attributes-Reflection) · [Русский](RU-CSharp-Attributes-Reflection) · [English](EN-CSharp-Attributes-Reflection) · [Deutsch](DE-CSharp-Attributes-Reflection) · [Français](FR-CSharp-Attributes-Reflection) · [Italiano](IT-CSharp-Attributes-Reflection) · [Español](ES-CSharp-Attributes-Reflection) · [繁體中文](ZH-TW-CSharp-Attributes-Reflection) · [日本語](JA-CSharp-Attributes-Reflection) · [한국어](KO-CSharp-Attributes-Reflection)

# Attributs, réflexion et dynamique

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

L'attribut stocke les métadonnées publicitaires ; il n'effectue pas nécessairement l'action lui-même. Reflection lit les informations sur les types et les membres au moment de l'exécution. `nameof` renvoie le nom de l'élément, `typeof` renvoie l'objet `Type`. `dynamic` diffère l'opération de liaison jusqu'à l'exécution.

```csharp
sealed class Example
{
    public string Name { get; set; } = "sample";
}
Type type = typeof(Example);
foreach (var property in type.GetProperties())
{
    UO.Print(property.Name);
}
```

```csharp
dynamic value = new { Name = "Ore", Amount = 3 };
UO.Print($"{value.Name}: {value.Amount}");
```

La réflexion et la dynamique ne donnent pas accès aux données de jeu que le client n'a pas reçues. Lors de l'appel d'un membre inconnu via dynamique, une erreur se produit au moment de l'exécution ; le code typé régulier le détecte souvent avant l'exécution.

Documentation officielle : [Attributs, réflexion et dynamique - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/reflection-and-attributes/).
