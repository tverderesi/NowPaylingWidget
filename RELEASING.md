# Release checklist

## Build from source on your Mac

Requires macOS 15.4 or newer and Xcode. Open the checked-in `NowPlayingWidget.xcodeproj` and follow the [local signing and installation steps](README.md#install-from-source--no-paid-apple-developer-membership-required). The project already includes a Swift package lockfile. XcodeGen is needed only to regenerate the project from `project.yml`, not to open a fresh checkout.

This is a WidgetKit widget plus a helper, not a standalone menu bar app. Start the helper using Xcode, add **Now Playing** from the widget gallery, then start playback. Local signing is not a substitute for signing a download for other users. No gatekeeper or system security settings need changing for the documented source build.

## What CI covers

CI runs the macOS tests, builds the Release configuration against the checked-in package revision, and checks that the app contains the WidgetKit extension with matching version metadata. CI's release build is deliberately unsigned; it is not an installable release and should not be attached to a public release. These checks do not exercise the desktop widget gallery or real playback on a clean Mac.

## Before distributing a downloadable app

- Confirm the release version and supported architectures. Make the checked-in project and its XcodeGen source agree.
- Sign the app and embedded extension for distribution, notarize the final download, and verify both the signature and notarization against that exact artifact. Do not publish an unsigned build as a normal install.
- On a separate supported Mac, install from the exact downloadable artifact, launch the helper, add both widget sizes, and check title/artwork, updates on track changes, and reset when the helper is unavailable. Check any intended Intel build on an Intel Mac before claiming Intel support.
- Include [the third-party notice](THIRD-PARTY-NOTICES.txt) alongside the download and include a SHA-256 checksum.
- Document the supported macOS versions and the private MediaRemote compatibility risk. Describe it as a GitHub distribution, not a Mac App Store build.
