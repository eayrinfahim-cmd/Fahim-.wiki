===== PROJECT: ImoFree-Fixed =====

===== FILE: settings.gradle.kts =====

pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "ImoFree"
include(":app")


===== FILE: build.gradle.kts =====

plugins {
    id("com.android.application") version "8.13.0" apply false
    id("org.jetbrains.kotlin.android") version "2.2.20" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.2.20" apply false
}


===== FILE: gradle.properties =====

org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official


===== FILE: app/build.gradle.kts =====

plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}

android {
    namespace = "com.imofree.app"

    compileSdk = 36

    defaultConfig {
        applicationId = "com.imofree.app"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"
    }
}

dependencies {

    implementation(
        platform(
            "androidx.compose:compose-bom:2025.09.00"
        )
    )

    implementation(
        "androidx.core:core-ktx:1.17.0"
    )

    implementation(
        "androidx.activity:activity-compose:1.11.0"
    )

    implementation(
        "androidx.compose.ui:ui"
    )

    implementation(
        "androidx.compose.ui:ui-tooling-preview"
    )

    implementation(
        "androidx.compose.material3:material3"
    )

    implementation(
        "androidx.compose.material:material-icons-extended"
    )

    implementation(
        "androidx.navigation:navigation-compose:2.9.4"
    )

    debugImplementation(
        "androidx.compose.ui:ui-tooling"
    )
}


===== FILE: app/src/main/AndroidManifest.xml =====

<?xml version="1.0" encoding="utf-8"?>

<manifest
    xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:theme="@style/Theme.ImoFree"
        android:label="Imo Free"
        android:allowBackup="true"
        android:supportsRtl="true">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>

                <action
                    android:name="android.intent.action.MAIN" />

                <category
                    android:name="android.intent.category.LAUNCHER" />

            </intent-filter>

        </activity>

    </application>

</manifest>


===== FILE: app/src/main/res/values/styles.xml =====

<?xml version="1.0" encoding="utf-8"?>

<resources>

    <style
        name="Theme.ImoFree"
        parent="android:style/Theme.Material.Light.NoActionBar">

    </style>

</resources>


===== FILE: app/src/main/java/com/imofree/app/MainActivity.kt =====

package com.imofree.app

import android.os.Bundle

import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent

import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*

import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController


class MainActivity :
    ComponentActivity() {

    override fun onCreate(
        savedInstanceState: Bundle?
    ) {

        super.onCreate(
            savedInstanceState
        )

        setContent {

            ImoFreeApp()

        }
    }
}


@Composable
private fun ImoFreeApp() {

    val nav =
        rememberNavController()

    MaterialTheme {

        NavHost(
            navController = nav,
            startDestination = "home"
        ) {

            composable("home") {

                Home(
                    onContacts = {
                        nav.navigate("contacts")
                    },

                    onMessages = {
                        nav.navigate("messages")
                    },

                    onCalls = {
                        nav.navigate("calls")
                    }
                )
            }


            composable("contacts") {

                Contacts(
                    onBack = {
                        nav.popBackStack()
                    }
                )
            }


            composable("messages") {

                Messages(
                    onBack = {
                        nav.popBackStack()
                    }
                )
            }


            composable("calls") {

                Calls(
                    onBack = {
                        nav.popBackStack()
                    }
                )
            }
        }
    }
}


@Composable
private fun Home(
    onContacts: () -> Unit,
    onMessages: () -> Unit,
    onCalls: () -> Unit
) {

    Column(

        modifier =
            Modifier
                .fillMaxSize()
                .padding(24.dp),

        verticalArrangement =
            Arrangement.spacedBy(14.dp)

    ) {

        Text(
            text = "Imo Free",
            style =
                MaterialTheme
                    .typography
                    .headlineLarge
        )

        Text(
            "Messaging • Voice • Video • Files"
        )


        Button(
            onClick = onContacts,
            modifier =
                Modifier.fillMaxWidth()
        ) {

            Text("Contacts")
        }


        Button(
            onClick = onMessages,
            modifier =
                Modifier.fillMaxWidth()
        ) {

            Text("Messages")
        }


        Button(
            onClick = onCalls,
            modifier =
                Modifier.fillMaxWidth()
        ) {

            Text("Calls")
        }
    }
}


@Composable
private fun Contacts(
    onBack: () -> Unit
) {

    Column(

        modifier =
            Modifier
                .fillMaxSize()
                .padding(24.dp),

        verticalArrangement =
            Arrangement.spacedBy(12.dp)

    ) {

        Text(
            "Contacts",
            style =
                MaterialTheme
                    .typography
                    .headlineMedium
        )


        Text(
            "Contacts will be connected to Firebase in the backend version."
        )


        Button(
            onClick = onBack
        ) {

            Text("Back")
        }
    }
}


@Composable
private fun Messages(
    onBack: () -> Unit
) {

    var text by
        remember {
            mutableStateOf("")
        }


    Column(

        modifier =
            Modifier
                .fillMaxSize()
                .padding(24.dp),

        verticalArrangement =
            Arrangement.spacedBy(12.dp)

    ) {

        Text(
            "Messages",
            style =
                MaterialTheme
                    .typography
                    .headlineMedium
        )


        OutlinedTextField(

            value = text,

            onValueChange = {
                text = it
            },

            label = {
                Text("Message")
            },

            modifier =
                Modifier.fillMaxWidth()
        )


        Button(
            onClick = {
                text = ""
            }
        ) {

            Text("Send")
        }


        Button(
            onClick = onBack
        ) {

            Text("Back")
        }
    }
}


@Composable
private fun Calls(
    onBack: () -> Unit
) {

    Column(

        modifier =
            Modifier
                .fillMaxSize()
                .padding(24.dp),

        verticalArrangement =
            Arrangement.spacedBy(12.dp)

    ) {

        Text(
            "Calls",
            style =
                MaterialTheme
                    .typography
                    .headlineMedium
        )


        Text(
            "Audio and video call UI foundation."
        )


        Button(
            onClick = onBack
        ) {

            Text("Back")
        }
    }
}


===== FILE: README.md =====

# Imo Free

Android Studio starter project.

## Build

1. Open this project in Android Studio.
2. Wait for Gradle Sync.
3. Select an Android device.
4. Press Run.

Or:

Build
→ Build APK(s)

The generated APK will normally be inside:

app/build/outputs/apk/

## Important

This version is a buildable starter UI.

Firebase OTP,
realtime messaging,
file sharing,
FCM notifications,
and production WebRTC
need to be connected separately.

===== END OF PROJECT =====## 