# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie le drapeau local SilentMode runtime.

## Syntaxe exacte

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## Paramètres

- `Value` — 0 s'éteint ; tout entier non nul inclut.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur sont inchangés.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Modifie le drapeau local SilentMode runtime.

Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur sont inchangés.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur sont inchangés.

Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur sont inchangés.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GumpLinesResult`.

Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur sont inchangés.


## Exemples

### Appel direct

```vb

Sub Main()
    # Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les
    # résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi
    # affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est
    # supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur
    # sont inchangés.

    UO.SetSilentMode(1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur sont inchangés.

### Option explicite

```vb

Sub Main()
    # Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les
    # résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi
    # affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est
    # supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur
    # sont inchangés.

    UO.SetSilentMode(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur sont inchangés.

### Fonction d'assistance complète

```vb

Sub Main()
    # Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les
    # résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi
    # affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est
    # supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur
    # sont inchangés.

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre SilentMode sous la forme 0/1. GumpLinesResult lit ce drapeau : avec 0, les résultats non vides de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont aussi affichés dans la fenêtre de texte, qui s’ouvre ; avec 1, cet affichage supplémentaire est supprimé. Le tableau renvoyé reste identique. Les autres Print, sons et messages du serveur sont inchangés.

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
