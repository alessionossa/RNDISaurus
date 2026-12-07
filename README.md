![RNDISaurus: the app icon and name, with a laptop connected to a phone](.github/assets/banner.png)

# RNDISaurus — Android USB tethering for Mac

*RNDISaurus* 🦖 is a native RNDIS driver that makes Android USB tethering work on macOS,
on Apple silicon and Intel Macs. Plug in your Android phone, turn on USB tethering, and
you're online: no kernel extension, no Reduced Security, no Terminal. A modern HoRNDIS
alternative, built with DriverKit and sold on the Mac App Store.

<p>
  <a href="https://apps.apple.com/us/app/rndisaurus-usb-tethering/id6808648740"><img src=".github/assets/badge-download-mac.svg" height="44" alt="Download on the Mac App Store"></a>
</p>

Many Android phones tether over USB only with RNDIS, and macOS has no driver for it.
iPhones and phones that tether with CDC-NCM, like recent Google Pixels, work without
RNDISaurus, and the app tells you when that's the case.

On [rndisaurus.nossa.me](https://rndisaurus.nossa.me):
[why Android USB tethering doesn't work on a Mac](https://rndisaurus.nossa.me/android-usb-tethering-mac/),
[switching from HoRNDIS](https://rndisaurus.nossa.me/horndis/),
[supported phones](https://rndisaurus.nossa.me/#devices) and
[support](https://rndisaurus.nossa.me/support/).

<p align="center">
  <img src=".github/assets/app-window.png" width="700" alt="The RNDISaurus window showing a connected phone">
</p>

## Status

Available on the
[Mac App Store](https://apps.apple.com/us/app/rndisaurus-usb-tethering/id6808648740).

## Requirements

- macOS 14 Sonoma or later, on Apple silicon or Intel.
- An RNDIS device with USB tethering turned on.
- Supported interface classes are 224/1/3, 2/2/255 and 239/4/1; non-composite 224/0/0
  devices are unsupported.
- Released builds work only with devices from the
  [makers Apple approved](https://rndisaurus.nossa.me/#devices) for the driver.

## Driver and security

- **Native:** a DriverKit driver extension, which runs outside the kernel. The phone
  appears in System Settings as a real Ethernet adapter, not a virtual interface, with no
  privileged helper or virtual machine in between.
- **Security stays on:** no kernel extension, no Reduced Security, no Terminal commands.
  System Integrity Protection stays on, nothing runs in the kernel or as root, and the app
  runs in Apple's App Sandbox.
- **Nothing left running:** the driver starts when you plug in your phone and stops when
  you unplug it. The app doesn't need to stay open.

## Source

The driver extension is open source. Its source is published at
[github.com/alessionossa/RNDISaurus](https://github.com/alessionossa/RNDISaurus), one
snapshot per released build: tag `v<version>-<build>` matches the version shown in the
app's About window. The app itself is closed source.

- `RNDISaurusDriver/` — the DriverKit extension: RNDIS protocol (`RNDISProtocol.*`, no
  DriverKit dependency), control plane, data path, diagnostics user client,
  `Info.plist` matching personalities and the development-signing entitlements.
- `Packages/RNDISaurusDiagnostics/Sources/RNDISaurusDiagnosticsC/include/RNDISaurusDiagnostics.h`
  — the plain-C diagnostics snapshot the driver returns to its clients.

These sources are not a standalone build: a dext is built as a DriverKit target of an
Xcode project, and runs only when signed with DriverKit entitlements granted by Apple.

## Issues

Bug and device reports are welcome as
[issues](https://github.com/alessionossa/RNDISaurus/issues). For a device problem,
include the phone model, its Android version, and the report from **Window ›
Diagnostics › Copy Diagnostics** in the app.

The published source is a snapshot of each release: pull requests are not accepted, and
code pasted into issues is not merged. Fixes are written and released through the app.

## License

The driver is licensed under the [Mozilla Public License 2.0](LICENSE) and the
diagnostics header under the MIT License; everything else is proprietary. Details and
third-party notices are in [NOTICE.md](NOTICE.md).

Apple, the Apple logo, Mac and macOS are trademarks of Apple Inc., registered in the U.S.
and other countries. App Store and Mac App Store are service marks of Apple Inc.,
registered in the U.S. and other countries. Android is a trademark of Google LLC.

## Acknowledgements

RNDISaurus is a successor in spirit to [HoRNDIS](https://github.com/jwise/HoRNDIS) by
Joshua Wise. Its behaviour was also informed by the Linux RNDIS host and gadget drivers
by [David Brownell](http://lwn.net/Articles/437618/),
[JellyBrick/ReRNDIS](https://github.com/JellyBrick/ReRNDIS),
[prostec-labs/TetherKit](https://github.com/prostec-labs/TetherKit) and
[XiaoMiku01/TetherKit](https://github.com/XiaoMiku01/TetherKit).
