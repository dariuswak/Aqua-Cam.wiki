
# Aqua Cam by [dariuswak](https://github.com/dariuswak)

This is the main distribution, released from the `main` branch.
- [App Store link](https://apps.apple.com/app/id6504455793)
- IPA binary: [Releases](../releases)

See also
* [Version History ‐ Release Notes](Version-History-%E2%80%90-Release-Notes)
* [Releases](../releases)

# Distribution Guide

This guide describes steps to distribute the app through Apple App Store, using Xcode Cloud build system.

1. Create a branch named `release-<username>` where username is the maintainer name, e.g. `release-dariuswak`.
1. Set the project's `DEVELOPMENT_TEAM` ID (e.g. by just deploying the app locally), commit to the above branch.\
   This step will create a unique Bundle ID. Repeat for tests and UI tests, too.
   [Link to an example commit](https://github.com/dariuswak/Aqua-Cam/commit/e1196ad2e68f335001b2e6ed2a99372f40d4cbd7) and [commit](https://github.com/dariuswak/Aqua-Cam/commit/d2b08208e85e0454708d2a3ef8acc1330a0bb586).
1. Configure Xcode Cloud workflow
    1. Connect GitHub repository <https://github.com/dariuswak/Aqua-Cam.git>
    1. Select branch `release-<username>` (see step #1)
    1. Choose to build an archive for App Store distribution (App Store Connect)
    1. Let it build.
    1. Create a release and tag in the repository.
       [Link to an example release](https://github.com/dariuswak/Aqua-Cam/releases/tag/v1.0-dariuswak).
    1. Download the App Store IPA binary and upload to the release tag.
1. Go to [App Store Connect](https://appstoreconnect.apple.com), select Apps, select Aqua Cam
1. Go to General, App Information, Localizable Information
1. Change the app name to `Aqua Cam by <username>`, e.g. `Aqua Cam by dariuswak`\
   This step will create a unique app name, to be distinguishable in the App Store.
1. Fill in the required forms and submit for review.
1. Update this page adding description of the differences comparing to the `main` branch.

See also: [Developer Reference#Working with branches](Developer-Reference#working-with-branches)