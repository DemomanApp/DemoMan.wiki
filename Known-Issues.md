## Linux Specific

- External links don't open in the Flatpak version. This is an [upstream issue](https://github.com/tauri-apps/tauri/issues/10617), I haven't yet found a permanent solution. As a workaround, you can right-click links and copy them.
- The AppImage build shows a blank screen on some setups (see issue [#201](https://github.com/DemomanApp/DemoMan/issues/201)).
  This is also an upstream issue I can't fix. One workaround seems to be building the app from source, as the issue seems to only occur on binaries built on GitHub actions runners.