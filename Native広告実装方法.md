# Native 広告実装方法

## 実装準備

SDK の導入がまだの場合は、以下の手順で導入頂く必要があります。

- [[SDKの導入]]

## アドフリくん Native 広告のインポート

```typescript
import { AdfurikunNative } from "react-native-adfurikunsdk";
```

## Native 広告を利用するやり方

`AdfurikunNative`タグで View の中で利用可能になります。<br>

```typescript
<AdfurikunNative appId="abcdxyz1234" width={320} height={180} />
```

必須な Property は`appId`(広告枠 ID)、`width`、`height`になります。

## Native 広告のロード

Native 広告をロードするために`ref`を利用してまず対象になる`<AdfurikunNative/>`の isntance を保存します

```typescript
<AdfurikunNative ref = { native }
                .../>
```

その後 Native 広告ロードしたい時点で

```
native.current?.loadAd();
```

の形で`loadAd`関数を呼び出して下さい

## Native 広告の表示

Native 広告を表示したい時点で以下の形で`playAd`関数を呼び出して下さい

```typescript
native.current?.playAd();
```

・再生準備が完了したアドネットワークの中から、1 つアドネットワークが選択されます。<br>

## Native 広告のリスナー/Callback 設定

アドフリくんからのコールバックを以下の形で設定出来ます<br>

```typescript
<AdfurikunNative
  onAdLoadFinish={(data) => {}}
  onAdLoadError={(data) => {}}
  onADFMediaViewPlayStart={(data) => {}}
  onADFMediaViewPlayFinish={(data) => {}}
  onADFMediaViewPlayFail={(data) => {}}
  onADFMediaViewClick={(data) => {}}
/>
```
