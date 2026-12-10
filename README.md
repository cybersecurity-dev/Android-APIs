<div align="center">
    <p align="center">
        <a href="https://github.com/cybersecurity-dev/awesome-android-system-programming">
          <img width="25%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/Android.svg" />
        </a>
    </p>

```mermaid
timeline
    title Evolution of Android API Levels

    2008 : Android 1.0
         : API 1
         : First release

    2009 : Cupcake and Donut
         : APIs 3-4
         : Widgets and screen-density support

    2009-2010 : Eclair, Froyo and Gingerbread
              : APIs 5-10
              : Performance, NFC and mobile-platform growth

    2011 : Honeycomb
         : APIs 11-13
         : Tablet support

    2011 : Ice Cream Sandwich
         : APIs 14-15
         : Unified phone and tablet platform

    2012-2013 : Jelly Bean
              : APIs 16-18
              : Performance and notification improvements

    2013-2014 : KitKat
              : APIs 19-20
              : Low-memory devices and wearables

    2014-2015 : Lollipop
              : APIs 21-22
              : Material Design and ART

    2015 : Marshmallow
         : API 23
         : Runtime permissions

    2016 : Nougat
         : APIs 24-25
         : Multi-window and Vulkan

    2017 : Oreo
         : APIs 26-27
         : Notification channels and background limits

    2018 : Pie
         : API 28
         : Adaptive Battery

    2019 : Android 10
         : API 29
         : Dark theme and gesture navigation

    2020 : Android 11
         : API 30
         : One-time permissions

    2021-2022 : Android 12 and 12L
              : APIs 31-32
              : Material You and large-screen support

    2022 : Android 13
         : API 33
         : Photo Picker and notification permission

    2023 : Android 14
         : API 34
         : Ultra HDR and Credential Manager

    2024 : Android 15
         : API 35
         : Private Space and edge-to-edge changes

    2025 : Android 16
         : API 36
         : Adaptive layouts and improved large-screen support
```

# **`Android API`** Documentation
</div>

[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)]()
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]()
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)]()

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
flowchart LR
    EARLY["Early Android<br/>2008-2010<br/><br/>APIs 1-10<br/>Android 1.0-2.3"]

    TABLET["Tablet and Unified UI<br/>2011<br/><br/>APIs 11-15<br/>Honeycomb and ICS"]

    JELLY["Platform Refinement<br/>2012-2014<br/><br/>APIs 16-20<br/>Jelly Bean and KitKat"]

    MATERIAL["Material and Runtime Model<br/>2014-2015<br/><br/>APIs 21-23<br/>Lollipop and Marshmallow"]

    MODERN["Modern App Platform<br/>2016-2018<br/><br/>APIs 24-28<br/>Nougat, Oreo and Pie"]

    PRIVACY["Privacy and New Form Factors<br/>2019-2020<br/><br/>APIs 29-30<br/>Android 10 and 11"]

    LARGE["Material You and Large Screens<br/>2021-2022<br/><br/>APIs 31-33<br/>Android 12, 12L and 13"]

    CURRENT["Current Android<br/>2023-2025<br/><br/>APIs 34-36<br/>Android 14, 15 and 16"]

    EARLY --> TABLET --> JELLY --> MATERIAL
    MATERIAL --> MODERN --> PRIVACY --> LARGE --> CURRENT

    classDef early fill:#ECEFF1,color:#263238,stroke:#607D8B,stroke-width:2px
    classDef tablet fill:#E3F2FD,color:#0D47A1,stroke:#1976D2,stroke-width:2px
    classDef refinement fill:#E8F5E9,color:#1B5E20,stroke:#43A047,stroke-width:2px
    classDef material fill:#FFF3E0,color:#E65100,stroke:#FB8C00,stroke-width:2px
    classDef modern fill:#F3E5F5,color:#4A148C,stroke:#8E24AA,stroke-width:2px
    classDef privacy fill:#FCE4EC,color:#880E4F,stroke:#D81B60,stroke-width:2px
    classDef large fill:#FFFDE7,color:#5D4037,stroke:#FBC02D,stroke-width:2px
    classDef current fill:#E0F2F1,color:#004D40,stroke:#00897B,stroke-width:3px

    class EARLY early
    class TABLET tablet
    class JELLY refinement
    class MATERIAL material
    class MODERN modern
    class PRIVACY privacy
    class LARGE large
    class CURRENT current
