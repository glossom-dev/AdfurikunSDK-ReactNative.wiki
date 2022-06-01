# Banner 広告実装方法

## 実装準備

SDK の導入がまだの場合は、以下の手順で導入頂く必要があります。

- [[SDKの導入]]

## アドフリくん Banner 広告のインポート

```typescript
import { AdfurikunBanner } from "react-native-adfurikunsdk";
```

## Banner 広告を利用するやり方

`AdfurikunRectangle`タグで View の中で利用可能になります。<br>

```typescript
<AdfurikunBanner appId="abcdxyz1234" />
```

必須な Property は`appId`(広告枠 ID) になります。

## Banner 広告のロード

Banner 広告をロードするために`ref`を利用してまず対象になる`<AdfurikunBanner/>`の isntance を保存します

```typescript
<AdfurikunBanner ref = { Banner }
                .../>
```

その後 Banner 広告ロードしたい時点で

```
Banner.current?.loadAd();
```

の形で`loadAd`関数を呼び出して下さい

## Banner 広告の表示

Banner 広告を表示したい時点で以下の形で`playAd`関数を呼び出して下さい

```typescript
Banner.current?.playAd();
```

・再生準備が完了したアドネットワークの中から、1 つアドネットワークが選択されます。<br>

## Banner 広告のリスナー/Callback 設定

アドフリくんからのコールバックを以下の形で設定出来ます<br>

```typescript
<AdfurikunBanner
  onAdLoadFinish={(data) => {}}
  onAdLoadError={(data) => {}}
  onADFMediaViewPlayStart={(data) => {}}
  onADFMediaViewPlayFinish={(data) => {}}
  onADFMediaViewPlayFail={(data) => {}}
  onADFMediaViewClick={(data) => {}}
/>
```
