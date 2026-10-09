# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre un objet nommé serial pour une utilisation ultérieure par les scripts. La forme à deux arguments spécifie l'objet immédiatement ; un seul argument déclenche la sélection d'un objet par le curseur.

## Syntaxe exacte

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## Paramètres

- `name` — nom non vide sous lequel l'objet sera disponible dans runtime.
- `objectRawId` — serial ou un nom d'objet déjà enregistré. La surcharge à un argument n'accepte pas ce paramètre, mais demande à la place la sélection d'un objet.

## Retour

`Unit`. Vérifiez la liaison enregistrée en lisant l'objet par son nom ; l'appel ne renvoie pas serial.

## Comportement

- Étant donné deux arguments, runtime résout `objectRawId` et stocke serial sous `name`. Avec un argument, le client demande une sélection d'objet : l'élément ou mobile est sélectionné, mais pas la cellule de la carte. Avant la sélection, la liaison précédente portant le même nom est supprimée ; l'annulation/la perte du curseur ne le restaure pas.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. AddObject

Enregistre un objet serial nommé pour une utilisation ultérieure par les scripts. La forme à deux arguments spécifie l'objet immédiatement ; un seul argument déclenche la sélection d'un objet par le curseur. Étant donné deux arguments, runtime résout `objectRawId` et stocke serial sous `name`. Avec un argument, le client demande une sélection d'objet : l'élément ou mobile est sélectionné, mais pas la cellule de la carte. Avant la sélection, la liaison précédente portant le même nom est supprimée ; l'annulation/la perte du curseur ne le restaure pas.

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `AddObject`.

#### 2. AddObject

La méthode `AddObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Set` sont appelés.

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `AddObject`.

#### 3. AddObject

La méthode `AddObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `AddObject` sont appelés.

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `AddObject`.

#### 4. AddObject

La méthode `AddObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `Objects` est lu ou modifié.

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AddObject`.

Résultat de la commande externe : `Unit`. Vérifiez la liaison enregistrée en lisant l'objet par son nom ; l'appel ne renvoie pas serial.


## Exemples

### Enregistrez serial d’un élément connu sous un nom pratique.

```vb
# Enregistrez serial d’un élément connu sous un nom pratique.
#
# Enregistre un objet nommé serial pour une utilisation ultérieure par les scripts. La forme à
# deux arguments spécifie l'objet immédiatement ; un seul argument déclenche la sélection d'un
# objet par le curseur.
#
# `Unit`. Vérifiez la liaison enregistrée en lisant l'objet par son nom ; l'appel ne renvoie pas
# serial.

SUB Main()
    # Enregistrez serial d’un élément connu sous un nom pratique.

    # Enregistrez serial d’un élément connu sous un nom pratique.
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**Explication des paramètres et du déroulement:**

- Enregistrez serial d’un élément connu sous un nom pratique.

### Demandez la sélection d'un élément ou mobile avec le curseur et nommez-le target.

```vb
# Demandez la sélection d'un élément ou mobile avec le curseur et nommez-le target.
#
# Enregistre un objet nommé serial pour une utilisation ultérieure par les scripts. La forme à
# deux arguments spécifie l'objet immédiatement ; un seul argument déclenche la sélection d'un
# objet par le curseur.
#
# `Unit`. Vérifiez la liaison enregistrée en lisant l'objet par son nom ; l'appel ne renvoie pas
# serial.

SUB Main()
    # Demandez la sélection d'un élément ou mobile avec le curseur et nommez-le target.

    # Demandez la sélection d'un élément ou mobile avec le curseur et nommez-le target.
    UO.AddObject('target')
END SUB
```

**Explication des paramètres et du déroulement:**

- Demandez la sélection d'un élément ou mobile avec le curseur et nommez-le target.

### Enregistrer à nouveau le nom remplace la liaison par un nouveau serial.

```vb
# Enregistrer à nouveau le nom remplace la liaison par un nouveau serial.
#
# Enregistre un objet nommé serial pour une utilisation ultérieure par les scripts. La forme à
# deux arguments spécifie l'objet immédiatement ; un seul argument déclenche la sélection d'un
# objet par le curseur.
#
# `Unit`. Vérifiez la liaison enregistrée en lisant l'objet par son nom ; l'appel ne renvoie pas
# serial.

SUB Main()
    # Enregistrer à nouveau le nom remplace la liaison par un nouveau serial.

    # Enregistrer à nouveau le nom remplace la liaison par un nouveau serial.
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**Explication des paramètres et du déroulement:**

- Enregistrer à nouveau le nom remplace la liaison par un nouveau serial.

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
