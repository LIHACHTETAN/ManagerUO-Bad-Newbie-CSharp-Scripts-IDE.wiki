# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Place serial dans la file d'attente de la prochaine requête target ou sélectionne une cible à l'aide de filtres.

## Syntaxe exacte

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## Paramètres

- `target` — Un serial/alias résolu positivement est défini directement, les autres paramètres sont ignorés. 0 ou -1 permet la recherche ; un autre sentinel numérique annule la cible suivante.
- `type` — Masque graphic/type ou type en option ; -1 sans limitation. Les types nommés sont autorisés par ResolveType/ParseTypeMask.
- `color` — hue en option : -1 ou 0xFFFF sans limitation.
- `distance` — Distance maximale facultative dans les cellules ; par défaut GetFindDistance. L'analyse ResolveCompactDistance autorise des valeurs spéciales en fonction du paramètre de recherche.
- `notoriety` — Numéro/masque facultatif notoriety. Un masque non vide limite les candidats à Mobile ; sans cela, mobiles et world items sont pris en compte.
- `nearest` — Boolean en option, TRUE par défaut : trie par distance, puis serial.
- `maxZ` — abs maximum en option (Z-selfZ), GetFindVertical par défaut.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Lors de la recherche, il exclut les filtres self, serial=0, ignore list standard et les filtres nommés type sélectionnés ; les doublons sont supprimés. Le serial positif direct ne passe pas ces filtres.
- La recherche lit uniquement les objets chargés. Aucune correspondance/message sentinel non valide et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas target et n'attend pas que le serveur le traite.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. CompactWaitTarget

Place serial dans la file d'attente de la prochaine requête target ou sélectionne une cible à l'aide de filtres.

Lors de la recherche, il exclut les filtres self, serial=0, ignore list standard et les filtres nommés type sélectionnés ; les doublons sont supprimés. Le serial positif direct ne passe pas ces filtres.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

Lors de la recherche, il exclut les filtres self, serial=0, ignore list standard et les filtres nommés type sélectionnés ; les doublons sont supprimés. Le serial positif direct ne passe pas ces filtres.

La recherche lit uniquement les objets chargés. Aucune correspondance/message sentinel non valide et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas target et n'attend pas que le serveur le traite.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

La recherche lit uniquement les objets chargés. Aucune correspondance/message sentinel non valide et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas target et n'attend pas que le serveur le traite.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetObject`.

La recherche lit uniquement les objets chargés. Aucune correspondance/message sentinel non valide et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas target et n'attend pas que le serveur le traite.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Place serial dans la file d'attente de la prochaine requête target ou sélectionne une cible à l'aide de filtres.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Place serial dans la file d'attente de la prochaine requête target ou sélectionne une cible à l'aide de filtres.

    # Place serial dans la file d'attente de la prochaine requête target ou sélectionne une cible à l'aide de filtres.
    UO.WaitTarget("self")
End Sub
```

**Explication des paramètres et du déroulement:**

- Place serial dans la file d'attente de la prochaine requête target ou sélectionne une cible à l'aide de filtres.

### Option explicite

```vb
# Option explicite
#
# Place serial dans la file d'attente de la prochaine requête target ou sélectionne une cible à l'aide de filtres.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Lors de la recherche, il exclut les filtres self, serial=0, ignore list standard et les filtres nommés type sélectionnés ;
    # les doublons sont supprimés. Le serial positif direct ne passe pas ces filtres.

    # Lors de la recherche, il exclut les filtres self, serial=0, ignore list standard et les filtres nommés type sélectionnés ; les doublons sont supprimés. Le serial positif direct ne passe pas ces filtres.
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lors de la recherche, il exclut les filtres self, serial=0, ignore list standard et les filtres nommés type sélectionnés ; les doublons sont supprimés. Le serial positif direct ne passe pas ces filtres.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Place serial dans la file d'attente de la prochaine requête target ou sélectionne une cible à l'aide de filtres.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La recherche lit uniquement les objets chargés. Aucune correspondance/sentinel invalide - message et
    # CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. Lui-même
    # WaitTarget n'utilise pas l'élément, n'ouvre pas target et n'attend pas que le serveur le traite.

    # La recherche lit uniquement les objets chargés. Aucune correspondance/message sentinel non valide et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas target et n'attend pas que le serveur le traite.
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explication des paramètres et du déroulement:**

- La recherche lit uniquement les objets chargés. Aucune correspondance/message sentinel non valide et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas target et n'attend pas que le serveur le traite.

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
