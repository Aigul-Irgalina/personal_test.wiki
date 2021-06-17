# Intro
Unlimint mobile SDK for Android (UnlimintSdk) helps you to embed card data forms in the merchant's mobile app and securely collect and transmit the user's card data for:
- Card tokenization (without a payment) on the Unlimint side
- Making a mobile payment
- Making a payment with card token

Android minSdkVersion 19.

**Wise notice**:
Unlimint mobile SDK just reminds you that the device is rooted. Please take a look at our ***security approach***. You can accept working on Rooted devices or 
reject a payment.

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
2. Call this method "MobileSdk.bindNewCardForResult(...)" for card binding or "MobileSdk.paymentForResult(...)" for making a mobile payment

3. For receiving the result of card binding or mobile payment you have to implement onActivityResult(...) method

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

   For mobile payment
   ```Xml
   <activity
   android:name=".sdk.scenario.payment.view.PaymentActivity"
   android:launchMode="singleInstance"
   android:screenOrientation="portrait"
   android:theme="@style/MobileSdkStyle"
   android:windowSoftInputMode="adjustResize" />   
   ```

   



# API Description
# Client-Backend Interaction
# UI Customization