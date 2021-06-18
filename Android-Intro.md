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

# SDK UI Description
## SDK UI API Description
### Card binding
<img src="https://github.com/Aigul-Irgalina/personal_test/blob/main/guide_png/Android_API_Description_Card_binding.png" alt="Card binding component diagram" width="50%" height="50%">

### Payment
<img src="https://github.com/Aigul-Irgalina/personal_test/blob/main/guide_png/Android_API_Description_Payment.png" alt="Payment component diagram" width="50%" height="50%">

### Root detection
<img src="https://github.com/Aigul-Irgalina/personal_test/blob/main/guide_png/Android_API_Description_Root_detection.png" alt="Root detection component diagram" width="50%" height="50%">

**Close SDK**: SDK can be closed via **close()** method (for example, if INSECURE_EVENT is coming with **true**)

Please find methods description in **[Documents] link: android-sdk-demo/Code Documentation/UnlimintSDK-UI/sdk-ui/com.unlimint.sdk.ui.api/-unlimint-sdk/index.md**


## HostApp - SDK UI - Backend Interaction

If you are implementing SDK UI (SDK UI contains SDK Core) then you need to do following inegrations.

### Card binding

insert png

|Step|Requirement text|
|---|---|
|1|HostApp (merchant mobile application) sends request to MerchantServer (merchant backend) to get mobile token (requestMobileToken).|
|2|MerchantServer sends POST request (JSON) with valid access token to UnlimintServer (API v3 endpoint https://cardpay.com/api/mobile/token) to get mobile token .<br>Request header: valid access_token for merchant. <br>Request parameters: <br>request.id - request ID, should be unique for 30 minutes time period, <br>request.time - request attempt date and time up to milliseconds in ISO 8601 format (milliseconds are optional part) (format example - yyyy-MM-dd'T'HH:mm:ss.SSS'Z').<br>Example: `{"request": {"id": "{{$guid}}","time": "{'yyyy-MM-dd'T'HH:mm:ss.SSS'Z'}"}}`|
|3|UnlimintServer returns response to MerchantServer with requested mobile token:<br>- mobile_token (string, unique identifier, 128 symbols),<br>- expires (date and time of mobile token expiration in ISO 8601 format, format example - yyyy-MM-dd'T'HH:mm:ss.SSS'Z').<br>Mobile token is only one-time use for payment operations.|
|4|MerchantServer sends mobile token to the HostApp.|
|5|HostApp calls bindNewCardForResult(mobileToken) method of the mobile SDK.|
|6|Customer fills in card data in card data form (SDK manages the screen).|
|7|Mobile SDK sends request with customer data, card data, mobile token (JSON) to UnlimintServer to bind a card. API v3 endpoint https://cardpay.com/api/mobile/*** (here is presented masked endpoint).|
|8|UnlimintServer sends a card binding response with transaction id and redirect URL (for 3DS verification) to the mobile SDK.|
|9|Mobile SDK returns transaction id to the HostApp.|
|10|HostApp sends transaction id to the MerchantServer.|
|11|Mobile SDK presents webview with 3dsUrl to the customer for 3-D Secure verification.|
|12|3-D Secure verification procedure passes and customer is redirected to success or decline url (bindingResult).|
|13|UnlimintServer sends callback to the MerchantServer (with transaction id and filing id).|
|14|MerchantServer compares received transaction id's from the HostApp and callback and saves a received filing id for a future use (recommended to do).|

### Checkout

insert png

|Step|Requirement text|
|---|---|
|1|text|
|2|text|

### Payment

insert png

|Step|Requirement text|
|---|---|
|1|HostApp (merchant mobile application) sends request to MerchantServer (merchant backend) to get mobile token (requestMobileToken).|
|2|MerchantServer sends POST request (JSON) with valid access token to UnlimintServer (API v3 endpoint https://cardpay.com/api/mobile/token) to get mobile token .<br>Request header: valid access_token for merchant. <br>Request parameters: <br>request.id - request ID, should be unique for 30 minutes time period, <br>request.time - request attempt date and time up to milliseconds in ISO 8601 format (milliseconds are optional part) (format example - yyyy-MM-dd'T'HH:mm:ss.SSS'Z').<br>Example: `{"request": {"id": "{{$guid}}","time": "{'yyyy-MM-dd'T'HH:mm:ss.SSS'Z'}"}}`|
|3|UnlimintServer returns response to MerchantServer with requested mobile token:<br>- mobile_token (string, unique identifier, 128 symbols),<br>- expires (date and time of mobile token expiration in ISO 8601 format, format example - yyyy-MM-dd'T'HH:mm:ss.SSS'Z').<br>Mobile token is only one-time use for payment operations.|
|4|MerchantServer sends mobile token to the HostApp.|
|5|HostApp sends request to MerchantServer to create a payment.|
|6|MerchantServer creates a payment record and unique order id.|
|7|MerchantServer responds to HostApp with generated order id.|
|8|HostApp calls paymentForResult(mobileToken) method of the mobile SDK.|
|9|Customer fills in card data in card data form (SDK manages the screen).|
|10|Mobile SDK sends request with customer data, card data, mobile token (JSON) to UnlimintServer to make a payment. API v3 endpoint https://cardpay.com/api/mobile/*** (here is presented masked endpoint).|
|11|UnlimintServer sends a payment response with transaction id and redirect URL (for 3DS verification) to the mobile SDK.|
|12|Mobile SDK returns transaction id to the HostApp.|
|13|HostApp sends transaction id to the MerchantServer.|
|14|Mobile SDK presents webview with 3dsUrl to the customer for 3-D Secure verification.|
|15|3-D Secure verification procedure passes and customer is redirected to success or decline url (bindingResult).|
|16|UnlimintServer sends callback to the MerchantServer (with transaction id and order id).|
|17|MerchantServer compares received order id's from the HostApp and callback and saves a received card token for a future use (if generateToken was true).|

# SDK Core Description
## SDK Core API Description 

???
Are diagrams differ from SDK UI?

Please find methods description in **[Documents] link: android-sdk-demo/Code Documentation/UnlimintSDK-UI/sdk-ui/com.unlimint.sdk.ui.api/-unlimint-sdk/index.md**

## HostApp - SDK Core - Backend Interaction

If you are implementing only SDK Core then you need to do following inegrations.

# UI Customization