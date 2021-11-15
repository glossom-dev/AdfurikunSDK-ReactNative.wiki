# AdfurikunSdk

```typescript
setUserGender(gender: AdfurikunUserGender)
```
パラメータ | 説明
:--- | :---
`other` | その他
`male` | 男性
`female` | 女性

アプリユーザーの性別を設定します。

---

```typescript
setUserAge(age: number)
```

アプリユーザーの年齢を設定します。

---

```typescript
setSoundState(state: boolean)
```
パラメータ | 説明
:--- | :---
`ture` | 音有り
`false` | 音無し

広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

---

```typescript
setTestMode(isTestMode: boolean)
```
パラメータ | 説明
:--- | :---
`ture` | テストモード
`false` | 本番モード

広告をテストモードで配信するかを設定します。アプリをリリースする時は`false`にして下さい。

---

```typescript
setUserConsent(hasUserConsent: boolean)
```
パラメータ | 説明
:--- | :---
`true` | 同意する
`false` | 同意しない

アプリユーザーのGDPR同意をを設定します。

---

```typescript
outputDetailedLog()
```

詳細なデバッグログを出力します。(iOSのみ)