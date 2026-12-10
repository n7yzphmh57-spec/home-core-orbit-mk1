# HOME-CORE ORBIT Mk1 — implementation specification

Status: implementation baseline prepared from the current upstream Orbit fork.
Target device: Samsung Galaxy S20 FE 5G, model SM-G781B, Android 13, 6 GB RAM.
Power: USB-C mains with the original internal battery retained as short-duration backup.
Audio: original phone microphone and speaker.
Form: stationary landscape desk companion; motorized neck explicitly deferred to Mk2.
AI locality: all inference, speech processing, embeddings and memory must remain on the HOME-CORE LAN / phone. No cloud AI APIs.

## 1. Goals and non-goals

Mk1 must preserve Orbit's existing holographic eyes, expression system, basic touch interaction and local camera-based presence/face tracking where those features can be retained without identifying people.

Mk1 must replace the Gemini Live conversation path with a private HOME-CORE gateway. The phone must not connect directly to Ollama. The gateway authenticates the device and profile, applies authorization, manages conversation context and streams model output back to the phone.

Mk1 begins with push-to-talk. Always-on wake-word operation is a later acceptance item after stable push-to-talk, local STT and local TTS are validated.

Not included in Mk1: servos, ESP32, remote camera streaming, cloud APIs, internet search, external weather or radio services, Spotify integrations, facial identity recognition, public inbound access, or autonomous unrestricted server administration.

## 2. Phone app adaptation

Repository package currently uses `com.example.companion2` and application ID `io.github.dinosaurmike.orbit`. Avoid changing application identity until an explicit migration plan exists; a change would affect update/install behaviour.

Create an isolated Mk1 implementation branch. Introduce a new gateway client and conversation controller instead of attempting a wholesale rewrite of the large GeminiLive implementation in one commit.

Proposed responsibilities:
- `HomeCoreGateway.kt`: authenticated private-LAN HTTP(S) streaming client; connection state; bounded timeouts; cancellation; typed error handling.
- `OrbitConversation.kt`: turn lifecycle, transcript/caption events, expression events and local tool dispatch.
- `LocalSpeechInput.kt`: push-to-talk capture and local offline STT interface.
- `LocalSpeechOutput.kt`: offline TTS interface; audio lifecycle and interruption.
- `OrbitProfile.kt`: manually selected profile identifier and display name; no face-based identity.
- `PrivacyController.kt`: microphone/camera state, clear listening indicator and explicit privacy-mode shutdown.
- `OrbitEndpointSettings.kt`: LAN gateway URL and device pairing/token enrollment; secret stored through Android Keystore.

Retain the existing visual rendering files and expression vocabulary. Remove or disable Gemini-specific code, API-key settings, and all cloud-backed integrations from the Mk1 build only after a complete dependency and call-site audit. Do not leave a dormant fallback that can silently call Google.

## 3. Speech and audio

Initial interaction:
1. User taps the eyes / talk control.
2. Phone captures audio locally.
3. Offline STT converts audio to text locally.
4. Only recognized text is sent to HOME-CORE over authenticated LAN.
5. The gateway streams text/events from Ollama.
6. Phone performs local TTS and animates eyes from typed status/expression events.

No raw audio is sent to HOME-CORE or anywhere else in the first iteration; text-only requests reduce bandwidth and simplify privacy verification. A later audio-streaming feature requires a separate design review.

Use bundled/licensed offline STT and TTS models. Before selecting model artifacts, document model source, license, language coverage, download size and runtime compatibility. Do not silently download models at runtime. Provision models during a deliberate setup step and verify checksums.

Wake word: defer until the text/voice loop works. The current repository contains an ONNX-based fast ear and also a Vosk path that downloads a model from alphacephei.com on first use; Mk1 must not rely on that first-run external download. If retained, models must be included or provisioned locally with verified licenses and checksums.

## 4. Gateway and HOME-CORE services

Proposed logical services:
- Ollama: local model inference, private container network only; never expose its API to the phone or LAN directly.
- `orbit-gateway`: one authenticated API for phone clients; profile authorization; prompt/context assembly; rate and request limits; streaming response; safe tool dispatch.
- Retrieval: introduce only after profile-bound access-control tests pass. Do not put all family documents in one shared index.
- Model: begin with Qwen3 1.7B as a feasibility benchmark on the Ryzen 5 3500U host; benchmark latency, memory and thermal behaviour before considering a larger model. Do not claim performance until measured.

