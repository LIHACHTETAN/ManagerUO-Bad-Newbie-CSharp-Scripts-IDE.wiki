# UO.WaitTargetSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Prépare une réponse à la prochaine cible du serveur via l'alias self.

## Syntaxe exacte

```text
UO.WaitTargetSelf() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

## Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitTargetSelf

Prépare une réponse à la prochaine cible du serveur via l'alias self.

Formulaires enregistrés :
```text
UO.WaitTargetSelf() -> Unit
```

L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.

Fragment testé C# :
```csharp
public void WaitTargetSelf() => WaitTargetObject("self");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetSelf`.

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.


## Exemples

### Préparez la cible

```vb
# Préparez la cible
#
# Prépare une réponse à la prochaine cible du serveur via l'alias self.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # Il n’y a pas d’arguments ; self est utilisé.
    # La commande n'ouvre pas le viseur et n'effectue pas l'action elle-même.

    UO.WaitTargetSelf()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas d’arguments ; self est utilisé.
- La commande n'ouvre pas le viseur et n'effectue pas l'action elle-même.

### Vérifier la présence de l'objet sélectionné

```vb
# Vérifier la présence de l'objet sélectionné
#
# Prépare une réponse à la prochaine cible du serveur via l'alias self.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # self doit être résolu en personnage chargé pour cette compétence.
    # Le contrôle Exists élimine l'objet inconnu ; sélection du type d'objet et de la validité des compétences
    # restent des conditions de script.

    IF UO.Exists('self') THEN
        UO.CancelWaitTarget()
        UO.WaitTargetSelf()
        UO.UseSkill('Anatomy')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- self doit être résolu en personnage chargé pour cette compétence.
- Le contrôle Exists élimine l'objet inconnu ; le choix du type d'objet et la validité des compétences restent des conditions du script.

### Annuler une cible préparée

```vb
# Annuler une cible préparée
#
# Prépare une réponse à la prochaine cible du serveur via l'alias self.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # IsWaitTargetActive vérifie la file d'attente de réponses.
    # CancelWaitTarget supprime la préparation sans fermer la portée personnalisée déjà ouverte.

    UO.WaitTargetSelf()
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsWaitTargetActive vérifie la file d'attente de réponses.
- CancelWaitTarget supprime la préparation sans fermer la portée personnalisée déjà ouverte.

---

[ru](API-UO-WaitTargetSelf) · [en](API-UO-WaitTargetSelf-en) · [uk](API-UO-WaitTargetSelf-uk) · [de](API-UO-WaitTargetSelf-de) · [fr](API-UO-WaitTargetSelf-fr) · [it](API-UO-WaitTargetSelf-it) · [es](API-UO-WaitTargetSelf-es) · [zh-tw](API-UO-WaitTargetSelf-zh-tw) · [ja](API-UO-WaitTargetSelf-ja) · [ko](API-UO-WaitTargetSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
