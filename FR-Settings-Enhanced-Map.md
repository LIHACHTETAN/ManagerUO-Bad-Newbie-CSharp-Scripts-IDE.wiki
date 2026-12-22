[Українська](Settings-Enhanced-Map) · [Русский](RU-Settings-Enhanced-Map) · [English](EN-Settings-Enhanced-Map) · [Deutsch](DE-Settings-Enhanced-Map) · [Français](FR-Settings-Enhanced-Map) · [Italiano](IT-Settings-Enhanced-Map) · [Español](ES-Settings-Enhanced-Map) · [繁體中文](ZH-TW-Settings-Enhanced-Map) · [日本語](JA-Settings-Enhanced-Map) · [한국어](KO-Settings-Enhanced-Map)

# EnhancedMap : serveur, participants et carte partagée

Les cartes intégrées à Manager et Full Client se connectent à un serveur EnhancedMap compatible. Les deux programmes partagent les profils de serveur, les données cartographiques et la connexion au serveur de carte.

Quand la fenêtre Manager est active, EnhancedMap transmet les coordonnées du personnage du profil sélectionné. Quand une fenêtre de jeu de Full Client est active, EnhancedMap transmet les coordonnées du personnage de cette fenêtre. Le changement de source conserve la connexion au serveur de carte. Dans Manager, vous pouvez sélectionner un personnage connecté même si sa fenêtre de jeu est fermée.

## Connexion

1. Dans Manager, ouvrez la section de connexion sur la carte. Dans Full Client, cliquez sur la carte avec le bouton droit de la souris et choisissez **Serveur EnhancedMap**. Les paramètres de connexion, la liste des profils et les sous-menus de Full Client reprennent le style sombre et translucide du menu contextuel. Ajoutez un profil de serveur.
2. Saisissez le nom du profil, l’adresse, le port et le nom d’utilisateur du serveur de carte, puis enregistrez. Le port habituel est 8887 ; utilisez celui de votre serveur.
3. Saisissez le mot de passe et connectez-vous. L’administrateur du serveur de carte fournit les identifiants.
4. Activez si nécessaire la mémorisation du mot de passe, la connexion automatique et la reconnexion avec son intervalle.

Vous pouvez ouvrir les paramètres d’EnhancedMap pendant la partie. Manager vérifie les informations actuelles du profil de serveur sélectionné lorsqu’il lit le mot de passe enregistré.

## Participants, caméra et messages

- La liste présente les utilisateurs du même salon. Santé, endurance et mana reçus sont affichés séparément.
- Afficher sur la carte centre la vue ; suivre déplace la caméra selon la position du participant. L’action de déplacement de la carte déplace le personnage.
- Faites un clic droit sur la carte et choisissez **Aller à l'emplacement**. La fenêtre sombre et translucide accepte `X,Y`, `X,Y,Z` ou les coordonnées du sextant. **Afficher les coordonnées** centre la carte. **Marcher vers les coordonnées** et **Courir vers les coordonnées** déplacent le personnage.
- Le chat envoie du texte aux participants. Les repères partagés contiennent coordonnées, carte et description ; vous pouvez supprimer vos propres repères.
- Une alerte transmet des coordonnées. Panic active le signal de détresse dans les données du personnage jusqu’à sa désactivation, la déconnexion du jeu ou le changement de connexion.
- Un utilisateur peut rester connecté au serveur de carte après avoir quitté le jeu. La position réinitialisée 0,0 ne produit aucun repère.

## Stockage et compatibilité

Les réglages se trouvent dans `Game Manager/Enhanced Map/connections.json`. Les mots de passe de connexion sont protégés pour l’utilisateur Windows actuel et conservés dans le même dossier portable. Saisissez-les de nouveau sur un autre ordinateur. Les profils de serveur sont partagés ; le serveur sélectionné dépend du profil du personnage.

Les protocoles binaires EnhancedMap 2 et 3 sont pris en charge. Un serveur incompatible affiche une cause et une solution. Le texte du protocole utilise Latin-1 : remplacez les caractères non pris en charge. Importez Definitions, Icon et Maps depuis les données de carte ; les images invalides ont leur propre diagnostic.

