# Driver dashboard — implementation scope

This fork keeps Open Headunit's existing Android Auto / experimental CarPlay receiver and native Android launcher. It does not replace the projection protocol or pretend that a launcher can independently read every phone app.

## Requested experience and where it belongs

| Requested feature | Implementation path | Current status / constraint |
|---|---|---|
| Music from the app selected on the phone | Android Auto media projection | The phone's Android Auto-compatible media app supplies its own projected media UI and playback controls. The receiver should not scrape Spotify/YouTube Music or duplicate their private APIs. |
| Notifications | Android Auto notification projection | Delivered by the active Android Auto session, subject to phone permissions and Android Auto policy. |
| Calls | Android Auto hands-free / call projection | Uses the receiver's existing Android Auto Bluetooth and audio paths. Phone/head-unit Bluetooth routing and microphone permissions still matter. |
| Maps | Android Auto navigation projection | Google Maps and other supported navigation apps render through the existing projection session. |
| Voice map search and commands | Android Auto Assistant / voice session | Use the projected voice action/microphone control. It is not safe to invent a separate always-listening voice service; Android Auto and phone permissions govern voice input. |
| Add up to 3–4 quick-launch apps | Native launcher favorites | Already implemented as exactly four favorite slots. These are apps/shortcuts installed and launchable on the receiver device, not an arbitrary remote list of every app installed on the phone. Phone apps that participate in Android Auto appear through Android Auto's supported app surface. |
| Customize layout | Native launcher customization and Android app widgets | Existing home supports favorite slots, up to two Android widgets, multiple home pages, page ordering, colors/background, button scale, clock/speed visibility and widget placement. Widget dimensions are provider-defined/minimum-size based; this is not a freeform pixel canvas with arbitrary drag-resize for every card. |

## Driving safety

- Keep touch targets large and the dashboard glanceable.
- Do not add keyboard-first navigation workflows while moving; use the projected voice action.
- Do not add unrestricted video playback to the driving surface. Any parked-only media mode needs a reliable parked-state signal from the vehicle/head unit; a generic Android tablet cannot reliably infer that state.
- Do not run a permanent hot microphone service. Start voice capture only through the supported projection/OS voice flow.

## Connection and compatibility boundaries

- Wired and wireless Android Auto remain handled by the existing receiver engine and its documented setup paths.
- Apple CarPlay remains experimental as documented upstream. Do not describe it as universally compatible.
- Android Auto 17.4+ can block legacy wireless startup triggers; follow the upstream README's Native Mode, USB dongle, or Headunit Server guidance where applicable.
- Some wireless modes depend on the head unit's Bluetooth/Wi-Fi hardware and vendor services. No generic app can guarantee identical AUTO behavior on every head unit.

## Source and license

This project is derived from Open Headunit and retains its AGPL-3.0 license and upstream copyright notices. Distribute corresponding source for modified network-accessible versions as required by AGPL-3.0. Do not remove notices or ship Apple MFi credentials/certificates.
