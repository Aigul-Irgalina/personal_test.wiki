# Intro

Unlimint mobile SDK for Android (UnlimintSdk) helps you to embed card data forms in the merchant's mobile app and securely collect and transmit the user's card data for:
- Card tokenization (without a payment) on the Unlimint side
- Making a payment
- Making a payment with card token

Android minSdkVersion 19.

**Wise notice**:
Unlimint mobile SDK just reminds you that the device is rooted. Please take a look at our ***security approach***. You can accept working on Rooted devices or reject a payment.

For integration with MobileSdk you have to do the following steps:

1. Add Mobile Sdk .aar to your project and next dependencies to your Android project

   ```Kotlin
   repositories {
    google()
    jcenter()
    maven { url "https://repos.unlimint.io/repository/mobile-sdk/" }
   }
   implementation 'com.unlimint.sdk:mobile-sdk:$version'
   ```
2. Call this method "MobileSdk.bindNewCardForResult(...)" for card binding or "MobileSdk.paymentForResult(...)" for making a payment

3. For receiving the result of card binding or payment you have to implement onActivityResult(...) method

4. After sending a card data (using the "MobileSdk.bindNewCardForResult(...)" or "MobileSdk.paymentForResult(...)" methods) and before 3DS 
verification procedure SDK receives "transaction_id" parameter

5. Mobile application should send this parameter to your Server part

6. Create an instance of Service and wait for the transaction_id

   ```Kotlin
   LocalBroadcastManager.getInstance(this).registerReceiver(listener, IntentFilter(MobileSdk.TransactionData.TRANSACTION_ACTION))
   val transactionId = intent?.getStringExtra(MobileSdk.TransactionData.TRANSACTION_ID)

   ```
7. Add style to your styles.xml 

   ```Xml
   <style name="MobileSdkStyle" parent="Theme.MobileSdk.Light">
   ```
8. Add <activity> to your manifest.xml with your added theme

   For card binding
   ```Xml
   <activity
   android:name=".sdk.scenario.binding.view.BindActivity"
   android:launchMode="singleInstance"
   android:screenOrientation="portrait"
   android:theme="@style/MobileSdkStyle"
   android:windowSoftInputMode="adjustResize" />
   ```

   For payment
   ```Xml
   <activity
   android:name=".sdk.scenario.payment.view.PaymentActivity"
   android:launchMode="singleInstance"
   android:screenOrientation="portrait"
   android:theme="@style/MobileSdkStyle"
   android:windowSoftInputMode="adjustResize" />   
   ```

# SDK UI API Description
### Card binding

insert png from here https://confluence.cardpay.com/display/~a.irgalina/API+Description

### Payment

insert png from here https://confluence.cardpay.com/display/~a.irgalina/API+Description

### Root detection

insert png from here https://confluence.cardpay.com/display/~a.irgalina/API+Description

**Close SDK**: SDK can be closed via **close()** method (for example, if INSECURE_EVENT is coming with **true**)

Please find methods description in **[Documents] link: android-sdk-demo/Code Documentation/UnlimintSDK-UI/sdk-ui/com.unlimint.sdk.ui.api/-unlimint-sdk/index.md**


# HostApp - SDK UI - Backend Interaction

If you are implementing SDK UI (SDK UI contains SDK Core) then you need to do following inegrations.

### Card binding

insert png

|Step|Requirement text|
|---|---|
|1|Host (merchant) mobile application sends request for getting mobile token to merchant backend (requestMobileToken)|
|2|Merchant backend sends POST request (JSON) with valid access token for getting mobile token to API v3 endpoint https://cardpay.com/api/mobile/token.<br>Request header: valid access_token for merchant. <br>Request parameters: <br>request.id - request ID, should be unique for 30 minutes time period, <br>request.time - request attempt date and time up to milliseconds in ISO 8601 format (milliseconds is optional part) (example of format - yyyy-MM-dd'T'HH:mm:ss.SSS'Z')|

### Checkout

insert png

|Step|Requirement text|
|---|---|
|1|Host (merchant) mobile application sends request for getting mobile token to merchant backend (requestMobileToken)|
|2|Merchant backend sends POST request (JSON) with valid access token for getting mobile token to API v3 endpoint https://cardpay.com/api/mobile/token.<br>Request header: valid access_token for merchant. <br>Request parameters: <br>request.id - request ID, should be unique for 30 minutes time period, <br>request.time - request attempt date and time up to milliseconds in ISO 8601 format (milliseconds is optional part) (example of format - yyyy-MM-dd'T'HH:mm:ss.SSS'Z')|

### Payment

insert png

|Step|Requirement text|
|---|---|
|1|Host (merchant) mobile application sends request for getting mobile token to merchant backend (requestMobileToken)|
|2|Merchant backend sends POST request (JSON) with valid access token for getting mobile token to API v3 endpoint https://cardpay.com/api/mobile/token.<br>Request header: valid access_token for merchant. <br>Request parameters: <br>request.id - request ID, should be unique for 30 minutes time period, <br>request.time - request attempt date and time up to milliseconds in ISO 8601 format (milliseconds is optional part) (example of format - yyyy-MM-dd'T'HH:mm:ss.SSS'Z')|

# SDK Core API Description 

???

# HostApp - SDK Core - Backend Interaction

If you are implementing only SDK Core then you need to do following inegrations.

# UI Customization