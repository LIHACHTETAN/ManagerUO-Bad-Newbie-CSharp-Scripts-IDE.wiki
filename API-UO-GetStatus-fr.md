# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie une demande d'état du serveur au mobile spécifié.

## Syntaxe exacte

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## Paramètres

- `id` — Objet Serial ou nom pris en charge self/backpack/lasttarget/objet enregistré ; les chaînes numériques et les chaînes 0x sont autorisées par runtime.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Le formulaire String résout le nom via GetObject ; Le formulaire Integer transfère directement serial. Bridge appelle GameActions.RequestMobileStatus(world,serial,true). La commande ne renvoie pas de données et n'attend pas de réponse. Lisez les GetHP/GetMaxHP et les autres getters séparément après la mise à jour mondiale.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetStatus

Envoie une demande d'état du serveur au mobile spécifié. Le formulaire String résout le nom via GetObject ; Le formulaire Integer transfère directement serial. Bridge appelle GameActions.RequestMobileStatus(world,serial,true). La commande ne renvoie pas de données et n'attend pas de réponse. Lisez les GetHP/GetMaxHP et les autres getters séparément après la mise à jour mondiale.

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetStatus`.

#### 2. GetStatus

La méthode `GetStatus` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetStatus` sont appelés.

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetStatus`.

#### 3. GetStatus

La méthode `GetStatus` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetStatus`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Demandez votre statut

```vb
# Demandez votre statut
#
# Envoie une demande d'état du serveur au mobile spécifié.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Une demande de statut est envoyée sans attendre de réponse.

    # Une demande de statut est envoyée sans attendre de réponse.
    UO.GetStatus('self')
END SUB
```

**Explication des paramètres et du déroulement:**

- Une demande de statut est envoyée sans attendre de réponse.

### Demande de serial

```vb
# Demande de serial
#
# Envoie une demande d'état du serveur au mobile spécifié.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le formulaire Integer envoie la même demande.

    # Le formulaire Integer envoie la même demande.
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le formulaire Integer envoie la même demande.

### Lire après une pause

```vb
# Lire après une pause
#
# Envoie une demande d'état du serveur au mobile spécifié.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Une pause ne garantit pas une nouvelle réponse ; getters renvoie le modèle local actuel.

    # Une pause ne garantit pas une nouvelle réponse ; getters renvoie le modèle local actuel.
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Une pause ne garantit pas une nouvelle réponse ; getters renvoie le modèle local actuel.

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
