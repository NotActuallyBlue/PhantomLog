<p align="center"><img src="img/icon.png" width="128" alt="PhantomLOG icon"></p>

# PhantomLOG

**The free Android app for your PhantomCAN.** Log your car, watch live gauges, and find out what happened on that last pull, no laptop
needed. It also sets up your PhantomDASH. Tuned or stock, it works the same. Made by Ghostwerks.

*Why does this exist? [Here's the story](https://github.com/NotActuallyBlue/PhantomCAN#why-i-built-this).*

[Download](../../releases/latest) · [What it does](#what-it-does) · [What you need](#what-you-need) · [Install](#install) · [First log](#your-first-log) · [Good to know](#good-to-know) · [Credits and licenses](#credits-and-licenses)

## What it does

* **Logging.** Records the engine (ECU) and the transmission (TCU) together into one file, with **Mode 22** (any car, stock or tuned) or **HSL** (faster; needs a tune with the HSL patch). The app reads the ECU and transmission codes (tuned ECUs included) and picks the matching list for your car: HSL when your software has one, otherwise Mode 22. If the ECU declines HSL, the app switches to Mode 22 automatically.
* **Up to 25 rows a second.** Engine and transmission are read side by side, so a slow transmission does not hold the engine back.
* **Live gauges.** Big, readable gauges with peaks and warning ranges, for when you don't have a PhantomDASH. Choose Hero or Grid layout with 4, 6, or 8 gauges and customize what each one shows; the app remembers them per car. A banner names any value that goes past its red limit, and you can set custom warning and alert limits for any gauge. Rotate the phone sideways for a car-mount layout with three big numbers. Set your turbo (Auto, IS20, or IS38) in Settings or the ECU menu.
* **Health check after every pull.** Tap a log and each pull is summarized plainly: knock retard (which cylinder, at what rpm), boost against its target, fuel pressure, lambda against target, intake air, and wheelspin, each green, yellow, or red. Tap any finding to jump straight to that moment on the graph. Log observations only — review with your tuner. **Share** sends the log with the check as text.
* **Your logs at a glance.** Every log shows its pulls, peak boost, 0–60, and anything the check found ("Knock Cyl 2", "Clean"), with filters for logs with pulls and flagged logs. The home screen shows your latest pulls.
* **Log viewer.** Charts, split view, scatter, heatmap and a road dyno, right on the phone, in metric or imperial. The dyno works out your power at the wheels and at the crank from a full-throttle pull, about what a Mustang dyno would read, with a Dynojet estimate beside it. Those are the power numbers your logs, pulls and Analyze lead with.
* **Analyze.** Every full-throttle pull side by side: wheel and crank power, the ECU's own calculated power and torque (the load on your engine and transmission, for limits), boost, the worst knock and which cylinder, lambda and fuel
  pressure against target, how hard the turbo worked, how hot the intake air got, and your 0–60, 40–80 and 60–100 mph times. Shifts
  are left out, so a gear change doesn't look like knock, and the times come from the rear wheels when they're logged, so wheelspin
  can't fool the clock. The strongest pull gets a star. Share it as a picture or copy it as text.
* **Your route on a map.** Enable **GPS route logging** in Settings and each log saves where you drove. The map shows the route colored by boost (or any value), each pull labeled, your peak boost and top speed, and a replay that drives the route again with the numbers counting along. Tap a spot and the graph jumps there. On the Gauges screen, a live map follows the car. Routes stay on your device and are never included when sharing.
* **Compare.** Lay a second log over the first, lined up at the strongest pull of each, to see what a change did.
* **Notes.** Add a note to any log (octane, tune revision, mods, ambient temp) so you know what changed between two logs.
* **Your files, your way.** Logs are CSV files in the same layout as Simos.app logs, so the tools you already use open them. Share them straight from the app, or open logs from Simos.app, Simos Tools, or your PC with **Import**.
* **Remembers your setup.** The app reconnects to your dongle and picks the lists and gauges you chose for your car the last time.
* **Looks like your dash.** The same eleven themes as the PhantomDASH, a day one and a night one, switched at sunrise and sunset where you are. With **Match PhantomDASH** on, the app uses your dash's themes and night hours.
* **PhantomDASH settings.** Opens the dash's own settings page inside the app and joins PhantomDASH Wi-Fi automatically after a one-time QR scan. Already on the dash's Wi-Fi? The app uses that.

PhantomLOG **only reads**: it never flashes or tunes your car. For flashing and tuning, use Simos.app with your PhantomCAN.

<p align="center"><img src="img/home.png" width="240" alt="Home screen"> <img src="img/gauges.png" width="240" alt="Live gauges"> <img src="img/pull_check.png" width="240" alt="Health check after a pull"></p>
<p align="center"><img src="img/gauges_landscape.png" width="600" alt="Gauges with the phone sideways"></p>

PhantomLOG also sets up the **PhantomDASH**, the in-car dash that shows the same live data on the windshield:

<p align="center"><img src="img/in_car_live.jpg" width="600" alt="PhantomDASH on a windshield mount in a Golf GTI at dusk, six live gauges"></p>

## What you need

* An **Android phone**, Android 8 or newer, 64-bit (almost every phone from the last several years). The PhantomDASH page needs Android 10 or newer.
* A **PhantomCAN** dongle in Simos mode. PhantomLOG checks that it's a genuine PhantomCAN when it connects; other Bluetooth adapters aren't supported.
* A car the PhantomCAN supports (see the PhantomCAN instructions).
* iPhone: not yet.

## Install

1. On your phone, open the [latest release](../../releases/latest) and download the **.apk** file (PhantomLog-1.1.9.apk right now).
2. Open the file. Android asks to allow installs from this source the first time: allow it, then tap **Install**.
3. Open PhantomLOG and allow **Nearby devices** (Bluetooth) when asked.

To check the download, compare its SHA-256 with the one in `SHA256SUMS` on the release page.

## Your first log

1. Plug in the PhantomCAN and turn the ignition on. Close Simos.app or any other app using the dongle: only one app can use it at a time.
2. In PhantomLOG, tap **Connect PhantomCAN** and pick it while the dongle's screen says **Connect your app** (if it says **Locked**, hold **KEY**, the right button, for 2 seconds).
3. PhantomLOG identifies your ECU and selects the matching profile automatically (HSL when supported, otherwise Mode 22). To change it, tap **Change**.
4. Tap **Record** to log, or **Gauges** to watch live. Tap **Stop recording** when done — the log appears under **Recent logs**, ready for a pull check.

## Good to know

* **Your dash stays live while you log.** While PhantomLOG is connected, your PhantomDASH keeps showing live values from what PhantomLOG is reading, as long as both read the car the same way (HSL or Mode 22). If they don't, PhantomLOG lets you know once. With PhantomCAN firmware from before December 2026, the dash pauses and shows **APP CONNECTED** instead.
* **One app at a time.** While PhantomLOG is connected, Simos.app can't connect.
* **The road dyno reads lower than a Dynojet.** It estimates real power at the wheels, close to what a Mustang (load) dyno shows; a Dynojet usually reads about 10–15 % higher. A stock Mk7 GTI (228 hp) often shows about 220 whp on a Dynojet, and about 200 here. Use a pull in 3rd gear or higher on a flat road; pulls in 1st and 2nd gear or with wheelspin read low, so they're left out.
* **Haldex** can be logged on its own, not together with the engine or transmission.
* **Your logs stay on your phone.** The app uses the internet only to check for firmware updates and to draw the map behind a route. Location is optional (used only for GPS routes and solar theme switching) and can be turned off in Settings.
* **Dash settings only while parked.** Joining the dash's Wi-Fi can interrupt wireless Android Auto or CarPlay for a moment, and the dash refuses changes above 10 mph.
* **Safety.** Don't operate the app while driving. Set it up before you go, or let a passenger handle it.
* Modifying a vehicle's emissions equipment or its emissions-related software can be illegal for road use where you live. PhantomLOG only shows and records what a control unit reports; you are responsible for complying with local law.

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
* cupertino_icons by Vladimir Kharlampidi (MIT)

The full license texts and notices of Flutter, its engine and every package in the app are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
