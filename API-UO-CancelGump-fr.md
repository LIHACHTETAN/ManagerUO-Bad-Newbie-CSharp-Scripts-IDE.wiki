# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ferme le serveur sélectionné gump via un résolveur compatible CloseSimpleGump.

## Syntaxe exacte

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## Paramètres

- `gumpId` — Integer/valeur numérique en option. Le résolveur recherche d'abord un server/local serial correspondant, puis l'index du serveur gump. Sans argument, -1 est transmis et le dernier gump est sélectionné.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Un argument nommé gumpId ne garantit pas de rechercher uniquement ID. CloseGumpUnsafe pour le serveur gump envoie le bouton 0, puis supprime la fenêtre locale. Si gump est introuvable, aucune action n'est effectuée. Il ne s'agit pas de CancelMenu et cela n'efface pas non plus le WaitGump en attente.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Ferme le serveur gump sélectionné via un résolveur CloseSimpleGump compatible. A ce stade, les `CloseSimpleGump` sont appelés. Un argument nommé gumpId ne garantit pas de rechercher uniquement ID. CloseGumpUnsafe pour le serveur gump envoie le bouton 0, puis supprime la fenêtre locale. Si gump n’est pas trouvé, aucune action n’est effectuée. Il ne s'agit pas de CancelMenu et cela n'efface pas non plus le WaitGump en attente.

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. CloseSimpleGump

La méthode `CloseSimpleGump` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CloseSimpleGump`.

#### 3. ResolveGumpUnsafe

La méthode `ResolveGumpUnsafe` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

La méthode `CloseGumpUnsafe` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CloseGumpUnsafe`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Fermer le dernier gump

```vb
# Fermer le dernier gump
#
# Ferme le serveur sélectionné gump via un résolveur compatible CloseSimpleGump.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le formulaire sans argument sélectionne le dernier serveur disponible gump.

    # Le formulaire sans argument sélectionne le dernier serveur disponible gump.
    UO.CancelGump()
END SUB
```

**Explication des paramètres et du déroulement:**

- Le formulaire sans argument sélectionne le dernier serveur disponible gump.

### Fermer gump par ID connu

```vb
# Fermer gump par ID connu
#
# Ferme le serveur sélectionné gump via un résolveur compatible CloseSimpleGump.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le ID réel du premier gump est utilisé ; la liste peut changer entre les appels.

    # Le ID réel du premier gump est utilisé ; la liste peut changer entre les appels.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le ID réel du premier gump est utilisé ; la liste peut changer entre les appels.

### Dernier index explicite

```vb
# Dernier index explicite
#
# Ferme le serveur sélectionné gump via un résolveur compatible CloseSimpleGump.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La valeur -1 sélectionne explicitement le dernier gump dans le résolveur.

    # La valeur -1 sélectionne explicitement le dernier gump dans le résolveur.
    UO.CancelGump(-1)
END SUB
```

**Explication des paramètres et du déroulement:**

- La valeur -1 sélectionne explicitement le dernier gump dans le résolveur.

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
