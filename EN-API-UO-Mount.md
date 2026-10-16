[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

## C# signatures

```csharp
int UO.Mount();
int UO.Mount(object? mount);
```

## Behavior and result

Mount and Dismount send a protocol use-object request without a manual double-click or the war-mode attack policy. The int result is the current Mount-layer item serial, not a success flag. Server confirmation is asynchronous: Mount may still return 0 and Dismount may return the serial before removal is confirmed. Read ObjAtLayer("Mount") after the server reply.

## Parameters

- `mount` — Mount creature serial; omitted means the last target.

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

## Chat commands

```text
#mount 0x00001234
#mount
```

## Complete C# examples

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

### 1

```csharp
int mountLayerSerial = UO.Mount(0x00001234);
UO.Print(UO.Int2Hex(mountLayerSerial));
```

### 2

```csharp
int currentSerial = UO.Mount();
UO.Print(UO.Int2Hex(currentSerial));
```

### 3

```csharp
UO.Mount(0x00001234);
for (int attempt = 0; attempt < 40; attempt++)
{
    var serial = UO.ObjAtLayer("Mount");
    if (Convert.ToString(serial) != "0" && Convert.ToString(serial) != "0x00000000")
    {
        UO.Print(Convert.ToString(serial));
        break;
    }
    await WaitAsync(50);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        int mountLayerSerial = api.Mount(0x00001234);
        api.Print(api.Int2Hex(mountLayerSerial));
    }
}
```

## Internal calls

```text
CSharpGameApi.Mount
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Mount
```

```text
ClassicUOInjectionApiBridge -> NativeMountController.Request
  -> OutgoingPackets.Send_UseObjectRequest (0x06)
  -> MountedLayerSerialUnsafe -> Player.FindItemByLayer(Layer.Mount)
```

## Sources

[ClassicUO](https://github.com/ClassicUO/ClassicUO/blob/main/src/ClassicUO.Client/Network/OutgoingPackets.cs) · [ServUO BaseMount](https://github.com/ServUO/ServUO/blob/pub57/Scripts/Mobiles/Normal/BaseMount.cs)


[ClassicUO.Game.Managers.NativeMountController.Request](EN-Runtime-Helpers-6#helper-6a5d54414c86f385)
