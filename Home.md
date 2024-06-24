# Aqua Cam 1.0

iPhone camera app for underwater photography and videography. \
To be used with Kraken Universal Smartphone Housing.

* Records videos in UHD Dolby Vision, 4K, slow motion
* Takes 4K HDR photos with live photo
* Allows to shoot with any of the 3 back-facing cameras
* Preview is overlayed with current shutter speed and ISO to control exposure
* Preview is overlayed with current housing pressure to monitor vacuum seal in realtime
* Diving overlay includes current dive time and, if supported by housing, depth & temperature
* Power saving function - switch off the housing and the app will automatically enter battery saving mode (screen switched off)
* Supports [Kraken Universal Smartphone Housing Pro (tested with KRH05)](https://krakensports.ca/product/universal-smartphone-housing-krh05-pro-depth-temp-sensor/)

See [[User Reference]] for full list of features and detailed documentation.

Tested with iPhone 13 Pro and [Kraken Housing KRH05](https://krakensports.ca/product/universal-smartphone-housing-krh05-pro-depth-temp-sensor/).

WARNING: iPhone requires a housing for underwater use.\
WARNING: This app requires Kraken Universal Smartphone Housing for underwater use.

This is free software. Binary distributions are made available by maintainers, refer to [[Binary Distributions]].

Look at what video footage the maintainer took with this app on iPhone 13 Pro and Kraken housing: <https://www.youtube.com/@dariuswak>.\
Videos marked as HDR, which is almost all from May 2022. Remember to watch on HDR-capable display for Dolby Vision experience.

# Before a dive

Follow the below checklist / sequence to prepare the camera for a dive.

1. Prepare the housing as instructed by the housing user manual
1. Ensure plenty of storage space for photos and videos
1. Switch off cellular and WiFi modems to save battery, but keep Bluetooth - required to connect to housing
1. Do not use aeroplane mode if you want photos and videos to save location info
1. Turn on a focus mode, any notifications will obscure preview throughout the dive. See Focus mode, below.
1. Switch off "Find My" notifications which may pop-up despite focus mode.
1. Launch the app
1. Clean the phone screen, oily screen will affect preview visibility
1. Place the phone in the housing
    1. Ensure preview in video mode isn't obscured
    1. Ensure the app automatically connected to the housing
1. Close and seal the housing as instructed by the housing user manual 
1. Double check if the vacuum port is securely closed
1. Take a test photo / video
1. Switch off the housing to save battery, the app will go to sleep too

### Focus mode

The best way is to define a new, dedicated "Diving" focus mode, and configure it to be automatically turned on when using the app.



# Limitations

### Kraken housing only

The app works with Kraken housing only, even though [Weefine WFH05 Smart housing With Depth Sensor](https://www.weefine.com/product/193.html) is identical to the tested Kraken housing.
It should be easy to make it work, it's mostly BLE discovery tuning and testing needed. 

If you own a Weefine housing please get in touch with the maintainers - [create an issue in GitHub](../../issues). With your help we can make it work.

### Tested only with iPhone 13 Pro and iPhone X

Please let the maintainers know whether the app works with other iPhone models, too - [create an issue in GitHub](../../issues).

Note that Xcode iPhone simulators can't be used to test the app, because simulators lack support for cameras and Bluetooth.

### Wide Angle (main) camera and in-water particles

Since the Wide Angle (main) camera in iPhone 13 Pro has "100% focus pixels", it tends to focus on particles floating in the water column instead of actual subject, resulting in out of focus, blurry photos and videos.

Currently there's no solution to this issue, but research will continue.

The workaround is to use Ultra Wide Angle camera for most shots, and use Wide Angle camera only when the subject is close by, well lit, and the water is clear.

### Depth Camera

The depth camera is unsupported and depth data isn't saved with photos.
Experiments showed lidar doesn't work underwater. Depth data without lidar wasn't considered good enough quality.

### Settings

Settings - cameras, video formats, bitrate, photos priority - are currently ignored.
Work in progress.

Values are currently hardcoded:
* Cameras: Wide, Ultra Wide, Tele.\
  Depth camera excluded.
* Video formats: all included
* Video bitrate: x2 - double the nominal - note the app saves large video files.
* Photo quality priority: Off
