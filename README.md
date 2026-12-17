# Dockyard releases

Dockyard is a native macOS app for managing Docker containers, images, volumes, networks and compose stacks. It can also set up [Colima](https://github.com/abiosoft/colima), a free Docker engine, for you.

This repository holds Dockyard's releases. Download the latest `Dockyard-<version>.dmg` from [Releases](https://github.com/rajaaltus/dockyard-releases/releases/latest), open it, and drag Dockyard to Applications.

The first time, right-click Dockyard in Applications and choose **Open**. The app isn't signed with an Apple Developer ID yet, so macOS asks once. If macOS says the app is damaged, run:

```
xattr -dr com.apple.quarantine /Applications/Dockyard.app
```

Dockyard runs on Apple silicon Macs. From version 1.3, it checks this repository for new releases and can update itself.
