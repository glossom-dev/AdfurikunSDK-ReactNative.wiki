# SDKの導入について

React Native環境のアドフリくんSDKを導入するには、アドフリくん Native SDKと React Native Plugin SDKの2つを導入する必要があります。<br>

React Native 開発環境にアドフリくんSDKを導入するには、「Native SDK」と「Plugin SDK」の2つを導入する必要があります。<br>

Native SDK は iOS と Android それぞれに存在し、アドフリくんが提供する全ての機能が実装されています。<br>
Plugin SDK は Native SDK を React Native 開発環境に適合させます。これにより、アドフリくんの機能を React Native でも使用可能になります。

## Plugin SDKの導入方法

### npmjsから導入する方法

1. 以下コマンドを実行して Plugin SDK をアプリに導入します。

      ```
      $ npm install react-native-adfurikunsdk
      ```

2. iOSの場合、AdMobを使用する為 ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

    key | string
    :--- | :---
    `GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID


3. アプリのコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。<br>
 - リワード広告
      ```
      import { 
         AdfurikunReward, 
         AdfurikunRewardCallbackResult, 
         AdfurikunRewardCallbackType } from 'react-native-adfurikunsdk';
      ```
 - インタースティシャル広告      
      ```
      import { 
         AdfurikunInterstitial, 
         AdfurikunInterstitialCallbackResult, 
         AdfurikunInterstitialCallbackType } from 'react-native-adfurikunsdk';
      ```
 - オプション設定      
      ```
      import { AdfurikunSdk } from 'react-native-adfurikunsdk';
      ```
      
### 手動ダウンロードして導入する方法

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)からアドフリくんReactNativeSDKをダウンロードして、拡張子を「zip」→「tgz」に変更します。

2. 以下コマンドを実行して Plugin SDK をアプリに導入します。

      ```
      $ npm install ダウンロードしたReactNativeSDKファイルパス
      ```

3. iOSの場合、AdMobを使用する為 ios/Runner/Info.plist に以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

    key | string
    :--- | :---
    `GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID


4. アプリのコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。<br>
 - リワード広告
      ```
      import { 
         AdfurikunReward, 
         AdfurikunRewardCallbackResult, 
         AdfurikunRewardCallbackType } from 'react-native-adfurikunsdk';
      ```
 - インタースティシャル広告      
      ```
      import { 
         AdfurikunInterstitial, 
         AdfurikunInterstitialCallbackResult, 
         AdfurikunInterstitialCallbackType } from 'react-native-adfurikunsdk';
      ```
 - オプション設定      
      ```
      import { AdfurikunSdk } from 'react-native-adfurikunsdk';
      ```
      
## Native SDKの導入方法

Native SDKはCocoaPodsとMavenを使って導入ができます。

### iOS

アプリケーションで管理しているPodfileを使ってアドフリくん iOS SDKを導入します。

```
  pod 'AdfurikunSDK-iOS'
```

CocoaPodsで導入する方法については[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#CocoaPodsを使う場合)の内容に詳しく書いてあります。<br>
特定バージョンを導入するとか、アプリケーションに導入するアドネットワークのみ導入するなど開発環境に合わせて導入をしてください。

CocoaPodsを利用しない場合には、[手動で追加する](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#手動で追加する場合)方法もありますので確認してください。

### Android

Android版の Native SDK の導入には Gradle を使用します。<br>
導入方法については、[こちら](https://github.com/gree-glossom/gls-adfurikunsdk-android-manual/wiki/アドフリくんSDKの導入)のページの「1. 事前準備」〜「4. AdMob関連の設定」を参考にしてください。<br>

#### ProGuard の設定
アプリ側で ProGuard を使用する場合、[こちら](https://github.com/gree-glossom/gls-adfurikunsdk-android-manual/wiki/アドフリくんSDKの導入)のページの「5. ProGuardの設定」を参考にしてください。
      
      