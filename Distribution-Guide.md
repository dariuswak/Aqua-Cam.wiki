This guide describes steps to distribute the app through Apple App Store, using Xcode Cloud build system.

1. Create a branch named `release-<username>` where username is the maintainer name, e.g. `dariuswak`.
1. Set a team ID (e.g. by just deploying the app locally), commit to the above branch.\
   This step will create a unique Bundle ID.
1. Configure Xcode Cloud workflow
    1. Connect GitHub repository <https://github.com/dariuswak/Aqua-Cam.git>
    1. Select branch `release-<username>` (see step #1)
    1. Choose to build an archive for App Store distribution (App Store Connect)
1. Go to [App Store Connect](https://appstoreconnect.apple.com), select Apps, select Aqua Cam
1. Go to General, App Information, Localizable Information
1. Change the app name to `Aqua Cam by <username>`\
   This step will create a unique app name, to be distinguishable in the App Store.