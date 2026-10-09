# UO.WaitTargetGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche un élément sur graphic/hue et le place dans la file d'attente de la cible suivante.

## Syntaxe exacte

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```

## Paramètres

- `type` — Graphic/type Integer, chaîne hex ou installé nommé type. Il ne s'agit pas d'un article serial.
- `color` — Integer hue en option ; par défaut, -1 est n'importe quelle couleur.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Région : ground/container selector 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 est appelé bridge.WaitTargetObject. Ces méthodes ne mettent pas directement à jour runtime TicksTarget.
- Aucun article - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; l'équipe n'utilise pas l'objet trouvé et n'attend pas cursor.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitTargetGround

Recherche un élément sur graphic/hue et le place dans la file d'attente de la cible suivante.

Région : ground/container selector 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 est appelé bridge.WaitTargetObject. Ces méthodes ne mettent pas directement à jour runtime TicksTarget.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetGround`.

#### 2. FindType

Région : ground/container selector 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 est appelé bridge.WaitTargetObject. Ces méthodes ne mettent pas directement à jour runtime TicksTarget.

Aucun article - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; l'équipe n'utilise pas l'objet trouvé et n'attend pas cursor.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `FindType`.

#### 3. WaitTargetObject

Aucun article - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; l'équipe n'utilise pas l'objet trouvé et n'attend pas cursor.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetObject`.

Aucun article - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; l'équipe n'utilise pas l'objet trouvé et n'attend pas cursor.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Recherche un élément sur graphic/hue et le place dans la file d'attente de la cible suivante.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Recherche un élément sur graphic/hue et le place dans la file d'attente de la cible suivante.

    # Recherche un élément sur graphic/hue et le place dans la file d'attente de la cible suivante.
    UO.WaitTargetGround("0x0E21")
End Sub
```

**Explication des paramètres et du déroulement:**

- Recherche un élément sur graphic/hue et le place dans la file d'attente de la cible suivante.

### Option explicite

```vb
# Option explicite
#
# Recherche un élément sur graphic/hue et le place dans la file d'attente de la cible suivante.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Région : ground/container selector 1 sans recherche récursive. Bridge.FindType revient
    # trouvé serial ; lorsque serial>0 est appelé bridge.WaitTargetObject. Ces méthodes ne font pas directement
    # mettre à jour runtime TicksTarget.

    # Région : ground/container selector 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 est appelé bridge.WaitTargetObject. Ces méthodes ne mettent pas directement à jour runtime TicksTarget.
    UO.WaitTargetGround("0x0E21", -1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Région : ground/container selector 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 est appelé bridge.WaitTargetObject. Ces méthodes ne mettent pas directement à jour runtime TicksTarget.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Recherche un élément sur graphic/hue et le place dans la file d'attente de la cible suivante.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Aucun article - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ;
    # l'équipe n'utilise pas l'objet trouvé et n'attend pas cursor.

    # Aucun article - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; l'équipe n'utilise pas l'objet trouvé et n'attend pas cursor.
    UO.WaitTargetGround("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explication des paramètres et du déroulement:**

- Aucun article - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; l'équipe n'utilise pas l'objet trouvé et n'attend pas cursor.

---

[ru](API-UO-WaitTargetGround) · [en](API-UO-WaitTargetGround-en) · [uk](API-UO-WaitTargetGround-uk) · [de](API-UO-WaitTargetGround-de) · [fr](API-UO-WaitTargetGround-fr) · [it](API-UO-WaitTargetGround-it) · [es](API-UO-WaitTargetGround-es) · [zh-tw](API-UO-WaitTargetGround-zh-tw) · [ja](API-UO-WaitTargetGround-ja) · [ko](API-UO-WaitTargetGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
