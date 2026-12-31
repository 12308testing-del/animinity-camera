# Animinity Camera

**Your face is optional.** A Windows 11 x64 virtual-camera companion that renders owned animated characters rather than a physical webcam.

## Public beta 0.8.0
[Download the Windows setup and inspect the source](https://github.com/12308testing-del/animinity-camera/releases/tag/v0.8.0-public-beta). Uninstall the prior Animinity Camera beta before installing this unsigned engineering beta.

The virtual camera advertises real 1920×1080 NV12 at 30 fps as its default, with 1280×720 and 640×360 alternatives. The consuming app picks a negotiated type. Existing 640×360 artwork is upscaled locally, not recreated with native HD detail. Headless tests verified the exact Windows DLL's five media descriptors; actual Discord negotiation and independent clean-machine testing remain pending.

The owned-character picker, editable reaction icons, BRB, scenes, voice controls and optional shortcuts remain. Rendering uses authorized flattened artwork; raw art, friend-specific identity information, account data and credentials are not included in the public client.

Windows: 152 tests, 149 passed and 3 expected skips. Native HD and legacy conversion contracts passed. The camera keeps only the latest local frame; exact repeated frames reuse the bounded HD conversion cache.

For build instructions, source and third-party notices, extract the supplied source archive and read its documentation. The original Microsoft sample components retain upstream MIT notices; no additional license to original logos or original artwork is granted.

See [SECURITY.md](SECURITY.md) for scope and limits. No independent security audit has been commissioned.

## SHA-256
- Setup: `76f8e752ed56b105911139d679229be20d8d4ed428a03d8ca1edb77213622dfd`
- Source: `507176a9a8bb6096301843b3f45bb387f28c66abd7bc0c36758c32f84f1b737e`
