# UO.StealthCnt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターのローカル ステルス オフセット カウンターを読み取ります。

## 正確な構文

```text
UO.StealthCnt() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer — IsHidden でのコール間の max(abs(deltaX),abs(deltaY)) の累積量。これは、stealth サーバー ステップの保証数や残りの制限ではありません。

## 動作

- Player がない場合、または Player が非表示でない場合は、count=0 をリセットし、現在の X/Y (または -1) を保存します。ステルス時、以前に保存したX/Yと比較し、オフセットを追加して座標を更新します。
- カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。 X/Y を使用せずに Z を変更しても、カウンターは増加しません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. StealthCnt

キャラクターのローカル ステルス オフセット カウンターを読み取ります。

Integer — IsHidden でのコール間の max(abs(deltaX),abs(deltaY)) の累積量。これは、stealth サーバー ステップの保証数や残りの制限ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `StealthCnt`.

カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。 X/Y を使用せずに Z を変更しても、カウンターは増加しません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# キャラクターのローカル ステルス オフセット カウンターを読み取ります。
#
# Integer — IsHidden でのコール間の max(abs(deltaX),abs(deltaY)) の累積量。これはそうではありません
# 保証されているサーバー stealth ステップ数と残りの制限はありません。

Sub Main()
    # キャラクターのローカル ステルス オフセット カウンターを読み取ります。

    # キャラクターのローカル ステルス オフセット カウンターを読み取ります。
    UO.Print(UO.StealthCnt())
End Sub
```

**パラメーターと実行の説明:**

- キャラクターのローカル ステルス オフセット カウンターを読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# キャラクターのローカル ステルス オフセット カウンターを読み取ります。
#
# Integer — IsHidden でのコール間の max(abs(deltaX),abs(deltaY)) の累積量。これはそうではありません
# 保証されているサーバー stealth ステップ数と残りの制限はありません。

Sub Main()
    # Player がない場合、または Player が非表示になっていない場合、count=0 をリセットし、現在の X/Y (または -1) を保存します。
    # ステルス時、以前に保存したX/Yと比較し、オフセットを追加して更新します
    # コーディネート。

    # Player がない場合、または Player が非表示でない場合は、count=0 をリセットし、現在の X/Y (または -1) を保存します。ステルス時、以前に保存したX/Yと比較し、オフセットを追加して座標を更新します。
    Dim before = UO.StealthCnt()
    UO.Wait(500)
    UO.Print(UO.StealthCnt() - before)
End Sub
```

**パラメーターと実行の説明:**

- Player がない場合、または Player が非表示でない場合は、count=0 をリセットし、現在の X/Y (または -1) を保存します。ステルス時、以前に保存したX/Yと比較し、オフセットを追加して座標を更新します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# キャラクターのローカル ステルス オフセット カウンターを読み取ります。
#
# Integer — IsHidden でのコール間の max(abs(deltaX),abs(deltaY)) の累積量。これはそうではありません
# 保証されているサーバー stealth ステップ数と残りの制限はありません。

Sub Main()
    # カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。
    # X/Y を使用せずに Z を変更しても、カウンターは増加しません。

    # カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。 X/Y を使用せずに Z を変更しても、カウンターは増加しません。
    If UO.Hidden() Then
        UO.Print(UO.StealthCnt())
    Else
        UO.Print(UO.StealthCnt())
    End If
End Sub
```

**パラメーターと実行の説明:**

- カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。 X/Y を使用せずに Z を変更しても、カウンターは増加しません。

---

[ru](API-UO-StealthCnt) · [en](API-UO-StealthCnt-en) · [uk](API-UO-StealthCnt-uk) · [de](API-UO-StealthCnt-de) · [fr](API-UO-StealthCnt-fr) · [it](API-UO-StealthCnt-it) · [es](API-UO-StealthCnt-es) · [zh-tw](API-UO-StealthCnt-zh-tw) · [ja](API-UO-StealthCnt-ja) · [ko](API-UO-StealthCnt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
