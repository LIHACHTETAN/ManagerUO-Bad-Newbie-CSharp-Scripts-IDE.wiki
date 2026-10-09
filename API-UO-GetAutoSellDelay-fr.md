# UO.GetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le délai de vente automatique actuel à partir du profil client.

## Syntaxe exacte

```text
UO.GetAutoSellDelay() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer - délai actuel en millisecondes. Les valeurs enregistrées par setter sont limitées à 0…65535. 0 signifie aucun délai supplémentaire ; ce n'est pas une erreur. S'il n'y a aucun profil chargé, 3 est renvoyé. La lecture ne renvoie pas la quantité d'article ni ne confirme la transaction.

## Comportement

- Le paramétrage est général pour le profil courant : les modifications dans un autre script ou UI sont visibles lors de sa prochaine lecture. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script.
- La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente.
- Il ne s'agit pas d'un retard dans le trading MassMove, Drag/Drop ou manuel. La nouvelle valeur est appliquée lors de la planification du prochain délai ; le moment déjà attribué n'est pas recalculé.
- Répertoires principaux :  et 

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit le délai de vente automatique actuel à partir du profil client. A ce stade, les `GetAutoSellDelay` sont appelés. Le paramétrage est général pour le profil courant : les modifications dans un autre script ou UI sont visibles lors de sa prochaine lecture. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script. La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente. Il ne s'agit pas d'un retard pour les transactions MassMove, Drag/Drop ou manuelles. La nouvelle valeur est appliquée lors de la planification du prochain délai ; le moment déjà attribué n'est pas recalculé. Répertoires principaux :  et 

```csharp
case "getautoselldelay":
                    return new InjectionValue(bridge.GetAutoSellDelay());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetAutoSellDelay

La méthode `GetAutoSellDelay` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetAutoSellDelay`.

Résultat de la commande externe : Integer - retard actuel en millisecondes. Les valeurs enregistrées par setter sont limitées à 0…65535. 0 signifie aucun délai supplémentaire ; ce n'est pas une erreur. S'il n'y a aucun profil chargé, 3 est renvoyé. La lecture ne renvoie pas la quantité d'article ni ne confirme la transaction.


## Exemples

### Afficher le délai actuel

```vb
# Afficher le délai actuel
#
# Lit le délai de vente automatique actuel à partir du profil client.
#
# Integer - délai actuel en millisecondes. Les valeurs enregistrées par setter sont limitées à
# 0…65535. 0 signifie aucun délai supplémentaire ; ce n'est pas une erreur. S'il n'y a aucun
# profil chargé, 3 est renvoyé. La lecture ne renvoie pas la quantité d'article ni ne confirme
# la transaction.

SUB Main()
    # Il n'y a pas d'arguments. delay — temps en millisecondes.
    # La valeur reflète le profil au moment de l'appel. Le VAR enregistré ne sera pas mis à jour
    # ultérieurement.

    # Il n'y a pas d'arguments. delay — temps en millisecondes.
    VAR delay = UO.GetAutoSellDelay()
    UO.Print('Delay ms: ' + STR(delay))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments. delay — temps en millisecondes.
- La valeur reflète le profil au moment de l'appel. Le VAR enregistré ne sera pas mis à jour ultérieurement.

### Modifier le paramètre et lire la valeur limitée

```vb
# Modifier le paramètre et lire la valeur limitée
#
# Lit le délai de vente automatique actuel à partir du profil client.
#
# Integer - délai actuel en millisecondes. Les valeurs enregistrées par setter sont limitées à
# 0…65535. 0 signifie aucun délai supplémentaire ; ce n'est pas une erreur. S'il n'y a aucun
# profil chargé, 3 est renvoyé. La lecture ne renvoie pas la quantité d'article ni ne confirme
# la transaction.

SUB Main()
    # setter reçoit 70000 ms ; le maximum autorisé est 65535. L'exemple modifie le paramètre de
    # profil.
    # actual doit contenir 65535 lorsque le profil est chargé. Getter renvoie la valeur contrainte
    # réelle plutôt que l'argument d'origine 70000.

    # setter reçoit 70000 ms ; le maximum autorisé est 65535. L'exemple modifie le paramètre de profil.
    UO.SetAutoSellDelay(70000)
    VAR actual = UO.GetAutoSellDelay()
    UO.Print(STR(actual))
END SUB
```

**Explication des paramètres et du déroulement:**

- setter reçoit 70000 ms ; le maximum autorisé est 65535. L'exemple modifie le paramètre de profil.
- actual doit contenir 65535 lorsque le profil est chargé. Getter renvoie la valeur contrainte réelle plutôt que l'argument d'origine 70000.

### Distinguer la latence nulle et non nulle

```vb
# Distinguer la latence nulle et non nulle
#
# Lit le délai de vente automatique actuel à partir du profil client.
#
# Integer - délai actuel en millisecondes. Les valeurs enregistrées par setter sont limitées à
# 0…65535. 0 signifie aucun délai supplémentaire ; ce n'est pas une erreur. S'il n'y a aucun
# profil chargé, 3 est renvoyé. La lecture ne renvoie pas la quantité d'article ni ne confirme
# la transaction.

SUB Main()
    # Zéro est coché explicitement. Cet exemple ne modifie pas le profil.
    # Une latence nulle ne signifie pas que l’opération est terminée. Pour le résultat de la
    # transaction, vérifiez les objets du jeu.

    # Zéro est coché explicitement. Cet exemple ne modifie pas le profil.
    VAR current = UO.GetAutoSellDelay()
    IF current = 0 THEN
        UO.Print('No additional delay')
    ELSE
        UO.Print('Delay: ' + STR(current) + ' ms')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Zéro est coché explicitement. Cet exemple ne modifie pas le profil.
- Une latence nulle ne signifie pas que l’opération est terminée. Pour le résultat de la transaction, vérifiez les objets du jeu.

---

[ru](API-UO-GetAutoSellDelay) · [en](API-UO-GetAutoSellDelay-en) · [uk](API-UO-GetAutoSellDelay-uk) · [de](API-UO-GetAutoSellDelay-de) · [fr](API-UO-GetAutoSellDelay-fr) · [it](API-UO-GetAutoSellDelay-it) · [es](API-UO-GetAutoSellDelay-es) · [zh-tw](API-UO-GetAutoSellDelay-zh-tw) · [ja](API-UO-GetAutoSellDelay-ja) · [ko](API-UO-GetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
