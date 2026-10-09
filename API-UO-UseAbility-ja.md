# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在の武器で利用可能な能力をリクエストします。

## 正確な構文

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## パラメーター

- `abilityName` — アビリティ名は、Integer ID 1..AbilityData.Abilities.Length のいずれかです。名前は正規化されます。文字/数字のみが大文字で保存され、比較されます。数値テキストは ID を意味します。
- `abilityId` — アビリティ名は、Integer ID 1..AbilityData.Abilities.Length のいずれかです。名前は正規化されます。文字/数字のみが大文字で保存され、比較されます。数値テキストは ID を意味します。

## 戻り値

Integer Boolean: 1 - ID は現在の Player のメイン/セカンダリ能力と一致し、対応する GameActions が召喚されます。 0 - Player なし、不明 ID/名前、または能力が現在の武器に属していません。

## 動作

- 文字列形式では ResolveAbility を使用します。すぐに数値 bridge.UseAbility。 Bridge は、現在の 2 つの能力から 0x80 をマスクし、ID と一致させてから、UsePrimaryAbility または UseSecondaryAbility を召喚します。
- これはローカル リクエストの受け入れであり、ヒット、mana の支出、またはサーバーによるアクティブ化の確認ではありません。利用可能な ID は GetWeaponAbilities を読み取り、アクティブな名前は GetActiveAbility です。
- GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. UseAbility

現在の武器で利用可能な能力をリクエストします。

文字列形式では ResolveAbility を使用します。すぐに数値 bridge.UseAbility。 Bridge は、現在の 2 つの能力から 0x80 をマスクし、ID と一致させてから、UsePrimaryAbility または UseSecondaryAbility を召喚します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UseAbility`.

#### 2. ResolveClassicUOAbilityId

文字列形式では ResolveAbility を使用します。すぐに数値 bridge.UseAbility。 Bridge は、現在の 2 つの能力から 0x80 をマスクし、ID と一致させてから、UsePrimaryAbility または UseSecondaryAbility を召喚します。

これはローカル リクエストの受け入れであり、ヒット、mana の支出、またはサーバーによるアクティブ化の確認ではありません。利用可能な ID は GetWeaponAbilities を読み取り、アクティブな名前は GetActiveAbility です。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ResolveClassicUOAbilityId`.

#### 3. UseAbility

これはローカル リクエストの受け入れであり、ヒット、mana の支出、またはサーバーによるアクティブ化の確認ではありません。利用可能な ID は GetWeaponAbilities を読み取り、アクティブな名前は GetActiveAbility です。

Integer Boolean: 1 - ID は現在の Player のメイン/セカンダリ能力と一致し、対応する GameActions が召喚されます。 0 - Player なし、不明 ID/名前、または能力が現在の武器に属していません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseAbility`.

#### 4. UsePrimaryAbility

GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/GameActions.cs`; 機能 `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/GameActions.cs`; 機能 `UseSecondaryAbility`.

これはローカル リクエストの受け入れであり、ヒット、mana の支出、またはサーバーによるアクティブ化の確認ではありません。利用可能な ID は GetWeaponAbilities を読み取り、アクティブな名前は GetActiveAbility です。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 現在の武器で利用可能な能力をリクエストします。
#
# Integer Boolean: 1 - ID は現在の Player のメイン/セカンダリ能力と一致し、
# 対応する GameActions が呼び出されます。 0 - Player なし、不明 ID/名前または能力なし
# 現在の武器に属します。

Sub Main()
    # 現在の武器で利用可能な能力をリクエストします。

    # 現在の武器で利用可能な能力をリクエストします。
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**パラメーターと実行の説明:**

- 現在の武器で利用可能な能力をリクエストします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 現在の武器で利用可能な能力をリクエストします。
#
# Integer Boolean: 1 - ID は現在の Player のメイン/セカンダリ能力と一致し、
# 対応する GameActions が呼び出されます。 0 - Player なし、不明 ID/名前または能力なし
# 現在の武器に属します。

Sub Main()
    # 文字列形式では ResolveAbility を使用します。すぐに数値 bridge.UseAbility。 Bridge マスク
    # 2 つの現在のアビリティで 0x80 を実行し、ID と一致してから、UsePrimaryAbility を呼び出すか、
    # UseSecondaryAbility.

    # 文字列形式では ResolveAbility を使用します。すぐに数値 bridge.UseAbility。 Bridge は、現在の 2 つの能力から 0x80 をマスクし、ID と一致させてから、UsePrimaryAbility または UseSecondaryAbility を召喚します。
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**パラメーターと実行の説明:**

- 文字列形式では ResolveAbility を使用します。すぐに数値 bridge.UseAbility。 Bridge は、現在の 2 つの能力から 0x80 をマスクし、ID と一致させてから、UsePrimaryAbility または UseSecondaryAbility を召喚します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 現在の武器で利用可能な能力をリクエストします。
#
# Integer Boolean: 1 - ID は現在の Player のメイン/セカンダリ能力と一致し、
# 対応する GameActions が呼び出されます。 0 - Player なし、不明 ID/名前または能力なし
# 現在の武器に属します。

Sub Main()
    # これはローカルリクエストの受け入れであり、ヒット、mana の支出、またはアクティベーションの確認ではありません。
    # サーバー。利用可能な ID は GetWeaponAbilities を読み取り、アクティブな名前は GetActiveAbility です。

    # これはローカル リクエストの受け入れであり、ヒット、mana の支出、またはサーバーによるアクティブ化の確認ではありません。利用可能な ID は GetWeaponAbilities を読み取り、アクティブな名前は GetActiveAbility です。
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**パラメーターと実行の説明:**

- これはローカル リクエストの受け入れであり、ヒット、mana の支出、またはサーバーによるアクティブ化の確認ではありません。利用可能な ID は GetWeaponAbilities を読み取り、アクティブな名前は GetActiveAbility です。

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
