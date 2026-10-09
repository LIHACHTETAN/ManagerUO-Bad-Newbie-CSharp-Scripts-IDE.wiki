# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Active un bouton Gump de serveur existant par index de fenêtre strict et ButtonID exact.

## Syntaxe exacte

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.
- `Value` — Integer - ButtonID à partir de la description d'un bouton standard. Ni le numéro de ligne, ni le bouton graphic, ni le GumpID.

## Retour

Integer (Boolean) - 1, si la fenêtre et le bouton sont trouvés et que l'action locale est effectuée ; 0 s’il n’y a pas de fenêtre/bouton. Changer la page renvoie également 1. Ceci ne constitue pas une confirmation du traitement du serveur.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Le bouton SwitchPage change de page localement. Le bouton Activate provoque une réponse spontanée ; la fenêtre se ferme généralement. Contrairement à SendGumpSelect, cette commande nécessite un ButtonID existant dans l'arborescence de contrôle.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Active un bouton Gump de serveur existant par index de fenêtre strict et ButtonID exact.

Formulaires enregistrés :
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le bouton SwitchPage change de page localement. Le bouton Activate provoque une réponse spontanée ; la fenêtre se ferme généralement. Contrairement à SendGumpSelect, cette commande nécessite un ButtonID existant dans l'arborescence de contrôle.

Fragment testé C# :
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ActivateGumpButton`.

Integer (Boolean) - 1, si la fenêtre et le bouton sont trouvés et que l'action locale est effectuée ; 0 s’il n’y a pas de fenêtre/bouton. Changer la page renvoie également 1. Ceci ne constitue pas une confirmation du traitement du serveur.


## Exemples

### Appuyez sur un bouton bien connu

```vb
# Appuyez sur un bouton bien connu
#
# Active un bouton Gump de serveur existant par index de fenêtre strict et ButtonID exact.
#
# Integer (Boolean) - 1, si la fenêtre et le bouton sont trouvés et que l'action locale est effectuée ; 0 sinon
# fenêtres/boutons. La modification de la page renvoie également 1. Ceci ne constitue pas une confirmation du traitement du serveur.

SUB Main()
    # 0 est l'index de la fenêtre, 77 est un exemple de ButtonID de l'inspecteur. Pour votre formulaire, vous avez besoin de son vrai ID.

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est l'index de la fenêtre, 77 est un exemple de ButtonID de l'inspecteur. Pour votre formulaire, vous avez besoin de son vrai ID.

### Vérifiez d'abord le type de fenêtre

```vb
# Vérifiez d'abord le type de fenêtre
#
# Active un bouton Gump de serveur existant par index de fenêtre strict et ButtonID exact.
#
# Integer (Boolean) - 1, si la fenêtre et le bouton sont trouvés et que l'action locale est effectuée ; 0 sinon
# fenêtres/boutons. La modification de la page renvoie également 1. Ceci ne constitue pas une confirmation du traitement du serveur.

SUB Main()
    # 0x12345678 - attendu GumpID, 100 - ButtonID. Ces deux nombres appartiennent à des espaces différents
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x12345678 - attendu GumpID, 100 - ButtonID. Ces deux nombres appartiennent à des espaces ID différents.

### Changer la case à cocher devant un bouton

```vb
# Changer la case à cocher devant un bouton
#
# Active un bouton Gump de serveur existant par index de fenêtre strict et ButtonID exact.
#
# Integer (Boolean) - 1, si la fenêtre et le bouton sont trouvés et que l'action locale est effectuée ; 0 sinon
# fenêtres/boutons. La modification de la page renvoie également 1. Ceci ne constitue pas une confirmation du traitement du serveur.

SUB Main()
    # 33 - case à cocher ID, 1 - activer, 100 - bouton ID. L'État du pavillon sera inclus dans la réponse uniquement pour
    # boutons Activate.

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 33 - case à cocher ID, 1 - activer, 100 - bouton ID. L'état de la case à cocher sera inclus dans la réponse uniquement pour le bouton Activate.

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
