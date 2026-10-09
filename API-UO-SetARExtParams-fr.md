# UO.SetARExtParams

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Choisit un serveur de la liste et un personnage pour une connexion ultérieure avec le même compte.

## Syntaxe exacte

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```

## Paramètres

- `ShardName` — Nom affiché facultatif dans la liste des serveurs, ni IP ni port. Vide ou omis utilise le ShardName actuel ; les espaces extérieurs sont retirés.
- `CharName` — Nom facultatif d’un personnage existant. Vide ou omis utilise le nom de self s’il est connu. Ni emplacement ni serial ; un nom non vide remplace le choix du numéro du profil.
- `UseAtEveryConnect` — Indicateur facultatif : FALSE/0 par défaut pour une connexion réussie ; TRUE/1 ou un autre entier non nul conserve le choix pour les connexions suivantes de cette session.

## Retour

Unit : aucune valeur. Configure une prochaine connexion, sans confirmer sa réussite ni l’existence du personnage.

## Comportement

- Dans le gestionnaire, un choix unique survit aux échecs réseau et n’est consommé qu’après l’entrée dans le monde. Ensuite, les réglages du profil reprennent. Le choix persistant dure jusqu’à modification ou fermeture du propriétaire de session ; le fichier du profil est inchangé. Un nouveau choix défini pendant la connexion reste disponible pour la suivante.
- Dans le client graphique autonome, le serveur est enregistré comme LastServerName et le personnage passe par LastCharacterManager. Une connexion réussie mémorise aussi le dernier personnage : le choix unique ne restaure pas automatiquement le précédent. Le choix persistant dure pendant le processus.
- N’active pas la reconnexion et ne déconnecte pas. SetARStatus, Connect et Disconnect sont séparés. Les noms doivent figurer dans les listes, sans distinction de casse. Si l’entrée automatique du personnage est désactivée, la sélection reste manuelle. Hors ligne, self peut être inconnu : donnez les noms. Compte, mot de passe, IP, port et Encryption restent inchangés ; une valeur vide sans nom actuel connu n’efface pas le choix précédent.

### Fonctions internes : de l’appel au résultat

Choisit un serveur de la liste et un personnage pour une connexion ultérieure avec le même compte.

#### 1. ExecuteClientApiCompatibility

Nom affiché facultatif dans la liste des serveurs, ni IP ni port. Vide ou omis utilise le ShardName actuel ; les espaces extérieurs sont retirés. Nom facultatif d’un personnage existant. Vide ou omis utilise le nom de self s’il est connu. Ni emplacement ni serial ; un nom non vide remplace le choix du numéro du profil. Indicateur facultatif : FALSE/0 par défaut pour une connexion réussie ; TRUE/1 ou un autre entier non nul conserve le choix pour les connexions suivantes de cette session.

Unit : aucune valeur. Configure une prochaine connexion, sans confirmer sa réussite ni l’existence du personnage.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetReconnectSelection

Dans le gestionnaire, un choix unique survit aux échecs réseau et n’est consommé qu’après l’entrée dans le monde. Ensuite, les réglages du profil reprennent. Le choix persistant dure jusqu’à modification ou fermeture du propriétaire de session ; le fichier du profil est inchangé. Un nouveau choix défini pendant la connexion reste disponible pour la suivante. Dans le client graphique autonome, le serveur est enregistré comme LastServerName et le personnage passe par LastCharacterManager. Une connexion réussie mémorise aussi le dernier personnage : le choix unique ne restaure pas automatiquement le précédent. Le choix persistant dure pendant le processus.

N’active pas la reconnexion et ne déconnecte pas. SetARStatus, Connect et Disconnect sont séparés. Les noms doivent figurer dans les listes, sans distinction de casse. Si l’entrée automatique du personnage est désactivée, la sélection reste manuelle. Hors ligne, self peut être inconnu : donnez les noms. Compte, mot de passe, IP, port et Encryption restent inchangés ; une valeur vide sans nom actuel connu n’efface pas le choix précédent.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetReconnectSelection`.

#### 3. BeginAttempt

Dans le gestionnaire, un choix unique survit aux échecs réseau et n’est consommé qu’après l’entrée dans le monde. Ensuite, les réglages du profil reprennent. Le choix persistant dure jusqu’à modification ou fermeture du propriétaire de session ; le fichier du profil est inchangé. Un nouveau choix défini pendant la connexion reste disponible pour la suivante.

Nom facultatif d’un personnage existant. Vide ou omis utilise le nom de self s’il est connu. Ni emplacement ni serial ; un nom non vide remplace le choix du numéro du profil.

Source du projet: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; fonction `BeginAttempt`.

#### 4. CompleteLogin

Dans le gestionnaire, un choix unique survit aux échecs réseau et n’est consommé qu’après l’entrée dans le monde. Ensuite, les réglages du profil reprennent. Le choix persistant dure jusqu’à modification ou fermeture du propriétaire de session ; le fichier du profil est inchangé. Un nouveau choix défini pendant la connexion reste disponible pour la suivante.

