# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l'objet hue et le formate sous forme de chaîne hexadécimale.

## Syntaxe exacte

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## Paramètres

- `id` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

## Retour

String de la forme "0x0481" - hue/code couleur, quatre chiffres hex après 0x. Pour un objet manquant, "0x0000" est renvoyé ; le même code se produit pour un élément non peint. La couleur n'est pas graphic/type ou unique à serial.

## Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetColor

Lit l'objet hue et le formate sous forme de chaîne hexadécimale. Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur. Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetColor`.

#### 2. GetColor

La méthode `GetColor` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetColor` sont appelés.

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetColor`.

#### 3. GetColor

La méthode `GetColor` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetColor`.

Résultat de la commande externe : String de la forme "0x0481" - hue/code couleur, quatre chiffres hex après 0x. Pour un objet manquant, "0x0000" est renvoyé ; le même code se produit pour un élément non peint. La couleur n'est pas graphic/type ou unique à serial.


## Exemples

### Découvrez la couleur du dernier article

```vb
# Découvrez la couleur du dernier article
#
# Lit l'objet hue et le formate sous forme de chaîne hexadécimale.
#
# String de la forme "0x0481" - hue/code couleur, quatre chiffres hex après 0x. Pour un objet
# manquant, "0x0000" est renvoyé ; le même code se produit pour un élément non peint. La couleur
# n'est pas graphic/type ou unique à serial.

SUB Main()
    # id=lastobject - dernier objet utilisé.
    # Le résultat est déjà une chaîne hex et ne nécessite pas Int2Hex.

    # id=lastobject - dernier objet utilisé.
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**Explication des paramètres et du déroulement:**

- id=lastobject - dernier objet utilisé.
- Le résultat est déjà une chaîne hex et ne nécessite pas Int2Hex.

### Cherchez un objet de la même couleur

```vb
# Cherchez un objet de la même couleur
#
# Lit l'objet hue et le formate sous forme de chaîne hexadécimale.
#
# String de la forme "0x0481" - hue/code couleur, quatre chiffres hex après 0x. Pour un objet
# manquant, "0x0000" est renvoyé ; le même code se produit pour un élément non peint. La couleur
# n'est pas graphic/type ou unique à serial.

SUB Main()
    # type et hue sont des caractéristiques différentes de l'échantillon ; FindType accepte les deux
    # représentations hex.
    # match - serial trouvé ou une chaîne vide. La couleur ne remplace pas type.

    # type et hue sont des caractéristiques différentes de l'échantillon ; FindType accepte les deux représentations hex.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- type et hue sont des caractéristiques différentes de l'échantillon ; FindType accepte les deux représentations hex.
- match - serial trouvé ou une chaîne vide. La couleur ne remplace pas type.

### Convertir hue en un entier pour comparaison

```vb
# Convertir hue en un entier pour comparaison
#
# Lit l'objet hue et le formate sous forme de chaîne hexadécimale.
#
# String de la forme "0x0481" - hue/code couleur, quatre chiffres hex après 0x. Pour un objet
# manquant, "0x0000" est renvoyé ; le même code se produit pour un élément non peint. La couleur
# n'est pas graphic/type ou unique à serial.

SUB Main()
    # GetColor lit self ; Hex2Int convertit le texte hex en Integer.
    # Le null hue n'indique pas à lui seul si le personnage est présent dans le monde.

    # GetColor lit self ; Hex2Int convertit le texte hex en Integer.
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetColor lit self ; Hex2Int convertit le texte hex en Integer.
- Le null hue n'indique pas à lui seul si le personnage est présent dans le monde.

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