## Commandes du serveur

Le rôle minimal est 1 pour l’administrateur de salon et 2 pour l’administrateur de serveur. Saisissez les mots de passe de adduser, addroom, setpassword et setroompassword dans le champ masqué séparé ; ils ne figurent pas dans les paramètres textuels ci-dessous. Le serveur décide des autorisations.

| Commande | Paramètres textuels | Rôle minimal |
| --- | --- | --- |
| `adduser` | utilisateur salon niveau | 1 |
| `removeuser` | utilisateur | 1 |
| `addroom` | salon | 2 |
| `removeroom` | salon | 2 |
| `setpassword` | utilisateur | 1 |
| `setroom` | utilisateur salon | 2 |
| `allusersonline` | — | 2 |
| `userinfo` | utilisateur | 2 |
| `kick` | utilisateur | 1 |
| `ban` | utilisateur | 1 |
| `enableuser` | utilisateur | 1 |
| `allusersinroom` | salon (facultatif) | 1 |
| `allusers` | — | 2 |
| `statistics` | — | 2 |
| `setprivileges` | utilisateur niveau | 2 |
| `setloginsys` | 0 ou 1 | 2 |
| `setroompassword` | salon | 2 |
| `getroompassword` | salon | 2 |
| `allrooms` | — | 2 |
| `getport` | — | 2 |
| `setkicktime` | secondes | 2 |
| `setmaxusersconnection` | nombre | 2 |
| `sendmsg` | message | 2 |

sendmsg dépend de la version du serveur. Le serveur définit aussi les règles des salons, les comptes et les commandes disponibles.

## Coordonnées en C#

Exemple .csx court et complet pour un personnage connecté. Aucune déclaration Main n’est nécessaire.

```csharp
var characterX = UO.GetX("self");
var characterY = UO.GetY("self");
UO.Print($"X={characterX}; Y={characterY}");
```

[UO.GetX](FR-UO-Commands-15#entry-api-uo-getx) · [UO.GetY](FR-UO-Commands-15#entry-api-uo-gety) · [C# Scripts IDE](FR-CSharp-IDE)

## Commandes de la carte Manager

Boutons, options, connexions, repères, coordonnées et distances sont regroupés au-dessus de la carte. Le canevas commence sous les commandes. Dans une fenêtre étroite, les commandes passent à la ligne ; une faible hauteur permet de faire défiler la barre. Menus et panneaux restent dans les limites visibles de la carte, dans l’onglet Manager comme dans une fenêtre détachée.


<!-- ENHANCEDMAP-CONTEXT-ENTRY -->
## Ouvrir EnhancedMap dans le client graphique

Dans Full_Client, faites un clic droit dans la carte et choisissez **Serveur EnhancedMap** au milieu du menu contextuel. La fenêtre habituelle de connexions, participants, discussion, marqueurs et commandes s’ouvre ; un second choix remet cette fenêtre au premier plan. Le bouton séparé sur la carte a été retiré. Les commandes supérieures de la carte du Manager fonctionnent comme avant.

<!-- OPTIONS-PAGE-HELP -->
Dans Options, Default réinitialise la page sélectionnée, Apply applique les modifications en gardant cette page ouverte et Cancel abandonne les modifications non appliquées. Le contenu long défile dans la page et les commandes restent dans ses limites. Après un redimensionnement de la fenêtre de jeu alors qu’Options est ouvert, fermez puis rouvrez Options si la disposition doit être actualisée.
<!-- /OPTIONS-PAGE-HELP -->
<!-- /ENHANCEDMAP-CONTEXT-ENTRY -->

## Zone de la carte

Cliquez avec le bouton droit sur la carte et ouvrez **Zone de la carte**. Choisissez 32, 64, 128, 256, 512 ou 1024 cases par côté, ou **Carte entière**. Utilisez la molette sur la carte pour zoomer. Le suivi du personnage reste actif.
