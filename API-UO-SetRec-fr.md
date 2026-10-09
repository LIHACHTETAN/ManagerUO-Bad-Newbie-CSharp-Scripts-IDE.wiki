# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Prépare l'enregistrement de la prochaine commande legacy UO.

## Syntaxe exacte

```text
UO.SetRec() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias efface state.RecordedAction et définit recordNextLegacyAction=true. L'appel suivant au même legacy-dispatcher, à l'exception de SetRec/UseRec, sérialise le nom et les arguments avant d'exécuter la commande, puis efface l'indicateur.
- Cela n'enregistre pas toutes les actions de la souris, les événements UO getters ou le serveur. Répète une seule commande d'un legacy-dispatcher pris en charge. L'ancienne sauvegarde est immédiatement effacée.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.
- L’enregistrement conserve les types Integer, Decimal, String, Array récursif et Unit. Les autres Object sont enregistrés comme texte ToString ; leur identité d’objet/handle n’est pas restaurée lors de la répétition.
- RecordedAction est partagé dans le profil, mais recordNextLegacyAction/replayingLegacyAction sont privés à cette instance InjectionApiUO. Seule cette instance enregistre son prochain appel legacy. Un autre script peut effacer ou répéter l’enregistrement partagé sans consommer son drapeau d’attente.
- Seul SetRec() sans argument est enregistré. Il efface immédiatement RecordedAction : remain() renvoie 0 jusqu’à la capture d’une action legacy suivante par cette instance ; armer l’enregistrement ne crée pas une action sauvegardée. remain() lit sans consommer le drapeau.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Prépare l'enregistrement de la prochaine commande legacy UO.

ExecuteLegacyManualAlias efface state.RecordedAction et définit recordNextLegacyAction=true. L'appel suivant au même legacy-dispatcher, à l'exception de SetRec/UseRec, sérialise le nom et les arguments avant d'exécuter la commande, puis efface l'indicateur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias efface state.RecordedAction et définit recordNextLegacyAction=true. L'appel suivant au même legacy-dispatcher, à l'exception de SetRec/UseRec, sérialise le nom et les arguments avant d'exécuter la commande, puis efface l'indicateur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

L’enregistrement conserve les types Integer, Decimal, String, Array récursif et Unit. Les autres Object sont enregistrés comme texte ToString ; leur identité d’objet/handle n’est pas restaurée lors de la répétition.

L’enregistrement conserve les types Integer, Decimal, String, Array récursif et Unit. Les autres Object sont enregistrés comme texte ToString ; leur identité d’objet/handle n’est pas restaurée lors de la répétition.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SerializeRecordedValue`.

#### 4. RecordedActionRemain

Seul SetRec() sans argument est enregistré. Il efface immédiatement RecordedAction : remain() renvoie 0 jusqu’à la capture d’une action legacy suivante par cette instance ; armer l’enregistrement ne crée pas une action sauvegardée. remain() lit sans consommer le drapeau.

Seul SetRec() sans argument est enregistré. Il efface immédiatement RecordedAction : remain() renvoie 0 jusqu’à la capture d’une action legacy suivante par cette instance ; armer l’enregistrement ne crée pas une action sauvegardée. remain() lit sans consommer le drapeau.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `RecordedActionRemain`.

Cela n'enregistre pas toutes les actions de la souris, les événements UO getters ou le serveur. Répète une seule commande d'un legacy-dispatcher pris en charge. L'ancienne sauvegarde est immédiatement effacée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Prépare l'enregistrement de la prochaine commande legacy UO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Prépare l'enregistrement de la prochaine commande legacy UO.

    # Prépare l'enregistrement de la prochaine commande legacy UO.
    UO.SetRec()
    UO.Light(15)
End Sub
```

**Explication des paramètres et du déroulement:**

- Prépare l'enregistrement de la prochaine commande legacy UO.

### Option explicite

```vb
# Option explicite
#
# Prépare l'enregistrement de la prochaine commande legacy UO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias efface state.RecordedAction et définit recordNextLegacyAction=true.
    # Le prochain appel au même legacy-dispatcher, à l'exception de SetRec/UseRec, sérialise le nom et les arguments pour
    # exécute la commande, puis efface le drapeau.

    # ExecuteLegacyManualAlias efface state.RecordedAction et définit recordNextLegacyAction=true. L'appel suivant au même legacy-dispatcher, à l'exception de SetRec/UseRec, sérialise le nom et les arguments avant d'exécuter la commande, puis efface l'indicateur.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias efface state.RecordedAction et définit recordNextLegacyAction=true. L'appel suivant au même legacy-dispatcher, à l'exception de SetRec/UseRec, sérialise le nom et les arguments avant d'exécuter la commande, puis efface l'indicateur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Prépare l'enregistrement de la prochaine commande legacy UO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Cela n'enregistre pas toutes les actions de la souris, les événements UO getters ou le serveur. Répétitions uniquement
    # une commande prise en charge par legacy-dispatcher. L'ancienne sauvegarde est immédiatement effacée.

    # Cela n'enregistre pas toutes les actions de la souris, les événements UO getters ou le serveur. Répète une seule commande d'un legacy-dispatcher pris en charge. L'ancienne sauvegarde est immédiatement effacée.
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Explication des paramètres et du déroulement:**

- Cela n'enregistre pas toutes les actions de la souris, les événements UO getters ou le serveur. Répète une seule commande d'un legacy-dispatcher pris en charge. L'ancienne sauvegarde est immédiatement effacée.

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
