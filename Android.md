The android app used as a hub to manage the functionalities of the smart home was developed with Android Studio, using API 19: Android 4.4(KitKat) and the minimum SDK, the Back end portion of the app was made using Kotlin as the programming language. 

This Page serves to explain some of the Libraries used as well as the functions present in the code. All the code for the Android App is in the client folder  in the root of this repository.

## Installation

Installation of the app should be done using the app-debug.apk present in the [APK](https://github.com/fssecur3/smart-home/tree/main/APK) folder.


## Functions

changeIP: Changes Base URL to connect to the server

getMusicStatus: Checks if there is music playing

getMusicStatus: Starts the music

stopMusic: Stops the music

nextMusic: Advances to the next song

beforeMusic: Goes to the previous song

checkLights: Takes the room id as a parameter to check the lights state in that room

changeLights: Takes the room id and the state of the switch as parameters to turn the light on/off

setAuto: Takes the state of the switch as a parameter to turn the auto system on/off

getAutoRequest: Gets the current status of the Auto System

changeMiniLumi: Changes Minimum Luminosity

updateMiniLumi: Updates Minimum Luminosity in the UI and in the Arduino

printAutomatic: Takes the state of the switch as a parameter to give some feedback when user switches the Automatic lights

printLights: Takes the state of the switch as a parameter to give some feedback when user switches the lights

getMiniLumi: Updates the Minimum Luminosity value display on the App

updateLumi: Updates the Luminosity value display on the App

updateTemp: Updates the Temperature value display on the App

getRequest: Takes a URL as a parameter and sends a GET request to it

postRequest:Takes a URL and a body as parameters and sends a Post request to the url