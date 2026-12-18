<p align="center"><img src="img/icon.png" width="128" alt="PhantomLOG icon"></p>

# PhantomLOG

**The free Android app for your PhantomCAN.** Log your car, watch live gauges, and see what happened on that last pull, no laptop
needed. It also sets up your PhantomDASH. Made by Ghostwerks.

*Why does this exist? [Here's the story](https://github.com/NotActuallyBlue/PhantomCAN#why-i-built-this).*

[Download](../../releases/latest) · [What it does](#what-it-does) · [What you need](#what-you-need) · [Install](#install) · [First log](#your-first-log) · [Good to know](#good-to-know) · [Credits and licenses](#credits-and-licenses)

<p align="center"><img src="img/home.png" width="240" alt="Home screen"> <img src="img/gauges.png" width="240" alt="Live gauges"> <img src="img/pull_check.png" width="240" alt="Health check after a pull"></p>

## What it does

* **Logging.** Records the ECU and the transmission together into one file, up to 25 rows a second, with **Mode 22** (any car) or **HSL**
  (faster; needs a tune with the HSL patch). It reads your ECU and transmission and picks the matching list, falling back to Mode 22 if
  HSL is refused.
* **Live gauges.** Big gauges with peaks and warning colors, in a Hero or Grid layout with 4, 6 or 8 gauges, kept per car. A banner names
  any value past its red limit, and you can set your own limits. Turn the phone sideways for three big numbers.
* **A health check after every pull.** Knock (which cylinder, at what rpm), boost and fuel pressure against target, lambda, intake air
  and wheelspin, each green, yellow or red. Tap a finding to jump to that moment on the graph. These are observations to review with your
  tuner, not a verdict.
* **Your logs at a glance.** Each log shows its pulls, peak boost, 0–60 and anything the check found, with filters for logs with pulls or flags.
* **Log viewer.** Graphs, split view, scatter, heatmap, a route map and a road dyno, in metric or imperial. The dyno works out wheel and
  crank power from a full-throttle pull, about what a Mustang dyno reads, with a Dynojet estimate beside it.
* **Analyze.** Every pull side by side: power, boost, the worst knock, lambda and fuel pressure against target, intake air, and 0–60,
  40–80 and 60–100 mph times. Gear changes are left out so a shift doesn't look like knock. Share it as a picture or text.
* **Compare and notes.** Lay a second log over the first, lined up at the strongest pull, and note what changed (octane, tune, mods).
* **Your route on a map** if you turn on **GPS route logging**, colored by boost or any value. Routes stay on your phone and are never shared.
* **Your files.** Logs are CSV files in the Simos.app layout, so the tools you already use open them. **Import** opens logs from Simos.app,
  Simos Tools or your PC.
* **Matches your dash.** The same eleven themes as the PhantomDASH, switched at sunrise and sunset, or your dash's own themes and hours
  with **Match PhantomDASH**. The dash's settings page opens inside the app, and it joins the dash's Wi-Fi for you after one QR scan.

PhantomLOG **only reads**: it never flashes or tunes your car. For that, use Simos.app with your PhantomCAN.

<p align="center"><img src="img/gauges_landscape.png" width="600" alt="Gauges with the phone sideways"></p>

## What you need

* An **Android phone**, Android 8 or newer, 64-bit. The PhantomDASH page needs Android 10 or newer. iPhone: not yet.
* A **PhantomCAN** dongle. PhantomLOG checks that it's a genuine PhantomCAN when it connects; other Bluetooth adapters aren't supported.

## Install

1. On your phone, open the [latest release](../../releases/latest) and download the **.apk** file.
2. Open it. Android asks to allow installs from this source the first time: allow it, then tap **Install**.
3. Open PhantomLOG and allow **Nearby devices** (Bluetooth) when asked.

To check the download, compare its SHA-256 with `SHA256SUMS` on the release page. Updates install right over the old version; your logs
and settings stay.

## Your first log

1. Plug in the PhantomCAN and turn the ignition on. Close Simos.app: only one app can use the dongle at a time.
2. Tap **Connect PhantomCAN** while the dongle says **Connect your app** (if it says **Locked**, hold **KEY** for 2 seconds).
3. PhantomLOG finds your ECU and picks the list (tap **Change** to pick another).
4. Tap **Record** to log, or **Gauges** to watch live. Tap **Stop recording** when you're done; the log shows up under **Recent logs**.

## Good to know

* **Your dash stays live while you log,** as long as the dash and PhantomLOG read the car the same way (HSL or Mode 22). If they don't,
  PhantomLOG tells you once.
* **The road dyno reads lower than a Dynojet.** It's close to a Mustang (load) dyno; a Dynojet usually reads 10–15 % higher. Use a pull in
  3rd gear or higher on a flat road. Pulls in 1st and 2nd gear or with wheelspin are left out.
* **Haldex** is logged on its own, not together with the ECU or transmission.
* **Your logs stay on your phone.** The app only goes online to check for firmware updates and to draw maps. Location is optional (GPS
  routes and sunrise/sunset themes) and can be turned off in Settings.
* **Change dash settings while parked.** Joining the dash's Wi-Fi can interrupt wireless Android Auto or CarPlay for a moment.
* Don't use the app while driving. Modifying a car's emissions equipment or emissions-related software can be illegal for road use where you
  live. PhantomLOG only shows and records what a control unit reports.

## Credits and licenses

PhantomLOG is made by Ghostwerks and is free to use. It is provided as a ready-to-install app on the [Releases](../../releases) page.

Volkswagen, Audi, Android, Bluetooth and the other names used here belong to their owners. This app is not affiliated with or endorsed by them. PhantomLOG, PhantomCAN, PhantomDASH and Ghostwerks are names of these products and their maker. Simos.app and Simos Tools are separate products by their own developers. PhantomLOG is built to be used alongside Simos.app and opens logs from both; it is not made, sponsored, endorsed or supported by their developers.

PhantomLOG is built with [Flutter](https://flutter.dev) and these open-source packages, used under their licenses:

* flutter_reactive_ble and reactive_ble_mobile by Signify Holding (BSD license)
* mobile_scanner by Julian Steenbakker (BSD 3-Clause), using Google ML Kit for reading codes
* webview_flutter, webview_flutter_android, path_provider and material_ui by the Flutter Authors (BSD 3-Clause)
* google_maps_flutter by the Flutter Authors (BSD 3-Clause), using the Google Maps SDK for Android under Google's terms; map data © Google
* share_plus by the Flutter project authors (BSD 3-Clause)
* permission_handler by Baseflow (MIT)
* cryptography (Apache 2.0)
* pointycastle, from the Legion of the Bouncy Castle (MIT)
* cupertino_icons by Vladimir Kharlampidi (MIT)

The full license texts and notices of Flutter, its engine and every package in the app are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
