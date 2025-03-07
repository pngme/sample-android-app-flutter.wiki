<p align="center">
 <img src="https://admin.pngme.com/logo.png" alt="Pngme" width="100" height="100">
 <h3 align="center">Integrating Pngme SDK v7.0.0 with Flutter</h3>
</p>

## Overview

This guide will help you integrate the Pngme SDK v7.0.0 with your Flutter application to collect and analyze SMS data.

**NOTE:** Pngme currently provides its SDK as a native Android library written in Kotlin, not as a dedicated Flutter package. This integration guide shows you how to create a bridge between your Flutter app and the native Pngme SDK using Flutter's Method Channel mechanism. This approach allows your Flutter app to access the specialized Android functionality needed to read SMS messages and process financial data, while maintaining most of your application logic in Dart. By following these steps, you'll create a seamless connection between Flutter and the Pngme SDK that maintains performance and full access to the SDK's capabilities.

## Prerequisites
* Flutter development environment set up
* Android Studio installed
* Basic understanding of Flutter and Android development

## Step 1: Update Android Build Configuration
Add the JitPack package manager to your project.
1. Open your Flutter project
1. Navigate to `/android/build.gradle`
1. Add the following code inside the `allprojects` block:

```groovy
allprojects {
    repositories {
        // Your existing repositories
        maven { url 'https://jitpack.io' }
    }
}
```

## Step 2: Verify Kotlin Version
Ensure your project uses Kotlin version 1.4.32 or higher.

1. In the same `/android/build.gradle` file
1. Check the `ext.kotlin_version` value
1. Update it if needed:

```groovy
buildscript {
    ext.kotlin_version = '1.4.32'  // Make sure this is 1.4.32 or higher
    // Rest of the file remains unchanged
}
```

## Step 3: Add Dependencies
Add the Pngme SDK and required Android libraries.

1. Open `/android/app/build.gradle`
1. Add these dependencies inside the dependencies block:

```groovy
dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
    // Add Pngme SDK and support libraries
    implementation 'com.github.pngme:android-sdk:v7.0.1'
    implementation 'androidx.appcompat:appcompat:1.2.0'
    implementation 'androidx.multidex:multidex:2.0.1'
}
```
## Step 4: Enable Multidex Support
Enable multidex to handle the additional methods from the SDK.

1. In the same `/android/app/build.gradle` file
1. Add this inside the `android -> defaultConfig` block:

```groovy
android {
    defaultConfig {
        // Other configuration...
        multiDexEnabled = true
    }
}
```
### Step 5: Create the SDK Helper Class

Create a Kotlin class to handle communication with the Pngme SDK.

1. Create this directory structure if it doesn't exist:
`/android/app/src/main/kotlin/com/example/[YOUR_PROJECT_NAME]/`
Replace `[YOUR_PROJECT_NAME]` with your actual Flutter project name

1. Create a new file named `PngmeSDKHelper.kt` in this directory
1. Paste the following code (update the package name with your project name):

```kotlin
package com.example.[YOUR_PROJECT_NAME]  // Replace with your project name

import com.pngme.sdk.library.PngmeSdk
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle

class PngmeSDKHelper : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        goHelper()
    }
    
    private fun goHelper() {
        val sdkToken: String = intent.getStringExtra("sdkToken")!!
        val firstName: String = intent.getStringExtra("firstName")!!
        val lastName: String = intent.getStringExtra("lastName")!!
        val email: String = intent.getStringExtra("email")!!
        val phoneNumber: String = intent.getStringExtra("phoneNumber")!!
        val externalId: String = intent.getStringExtra("externalId")!!
        val companyName: String = intent.getStringExtra("companyName")!!
        val hasAcceptedTerms: Boolean = intent.getBooleanExtra("hasAcceptedTerms", false)
        
        PngmeSdk.goWithCustomDialog(
            this,
            sdkToken,
            firstName,
            lastName,
            email,
            phoneNumber,
            externalId,
            companyName,
            hasAcceptedTerms,
            ::onComplete
        )
    }
    
    private fun onComplete() {
        this.finish()
    }
}
```
### Step 6: Update the Android Manifest
Register the Helper class as an activity in your Android manifest.

1. Open `/android/app/src/main/AndroidManifest.xml`
1. Add the following activity inside the <application> tags:
```xml
<activity 
    android:name="com.example.[YOUR_PROJECT_NAME].PngmeSDKHelper" 
    android:theme="@style/Theme.AppCompat.NoActionBar" />
```
Replace `[YOUR_PROJECT_NAME]` with your actual project name

### Step 7: Update MainActivity.kt

Modify your `MainActivity` to create a Method Channel for Flutter-to-Kotlin communication.

1. Open `/android/app/src/main/kotlin/com/example/[YOUR_PROJECT_NAME]/MainActivity.kt`

1. Replace its contents with the following code (update the package name):

