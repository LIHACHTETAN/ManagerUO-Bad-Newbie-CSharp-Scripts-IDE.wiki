# UO.InParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la présence du groupe actuel en fonction du statut Party du client.

## Syntaxe exacte

```text
UO.InParty() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 — dans Party, un leader non nul serial est connu. Integer 0 - il n'y a pas de leader. Il ne s'agit pas du nombre de participants ni de l'indice de votre propre personnage dans la liste.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Ce client vérifie Party.Leader, pas seulement le nombre de lignes de liste non vides. Si l'invitation est acceptée, le statut changera après la mise à jour du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie la présence du groupe actuel en fonction du statut Party du client.

Formulaires enregistrés :
```text
UO.InParty() -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
case "inparty": return new InjectionValue(bridge.InParty());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. InParty

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `InParty`.

Integer 1 — dans Party, un leader non nul serial est connu. Integer 0 - il n'y a pas de leader. Il ne s'agit pas du nombre de participants ni de l'indice de votre propre personnage dans la liste.


## Exemples

### Script de branche basé sur la disponibilité du groupe

```vb
# Script de branche basé sur la disponibilité du groupe
#
# Vérifie la présence du groupe actuel en fonction du statut Party du client.
#
# Integer 1 — dans Party, un leader non nul serial est connu. Integer 0 - il n'y a pas de leader. Ce n'est pas un numéro
# participants et non l'index de votre propre personnage dans la liste.

SUB Main()
    # Il n'y a pas d'arguments. Le groupe du personnage actuel est coché.
    # L'équipe ne crée pas de groupe et n'accepte pas l'invitation.

    IF UO.InParty() THEN
        UO.Print('Party is active')
    ELSE
        UO.Print('No active party')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments. Le groupe du personnage actuel est coché.
- L'équipe ne crée pas de groupe et n'accepte pas l'invitation.

### Enregistrer l'état une fois

```vb
# Enregistrer l'état une fois
#
# Vérifie la présence du groupe actuel en fonction du statut Party du client.
#
# Integer 1 — dans Party, un leader non nul serial est connu. Integer 0 - il n'y a pas de leader. Ce n'est pas un numéro
# participants et non l'index de votre propre personnage dans la liste.

SUB Main()
    # inParty — numérique Boolean, pas le nombre de participants.
    # La réutilisation d'une variable ne relit pas le groupe modifié.

    VAR inParty = UO.InParty()
    UO.Print('Party 1/0: ' + STR(inParty))
END SUB
```

**Explication des paramètres et du déroulement:**

- inParty — numérique Boolean, pas le nombre de participants.
- La réutilisation d'une variable ne relit pas le groupe modifié.

### Attendez la mise à jour pas plus de quelques vérifications

```vb
# Attendez la mise à jour pas plus de quelques vérifications
#
# Vérifie la présence du groupe actuel en fonction du statut Party du client.
#
# Integer 1 — dans Party, un leader non nul serial est connu. Integer 0 - il n'y a pas de leader. Ce n'est pas un numéro
# participants et non l'index de votre propre personnage dans la liste.

SUB Main()
    # Pas plus de 10 fait une pause sur 200 ms ; Le cycle est limité à environ deux secondes plus l'exécution de la commande.
    # Attendre n’envoie pas d’invitations et ne garantit pas l’adhésion au groupe.

    VAR attempts = 0
    WHILE UO.InParty() = 0 AND attempts < 10
        WAIT(200)
        attempts = attempts + 1
    WEND
    IF UO.InParty() THEN
        UO.Print('Party state received')
    ELSE
        UO.Print('Party still absent')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Pas plus de 10 fait une pause sur 200 ms ; Le cycle est limité à environ deux secondes plus l'exécution de la commande.
- Attendre n’envoie pas d’invitations et ne garantit pas l’adhésion au groupe.

---

[ru](API-UO-InParty) · [en](API-UO-InParty-en) · [uk](API-UO-InParty-uk) · [de](API-UO-InParty-de) · [fr](API-UO-InParty-fr) · [it](API-UO-InParty-it) · [es](API-UO-InParty-es) · [zh-tw](API-UO-InParty-zh-tw) · [ja](API-UO-InParty-ja) · [ko](API-UO-InParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
