# ClassicUO C# Scripts IDE — 60.0.1

Scripts use `.csx` files, Roslyn compilation and the ordinary .NET 10 runtime. The editor remains Monaco inside Eclipse Theia. The profile manager retains separate game sessions.

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

Source executes from top to bottom. `UO` belongs to the current session, `Args` contains launch arguments, and `Cancellation` is the execution cancellation token. Game adapter signatures appear in the [API index](Runtime-API-Alphabetical-Index).