Unit : aucune valeur. Configure une prochaine connexion, sans confirmer sa réussite ni l’existence du personnage.

Source du projet: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; fonction `CompleteLogin`.

N’active pas la reconnexion et ne déconnecte pas. SetARStatus, Connect et Disconnect sont séparés. Les noms doivent figurer dans les listes, sans distinction de casse. Si l’entrée automatique du personnage est désactivée, la sélection reste manuelle. Hors ligne, self peut être inconnu : donnez les noms. Compte, mot de passe, IP, port et Encryption restent inchangés ; une valeur vide sans nom actuel connu n’efface pas le choix précédent.


## Exemples

### SetARExtParams — 1

```vb
# SetARExtParams — 1
#
# Choisit un serveur de la liste et un personnage pour une connexion ultérieure avec le même
# compte.
#
# Unit : aucune valeur. Configure une prochaine connexion, sans confirmer sa réussite ni
# l’existence du personnage.

SUB Main()
    # Exemple 1 uniquement en ligne : les chaînes vides prennent les noms actuels ; TRUE les
    # conserve et SetARStatus(TRUE) active la reconnexion sans connexion immédiate.

    If Not UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("", "", TRUE)
    UO.SetARStatus(TRUE)
END SUB
```

**Explication des paramètres et du déroulement:**

- Exemple 1 uniquement en ligne : les chaînes vides prennent les noms actuels ; TRUE les conserve et SetARStatus(TRUE) active la reconnexion sans connexion immédiate.

### SetARExtParams — 2

```vb
# SetARExtParams — 2
#
# Choisit un serveur de la liste et un personnage pour une connexion ultérieure avec le même
# compte.
#
# Unit : aucune valeur. Configure une prochaine connexion, sans confirmer sa réussite ni
# l’existence du personnage.

SUB Main()
    # Exemple 2 cherche Example Character dans GetCharsListForShard. Les indices commencent à 0 ;
    # LCase ignore la casse. FALSE vise une connexion réussie, puis reconnexion et Disconnect sont
    # demandés. Remplacez le nom. S’il manque, la connexion demeure. La pause automatique peut
    # retarder RETURN jusqu’au retour en ligne.

    If Not UO.Connected() Then
        Return
    End If
    Dim wanted = "Example Character"
    Dim names = UO.GetCharsListForShard()
    Dim i = 0
    While i < GetArrayLength(names)
        If LCase(names[i]) = LCase(wanted) Then
            UO.SetARExtParams("", names[i], FALSE)
            UO.SetARStatus(TRUE)
            UO.Disconnect()
            Return
        End If
        i += 1
    Wend
END SUB
```

**Explication des paramètres et du déroulement:**

- Exemple 2 cherche Example Character dans GetCharsListForShard. Les indices commencent à 0 ; LCase ignore la casse. FALSE vise une connexion réussie, puis reconnexion et Disconnect sont demandés. Remplacez le nom. S’il manque, la connexion demeure. La pause automatique peut retarder RETURN jusqu’au retour en ligne.

### SetARExtParams — 3

```vb
# SetARExtParams — 3
#
# Choisit un serveur de la liste et un personnage pour une connexion ultérieure avec le même
# compte.
#
# Unit : aucune valeur. Configure une prochaine connexion, sans confirmer sa réussite ni
# l’existence du personnage.

SUB Main()
    # Exemple 3 dans un script hors ligne en cours d’exécution. Remplacez Example Shard et Example
    # Character. TRUE conserve le choix, SetARStatus(FALSE) désactive les répétitions, Connect
    # demande une connexion avec les identifiants enregistrés sans attendre le monde. Un script
    # automatiquement suspendu doit d’abord reprendre.

    If UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("Example Shard", "Example Character", TRUE)
    UO.SetARStatus(FALSE)
    UO.Connect()
END SUB
```

**Explication des paramètres et du déroulement:**

- Exemple 3 dans un script hors ligne en cours d’exécution. Remplacez Example Shard et Example Character. TRUE conserve le choix, SetARStatus(FALSE) désactive les répétitions, Connect demande une connexion avec les identifiants enregistrés sans attendre le monde. Un script automatiquement suspendu doit d’abord reprendre.

---

[ru](API-UO-SetARExtParams) · [en](API-UO-SetARExtParams-en) · [uk](API-UO-SetARExtParams-uk) · [de](API-UO-SetARExtParams-de) · [fr](API-UO-SetARExtParams-fr) · [it](API-UO-SetARExtParams-it) · [es](API-UO-SetARExtParams-es) · [zh-tw](API-UO-SetARExtParams-zh-tw) · [ja](API-UO-SetARExtParams-ja) · [ko](API-UO-SetARExtParams-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