HOME-CORE hardware is an HP 15s-eq0017nw with Ryzen 5 3500U, integrated Vega graphics and originally 8 GB RAM; an extra 8 GB module was ordered. Verify installed RAM, free memory, storage, OS and ZimaOS app availability before deployment. Samsung T7 is mounted but exact mount point/filesystem/role must be checked before placing model or application data there.

Use ZimaOS-native application/storage management wherever practical. Do not alter current family storage, accounts, firewall or existing apps as part of the ORBIT baseline.

## 5. Profiles and authorization

Initial profiles: `aleksander`, `olenka`, `guest`.
- Profile selection is manual or explicitly confirmed by voice.
- Never infer identity from face recognition.
- Each profile has a distinct conversation namespace and memory partition.
- Guest has no persistent personal memory by default.
- Shared knowledge is limited to documents explicitly approved for shared use.
- Individual folders and memory must not be visible to another profile.
- Gateway authorizes every retrieval and tool request; Android UI profile selection alone is not a security boundary.

## 6. Privacy and security

- No cloud AI API or third-party inference.
- No public port forwarding for the gateway.
- Use authenticated HTTPS on the home LAN; do not ship a trust-all certificate handler.
- Pairing secret/device token stored with Android Keystore.
- Never put model server credentials, admin credentials or tokens in source control or logs.
- Gateway must not grant the model a shell, unrestricted Docker socket or root access.
- Any future administrative tool is allowlisted, typed, least-privilege, audited and requires explicit user confirmation for state-changing operations.
- Audio is transient; do not persist raw recordings by default.
- Camera processing stays on device; no face identification.
- Listening state must be visible. Privacy mode must stop microphone capture and camera processing, not just hide the indicator.
- Disable cloud integrations and background update/model-download checks in Mk1.
- Verify with WAN disconnected while LAN remains connected. Also inspect app/network logs and DNS/connection attempts to establish that no hidden external dependencies remain.

## 7. Physical design

- Landscape phone cradle, OLED black front, cyan/ice-blue eyes.
- Three-piece ASA enclosure: cradle, bezel and weighted base.
- Removable rear/service panel; cable routing; silicone contact pads.
- Ventilation and clearance around the phone; do not compress, enclose tightly or bypass the internal battery.
- USB-C, power/volume buttons, cameras, microphone and speaker remain accessible.
- Screen brightness and OLED burn-in mitigation.
- Measure the physical handset with calipers before CAD; nominal product dimensions are not the enclosure design datum.
- If the battery is swollen, hot or abnormal, stop and replace professionally before enclosure use.

## 8. Milestones and acceptance gates

M0 — Baseline and audit:
- Fork preserved; dedicated branch used.
- Build environment and repository CI understood.
- HOME-CORE read-only audit collected before server deployment.

M1 — Phone visual proof:
- Build installs on SM-G781B / Android 13.
- Eyes render in landscape, touch interactions work, no Gemini key/setup appears.

M2 — Local voice:
- Push-to-talk capture works.
- Offline STT and offline TTS work with WAN disabled.
- Raw audio never leaves device.

M3 — Gateway conversation:
- Phone pairs with gateway over private LAN.
- Streaming text response and local TTS work.
- Gateway does not expose Ollama directly.

M4 — Profile isolation:
- Aleksander, Oleńka and Guest cannot read each other's private memory or private source documents.
- Shared documents only appear when explicitly approved.
- Negative authorization tests pass.

M5 — Offline/privacy:
- Complete conversational path works with WAN disconnected.
- No cloud AI, external inference, auto model downloads or external integrations.
- Privacy mode demonstrably disables camera and microphone capture.

M6 — Physical Mk1:
- ASA enclosure fits measured phone.
- Thermal behaviour acceptable under sustained operation.
- Charging, audio, camera and buttons remain accessible.
- Internal battery is unmodified and protected.

M7 — Mk2 planning:
- Separate design for 2-DOF movement, ESP32, servo power and mechanical safety. No Mk2 electronics included in Mk1.

## 9. Development rules

- Keep changes small and buildable; do not delete Gemini code until all call sites and dependencies are migrated.
- Run unit tests, Android lint and an SM-G781B device smoke test for relevant changes.
- Add tests for gateway protocol, token handling, profile authorization and privacy state transitions.
- Record every model artifact's licence and checksum.
- Do not deploy server services until a read-only HOME-CORE audit confirms available RAM, mounts, ZimaOS version and current container/app state.
- Never make claims that an item works until verified on the actual device or HOME-CORE host.
