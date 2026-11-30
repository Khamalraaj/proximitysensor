# Ex.No: 5 – Develop a Simple Application for Proximity Sensor Using Sensor Manager in Android Studio

#### Name: Khamalraaj S
#### Roll.No: 212224230122


## AIM

To develop a simple Android application to detect nearby objects using the Proximity Sensor with Sensor Manager in Android Studio.

## EQUIPMENTS REQUIRED

- Android Studio (Minimum Giraffe)
- Android mobile device with a proximity sensor
- USB cable

## ALGORITHM

**Step 1:** Open Android Studio and select File → New → New Project.

**Step 2:** Enter the application name as `ProximitySensorApp`.

**Step 3:** Select the Minimum SDK as API 21 or above.

**Step 4:** Select Empty Views Activity and click Finish.

**Step 5:** Design the user interface in `activity_main.xml` using TextViews and LinearLayout.

**Step 6:** Create a SensorManager object to access the device sensors.

**Step 7:** Get the default proximity sensor using `Sensor.TYPE_PROXIMITY`.

**Step 8:** Implement the `SensorEventListener` interface to receive sensor updates.

**Step 9:** Register the sensor listener in `onResume()` and unregister it in `onPause()`.

**Step 10:** Check the distance value received from the proximity sensor:
- If the distance is less than the maximum range, display **OBJECT IS NEAR** and change the background to red.
- Otherwise, display **OBJECT IS FAR** and change the background to green.

**Step 11:** Run the application on an Android mobile device and test the proximity sensor.

## PROGRAM

### 1. activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:background="#00FF00"
    android:padding="20dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="PROXIMITY SENSOR"
        android:textSize="28sp"
        android:textColor="#FFFFFF"
        android:layout_marginBottom="90dp" />

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Waiting for sensor data..."
        android:textSize="22sp"
        android:textColor="#FFFFFF"
        android:gravity="center" />

</LinearLayout>
```

### 2. MainActivity.java

```java
package com.example.proximitysensor;

import android.app.Activity;
import android.os.Bundle;
import android.graphics.Color;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.widget.LinearLayout;
import android.widget.TextView;

public class MainActivity extends Activity
        implements SensorEventListener {

    SensorManager sensorManager;
    Sensor proximitySensor;

    TextView tvStatus;
    LinearLayout layout;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        layout = findViewById(R.id.layout);
        tvStatus = findViewById(R.id.tvStatus);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        proximitySensor = sensorManager.getDefaultSensor(
                Sensor.TYPE_PROXIMITY);

        if (proximitySensor == null) {
            tvStatus.setText("Proximity Sensor Not Available");
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (proximitySensor != null) {
            sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_NORMAL);
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }

    @Override
    public void onSensorChanged(SensorEvent event) {

        float distance = event.values[0];
        float maxRange = proximitySensor.getMaximumRange();

        if (distance < maxRange) {
            tvStatus.setText(
                    "OBJECT IS NEAR\nDistance: "
                    + distance + " cm");

            layout.setBackgroundColor(Color.RED);
        } else {
            tvStatus.setText(
                    "OBJECT IS FAR\nDistance: "
                    + distance + " cm");

            layout.setBackgroundColor(Color.GREEN);
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
    }
}
```

## OUTPUT

### 1. Object is NEAR

**Expected Output:**
- Message: OBJECT IS NEAR
- Distance: 0.0 cm
- Background: Red

<img width="705" height="1536" alt="image" src="https://github.com/user-attachments/assets/e6ed5fb8-7da1-4692-ae92-95d248e8e38f" />

### 2. Object is FAR

**Expected Output:**
- Message: OBJECT IS FAR
- Distance: 5.0 cm
- Background: Green
  
<img width="705" height="1536" alt="image" src="https://github.com/user-attachments/assets/7cbbb09e-3562-4d42-9962-b72a12d47a1c" />


## RESULT

Thus, a simple Android application to detect nearby objects using the Proximity Sensor and Sensor Manager in Android Studio was developed and executed successfully.
