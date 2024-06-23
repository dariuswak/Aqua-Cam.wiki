# Features

## Automatic connection to housing

The app connects to the housing automatically when the phone is brought close to the housing (a few centimetres away, BLE signal stronger than -60dB).


## Photo capturing

The app captures photos in 4K / 12MP resolution 4032x3024 using Wide, Ultra Wide or Telephoto back camera.

Additionally, the app can capture photos during video recording with Mode Button acting the photo shutter, with quality/resolution depending on selected video format.

Use Menu Button to cycle between camera selection and video format selection (video format selection unused in Photo Mode), then Up/Down Button to change camera.

## Video recording

The app records videos using Wide, Ultra Wide or Telephoto back camera.

The available video formats are:
* `4K` - 4032x3024, 30 fps, no image stabilisation, no depth data
* `UHD` - 3840x2160, 60 fps, HDR
* `HD 4/3` - 1920x1440, 60 fps, HDR
* `HD slow motion` - 1920x1080, 120 fps
* `HD` - 1920x1080, 60 fps, HDR

Photos captured during video recording by pressing Mode Button are captured with resolution as above, with quality depending on the video format.

Use Menu Button to cycle between camera selection and video format selection, then Up/Down Button to change camera or video format, accordingly.


## Log

The app continuously logs significant events at runtime. The log file is in TSV format (tab-separated values), and is saved to local phone storage `On My iPhone/Aqua Cam/logs/`.
The file names contain timestamp of when the log file has been created (the app launch time). The log file is flushed every 10 seconds.

The log columns are:
1. `timestamp` (date, time, zone offset)
1. `depth` (in meters)
1. `temp` (temperature, in °C)
1. `housing_battery`
1. `camera_battery` (phone battery)
1. `event`
1. `error`

Logged events:
* Change in depth, temperature, housing or camera battery - in these cases the "event" field is empty, and the changed value is placed in its relevant column.
* `capture-photo`, `record-movie-begin` and `record-movie-end`
* Errors, if any
* and many others

Note: housing sensors (e.g. depth, temperature) aren't recorded when the housing is switched off during the dive (battery saving).
If continuous recording of dive parameters is desired, don't switch off the housing. To save battery, put the app to sleep by triple-pressing the Focus Button. 

Note: If the current log file is deleted (permanently, from Bin/Recently Deleted), the subsequent log events are lost.
Close the app and re-launch it again to start a new log file.


## Sleep timer management

When the app is active, the idle timer is disabled, preventing the phone from going to sleep.
It isn't possible to wake the phone while in the housing.


## Screen long press

Brings back the disconnected controls (right) pane if it was hidden - useful after the phone is removed from the housing when it was switched off.
