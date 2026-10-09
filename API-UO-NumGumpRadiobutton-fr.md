# UO.NumGumpRadiobutton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Définit l'état d'un bouton radio dans un serveur Gump par index.

## Syntaxe exacte

```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.
- `RadiobuttonID` — Integer est le ID exact de l'élément de la description Gump. Il ne s'agit pas du numéro de série de l'élément ; le ID manquant n'est pas remplacé par un index.
- `Value` — Integer - activation/sélection de 1, désactivation de 0. Les valeurs numériques non nulles, true et checked, sont également reconnues. 0 et 1 sont recommandés.

## Retour

Integer (Boolean) — 1, si l'élément requis est trouvé et que sa valeur finale correspond à celle spécifiée ; 0 si l'index n'est pas valide, il n'y a pas de type ID/élément, ou si le champ n'a pas accepté une valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Modifie l'état local. Les champs et boutons radio cochés sont envoyés suivis de la réponse du bouton.
- La sélection d'un bouton radio désélectionne le bouton radio adjacent du même groupe ; les cases à cocher régulières sont indépendantes.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Définit l'état d'un bouton radio dans un serveur Gump par index.

Formulaires enregistrés :
```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetIndexedGumpValue

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Modifie l'état local. Les champs et boutons radio cochés sont envoyés suivis de la réponse du bouton.

Fragment testé C# :
```csharp
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)
            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)
                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetIndexedGumpValue`.

#### 3. TrySetGumpValue

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La sélection d'un bouton radio désélectionne le bouton radio adjacent du même groupe ; les cases à cocher régulières sont indépendantes.

Fragment testé C# :
```csharp
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)
            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TrySetGumpValue`.

Integer (Boolean) — 1, si l'élément requis est trouvé et que sa valeur finale correspond à celle spécifiée ; 0 si l'index n'est pas valide, il n'y a pas de type ID/élément, ou si le champ n'a pas accepté une valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.


## Exemples

### Définissez la valeur et vérifiez le résultat

```vb
# Définissez la valeur et vérifiez le résultat
#
# Définit l'état d'un bouton radio dans un serveur Gump par index.
#
# Integer (Boolean) — 1, si l'élément requis est trouvé et que sa valeur finale correspond
# donné; 0 si l'index n'est pas valide, il n'y a pas de type ID/élément, ou si le champ n'est pas
# Pris la valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

SUB Main()
    # 0 — index de fenêtre ; 33 - exactement RadiobuttonID ; 1 - nouvelle valeur. Remplacez 33 ID de votre
    # Gampa.

    VAR ok = UO.NumGumpRadiobutton(0, 33, 1)
    IF ok = 0 THEN
        UO.Print('Control missing or value rejected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 — index de fenêtre ; 33 - exactement RadiobuttonID ; 1 - nouvelle valeur. Remplacez 33 par ID de votre Gump.

### Effacer la valeur

```vb
# Effacer la valeur
#
# Définit l'état d'un bouton radio dans un serveur Gump par index.
#
# Integer (Boolean) — 1, si l'élément requis est trouvé et que sa valeur finale correspond
# donné; 0 si l'index n'est pas valide, il n'y a pas de type ID/élément, ou si le champ n'est pas
# Pris la valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

SUB Main()
    # 0 efface le champ ou le décoche. Le succès du changement est renvoyé, et non la nouvelle valeur du champ.

    VAR ok = UO.NumGumpRadiobutton(0, 33, 0)
    UO.Print(STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 efface le champ ou le décoche. Le succès du changement est renvoyé, et non la nouvelle valeur du champ.

### Remplissez avant de répondre

```vb
# Remplissez avant de répondre
#
# Définit l'état d'un bouton radio dans un serveur Gump par index.
#
# Integer (Boolean) — 1, si l'élément requis est trouvé et que sa valeur finale correspond
# donné; 0 si l'index n'est pas valide, il n'y a pas de type ID/élément, ou si le champ n'est pas
# Pris la valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

SUB Main()
    # 100 - exemple de confirmation du serveur ButtonID ; il doit être remplacé ID de votre fenêtre. 0 dans
    # SendGumpSelect(0,100) — index de fenêtre.
    # La réponse peut fermer le gump et modifier les index. sent signifie envoi local, pas
    # le résultat de l'opération confirmé par le serveur.

    IF UO.NumGumpRadiobutton(0, 33, 1) THEN
        VAR sent = UO.SendGumpSelect(0, 100)
        UO.Print(STR(sent))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 100 - exemple de confirmation du serveur ButtonID ; il doit être remplacé ID de votre fenêtre. 0 à SendGumpSelect(0,100) - index de fenêtre.
- La réponse peut fermer le gump et modifier les index. sent signifie envoi local, résultat de l'opération non confirmé par le serveur.

---

[ru](API-UO-NumGumpRadiobutton) · [en](API-UO-NumGumpRadiobutton-en) · [uk](API-UO-NumGumpRadiobutton-uk) · [de](API-UO-NumGumpRadiobutton-de) · [fr](API-UO-NumGumpRadiobutton-fr) · [it](API-UO-NumGumpRadiobutton-it) · [es](API-UO-NumGumpRadiobutton-es) · [zh-tw](API-UO-NumGumpRadiobutton-zh-tw) · [ja](API-UO-NumGumpRadiobutton-ja) · [ko](API-UO-NumGumpRadiobutton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
