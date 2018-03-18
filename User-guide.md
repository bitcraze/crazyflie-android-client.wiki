# User guide

## UI

## Connecting to the Crazyflie

### Crazyradio (Crazyflie/Crazyflie 2.0)
1. Connect the Crazyradio dongle to the Android device with the USB OTG cable.
2. A pop-up dialog should ask you which app you would like to use with the USB device.
3. Select the Crazyflie app (“Crazyflie Client”).
4. When you run the app for the first time, you can scan for the Crazyflie (must be switched on).
   * Preferences button → Connection Settings → Radio Scan
   * Or you can set channel and data rate in the preferences manually
5. Connect to the Crazyflie by clicking on the connect button.
6. If the connection is established, the connect button should have a green background and the green LEDs on the Crazyflie and the Crazyradio should blink rapidly.

### Bluetooth Low Energy (BLE) (Crazyflie 2.0)
**Please note:**
* Your Android device must support Bluetooth LE (Low Energy) 4.0 and run Android 4.4+ (eg. Nexus 4, Nexus 5, Samsung Galaxy S4).
* Make sure that you have not paired your phone with the Crazyflie 2.0 via your phone's general Bluetooth settings, otherwise the app will not be able to connect properly (connection will claim to be successful, but controls won't work).
* The (old) Crazyflie does NOT support Bluetooth LE, only Crazyflie 2.0 supports Bluetooth LE.


1. To start a Bluetooth LE connection just make sure that no Crazyradio is connected.
2. If you have not turned on Bluetooth on your phone you will be asked to turn it on.
3. Connect to the Crazyflie by clicking on the connect button.
   * Sometimes it might take a few seconds and it might fail the first time, in that case please try again.
4. If the connection is established, the connect button should have a blue background and the green LEDs on the Crazyflie and the Crazyradio should blink rapidly.

## Basic controls

## [Connecting an external controller](https://github.com/bitcraze/crazyflie-android-client/wiki/Connecting-an-external-controller)

## [Advanced features](https://github.com/bitcraze/crazyflie-android-client/wiki/Advanced-features)

## Preferences



## Feature support
|Feature|Crazyradio|Bluetooth LE|
|-------|----------|---|
|Basic controls|Yes|Yes|
|Connection quality|Yes|Yes|
|Battery|Yes|No|
|Console|Yes|Yes|
|[Bootloader](https://github.com/bitcraze/crazyflie-android-client/wiki/Advanced-features#bootloader)|Yes|No|
|[Altitude hold](https://github.com/bitcraze/crazyflie-android-client/wiki/Advanced-features#altitude-hold)|Yes|No|
|[Height hold](https://github.com/bitcraze/crazyflie-android-client/wiki/Advanced-features#height-hold)|Yes|No|
|Decks ([LED](https://github.com/bitcraze/crazyflie-android-client/wiki/Advanced-features#led-ring-deck), [Buzzer](https://github.com/bitcraze/crazyflie-android-client/wiki/Advanced-features#buzzer-deck))|Yes|No|
|Param/Log|Yes|No|