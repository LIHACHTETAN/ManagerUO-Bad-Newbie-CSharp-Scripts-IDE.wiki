# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Décode la notation littérale EasyUO en base 26 avec A=0.

## Syntaxe exacte

```text
UO.EUO2ID(EUO:Any) -> Any
```

## Paramètres

- `EUO` — Chaîne/valeur EasyUO. Les lettres sont converties en majuscules ; les caractères autres que des lettres sont ignorés.

## Retour

Integer — valeur numérique reçue en bits 32 ; ce n'est pas une chaîne hex.

## Comportement

- Calcule séquentiellement value=value*26+(letter-A). L'accumulateur uint exécute unchecked, de sorte que le débordement s'enroule autour des bits 32. Une chaîne vide et une chaîne sans lettres donnent 0. Ne cherche aucun objet dans le monde.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Décode la notation de lettres EasyUO en base 26 avec A=0. Calcule séquentiellement value=value*26+(letter-A). L'accumulateur uint exécute unchecked, le débordement est donc enroulé autour des bits 32. Une chaîne vide et une chaîne sans lettres donnent 0. Ne cherche aucun objet dans le monde.

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

La méthode `DecodeEasyUoId` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `DecodeEasyUoId`.

Résultat de la commande externe : Integer - la valeur numérique résultante du bit 32 ; ce n'est pas une chaîne hex.


## Exemples

### Valeur d'une seule lettre

```vb
# Valeur d'une seule lettre
#
# Décode la notation littérale EasyUO en base 26 avec A=0.
#
# Integer — valeur numérique reçue en bits 32 ; ce n'est pas une chaîne hex.

SUB Main()
    # B code le nombre 1.

    # B code le nombre 1.
    VAR value = UO.EUO2ID('B')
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
# Integer — valeur numérique reçue en bits 32 ; ce n'est pas une chaîne hex.

SUB Main()
    # Le cas n’est pas important ; Le trait d'union et le point d'exclamation sont ignorés.

    # Le cas n’est pas important ; Le trait d'union et le point d'exclamation sont ignorés.
    VAR value = UO.EUO2ID('b-!')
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
# Integer — valeur numérique reçue en bits 32 ; ce n'est pas une chaîne hex.

SUB Main()
    # A code zéro ; le résultat n'indique pas l'objet trouvé.

    # A code zéro ; le résultat n'indique pas l'objet trouvé.
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- A code zéro ; le résultat n'indique pas l'objet trouvé.

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
