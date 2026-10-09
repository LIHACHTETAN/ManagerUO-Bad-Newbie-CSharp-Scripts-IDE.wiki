# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime le serveur local gump dont le ServerSerial correspond au ID transmis.

## Syntaxe exacte

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## Paramètres

- `ID` — Integer/numérique ID gump par rapport à ServerSerial. Il ne s'agit pas d'un index de liste, ni de local serial.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Parcourt ServerGumpsUnsafe, prend un instantané de toutes les correspondances et appelle Dispose. N'envoie pas le bouton 0 ou le résultat du formulaire au serveur. S'il n'y a pas de correspondance, rien ne change.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime le serveur local gump dont le ServerSerial correspond au ID transmis. A ce stade, les `CloseClientGump` sont appelés. Parcourt ServerGumpsUnsafe, prend un instantané de toutes les correspondances et appelle Dispose. N'envoie pas le bouton 0 ou le résultat du formulaire au serveur. S'il n'y a pas de correspondance, rien ne change.

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

La méthode `CloseClientGump` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CloseClientGump`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Fermez le premier gump par ID

```vb
# Fermez le premier gump par ID
#
# Supprime le serveur local gump dont le ServerSerial correspond au ID transmis.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # GetGumpID fournit server ID ; CloseClientGump supprime les fenêtres locales correspondantes.

    # GetGumpID fournit server ID ; CloseClientGump supprime les fenêtres locales correspondantes.
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetGumpID fournit server ID ; CloseClientGump supprime les fenêtres locales correspondantes.

### ID à partir de la variable

```vb
# ID à partir de la variable
#
# Supprime le serveur local gump dont le ServerSerial correspond au ID transmis.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Spécifiez ID du serveur souhaité gump ; aucune correspondance n’est acceptable.

    # Spécifiez ID du serveur souhaité gump ; aucune correspondance n’est acceptable.
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**Explication des paramètres et du déroulement:**

- Spécifiez ID du serveur souhaité gump ; aucune correspondance n’est acceptable.

### Refermeture

```vb
# Refermeture
#
# Supprime le serveur local gump dont le ServerSerial correspond au ID transmis.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Après le premier Dispose, la deuxième fermeture ne trouve généralement plus la fenêtre.

    # Après le premier Dispose, la deuxième fermeture ne trouve généralement plus la fenêtre.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Après le premier Dispose, la deuxième fermeture ne trouve généralement plus la fenêtre.

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
