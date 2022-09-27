## npmjsから導入する方法
※. [npmjs](https://www.npmjs.com/package/react-native-adfurikunsdk)から導入する方法は全てのアドネットワークが導入されます。
1. 以下コマンドを実行してアドフリくんAdfurikunSdkをアプリに導入します。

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
      
4. Defaultではアドフリくんがサポートする全アドネットワークSDKが設置されるようになっています。もし、設置されるアドネットワークSDKを選択する場合には、`node_modules/react-native-adfurikunsdk/react-native-adfurikunsdk.podspec`ファイルの中身からいらないアドネットワーク項目を消してください。

## 手動ダウンロードして導入する方法

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)からアドフリくんReactNativeSDKをダウンロードして、拡張子を「zip」→「tgz」に変更します。

2. 以下コマンドを実行してアドフリくんAdfurikunSdkをアプリに導入します。

      ```
      $ npm install ダウンロードしたReactNativeSDKファイルパス
      ```

3. iOSの場合、AdMobを使用する為 ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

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