# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie le nom du caractère uniquement pour le sélecteur exact character.

## Syntaxe exacte

```text
UO.GetInfo(arg:String) -> String
```

## Paramètres

- `arg` — String. La valeur exacte sensible à la casse character appelle GetName("self") ; toute autre valeur n'est pas reconnue.

## Retour

String - le nom de votre personnage pour character ; chaîne littérale UNKNOWN pour tous les autres arguments. S'il n'y a aucun caractère, le nom peut être vide.

## Comportement

- La comparaison StringComparison.Ordinal est sensible à la casse. Seul le sélecteur character est pris en charge. La commande n'effectue pas de requêtes réseau : elle lit le nom à partir du modèle de caractère local. La fenêtre FillInfoWindow est contrôlée séparément.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetInfo

Renvoie le nom du caractère uniquement pour le sélecteur exact character. La comparaison StringComparison.Ordinal est sensible à la casse. Seul le sélecteur character est pris en charge. La commande n'effectue pas de requêtes réseau : elle lit le nom à partir du modèle de caractère local. La fenêtre FillInfoWindow est contrôlée séparément.

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetInfo`.

Résultat de la commande externe : String - le nom de votre personnage pour character ; chaîne littérale UNKNOWN pour tous les autres arguments. S'il n'y a aucun caractère, le nom peut être vide.


## Exemples

### Nom du personnage

```vb
# Nom du personnage
#
# Renvoie le nom du caractère uniquement pour le sélecteur exact character.
#
# String - le nom de votre personnage pour character ; chaîne littérale UNKNOWN pour tous les
# autres arguments. S'il n'y a aucun caractère, le nom peut être vide.

SUB Main()
    # Le littéral exact character se lit self.

    # Le littéral exact character se lit self.
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le littéral exact character se lit self.

### Registre différent

```vb
# Registre différent
#
# Renvoie le nom du caractère uniquement pour le sélecteur exact character.
#
# String - le nom de votre personnage pour character ; chaîne littérale UNKNOWN pour tous les
# autres arguments. S'il n'y a aucun caractère, le nom peut être vide.

SUB Main()
    # Character ne correspond pas et renvoie UNKNOWN.

    # Character ne correspond pas et renvoie UNKNOWN.
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**Explication des paramètres et du déroulement:**

- Character ne correspond pas et renvoie UNKNOWN.

### Sélecteur inconnu

```vb
# Sélecteur inconnu
#
# Renvoie le nom du caractère uniquement pour le sélecteur exact character.
#
# String - le nom de votre personnage pour character ; chaîne littérale UNKNOWN pour tous les
# autres arguments. S'il n'y a aucun caractère, le nom peut être vide.

SUB Main()
    # profile n'est pas pris en charge par cette implémentation.

    # profile n'est pas pris en charge par cette implémentation.
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**Explication des paramètres et du déroulement:**

- profile n'est pas pris en charge par cette implémentation.

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
