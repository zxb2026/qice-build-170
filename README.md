# qice-build-170

Windows build pipeline for QiCe desktop 1.7.4.

The build pulls the application source from a signed CDN package, runs PyInstaller on windows-latest, builds the Inno Setup installer, and publishes the release assets. The latest pipeline includes hover persistence across the 3-second quote refresh.
