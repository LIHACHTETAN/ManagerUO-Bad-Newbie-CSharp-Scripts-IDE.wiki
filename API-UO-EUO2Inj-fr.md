# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Décode la notation littérale EasyUO en base 26 avec A=0.

## Syntaxe exacte

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## Paramètres

- `easyValue` — Chaîne/valeur EasyUO. Les lettres sont converties en majuscules ; les caractères autres que des lettres sont ignorés.

## Retour

String — Chaîne hex Injection du serial résultant.

## Comportement

- Calcule séquentiellement value=value*26+(letter-A). L'accumulateur uint exécute unchecked, de sorte que le débordement s'enroule autour des bits 32. Une chaîne vide et une chaîne sans lettres donnent 0. Ne cherche aucun objet dans le monde.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. EUO2Inj

Décode la notation de lettres EasyUO en base 26 avec A=0. Calcule séquentiellement value=value*26+(letter-A). L'accumulateur uint exécute unchecked, le débordement est donc enroulé autour des bits 32. Une chaîne vide et une chaîne sans lettres donnent 0. Ne cherche aucun objet dans le monde.

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `EUO2Inj`.

Résultat de la commande externe : String - Chaîne hex Injection du serial reçu.


## Exemples

### Valeur d'une seule lettre

```vb
# Valeur d'une seule lettre
#
# Décode la notation littérale EasyUO en base 26 avec A=0.
#
# String — Chaîne hex Injection du serial résultant.

SUB Main()
    # B code le nombre 1.

    # B code le nombre 1.
    VAR value = UO.EUO2Inj('B')
    UO.Print(CStr(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- B code le nombre 1.

### Caractères autres que des lettres

```vb
# Caractères autres que des lettres
#
# Décode la notation littérale EasyUO en base 26 avec A=0.
#
# String — Chaîne hex Injection du serial résultant.

SUB Main()
    # Le cas n’est pas important ; Le trait d'union et le point d'exclamation sont ignorés.

    # Le cas n’est pas important ; Le trait d'union et le point d'exclamation sont ignorés.
    VAR value = UO.EUO2Inj('b-!')
    UO.Print(CStr(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le cas n’est pas important ; Le trait d'union et le point d'exclamation sont ignorés.

### Entrée nulle

```vb
# Entrée nulle
#
# Décode la notation littérale EasyUO en base 26 avec A=0.
#
# String — Chaîne hex Injection du serial résultant.

SUB Main()
    # A code zéro ; le résultat n'indique pas l'objet trouvé.

    # A code zéro ; le résultat n'indique pas l'objet trouvé.
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- A code zéro ; le résultat n'indique pas l'objet trouvé.

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
