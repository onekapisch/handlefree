# Handlefree compatibility

Last reviewed: 26 December 2026.

## Physically tested so far

- **The developer's Model Y:** all four cabin doors, frunk and trunk work in the app, and Shortcuts were confirmed in TestFlight.
- **A beta tester's Model Y Standard.**
- **Model 3:** confirmed by owners after the App Store launch (owner report, 8 October 2026).
- **Cybertruck:** one owner reports that all four doors, the frunk and the charge port (open and close) work, and that Open Trunk drops the tailgate (Handlefree 1.0.3, 9 November 2026). The tailgate closes on the truck, not from the app. Since 1.0.4 the app recognizes a Cybertruck from its VIN and shows its own controls.

## Cannot pair

- **Model S and Model X built before 2021.** They do not support Bluetooth phone keys, so Handlefree has nothing to pair with. On Model S from 2021 the doors present the handle instead of unlatching; frunk and trunk work. Model X from 2021 is not yet tested.

These are individual reports, not an independent certification or a guarantee across Tesla models, years or software versions.

## Features needing broader testing

- Charge-port cover open/close behavior.
- Fresh open/closed position feedback across vehicles and sleep states.
- Watch relaying, locked-phone mode and specific device configurations.
- Action Button routing on supported iPhones. (Apple Watch Ultra running Unlatch Driver Door was confirmed by the developer on 26 November 2026 with Handlefree 1.0.6.)
- Model S and X from 2021, more model years and steering configurations.

The app shows a Model Y, Model Y Standard, Model 3, Model S or Model X in the paint you choose; a Cybertruck keeps its own controls. The car on the screen does not enable, verify or certify an actuator. Follow the in-app confirmation process for individual controls.

## Requirements and limits

- iOS 17+ (Control Center and Lock Screen controls need iOS 18); watchOS 10+ for the companion.
- A Tesla that supports Bluetooth phone keys, and an existing Tesla key card for initial vehicle approval.
- A nearby iPhone for both phone and Watch commands; no standalone Watch key in this version.
- Bluetooth reachability is not a precise distance measurement. No fixed distance promise.
- Reader locations vary by vehicle; follow model-appropriate pairing instructions.
- Each passenger and rear door, the frunk, trunk and charge-port cover is its own action. Test each once in the app before relying on its Shortcut.
- iPhone only. Handlefree is not available in France.

For troubleshooting, use the [support guide](https://handlefree.app/support/). When reporting compatibility, supply model/year, software version, app version and the particular action. Do not publish a VIN, key or location.
