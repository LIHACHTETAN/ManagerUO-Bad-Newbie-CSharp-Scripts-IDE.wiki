[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Grupo

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Invitaciones de grupo, miembros, salidas y mensajes. Estas transacciones difieren del discurso general y del intercambio comercial.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| InParty | [UO.InParty](ES-API-UO-InParty) |
| Invite | [UO.InviteToParty](ES-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](ES-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](ES-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](ES-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](ES-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](ES-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](ES-API-UO-PartySay) |
| Mensaje de fiesta privada | [UO.PartyPrivateMessageTo](ES-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Fiesta

[UO.InParty](ES-API-UO-InParty) · [UO.InviteToParty](ES-API-UO-InviteToParty) · [UO.PartyAcceptInvite](ES-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](ES-API-UO-PartyDeclineInvite) · [UO.PartyLeave](ES-API-UO-PartyLeave) · [UO.RemoveFromParty](ES-API-UO-RemoveFromParty) · [UO.PartyMembersList](ES-API-UO-PartyMembersList) · [UO.PartyCanLootMe](ES-API-UO-PartyCanLootMe) · [UO.PartySay](ES-API-UO-PartySay) · [UO.PartyPrivateMessageTo](ES-API-UO-PartyPrivateMessageTo)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.PartyMembersList

[Parámetros, resultado y todos los escenarios](ES-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Parámetros, resultado y todos los escenarios](ES-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
