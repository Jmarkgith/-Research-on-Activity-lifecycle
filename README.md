# -Research-on-Activity-lifecycle
 package com.example.lifecycleapp

import android.os.Bundle
import android.util.Log
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    private val TAG = "ActivityLifecycle"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        Log.d(TAG, "onCreate: Activity created")
    }

    override fun onStart() {
        super.onStart()
        Log.d(TAG, "onStart: Activity is visible")
    }

    override fun onResume() {
        super.onResume()
        Log.d(TAG, "onResume: Activity is now in foreground and interactive")
    }

    override fun onPause() {
        super.onPause()
        Log.d(TAG, "onPause: Activity partially hidden (pause animations, save data)")
    }

    override fun onStop() {
        super.onStop()
        Log.d(TAG, "onStop: Activity is no longer visible")
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d(TAG, "onDestroy: Activity destroyed, cleanup resources")
    }
}
 on Activity lifecycle
