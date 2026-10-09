# UO.CloseSimpleGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ferme localement un serveur Gump qui peut être fermé par un index strict.

## Syntaxe exacte

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.

## Retour

Unit - ne renvoie rien. Le résultat ne peut pas être interprété comme une confirmation du serveur ou de Boolean.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Un index invalide et NoClose ne changent rien. La commande n'envoie pas la réponse du bouton au serveur. Pour cette réponse, utilisez SendGumpSelect.
- La fermeture modifie la liste et les index. Pour fermer en masse, parcourez la liste du dernier index au premier.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ferme localement un serveur Gump qui peut être fermé par un index strict. A ce stade, les `CloseSimpleGump` sont appelés. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste. Un index invalide et NoClose ne changent rien. La commande n'envoie pas la réponse du bouton au serveur. Pour cette réponse, utilisez SendGumpSelect. La fermeture modifie la liste et les index. Pour fermer en masse, parcourez la liste du dernier index au premier.

```csharp
case "closesimplegump":
                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));
                    else bridge.CloseSimpleGump(Arg(0));
                    return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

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

Résultat de la commande externe : Unit - ne renvoie rien. Le résultat ne peut pas être interprété comme une confirmation du serveur ou de Boolean.


## Exemples

### Fermer la première fenêtre

```vb
# Fermer la première fenêtre
#
# Ferme localement un serveur Gump qui peut être fermé par un index strict.
#
# Unit - ne renvoie rien. Le résultat ne peut pas être interprété comme une confirmation du
# serveur ou de Boolean.

SUB Main()
    # 0 est un index, pas ID. Si la fenêtre interdit la fermeture, elle reste ouverte.

    # 0 est un index, pas ID. Si la fenêtre interdit la fermeture, elle reste ouverte.
    UO.CloseSimpleGump(0)
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est un index, pas ID. Si la fenêtre interdit la fermeture, elle reste ouverte.

### Fermez toutes les fenêtres activées

```vb
# Fermez toutes les fenêtres activées
#
# Ferme localement un serveur Gump qui peut être fermé par un index strict.
#
# Unit - ne renvoie rien. Le résultat ne peut pas être interprété comme une confirmation du
# serveur ou de Boolean.

SUB Main()
    # Le parcours inversé réduit l’impact des changements d’index après la clôture. Lorsque vous
    # ouvrez de nouvelles fenêtres en parallèle, vérifiez à nouveau la liste.

    # Le parcours inversé réduit l’impact des changements d’index après la clôture. Lorsque vous ouvrez de nouvelles fenêtres en parallèle, vérifiez à nouveau la liste.
    VAR i = UO.GetGumpsCount() - 1
    WHILE i >= 0
        UO.CloseSimpleGump(i)
        i = i - 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- Le parcours inversé réduit l’impact des changements d’index après la clôture. Lorsque vous ouvrez de nouvelles fenêtres en parallèle, vérifiez à nouveau la liste.

### Enregistrer les informations avant de fermer

```vb
# Enregistrer les informations avant de fermer
#
# Ferme localement un serveur Gump qui peut être fermé par un index strict.
#
# Unit - ne renvoie rien. Le résultat ne peut pas être interprété comme une confirmation du
# serveur ou de Boolean.

SUB Main()
    # info[1] - GumpID enregistré. L'action ne renvoie rien, le résultat n'est donc pas affecté à la
    # variable.

    # info[1] - GumpID enregistré. L'action ne renvoie rien, le résultat n'est donc pas affecté à la variable.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.CloseSimpleGump(0)
        UO.Print(Hex(info[1]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- info[1] - GumpID enregistré. L'action ne renvoie rien, le résultat n'est donc pas affecté à la variable.

---

[ru](API-UO-CloseSimpleGump) · [en](API-UO-CloseSimpleGump-en) · [uk](API-UO-CloseSimpleGump-uk) · [de](API-UO-CloseSimpleGump-de) · [fr](API-UO-CloseSimpleGump-fr) · [it](API-UO-CloseSimpleGump-it) · [es](API-UO-CloseSimpleGump-es) · [zh-tw](API-UO-CloseSimpleGump-zh-tw) · [ja](API-UO-CloseSimpleGump-ja) · [ko](API-UO-CloseSimpleGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
