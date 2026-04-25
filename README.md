name: Build APK

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Setup JDK
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Grant permission
        run: chmod +x gradlew

      - name: Build APK
        run: ./gradlew assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: app-debug
          path: app/build/outputs/apk/debug/app-debug.apk


 package com.example.tradingapp

import android.os.Bundle
import android.widget.*
import androidx.appcompat.app.AppCompatActivity
import okhttp3.*
import org.json.JSONObject
import java.io.IOException

class MainActivity : AppCompatActivity() {

    var capital = 10000.0
    var acciones = mutableMapOf<String, Int>()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val tickerInput = findViewById<EditText>(R.id.tickerInput)
        val cantidadInput = findViewById<EditText>(R.id.cantidadInput)
        val precioText = findViewById<TextView>(R.id.precioText)
        val capitalText = findViewById<TextView>(R.id.capitalText)

        findViewById<Button>(R.id.btnPrecio).setOnClickListener {
            val ticker = tickerInput.text.toString()
            obtenerPrecio(ticker, precioText)
        }

        findViewById<Button>(R.id.btnComprar).setOnClickListener {
            val ticker = tickerInput.text.toString()
            val cantidad = cantidadInput.text.toString().toIntOrNull() ?: 0

            obtenerPrecio(ticker) { precio ->
                val costo = precio * cantidad
                if (capital >= costo) {
                    capital -= costo
                    acciones[ticker] = (acciones[ticker] ?: 0) + cantidad
                    runOnUiThread {
                        capitalText.text = "Capital: $capital"
                    }
                }
            }
        }

        findViewById<Button>(R.id.btnVender).setOnClickListener {
            val ticker = tickerInput.text.toString()
            val cantidad = cantidadInput.text.toString().toIntOrNull() ?: 0

            obtenerPrecio(ticker) { precio ->
                val disponibles = acciones[ticker] ?: 0
                if (disponibles >= cantidad) {
                    capital += precio * cantidad
                    acciones[ticker] = disponibles - cantidad
                    runOnUiThread {
                        capitalText.text = "Capital: $capital"
                    }
                }
            }
        }
    }

    fun obtenerPrecio(ticker: String, textView: TextView? = null, callback: ((Double) -> Unit)? = null) {
        val client = OkHttpClient()
        val url = "https://query1.finance.yahoo.com/v7/finance/quote?symbols=$ticker"

        val request = Request.Builder().url(url).build()

        client.newCall(request).enqueue(object : Callback {
            override fun onFailure(call: Call, e: IOException) {}

            override fun onResponse(call: Call, response: Response) {
                val json = JSONObject(response.body!!.string())
                val precio = json.getJSONObject("quoteResponse")
                    .getJSONArray("result")
                    .getJSONObject(0)
                    .getDouble("regularMarketPrice")

                runOnUiThread {
                    textView?.text = "Precio: $precio"
                }

                callback?.invoke(precio)
            }
        })
    }
}

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:padding="16dp"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <EditText
        android:id="@+id/tickerInput"
        android:hint="AAPL"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

    <EditText
        android:id="@+id/cantidadInput"
        android:hint="Cantidad"
        android:inputType="number"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

    <Button android:id="@+id/btnPrecio"
        android:text="Precio"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

    <Button android:id="@+id/btnComprar"
        android:text="Comprar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

    <Button android:id="@+id/btnVender"
        android:text="Vender"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

    <TextView android:id="@+id/precioText"
        android:text="Precio:"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

    <TextView android:id="@+id/capitalText"
        android:text="Capital: 10000"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

</LinearLayout>

plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

android {
    namespace 'com.example.tradingapp'
    compileSdk 34

    defaultConfig {
        applicationId "com.example.tradingapp"
        minSdk 21
        targetSdk 34
    }

    buildTypes {
        release {
            minifyEnabled false
        }
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.squareup.okhttp3:okhttp:4.9.3'
}

<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.tradingapp">

    <uses-permission android:name="android.permission.INTERNET"/>

    <application
        android:allowBackup="true"
        android:label="TradingApp">

        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>

    </application>
</manifest>
