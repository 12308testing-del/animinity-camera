# Animinity Camera
**Your face is optional.** An animated Windows 11 x64 virtual camera for characters you own.

## Download the public engineering beta
[Animinity Camera — Windows setup](https://github.com/12308testing-del/animinity-camera/releases/tag/v0.6.0-public-beta)

The beta includes an owned-character portrait picker with warm switching, six illustrated 3D-style reactions, BRB text, locally customizable backgrounds and desk finishes, voice sensitivity, and calibrated mouse and keyboard reactions.

**Unsigned Windows beta:** 129 source tests executed (127 passed, two expected skips), compiled and verified packaging. Independent fresh-machine install, Discord camera capture, lifecycle and uninstall testing, code signing, and security review remain pending. Do not bypass Windows security protections. The virtual camera requires a Windows 11 x64 machine and a valid claimed identity.

- Installer SHA-256: `2ce2db08d86f705cf8a6a0f7a96d48b95b5541a9a1c335741f9e6f098cb2bf43`
- Source ZIP SHA-256: `8e079f6a41e7b2bd54257ea2740426ae20e7b83fcf82ac653e0d4124a83ba1ff`
- [Download client source, tests, and packaging](Animinity-Camera-Public-Beta-Source-Final.zip)
- [Security and privacy](SECURITY.md) · [Rights and third-party notices](NOTICE.md)

## Privacy-minded design
Pair only with your own characters on the official [Animinity site](https://aninimity.lol/). The application retrieves authorized flattened frames, not layered character artwork. Optional owned-character switching requires separate explicit consent and a time-limited account-bound session. No raw artwork, founder/friend invite codes, production credentials, customer data, wallet keys, or historical private builds are included here.

The camera renders synthetic character pixels. It does not capture your webcam or screen. Optional camera-gated live input uses keyboard activity headers without typed characters, relative mouse/click signals, and a microphone peak meter without audio recording. Scene preferences are stored locally on Apply. No tracking or update service is included.

## Inspect and build
The source archive includes the Python/Tk companion, native Media Foundation code, tests, dependency pins, and an NSIS public-beta packaging recipe with complete license notices. Extract in an isolated workspace. Run `python -m unittest discover -s tests -v`. The Windows setup includes the official Microsoft-signed Visual C++ runtime and verified native helper digests. The native source must be built in a neutral nonpersonal source path to avoid leaking developer diagnostic paths; the provided DLL passed a binary privacy and ABI check. Build and test logs are not included to protect developer data.

The code is visible for inspection and beta use. The adapted Microsoft sample retains its upstream MIT license; original branding/art are not generally licensed for reuse. See [NOTICE.md](NOTICE.md). No security guarantee or independent audit is claimed.