```

## 📖 Contents
- [My Awesome Lists](#my-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)


| Framework Category         | Description                                                                                                                                                                                                                            | Key Classes/Packages                                                                                                                                                                                                                                                                                                                         |
| :------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Activity & Fragment** | Fundamental building blocks for user interfaces. Activities represent a single screen with a user interface, while Fragments represent reusable portions of an Activity's UI.                                                        | `android.app.Activity`, `androidx.fragment.app.Fragment`, `android.content.Intent`, `android.os.Bundle`, `androidx.appcompat.app.AppCompatActivity`                                                                                                                                                                                           |
| **UI (Views & Layouts)** | APIs for creating and managing the visual elements of an application's user interface, including layouts (how elements are arranged) and individual UI components (like buttons, text fields, lists).                                  | `android.view.View`, `android.view.ViewGroup`, `android.widget.*` (TextView, EditText, Button, RecyclerView, ListView, etc.), `android.view.LayoutInflater`, `androidx.constraintlayout.widget.ConstraintLayout`, `androidx.recyclerview.widget.RecyclerView`                                                                     |
| **Application Components** | Components that don't have a direct UI but perform background tasks or interact with other applications: Services (for long-running tasks), Broadcast Receivers (for reacting to system-wide events), Content Providers (for managing shared application data). | `android.app.Service`, `android.content.BroadcastReceiver`, `android.content.Intent`, `android.content.ContentProvider`, `android.net.Uri`, `android.content.Context`                                                                                                                                                           |
| **Data Storage** | APIs for storing and retrieving application data, including shared preferences (for simple key-value pairs), internal/external storage (for files), and SQLite databases (for structured data).                                      | `android.content.SharedPreferences`, `android.content.Context.getSharedPreferences`, `java.io.File`, `android.database.sqlite.SQLiteDatabase`, `android.database.Cursor`, `androidx.room.*` (Room Persistence Library)                                                                                                                                 |
| **Networking** | APIs for performing network operations, such as making HTTP requests and working with sockets.                                                                                                                                          | `java.net.*` (standard Java networking), `android.net.ConnectivityManager`, `android.net.NetworkInfo`, `android.net.wifi.WifiManager`, `okhttp3.*` (popular third-party library often used), `java.net.HttpURLConnection`                                                                                                                                  |
| **Location & Sensors** | APIs for accessing device location information (GPS, Wi-Fi, cell) and various hardware sensors (accelerometer, gyroscope, etc.).                                                                                                      | `android.location.LocationManager`, `android.location.LocationListener`, `android.hardware.SensorManager`, `android.hardware.SensorEventListener`, `android.hardware.Sensor`                                                                                                                                                                     |
| **Permissions** | System for declaring and requesting permissions to access sensitive user data or system features.                                                                                                                                    | `android.Manifest.permission.*`, `androidx.core.app.ActivityCompat.requestPermissions`, `androidx.activity.result.contract.ActivityResultContracts.RequestPermission`, `androidx.activity.result.contract.ActivityResultContracts.RequestMultiplePermissions`                                                                               |
| **Background Tasks** | APIs for managing tasks that run in the background, even when the application is not in the foreground (e.g., using WorkManager for reliable background execution).                                                                 | `androidx.work.*` (WorkManager), `android.app.AlarmManager`, `android.content.IntentService` (deprecated but still relevant in some older code)                                                                                                                                                                                                 |
| **Notifications** | APIs for displaying alerts and information to the user outside of the application's UI.                                                                                                                                              | `android.app.NotificationManager`, `android.app.NotificationCompat.Builder`, `android.app.PendingIntent`                                                                                                                                                                                                                                        |
| **Graphics & Multimedia** | APIs for drawing graphics (2D and 3D), handling images, audio, and video.                                                                                                                                                            | `android.graphics.*` (Canvas, Paint, Bitmap, Drawable), `android.media.*` (MediaPlayer, MediaRecorder), `android.opengl.*` (for OpenGL ES), `android.graphics.drawable.*`                                                                                                                                                                             |
| **Telephony & Connectivity** | APIs for accessing phone-related information and managing various connectivity options (Wi-Fi, Bluetooth, cellular).                                                                                                                | `android.telephony.*` (TelephonyManager, SmsManager), `android.net.wifi.WifiManager`, `android.bluetooth.*` (BluetoothAdapter, BluetoothDevice), `android.net.ConnectivityManager`                                                                                                                                                                   |
| **Content Providers** | APIs that allow applications to share data with each other in a structured and secure way.                                                                                                                                         | `android.content.ContentProvider`, `android.content.ContentResolver`, `android.net.Uri`, `android.provider.*` (MediaStore, ContactsContract)                                                                                                                                                                                                   |
| **Security & Identity** | APIs for handling security-related tasks like cryptography, secure storage, and user authentication.                                                                                                                                | `java.security.*` (standard Java security), `javax.crypto.*` (standard Java cryptography), `android.security.*` (KeyStore, KeyChain), `androidx.biometric.*` (BiometricPrompt)                                                                                                                                                                     |
| **Testing** | Framework and APIs to facilitate various types of application testing (unit, integration, UI).                                                                                                                                      | `junit.*`, `androidx.test.*` (AndroidJUnit4, ActivityScenario, Espresso, UI Automator), `org.mockito.*`                                                                                                                                                                                                                                       |


### My Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/android-apis/graphs/contributors)!

[🔼 Back to top](#android-api-documentation)
