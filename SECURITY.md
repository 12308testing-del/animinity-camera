# Security & privacy — Animinity Camera public engineering beta
The current calibrated-picker build is **unsigned and not independently audited or production-accepted**. No software is guaranteed unhackable.

## Access boundaries
The native app pairs through the official HTTPS service, using an expiring scoped bearer from a one-time browser approval, held in memory. Optional explicit browser consent enables an owned-only inventory and warm switching; it does not allow wallet settings or unowned assets. New target frame tokens retain their own character scope. Raw artist layers and production server secrets are not included in this public camera-only repo or setup.

The camera displays generated avatar pixels only, after the user explicitly starts it. It does not record a physical webcam or screen. Optional global input is off by default: keyboard registration detects activity headers without keycodes or text; mouse movement/clicks are bounded ephemeral pose signals; microphone input is an OS peak meter scalar without recording samples. No events or audio recordings are uploaded. Input sources close on stop, sign-out and camera failure; camera/entitlement expiration fails closed.

Personalization and selected reaction settings are stored locally only on explicit Apply. A chosen custom background is decoded locally with bounded file size and dimensions, restricted to local paths. Preferences are nonsecret; a local selected background filename/path may remain in the user's local settings. It is not sent to Animinity. The app requires access to the selected file to reopen it. No third-party web uploads or analytics are built into these controls.

## Native limitations
The current native Media Foundation camera is session-only, with a local named pipe. Broker checks elevation, denies remote/anonymous readers, grants limited system/FrameServer service and current-user access, and refuses duplicate first-instance creation. Frames are bounded, stale/invalid frames fail closed, and helper binary digests are checked. This is still a fixed developer pipe namespace, not a proof of multi-user hardening. Same-user malware, a privileged local adversary, an attacker who alters the entire app/OS, denial of service and OS/runtime bugs remain outside assurance. Use only designated Windows 11 x64 beta testers.

A recipient of an image can always capture the displayed pixels. Protected flattened frames reduce exposure of original source art; they cannot make visible artwork uncopyable. Scope and permissions require independent review before public launch.

## Release status
This is source-visible, unsigned engineering beta software. Release page supplies the actual SHA-256 and verified build/test results. The public source is sanitized to remove private labels and does not contain private art packs, account records, invite codes or production secrets.

## Remaining gates
Independent clean-machine install, launch, Camera app and Discord frame capture, stop/logout/crash, multi-user denial, locked files and clean uninstall; supply-chain review; entitlement/API review; publisher code-signing and independent security audit. Test results alone are not a security certificate.

Report vulnerabilities privately with version and reproducible behavior. Do not send passwords, private keys, claim codes or account/session data.

BRB freezes only the already-composed avatar scene in RAM, darkens and blurs it; it never captures the desktop or physical camera. The editable text is local and only visible in emitted synthetic camera pixels. This is a visual intermission, not a microphone mute or a virtual-camera disconnect. Clearing, stopping or signing out releases the paused scene.


Camera Studio: scene presets, voice response presets and expandable timing, optional app-focused shortcuts, and six curated icon choices are editable locally. The selected icon name for each slot is saved with local preferences; custom external icons are not loaded. BRB freezes the avatar-only scene with local icon motion. No additional global input access or capture is introduced.

HD output maintains the same 640×360 latest-only authenticated local pipe and access policy. An in-memory single-frame scaler cache is cleared on stale/failed transport, stop, pause and stream reset. No new input capture, storage or network access.

General HD retrieval uses only fixed official HTTPS paths for supported numeric IDs; exact SD and HD revision headers, payload SHA, object size/RIFF geometry/digest and grant expiry are validated. Missing HD manifest can preserve original SD. The checked decoded full bases and bounded patch cache exist only in memory for the current grant; current binding is reverified while active. No new raw artist layers, private identity keys, arbitrary paths, or permanent cache.
