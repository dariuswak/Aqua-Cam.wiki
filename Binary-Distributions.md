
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

# Working with branches

The recommended git workflow.

## `release-<username>`

This branch purpose is to perform releases only.

1. This branch should have set `DEVELOPMENT_TEAM` ID just after it has been created (one-off change).
1. To release, `main` branch should be merged into this branch, which will automatically trigger release process in Xcode Cloud.
1. Beside that, this branch should never get any changes.

## `dev-<username>`

This branch purpose is to perform all development.

1. This branch should have merged `release-<username>` into it, with `DEVELOPMENT_TEAM` ID set, just after it has been created (one-off change).
That way all development and testing can be conveniently done from this branch (i.e. short-lived PR branches created from and merged into it).
    1. After that, this branch should be merged into `main` ignoring `DEVELOPMENT_TEAM` ID changes (i.e. `git checkout main; git merge --strategy ours dev-<username>` (one-off change).
This way `dev-<username>` can be frequently merged into `main` without risk of accidentally setting `DEVELOPMENT_TEAM` ID in `main`.
1. This branch should be frequently merged into `main` to share changes with others, and to support releases.

## `main`

This branch purpose is to accumulate changes from all development teams, and to support releases.

1. All changes from all `dev-<username>` branches should be frequently merged into `main`.
    1. Except `DEVELOPMENT_TEAM` ID in the project file - which MUST NEVER BE MERGED INTO `main`!
1. This branch is to be merged into `release-<username>` to perform release.
    1. Just before that, it should have incremented release version. [Example PR](../pull/8).