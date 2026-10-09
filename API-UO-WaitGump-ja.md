# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

一度限りのボタン応答を順番に登録します。スクリプトは直ちに続行し、ウィンドウがなくても 30 秒間停止しません。

## 正確な構文

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## パラメーター

- `triggerId` — Integer の ButtonID または数値 String。単一文字列では | やコンマで順序を区切れます。2..16 引数の形式では配列や入れ子の列も指定できます。登録前にすべての ID を解析します。空の列、クライアント全体で 256 件を超える待機ボタン、32 段を超える入れ子は、部分登録せずエラーにします。
- `Value` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger1` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger2` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger3` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger4` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger5` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger6` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger7` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger8` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger9` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger10` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger11` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger12` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger13` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger14` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger15` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。
- `trigger16` — 順序の要素：Integer ButtonID、数値 String、|/コンマで区切る文字列、またはそれらの Array。左から右へ triggerId の制限と規則で処理します。Value は単独の Any 引数名で、配列も指定できます。

## 戻り値

Unit — 戻り値はありません。成功、新しい値、サーバーの確認のいずれも返しません。

## 動作

- 指定 ButtonID の実際の Activate ボタンが必要です。ページ切替や不一致のウィンドウは無視します。後の ID は先頭の待機 ID を追い越しません。レイアウト受信 1 回につき各ウィンドウへ最大 1 回応答します。再構築時は同じウィンドウオブジェクトを再利用できます。
- 同じスクリプトの次の WaitGump は待機列に追加します。GumpID で絞り込まないため、正確な指定には NumGumpButton または SendGumpSelect を使います。ButtonID=0 も ID 0 の実際の Activate ボタンが必要で、すべてのウィンドウを閉じる指定ではありません。
- プロシージャの正常終了後も待機操作は残ります。所有者の中止または名前付き Terminate はその操作を削除します。TerminateAll は終了済みプロシージャの分も含め全件削除します。ワールド変更でもキューを消去します。プロファイルには保存しません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitGump

ボタンに対する一連のワンタイム応答を登録します。スクリプトはすぐに実行を続けます。ウィンドウが存在しなくても、30 秒の遅延は発生しません。

登録フォーム:
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

本物のボタンを探しています Activate 右で ButtonID;必要なボタンがないページやウィンドウを切り替えるボタンはスキップされます。その後 ID 最初に待っている人を迂回しないでください。 1 つのマークアップ配信の場合、1 つのウィンドウに複数の応答はありません。更新されたマークアップでは、同じウィンドウ オブジェクトを使用できます。

確認済みのスニペット C#:
```csharp
public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                    .Select(value => new InjectionValue(value.Trim())).ToArray();
                CompactWaitGump(chain);
                return;
            }
            WaitGump(NumberConversions.ToInt(triggerId));
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitGump`.

#### 2. WaitGump

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

同じスクリプトの次の WaitGump は、保留中のシーケンスを完了します。検索は GumpID に限定されません。正確に選択するには、NumGumpButton または SendGumpSelect を使用します。 ButtonID=0 は、既存のボタン Activate と ID 0 でのみ機能します。これは普遍的な閉鎖ではありません。

テストされたフラグメント C#:
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitGump`.

#### 3. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前の Terminate をキャンセルすると、その期待はなくなります。 TerminateAll は、手順完了後に残ったものも含めてすべて削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

テストされたフラグメント C#:
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 4. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前の Terminate をキャンセルすると、その期待はなくなります。 TerminateAll は、手順完了後に残ったものも含めてすべて削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

テストされたフラグメント C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 5. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前の Terminate をキャンセルすると、その期待はなくなります。 TerminateAll は、手順完了後に残ったものも含めてすべて削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

テストされたフラグメント C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 6. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前の Terminate をキャンセルすると、その期待はなくなります。 TerminateAll は、手順完了後に残ったものも含めてすべて削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

テストされたフラグメント C#:
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 7. CompactWaitGump

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前の Terminate をキャンセルすると、その期待はなくなります。 TerminateAll は、手順完了後に残ったものも含めてすべて削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

テストされたフラグメント C#:
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CompactWaitGump`.

#### 8. WaitGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前の Terminate をキャンセルすると、その期待はなくなります。 TerminateAll は、手順完了後に残ったものも含めてすべて削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

テストされたフラグメント C#:
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitGumpSelect`.

Unit - 何も返しません。成功も、新しい値も、サーバーの確認も返しません。


## 使用例

### 単一応答

```vb
# 単一応答
#
# 一度限りのボタン応答を順番に登録します。スクリプトは直ちに続行し、ウィンドウがなくても 30 秒間停止しません。
#
# Unit — 戻り値はありません。成功、新しい値、サーバーの確認のいずれも返しません。

SUB Main()
    # 100 は応答の ButtonID です。WaitGump は UseObject より先に登録します。スクリプトの続行はサーバーの確認を意味しません。

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**パラメーターと実行の説明:**

- 100 は応答の ButtonID です。WaitGump は UseObject より先に登録します。スクリプトの続行はサーバーの確認を意味しません。

### 複数の段階

```vb
# 複数の段階
#
# 一度限りのボタン応答を順番に登録します。スクリプトは直ちに続行し、ウィンドウがなくても 30 秒間停止しません。
#
# Unit — 戻り値はありません。成功、新しい値、サーバーの確認のいずれも返しません。

SUB Main()
    # 7、22、1 は連続するフォームの ButtonID で、この順に調べます。引数の個数は待ち時間ではなく、呼び出しで列全体を登録します。

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**パラメーターと実行の説明:**

- 7、22、1 は連続するフォームの ButtonID で、この順に調べます。引数の個数は待ち時間ではなく、呼び出しで列全体を登録します。

### 待機操作を中止

```vb
# 待機操作を中止
#
# 一度限りのボタン応答を順番に登録します。スクリプトは直ちに続行し、ウィンドウがなくても 30 秒間停止しません。
#
# Unit — 戻り値はありません。成功、新しい値、サーバーの確認のいずれも返しません。

SUB Main()
    # 7|22|1 は同じ順序を指定します。その後の TerminateAll は全 Gump 待機操作を削除し、全プロシージャを停止します。全体に作用します。

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**パラメーターと実行の説明:**

- 7|22|1 は同じ順序を指定します。その後の TerminateAll は全 Gump 待機操作を削除し、全プロシージャを停止します。全体に作用します。

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
