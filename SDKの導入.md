# SDKの導入について

React Native環境のアドフリくんSDKを導入するには、アドフリくん Native SDKと React Native SDKの2つを導入する必要があります。<br>

React Native 開発環境にアドフリくんSDKを導入するには、「Native SDK」と「React Native SDK」の2つを導入する必要があります。<br>

Native SDK は iOS と Android それぞれに存在し、アドフリくんが提供する全ての機能が実装されています。<br>
React Native SDK は Native SDK を React Native 開発環境に適合させます。これにより、アドフリくんの機能を React Native でも使用可能になります。

## React Native SDKの導入方法

### npmjsから導入する方法

1. 以下コマンドを実行して React Native SDK をアプリに導入します。

      ```
      $ npm install react-native-adfurikunsdk
      ```

2. iOSの場合、AdMobを使用する為 ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

    key | string
    :--- | :---
    `GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID


3. アプリのコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。<br>
 - 動画リワード広告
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

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)からアドフリくんReact Native SDK(`adfurikunSDK_ReactNative_moviereward_{バージョン番号}.zip`)をダウンロードして、拡張子を「zip」→「tgz」に変更します。

2. 以下コマンドを実行して React Native SDKをアプリに導入します。

      ```
      $ npm install ダウンロードしたReact Native SDKのファイルパス
      ```

3. iOSの場合、AdMobを使用する為 ios/Runner/Info.plist に以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

    key | string
    :--- | :---
    `GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID


4. アプリのコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。<br>
 - 動画リワード広告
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

Native SDKはiOSはSwift Package Manager(SPM)またはCocoaPods、AndroidはMavenを使って導入ができます。

### iOS

アドフリくん iOS SDKは、Swift Package Manager(SPM)またはCocoaPodsを使って導入できます。<br>

<details open>
<summary><u><b>SPMを使う場合（React Native SDK 2.2.0以上、React Native 0.87以上）</b></u></summary>

> [!NOTE]
> SPMでの導入にはReact Native 0.87以上が必要です。React Native 0.80〜0.86の場合は、[CocoaPodsを使う場合](#ios)の手順で導入してください。

React Native 0.87のSPMサポートを使って、アプリケーションのXcodeプロジェクト（`ios/{アプリ名}.xcodeproj`）にアドフリくん iOS SDKを導入します。<br>
React Native SDKは `npx react-native spm` の実行時に自動で連携（autolink）されます。React Native側のSPMの設定については、React Nativeのドキュメントを参照してください。

```
  https://github.com/glossom-dev/Adfurikun-SPM-Core
```

SPMで導入する方法については[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#swift-package-managerを使う場合)の内容に詳しく書いてあります。<br>
アプリケーションに導入するアドネットワークのみ導入するなど開発環境に合わせて導入をしてください。**Dependency Rule** には **[Up to Next Major Version]** を選択することをおすすめします。<br>
↓アドフリくん iOS SDK 4.5.0verを導入する際は以下のようになります。
```
  https://github.com/glossom-dev/Adfurikun-SPM-Afio      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-AppLovin  : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Five      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Fyber     : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-InMobi    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Maio      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Mintegral : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Pangle    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-UnityAds  : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Vungle    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-AdMob     : 4.5.0
```

</details>

<details>
<summary><u><b>CocoaPodsを使う場合</b></u></summary>

アプリケーションで管理しているPodfileを使ってアドフリくん iOS SDKを導入します。

```
  pod 'AdfurikunSDK-iOS'
```

CocoaPodsで導入する方法については[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#CocoaPodsを使う場合)の内容に詳しく書いてあります。<br>
特定バージョンを導入するとか、アプリケーションに導入するアドネットワークのみ導入するなど開発環境に合わせて導入をしてください。<br>
↓アドフリくん iOS SDK 4.3.0verを導入する際は以下のようになります。
```
# AdMob以外の全アドネットワークを導入する例です。アドネットワークを個別に指定しない場合、デフォルトで全アドネットワークが導入されます。
  pod 'AdfurikunSDK-iOS/Afio', '4.3.0'
  pod 'AdfurikunSDK-iOS/AppLovin', '4.3.0'
  pod 'AdfurikunSDK-iOS/Five', '4.3.0'
  pod 'AdfurikunSDK-iOS/Fyber', '4.3.0'
  pod 'AdfurikunSDK-iOS/InMobi', '4.3.0'
  pod 'AdfurikunSDK-iOS/ironSource', '4.3.0'
  pod 'AdfurikunSDK-iOS/Maio', '4.3.0'
  pod 'AdfurikunSDK-iOS/Mintegral', '4.3.0'
  pod 'AdfurikunSDK-iOS/Pangle', '4.3.0'
  pod 'AdfurikunSDK-iOS/UnityAds', '4.3.0'
  pod 'AdfurikunSDK-iOS/Vungle', '4.3.0'
```

CocoaPodsを利用しない場合には、[手動で追加する](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#手動で追加する場合)方法もありますので確認してください。

</details>

### Android

Android版の Native SDK の導入には Gradle を使用します。<br>
導入方法については、[こちら](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入)のページの「1. 事前準備」〜「4. AdMob関連の設定」を参考にしてください。<br>
↓アドフリくん Android SDK 4.3.0verを導入する際は以下になります。
 ```
・android/build.gradleのallprojectsのrepositoriesに下記のコードを追加します

        google()
        mavenCentral()
        maven { url "https://imobile-maio.github.io/maven" }                                            // Maio
        maven { url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }                    // Afio
        maven { url 'https://artifact.bytedance.com/repository/pangle' }                                // Pangle
        maven { url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }   // Mintegral
        maven { url 'https://github.com/glossom-dev/AdfurikunSDK-Android/raw/master' }                  // Adfurikun    

・android/app/build.gradleのdependenciesに下記のコードを追加します

    // AndroidXライブラリ
    implementation 'androidx.annotation:annotation:1.3.0'
    implementation 'androidx.appcompat:appcompat:1.3.1'
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0'
    implementation "androidx.constraintlayout:constraintlayout:2.1.0"
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0'
    // GoogleServiceAds
    implementation 'com.google.android.gms:play-services-ads:23.2.0'        // AdMobを利用する場合
    // Kotlin
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.0.0'
    // Adfurikun
    implementation 'jp.adfully:adfurikunsdk:4.3.0'
    // 各アドネットワーク追記
    implementation 'com.applovin:applovin-sdk:13.5.1'                       // AppLovin
    implementation 'com.unity3d.ads:unity-ads:4.16.5'                       // UnityAds
    implementation 'com.maio:android-sdk-v2:2.0.8@aar'                      // Maio
    implementation 'com.vungle:vungle-ads:7.6.3'                            // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:2.9.20251028'            // Five
    implementation 'com.amoad:amoad-sdk:5.2.31'                             // Afio
    implementation 'com.pangle.global:pag-sdk:7.8.0.8'                      // Pangle
    implementation 'com.unity3d.ads-mediation:mediation-sdk:9.2.0'          // IronSource
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:17.0.61'   // Mintegral
    implementation 'com.fyber:marketplace-sdk:8.4.2'                        // Fyber
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:11.1.0'       // InMobi
 ```

#### ProGuard の設定
アプリ側で ProGuard を使用する場合、[こちら](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/ProGuardの設定)のページを参考にしてください。
      
      
