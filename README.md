# Animinity Camera
**Your face is optional.** An animated Windows 11 x64 virtual camera for characters you own.

## Download 0.7.0 public engineering beta
[Animinity Camera — Windows setup](https://github.com/12308testing-del/animinity-camera/releases/tag/v0.7.0-public-beta)

The beta includes an owned-character portrait picker with warm switching, six illustrated 3D-style reactions, BRB text, locally customizable backgrounds and desk finishes, voice sensitivity, and calibrated mouse and keyboard reactions. New in 0.7.0: BRB freezes and softly blurs the full composed avatar scene with centered editable text, approved 3D popcorn icon, and a smooth return. It is a visual intermission, not a microphone mute or camera disconnect.

**Unsigned Windows beta:** 139 source tests executed (136 passed, three expected platform/GUI skips), compiled and verified packaging. Independent fresh-machine install, Discord camera capture, lifecycle and uninstall testing, code signing, and security review remain pending. Do not bypass Windows security protections. Existing beta users: close the camera and call apps, then uninstall the previous beta before installing 0.7.0. Setup refuses to overwrite an existing COM source or installation path.

The virtual camera requires a Windows 11 x64 machine and a valid claimed identity.

- Installer SHA-256: `6b25afe24d4d1ff525fd646527cb98bdd9fc954208777b5b787f34e116581cbe`
- Source ZIP SHA-256: `611df1b766f816d553c8cb4a47976043406b0718267c9669299b437ed1db63e4`
- [Download client source, tests, and packaging](Animinity-Camera-0.7.0-Studio-Source-Final.zip)
- [Security and privacy](SECURITY.md) · [Rights and third-party notices](NOTICE.md)

## Privacy-minded design
Pair only with your own characters on the official [Animinity site](https://aninimity.lol/). The application retrieves authorized flattened frames, not layered character artwork. Optional owned-character switching requires separate explicit consent and a time-limited account-bound session. No raw artwork, founder/friend invite codes, production credentials, customer data, wallet keys, or historical private builds are included here.

The camera renders synthetic character pixels. It does not capture your webcam or screen. Optional camera-gated live input uses keyboard activity headers without typed characters, relative mouse/click signals, and a microphone peak meter without audio recording. Scene preferences are stored locally on Apply. No tracking or update service is included.

## Inspect and build
The source archive includes the Python/Tk companion, native Media Foundation code, tests, dependency pins, and an NSIS public-beta packaging recipe with complete license notices. Extract in an isolated workspace. Run `python -m unittest discover -s tests -v`. The Windows setup includes the official Microsoft-signed Visual C++ runtime and verified native helper digests. The native source must be built in a neutral nonpersonal source path to avoid leaking developer diagnostic paths; the provided DLL passed a binary privacy and ABI check. Build and test logs are not included to protect developer data.

The code is visible for inspection and beta use. The adapted Microsoft sample retains its upstream MIT license; original branding/art are not generally licensed for reuse. See [NOTICE.md](NOTICE.md). No security guarantee or independent audit is claimed.

## Camera Studio 0.7.0

The native main camera has direct reactions, a shortcut editor button and a dedicated Studio for visual scene choices, clear voice response presets with optional advanced timing, and six configurable reaction slots. Select one of the included six icons for each slot or BRB; preferences save locally. BRB freezes the background and gives the foreground icon subtle motion. No new permissions, microphone recordings, webcam capture, or external icon assets. The isolated compositor test and Windows non-GUI tests passed. Actual native widget rendering, interactive GUI acceptance and Discord capture still need a separate test environment.