```kotlin
package com.example.[YOUR_PROJECT_NAME]  // Replace with your project name

import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import androidx.annotation.NonNull
import io.flutter.plugin.common.MethodChannel
import android.content.Intent
import com.pngme.sdk.library.PngmeSdk

class MainActivity: FlutterActivity() {
    private val CHANNEL = "com.flutter.pngme/sdk"
    
    override fun configureFlutterEngine(@NonNull flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL).setMethodCallHandler {
                call, result ->
            if (call.method == "goWithCustomDialog") {
                // Get parameters from Flutter
                val sdkToken: String = call.argument("sdkToken")!!
                val firstName: String = call.argument("firstName")!!
                val lastName: String = call.argument("lastName")!!
                val email: String = call.argument("email")!!
                val phoneNumber: String = call.argument("phoneNumber")!!
                val externalId: String = call.argument("externalId")!!
                val companyName: String = call.argument("companyName")!!
                val hasAcceptedTerms: Boolean = call.argument("hasAcceptedTerms")!!
                
                // Create intent for PngmeSDKHelper
                val intent = Intent(context, PngmeSDKHelper::class.java)
                intent.putExtra("sdkToken", sdkToken)
                intent.putExtra("firstName", firstName)
                intent.putExtra("lastName", lastName)
                intent.putExtra("email", email)
                intent.putExtra("phoneNumber", phoneNumber)
                intent.putExtra("externalId", externalId)
                intent.putExtra("companyName", companyName)
                intent.putExtra("hasAcceptedTerms", hasAcceptedTerms)
                
                // Launch the helper activity
                activity.startActivity(intent)
                result.success("sdk invoked")
            } else {
                result.notImplemented()
            }
        }
    }
}
```

### Step 8: Add Flutter Code to Call the SDK

Create a service class in your Flutter code to communicate with the Pngme SDK.

1. Create a new Dart file (e.g., `lib/services/pngme_service.dart`)

1. Add this code:

```dart
import 'package:flutter/services.dart';

class PngmeService {
  static const platform = MethodChannel('com.flutter.pngme/sdk');
  
  static Future<void> startSmsCollection({
    required String sdkToken,
    required String firstName,
    required String lastName,
    required String email,
    required String phoneNumber,
    String externalId = '',
    required String companyName,
    required bool hasAcceptedTerms,
  }) async {
    try {
      await platform.invokeMethod('goWithCustomDialog', {
        'sdkToken': sdkToken,
        'firstName': firstName,
        'lastName': lastName,
        'email': email,
        'phoneNumber': phoneNumber,
        'externalId': externalId,
        'companyName': companyName,
        'hasAcceptedTerms': hasAcceptedTerms,
      });
    } on PlatformException catch (e) {
      print("Failed to invoke Pngme SDK: '${e.message}'.");
    }
  }
}
```

### Step 9: Use the Service in Your Flutter App

Now you can call the Pngme SDK from your Flutter UI.

Example use in a widget:

```dart
import 'package:flutter/material.dart';
import 'package:your_app/services/pngme_service.dart';

class SmsPermissionScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('SMS Access')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            // Show your custom consent dialog here first
            // After user accepts, call:
            PngmeService.startSmsCollection(
              sdkToken: 'YOUR_SDK_TOKEN', // Store securely!
              firstName: 'John',
              lastName: 'Doe',
              email: 'john.doe@example.com',
              phoneNumber: '23411234567',
              externalId: 'user123',
              companyName: 'Your Company',
              hasAcceptedTerms: true, // Only true if user consented
            );
          },
          child: Text('Allow SMS Access'),
        ),
      ),
    );
  }
}
```
## Important Notes
### Security

* Never hardcode the SDK token in your app. Use secure storage or fetch it from your server.
* Protect user data according to privacy regulations and best practices.

### Permissions

* You must show your own custom consent dialog before calling the SDK.
* Set `hasAcceptedTerms` to `true` only if the user has explicitly consented.

### Phone Number Format

* The phone number should be in international format without spaces or symbols (e.g., "23411234567").

## Testing
You can test the integration in an Android emulator:

1. Start your app in the emulator
1. Open the emulator's extended controls
1. Go to the "Phone" section
1. Set the sender to "Stanbic"
1. Enter a test message:

```text
Acc:XXXXXX1111
CR:NGN4,000.00
Desc:HELLO WORLD! SAMPLE MESSAGE
Bal:NGN50,000.00
```
1. Send the message
1. Run your app and grant the permissions

## Troubleshooting
### Common Issues:

1. Package name mismatch: Ensure the package name is consistent across all files
1. Missing dependencies: Check that all dependencies are added correctly
1. Method channel errors: Verify the channel name matches in both Flutter and Kotlin code
1. Permission errors: Make sure the user has granted the necessary permissions

If you encounter any issues, check the Android logs for detailed error messages.

## Next steps

See [Going Live with the SDK](https://developers.api.pngme.com/docs/going-live-with-the-sdk) to learn more about the whitelisting process with the Google Play store.