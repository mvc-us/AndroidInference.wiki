All data submissions are tagged with submission times in the form of `year-month-day-hour:minute:second(timezone)`

# One-time collection
Collected once per app installation.

## Device specifications
Basic information about the host device
* Manufacturer: from [Build.MANUFACTURER](https://developer.android.com/reference/android/os/Build.html#MANUFACTURER)
* Model: from [Build.MODEL](https://developer.android.com/reference/android/os/Build.html#MODEL)
* Android SDK level: from [Build.VERSION.SDK_INT](https://developer.android.com/reference/android/os/Build.VERSION.html#SDK_INT)
* Android version: from [Build.VERSION.RELEASE](https://developer.android.com/reference/android/os/Build.VERSION.html#RELEASE)
* Sensor list and count: from [SensorManager.getSensorList(Sensor.TYPE_ALL)](https://developer.android.com/reference/android/hardware/SensorManager.html#getSensorList(int))
* Git build short hash: the first seven digits of the [version hash](https://github.com/qtmdev/AndroidInference/commits/) from which this app was built

# Event-triggered collection
Collected when certain events occur.

## ACRA crash reports
Reported whenever the app crashes unexpectedly
* Android version: from [ACRA ANDROID_VERSION report field](https://github.com/ACRA/acra/wiki/ReportContent#android_version)
* App version code: from [ACRA APP_VERSION_CODE report field](https://github.com/ACRA/acra/wiki/ReportContent#app_version_code)
* App version name: from [ACRA APP_VERSION_NAME report field](https://github.com/ACRA/acra/wiki/ReportContent#app_version_name)
* Hardware build: from [ACRA BUILD report field](https://github.com/ACRA/acra/wiki/ReportContent#build)
* App package name: from [ACRA PACKAGE_NAME report field](https://github.com/ACRA/acra/wiki/ReportContent#package_name)
* Report ID: from [ACRA REPORT_ID report field](https://github.com/ACRA/acra/wiki/ReportContent#report_id)
* Stack trace: from [ACRA STACK_TRACE report field](https://github.com/ACRA/acra/wiki/ReportContent#stack_trace)
* App start time: from [ACRA USER_APP_START_DATE report field](https://github.com/ACRA/acra/wiki/ReportContent#user_app_start_date)
* App crash time: from [ACRA USER_CRASH_DATE report field](https://github.com/ACRA/acra/wiki/ReportContent#user_crash_date)

# Periodic collection
Polled and collected at regular intervals. For the purposes of this study, the reporting period is approximately 30 minutes, subject to [schedule batching](https://developer.android.com/reference/android/app/AlarmManager.html#setInexactRepeating(int,long,long,android.app.PendingIntent)) and [device sleep states](https://developer.android.com/reference/android/os/PowerManager.html).

## Location
Activates all available location providers (GPS, cell/wifi, passive history by default) for 3 seconds and reports [the best available](https://developer.android.com/guide/topics/location/strategies.html) fix.
* Fix time: from [Location.getTime()](https://developer.android.com/reference/android/location/Location.html#getTime()), in year-month-day-hour:minute:second(timezone)
* Latitude: from [Location.getLatitude()](https://developer.android.com/reference/android/location/Location.html#getLatitude())
* Longitude: from [Location.getLongitude()](https://developer.android.com/reference/android/location/Location.html#getLongitude())
* Reporting provider: from [Location.getProvider()](https://developer.android.com/reference/android/location/Location.html#getProvider())

## Power
Battery and charging state.
* Charging: true if [BatteryManager.EXTRA_STATUS](https://developer.android.com/reference/android/os/BatteryManager.html#EXTRA_STATUS) is either [BATTERY_STATUS_CHARGING](https://developer.android.com/reference/android/os/BatteryManager.html#BATTERY_STATUS_CHARGING) or [BATTERY_STATUS_FULL](https://developer.android.com/reference/android/os/BatteryManager.html#BATTERY_STATUS_FULL)
* On USB: true if [BatteryManager.EXTRA_PLUGGED](https://developer.android.com/reference/android/os/BatteryManager.html#EXTRA_PLUGGED) is [BATTERY_PLUGGED_USB](https://developer.android.com/reference/android/os/BatteryManager.html#BATTERY_PLUGGED_USB)
* On AC: true if [BatteryManager.EXTRA_PLUGGED](https://developer.android.com/reference/android/os/BatteryManager.html#EXTRA_PLUGGED) is [BATTERY_PLUGGED_AC](https://developer.android.com/reference/android/os/BatteryManager.html#BATTERY_PLUGGED_AC)
* Charge level: presented as [BatteryManager.EXTRA_LEVEL](https://developer.android.com/reference/android/os/BatteryManager.html#EXTRA_LEVEL) / [BatteryManager.EXTRA_SCALE](https://developer.android.com/reference/android/os/BatteryManager.html#EXTRA_SCALE) (e.g., "57 / 100")
* Temperature: the integer value of [BatteryManager.EXTRA_TEMPERATURE](https://developer.android.com/reference/android/os/BatteryManager.html#EXTRA_TEMPERATURE)
* Voltage: the integer value of [BatteryManager.EXTRA_VOLTAGE](https://developer.android.com/reference/android/os/BatteryManager.html#EXTRA_VOLTAGE)

## Screen

## Sensors

### Light

### Proximity

### Rotation

# Continuous collection
Updated continuously, but only reported periodically

## Generic events

## Step counter