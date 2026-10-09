# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Répète la commande legacy enregistrée UO.

## Syntaxe exacte

```text
UO.UseRec() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- TryDeserializeRecordedLegacyAction vérifie le préfixe YOKOREC1 et les arguments typed. Entrée non/invalide - message local, aucune action. Une entrée valide appelle ExecuteLegacyManualAlias avec le nom et les arguments enregistrés.
- L'indicateur replayingLegacyAction protège la relecture de l'écriture elle-même et est effacé par finally, même en cas d'erreur. L'entrée n'est pas supprimée après répétition : UseRec peut être rappelé. Les noms/serial sont résolus en fonction des types enregistrés et du monde actuel.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.
- L’enregistrement conserve les types Integer, Decimal, String, Array récursif et Unit. Les autres Object sont enregistrés comme texte ToString ; leur identité d’objet/handle n’est pas restaurée lors de la répétition.
- RecordedAction est partagé dans le profil, mais recordNextLegacyAction/replayingLegacyAction sont privés à cette instance InjectionApiUO. Seule cette instance enregistre son prochain appel legacy. Un autre script peut effacer ou répéter l’enregistrement partagé sans consommer son drapeau d’attente.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Répète la commande legacy enregistrée UO.

TryDeserializeRecordedLegacyAction vérifie le préfixe YOKOREC1 et les arguments typed. Entrée non/invalide - message local, aucune action. Une entrée valide appelle ExecuteLegacyManualAlias avec le nom et les arguments enregistrés.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction vérifie le préfixe YOKOREC1 et les arguments typed. Entrée non/invalide - message local, aucune action. Une entrée valide appelle ExecuteLegacyManualAlias avec le nom et les arguments enregistrés.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

L’enregistrement conserve les types Integer, Decimal, String, Array récursif et Unit. Les autres Object sont enregistrés comme texte ToString ; leur identité d’objet/handle n’est pas restaurée lors de la répétition.

L’enregistrement conserve les types Integer, Decimal, String, Array récursif et Unit. Les autres Object sont enregistrés comme texte ToString ; leur identité d’objet/handle n’est pas restaurée lors de la répétition.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SerializeRecordedValue`.

L'indicateur replayingLegacyAction protège la relecture de l'écriture elle-même et est effacé par finally, même en cas d'erreur. L'entrée n'est pas supprimée après répétition : UseRec peut être rappelé. Les noms/serial sont résolus en fonction des types enregistrés et du monde actuel.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Répète la commande legacy enregistrée UO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Répète la commande legacy enregistrée UO.

    # Répète la commande legacy enregistrée UO.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Explication des paramètres et du déroulement:**

- Répète la commande legacy enregistrée UO.

### Option explicite

```vb
# Option explicite
#
# Répète la commande legacy enregistrée UO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # TryDeserializeRecordedLegacyAction vérifie le préfixe YOKOREC1 et les arguments typed. Non/incorrect
    # entrée - message local, aucune action. Une entrée valide appelle
    # ExecuteLegacyManualAlias avec nom et arguments enregistrés.

    # TryDeserializeRecordedLegacyAction vérifie le préfixe YOKOREC1 et les arguments typed. Entrée non/invalide - message local, aucune action. Une entrée valide appelle ExecuteLegacyManualAlias avec le nom et les arguments enregistrés.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Explication des paramètres et du déroulement:**

- TryDeserializeRecordedLegacyAction vérifie le préfixe YOKOREC1 et les arguments typed. Entrée non/invalide - message local, aucune action. Une entrée valide appelle ExecuteLegacyManualAlias avec le nom et les arguments enregistrés.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Répète la commande legacy enregistrée UO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # L'indicateur replayingLegacyAction protège la rediffusion contre l'écriture elle-même et est effacé par finally, même
    # en cas d'erreur. L'entrée n'est pas supprimée après répétition : UseRec peut être rappelé. Noms/serial
    # sont résolus en fonction des types enregistrés et du monde actuel.

    # L'indicateur replayingLegacyAction protège la relecture de l'écriture elle-même et est effacé par finally, même en cas d'erreur. L'entrée n'est pas supprimée après répétition : UseRec peut être rappelé. Les noms/serial sont résolus en fonction des types enregistrés et du monde actuel.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Explication des paramètres et du déroulement:**

- L'indicateur replayingLegacyAction protège la relecture de l'écriture elle-même et est effacé par finally, même en cas d'erreur. L'entrée n'est pas supprimée après répétition : UseRec peut être rappelé. Les noms/serial sont résolus en fonction des types enregistrés et du monde actuel.

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
