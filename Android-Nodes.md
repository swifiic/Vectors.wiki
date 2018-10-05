Vectors consists of an Android app used for making the DTN of Android devices. It uses the Android Nearby API for autonomously connecting Android devices using a combination of Bluetooth and Wi-Fi direct.

## Requirements

* Android Version: 7.0+ (API 24+). Nearby support starts from Android 6.0, yet devices on 6.x have had issues with running Vectors

### Tested and Recommended Android Devices

* Xiaomi Redmi Note 4
* Moto G5(S/+)
* Moto G4(+)
* Samsung Galaxy Tab A 8.0
* Samsung Galaxy S8
* Nexus 9
* One Plus 5(T)

The major limiting factor is the device's ability to keep the Bluetooth connection active once connected to another device. Due to the device firmware's energy management features, the Bluetooth radio may not be active long enough for stable connections. This is largely vendor specific. Oppo phones have had several issues when it comes to this.

## Installation

The Android app is available from the Google Play Store  - [https://play.google.com/store/apps/details?id=in.swifiic.vectors](https://play.google.com/store/apps/details?id=in.swifiic.vectors)

It can also be built from source by importing the project in Android Studio after cloning the repository.

## Setting up the Network

After installing, launch the app on all the participating devices. The following permissions are required:

* Location - for Nearby Connections
* File Access - for writing files to the internal storage directory
* Contacts (optional) - for extracting the device user's E-mail ID

Press the 'Start Broadcasting' button to start searching for other devices running Vectors. On finding another device with Vectors running, the two devices will automatically try to negotiate a connection. Once the two devices are successfully connected, they will exchange the lists of video chunks available on each. These video chunks are transferred till both the devices have the same files (copy counts of video chunks permitting) or till the Bluetooth connection disconnects due to poor signal.

An Android device must be connected to both the source computer and the destination computer for transferring the files to other nodes in the network. For more information on how to set up the network, please see the [Deployment](https://github.com/swifiic/Vectors/wiki/Deployment) section.