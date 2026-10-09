# UO.Click

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie un simple clic sur un objet via GameActions.SingleClick.

## Syntaxe exacte

```text
UO.Click(name:Any) -> Unit
```

## Paramètres

- `name` — Objet Serial ou nom pris en charge self/backpack/lasttarget/objet enregistré ; les chaînes numériques et les chaînes 0x sont autorisées par runtime.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Click résout le lien via ObjectChecked. ClickOnObject utilise d'abord Arg pour serial et appelle Click(int). Il s'agit d'une demande de signature/informations sur l'article, et non de DoubleClick ou de l'utilisation de l'article. La réponse du serveur arrive de manière asynchrone.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Click

Envoie un simple clic sur un objet via GameActions.SingleClick. Click résout le lien via ObjectChecked. ClickOnObject utilise d'abord Arg pour serial et appelle Click(int). Il s'agit d'une demande de signature/informations sur l'article, et non de DoubleClick ou de l'utilisation de l'article. La réponse du serveur arrive de manière asynchrone.

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Click`.

#### 2. Click

La méthode `Click` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Click` sont appelés.

```csharp
public void Click(int id) => bridge.Click(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Click`.

#### 3. Click

La méthode `Click` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Click`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Cliquez sur le personnage

```vb
# Cliquez sur le personnage
#
# Envoie un simple clic sur un objet via GameActions.SingleClick.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un simple clic est envoyé à self.

    # Un simple clic est envoyé à self.
    UO.Click('self')
END SUB
```

**Explication des paramètres et du déroulement:**

- Un simple clic est envoyé à self.

### Cliquez sur la dernière cible

```vb
# Cliquez sur la dernière cible
#
# Envoie un simple clic sur un objet via GameActions.SingleClick.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Avant l'envoi, l'existence locale de la cible est vérifiée.

    # Avant l'envoi, l'existence locale de la cible est vérifiée.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.Click(target)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Avant l'envoi, l'existence locale de la cible est vérifiée.

### Cliquez sur le sac à dos

```vb
# Cliquez sur le sac à dos
#
# Envoie un simple clic sur un objet via GameActions.SingleClick.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un simple clic sur un sac à dos ne l'ouvre pas comme un double-clic dessus.

    # Un simple clic sur un sac à dos ne l'ouvre pas comme un double-clic dessus.
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.Click(bag)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Un simple clic sur un sac à dos ne l'ouvre pas comme un double-clic dessus.

---

[ru](API-UO-Click) · [en](API-UO-Click-en) · [uk](API-UO-Click-uk) · [de](API-UO-Click-de) · [fr](API-UO-Click-fr) · [it](API-UO-Click-it) · [es](API-UO-Click-es) · [zh-tw](API-UO-Click-zh-tw) · [ja](API-UO-Click-ja) · [ko](API-UO-Click-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
