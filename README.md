<a href="https://handlefree.app/"><img src="assets/handlefree-banner.png?v=2" width="100%" alt="Any door. One press. Handlefree for your Tesla: iPhone, Action Button, Siri and Control Center. A dark car seen from the side, red light in the gaps of two unlatched doors. Visit handlefree.app."></a>

# Handlefree · Any door. One press.

**Unlatch any door of your Tesla from your iPhone.** · [Deutsch](README.de.md)

Handlefree (formerly Teslatch) is a native iPhone app that opens the Tesla door you choose over local Bluetooth. Unlatch the driver door or a passenger door, open the frunk and trunk, and open or close the charge-port cover, from the app, an Apple Shortcut, the iPhone Action Button, a Control Center control or your Apple Watch.

<a href="https://apps.apple.com/app/handlefree-skip-the-handle/id6813757204"><img src="assets/appstore-badge-en.svg" height="48" alt="Download Handlefree on the App Store"></a>

**[handlefree.app →](https://handlefree.app/)** · [See it on a real car](https://handlefree.app/#real) · [Pricing](https://handlefree.app/pricing/) · [Guides](https://handlefree.app/guides/) · [Support](https://handlefree.app/support/)

> **Now on the App Store.** Handlefree was released on 7 October 2026. No account, no internet needed, built in Germany.
>
> This is the official **product showcase and feedback repository**, not the app's source code. Vehicle control happens in the native app, not in a browser.

## Built for the moment you get in

<table>
<tr><td width="33%"><h3>My door</h3><p>A focused driver-door control, with Siri, Shortcuts, Action Button and Control Center access so you can use the entry point that suits you.</p></td><td width="33%"><h3>Let someone in</h3><p>Hold a passenger door on your car for a moment, or the button in the middle for both front doors. Each door is a separate, named action.</p></td><td width="33%"><h3>Load the car</h3><p>The frunk and trunk are on the same car. Hold the trunk to open it, and hold it again to close a powered trunk.</p></td></tr>
</table>

### On a real car

<a href="https://handlefree.app/#real"><img src="assets/real-car-en.jpg" width="420" alt="A real recording: the iPhone Action Button is pressed and the driver door of the developer's Tesla unlatches. A label reads Driver door, Unlatched."></a>

*One press on the iPhone Action Button, filmed in one take on the developer's car and shown at original speed. [Watch the clip on handlefree.app](https://handlefree.app/#real). Other number plates and personal details are blurred.*

### The app, up close

<table>
<tr><td width="50%"><a href="assets/v200-home.jpg"><img src="assets/v200-home.jpg" alt="Handlefree 2.0: a white Model Y fills the screen, with a point of light on every door, the frunk, the trunk and the charge port, and the Unlatch Driver Door button" width="100%"></a></td><td width="50%"><a href="assets/v200-doors-for-two.jpg"><img src="assets/v200-doors-for-two.jpg" alt="Doors for two: a red Model 3 with both front doors reported open" width="100%"></a></td></tr>
<tr><td><a href="assets/v200-trunk.jpg"><img src="assets/v200-trunk.jpg" alt="Trunk: a blue Model X with the trunk reported open" width="100%"></a></td><td><a href="assets/v200-color.jpg"><img src="assets/v200-color.jpg" alt="Choosing the paint: a Model S in Frost Blue Metallic above the row of paints" width="100%"></a></td></tr>
</table>

*Handlefree 2.0 screens, captured in the iOS Simulator with demo data and simulated vehicle responses. The pictures illustrate the interface; they do not certify a particular model, trim or physical door position, and the paints come close without being an exact match. 3D car based on [a model by joyemeng](https://sketchfab.com/joyemeng), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed.*

## What makes it useful

| Experience | What to expect |
| --- | --- |
| **Door unlatch** | Release the latch of the door you choose, nearby. Unlatching is different from fully opening a door. |
| **Apple Shortcuts and Siri** | Siri phrases, native App Intents and ready-made Shortcuts for supported actions. |
| **iPhone Action Button** | Assign a door Shortcut on an iPhone with an Action Button. |
| **Control Center and Lock Screen** | One fixed control per door on iOS 18 or later, plus Open Frunk and Open Trunk. Each opens Handlefree and sends exactly that action. |
| **Widgets** | Home Screen and StandBy widgets for the doors, and one for the frunk and trunk (open only; closing the trunk stays in the app). |
| **Apple Watch** | Driver-door access, including a watch-face complication, relayed through the paired iPhone. On Apple Watch Ultra, the Action Button can run Unlatch Driver Door. |
| **Your car on the screen** | Model Y, Model Y Standard, Model 3, Model S or Model X, in the paint you choose and mapped to your steering side. A Cybertruck has its own controls. |
| **Hold to open** | Hold a door, the frunk, the trunk or the charge port. A line of light runs along its edge, your iPhone builds a gentle vibration, and one command goes out. Let go early and nothing is sent. |
| **Honest feedback** | Requested, accepted by the car, reported open or unavailable, plus how long a completed command took. A part opens on the screen only when the car reports it. A command acknowledgement is not treated as proof that a door moved. |
| **Holiday Mode** | Pause Handlefree commands until you turn the mode off with Face ID or your passcode. Other Tesla keys and apps are unaffected. |
| **English, German and Norwegian** | Localized app interface, Watch app and Siri phrases. Norwegian since 1.0.7. |

## Price

Handlefree is free to download on the App Store. Current prices are on [handlefree.app/pricing](https://handlefree.app/pricing/). Payment is handled by Apple; Handlefree never sees your card.

## Privacy by architecture

- **Nearby Bluetooth commands.** No Tesla Fleet API or internet command relay.
- **No Tesla account login.** Pair a local key using your existing vehicle key card.
- **No Handlefree account or backend.** No advertising or analytics SDK in the app.
- **Keys stay on the iPhone.** Protected with device-only Keychain storage; the Watch relays requests rather than receiving the vehicle key.
- **Diagnostics are your choice.** No automatic diagnostic upload. Review anything you choose to share.

Apple processes App Store purchases. If you join a TestFlight beta, Apple collects beta usage and crash information it can share with the developer. The website handlefree.app uses cookieless, aggregated Vercel Web Analytics; the app itself has no analytics. GitHub and email providers process data when you use those services. Read the [full privacy policy](https://handlefree.app/privacy-policy/).

## Compatibility and current evidence

| Requirement | Current position |
| --- | --- |
| iPhone | iOS 17 or later (Control Center and Lock Screen controls need iOS 18); Bluetooth enabled; a compatible Tesla and an existing vehicle key card for pairing. |
| Apple Watch | watchOS 10 or later; paired iPhone nearby. This version is not a standalone Watch key. |
| Vehicles | Teslas that support Bluetooth phone keys. Confirmed so far: the developer's Model Y (all four doors, frunk and trunk), a beta tester's Model Y Standard, Model 3 cars reported by owners, and one owner's Cybertruck, which has its own controls in the app. This is not fleet-wide certification. |
| Model S and X | On Model S from 2021, the doors present the handle instead of unlatching; frunk and trunk work. Model X is not yet tested. Model S and X built before 2021 have no phone key and cannot pair. |
| Range | Bluetooth reachability varies. There is no guaranteed distance boundary. |
| No vehicle power | Handlefree needs a powered, reachable car. In an emergency use the manual door release described in your owner's manual. |
| Availability | iPhone, in every App Store region except France. |

[Detailed compatibility notes](docs/COMPATIBILITY.md) · [Setup guides](https://handlefree.app/guides/)

## Getting started

1. Install Handlefree [from the App Store](https://apps.apple.com/app/handlefree-skip-the-handle/id6813757204).
2. While parked near the vehicle, follow Handlefree's pairing instructions with your existing Tesla key card at the interior card reader for your model.
3. Test each door in the app, then set up your preferred Shortcut, Action Button, Control Center or Watch control.

Keep the door or cargo area clear when testing. Do not rely on an animation alone to confirm physical movement.

## Popular guides

- [Open your Tesla door with the iPhone Action Button](https://handlefree.app/guides/action-button/)
- [Tesla manual door release: opening doors with no power, by model](https://handlefree.app/guides/manual-door-release/)
- [Tesla door won’t open: causes and fixes](https://handlefree.app/guides/door-wont-open/)
- [Open your Tesla charge port: every way, explained](https://handlefree.app/guides/charge-port/)
- [What drains a parked Tesla, and what to switch off](https://handlefree.app/guides/tesla-standby-drain/)
- [Lesser-known Tesla tips for Model Y and Model 3 (2026)](https://handlefree.app/guides/tesla-tips-2026/)
- [Tesla in winter: preconditioning, charging and ice](https://handlefree.app/guides/tesla-winter/)
- [Thinking about a Tesla? Start here](https://handlefree.app/guides/buying-a-tesla/)

[All guides in English and German →](https://handlefree.app/guides/)

## Questions people ask

**What does Handlefree cost?**

Handlefree is free to download on the App Store. Current prices are on [handlefree.app/pricing](https://handlefree.app/pricing/).

**Can it work without internet?**

Vehicle commands use local Bluetooth, so the car can be reached in a garage without signal. Installation, purchases, website access and support need their respective services. The iPhone must still be near the car.

**Can I open a passenger or rear door, not just the driver's?**

Yes, on supported vehicles. Each door is a separate action with its own Shortcut and Control Center control. Test each door in the app before relying on its Shortcut.

**Does the Watch work with the iPhone locked?**

By default the iPhone must be unlocked. An optional Watch-access setting allows locked-phone use after owner authentication and setup on the iPhone. The paired phone is still required nearby.

**Which Teslas work?**

Teslas that support Bluetooth phone keys. Model Y and Model 3 are confirmed, and one owner confirmed a Cybertruck. On Model S from 2021 the doors present the handle instead of unlatching, while frunk and trunk work; Model X is not yet tested. Model S and X built before 2021 cannot pair. Test each door in the app before relying on a Shortcut.

**Does Handlefree replace the Tesla app?**

It focuses on getting into the car. Keep the Tesla app for its wider vehicle features and remote services.

**Why the new name?**

The beta was called Teslatch. It was renamed Handlefree in September 2026 so the product name does not use Tesla's trademark. Pairings and settings carry over.

**Is this open source?**

No. This repository publishes product information and approved media. The native app implementation is private. No source-code or media licence is granted by this repository being public.

## Help improve Handlefree

Use a [bug report](https://github.com/onekapisch/handlefree/issues/new?template=bug-report.yml) for a reproducible problem or a [feature suggestion](https://github.com/onekapisch/handlefree/issues/new?template=feature-request.yml) for a specific entry or access improvement. Include the app version, phone/Watch OS and vehicle model/year where relevant.

**Never post your VIN, key material, account credentials, precise location or unredacted diagnostic logs in a public issue.** Security concerns belong in [private reporting](SECURITY.md).

## Made by OneKapisch

Built by **OneKapisch**, an independent software studio from 🇩🇪

[handlefree.app](https://handlefree.app/) · [Explore the studio](https://www.onekapisch.com/) · [More apps](https://www.onekapisch.com/products/)

Handlefree is an independent app and is not affiliated with or endorsed by Tesla, Inc. Tesla and vehicle model names belong to their respective owners. Apple, iPhone, Apple Watch, Siri and TestFlight are trademarks of Apple Inc. Artwork is stylized, not official Tesla CAD. The car in the banner is a studio rendering, not a photo: 3D model ["Tesla Model Y 2025"](https://sketchfab.com/joyemeng) by joyemeng, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed.

<sub>Product information reviewed 26 December 2026. Availability, prices and capabilities may change; handlefree.app has the current details.</sub>
