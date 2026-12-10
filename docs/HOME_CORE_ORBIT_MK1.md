# HOME-CORE ORBIT Mk1 — implementation specification

Status: implementation baseline for the dedicated HOME-CORE ORBIT repository.
Target device: Samsung Galaxy S20 FE 5G, model SM-G781B, Android 13, 6 GB RAM.
Power: USB-C mains with the original internal battery retained as short-duration backup.
Audio: original phone microphone and speaker.
Form: stationary landscape desk companion; motorized neck explicitly deferred to Mk2.
AI locality: all inference, speech processing, embeddings and memory remain on HOME-CORE or the phone. No cloud AI APIs. A narrowly scoped weather collector may request forecast data from an external weather provider; ORBIT itself never contacts that provider.

## 1. Goals and non-goals

Mk1 preserves Orbit's existing holographic eyes, expression system, basic touch interaction and local camera-based presence/face tracking, without identifying people.

Mk1 replaces the Gemini Live conversation path with a private HOME-CORE gateway. The phone must not connect directly to Ollama. The gateway authenticates the device and profile, applies authorization, manages conversation context and streams model output back to the phone.

Mk1 begins with push-to-talk. Always-on wake-word operation is a later acceptance item after stable push-to-talk, local STT and local TTS are validated.

Not included in Mk1: servos, ESP32, remote camera streaming, cloud AI APIs, internet search, third-party radio/music integrations, facial identity recognition, public inbound access, or autonomous unrestricted server administration.

## 2. Verified hardware and storage baseline

- Host: HP 15s-eq0017nw; AMD Ryzen 5 3500U; 4 cores / 8 threads; integrated Radeon Vega graphics; no dedicated AI GPU confirmed.
- OS: ZimaOS v1.8.1, x86-64.
- RAM: 16 GiB installed as two matching Hynix 8 GiB DDR4-2667 modules; configured speed 2400 MT/s; ZimaOS reported approximately 13 GiB usable.
- Internal NVMe: `/DATA` on the 476.9 GB Samsung NVMe; approximately 450 GB free at audit time.
- Samsung T7 Shield: ext4 label `FAMILY-DATA`, mounted at `/media/FAMILY-DATA`; approximately 870 GB free at audit time. This is family data storage and must not be used for ORBIT models, database or application data.
- Toshiba HDD: ext4 mounted at `/media/HOMECORE-BACKUP`; keep as a separate backup target, not a live ORBIT data directory.
- Docker Engine: 27.5.1, data root `/var/lib/docker`. At audit time, there were no containers, Compose projects, named volumes or non-default networks before ORBIT Ollama was installed.
- Current ORBIT Ollama deployment: container `homecore-orbit-ollama`, image `ollama/ollama:0.24.0`, persistent data at `/DATA/AppData/homecore-orbit/ollama`, attached to `homecore-orbit-private`, with no host-published port. Qwen3 1.7B has been downloaded; inference benchmark remains pending.

Use the internal NVMe for ORBIT application data, models and databases under `/DATA/AppData/homecore-orbit/`. Never put ORBIT data under `/DATA/.media/FAMILY-DATA`, `/media/FAMILY-DATA`, or the backup disk's live mount.

Use ZimaOS-native application/storage management wherever practical. Do not alter current family storage, accounts, firewall or existing family services as part of ORBIT.

## 3. Phone app adaptation

The upstream Orbit app currently uses application ID `io.github.dinosaurmike.orbit` and namespace `com.example.companion2`. Preserve identity until an explicit migration plan exists; changing it affects install/update behaviour.

Introduce a new gateway client and conversation controller instead of rewriting the large GeminiLive implementation in one commit.

Proposed responsibilities:
- `HomeCoreGateway.kt`: authenticated private-LAN HTTP(S) streaming client; connection state; bounded timeouts; cancellation; typed error handling.
- `OrbitConversation.kt`: turn lifecycle, transcript/caption events, expression events and local tool dispatch.
- `LocalSpeechInput.kt`: push-to-talk capture and local offline STT interface.
- `LocalSpeechOutput.kt`: offline TTS interface; audio lifecycle and interruption.
- `OrbitProfile.kt`: manually selected profile identifier and display name; no face-based identity.
- `PrivacyController.kt`: microphone/camera state, clear listening indicator and explicit privacy-mode shutdown.
- `OrbitEndpointSettings.kt`: LAN gateway URL and device pairing/token enrollment; secret stored through Android Keystore.

Retain existing visual rendering files and expression vocabulary. Remove or disable Gemini-specific code, API-key settings and cloud-backed integrations from the Mk1 build only after a complete dependency and call-site audit. Do not leave a dormant fallback that can silently call Google.

## 4. Speech and audio

Initial interaction:
1. User taps the eyes / talk control.
2. Phone captures audio locally.
3. Offline STT converts audio to text locally.
4. Only recognized text is sent to HOME-CORE over authenticated LAN.
5. The gateway streams text/events from Ollama.
6. Phone performs local TTS and animates eyes from typed status/expression events.

No raw audio is sent to HOME-CORE or anywhere else in the first iteration. Use bundled or deliberately provisioned, licensed offline STT/TTS models. Before selecting model artifacts, document model source, license, language coverage, download size and runtime compatibility. Verify checksums. Do not silently download models at runtime.

Wake word is deferred until the text/voice loop works. The upstream repository includes an ONNX-based fast ear and a Vosk path that can download a model at first use; Mk1 must not rely on hidden first-run external downloads.

## 5. Gateway and local AI services

Proposed logical services:
- Ollama: local model inference; no host-published API port. Keep it on a dedicated Docker network. After model downloads are complete, restrict its outbound network access unless a deliberate model update is being performed.
- `orbit-gateway`: authenticated API for phone clients; profile authorization; prompt/context assembly; rate and request limits; streaming response; safe tool dispatch. Publish only the gateway's required LAN-facing port, restrict it to the trusted LAN, and use authenticated TLS.
- Retrieval: introduce only after profile-bound access-control tests pass. Do not put all family documents in one shared index.
- Model: begin with Qwen3 1.7B; measure latency, RAM, CPU and thermal behaviour before considering a larger model. Do not claim performance until measured.

Never expose Ollama directly to the LAN or internet. The gateway must not grant the model a shell, unrestricted Docker socket or root access. Future administrative tools must be allowlisted, typed, least-privilege, audited and require explicit user confirmation for state-changing operations.

## 6. Profiles and authorization

Initial profiles: `aleksander`, `olenka`, `guest`.
- Profile selection is manual or explicitly confirmed by voice.
- Never infer identity from face recognition.
- Each profile has a distinct conversation namespace and memory partition.
- Guest has no persistent personal memory by default.
- Shared knowledge is limited to documents explicitly approved for shared use.
- Individual folders and memory must not be visible to another profile.
- Gateway authorizes every retrieval and tool request; Android UI profile selection alone is not a security boundary.

## 7. Privacy and security

- No cloud AI API or third-party inference.
- No public port forwarding for the gateway or weather service.
- Use authenticated HTTPS on the home LAN; do not ship a trust-all certificate handler.
- Pairing secret/device token stored with Android Keystore.
- Never put model server credentials, admin credentials or tokens in source control or logs.
- Audio is transient; do not persist raw recordings by default.
- Camera processing stays on device; no face identification.
- Listening state must be visible. Privacy mode must stop microphone capture and camera processing, not just hide the indicator.
- Disable cloud integrations and background update/model-download checks in Mk1.
- Verify with WAN disconnected while LAN remains connected. Inspect app/network logs and DNS/connection attempts to establish that no hidden external dependencies remain.
- Weather is a narrow exception for data acquisition: only the dedicated HOME-CORE weather collector may contact its configured forecast provider. It sends a fixed home-location request, never conversation text, audio, profile data or documents. ORBIT Android and the ORBIT gateway receive cached normalized weather only from the local weather service.

## 8. Physical design

- Landscape phone cradle, OLED black front, cyan/ice-blue eyes.
- Three-piece ASA enclosure: cradle, bezel and weighted base.
- Removable rear/service panel; cable routing; silicone contact pads.
- Ventilation and clearance around the phone; do not compress, enclose tightly or bypass the internal battery.
- USB-C, power/volume buttons, cameras, microphone and speaker remain accessible.
- Screen brightness and OLED burn-in mitigation.
- Measure the physical handset with calipers before CAD; nominal product dimensions are not the enclosure design datum.
- If the battery is swollen, hot or abnormal, stop use and have it replaced professionally before enclosure use.

## 9. Skills architecture and roadmap

Skills are capabilities exposed through the authenticated HOME-CORE gateway. Each skill has a narrow API, explicit data ownership, authorization rules and tests. The language model may request skill actions, but it does not receive unrestricted filesystem, database, network or shell access.

### W0 — HOME-CORE Weather Service (must precede ORBIT Weather Skill)

Deploy a dedicated weather collector on HOME-CORE before implementing ORBIT's weather feature:
- First check whether the installed ZimaOS v1.8.1 provides a supported local weather API or an installed weather app with a documented local endpoint. Verify the endpoint, authentication and response shape on this actual host; do not assume a newer CasaOS/ReCasaOS endpoint exists in this build.
- If no supported local service exists, install a lightweight dedicated weather collector as a ZimaOS-managed app. Do not install a full home automation platform solely for weather.
- The collector is the only ORBIT-related component permitted to contact the configured external weather provider.
- Fetch forecasts for a manually configured home location; normalize to a small local schema; cache current conditions and forecasts on internal NVMe under `/DATA/AppData/homecore-orbit/`.
- Store provider, retrieval time, forecast period and freshness/staleness metadata.
- Refresh conservatively, initially every 30–60 minutes. Serve the latest cache when WAN/provider is unavailable and clearly state its age.
- The collector must not receive conversation text, voice, family profile data or documents.
- Keep upstream access separate from Ollama and the ORBIT gateway. No public inbound port is required.

### W1 — Gateway weather adapter

- Add a narrowly scoped gateway adapter that reads cached weather data over a private Docker network.
- Return only needed fields: conditions, temperature, precipitation probability/amount, wind, forecast period and freshness metadata.
- Do not proxy arbitrary URLs or expose a general-purpose internet fetch tool.
- Configure the home location on HOME-CORE, not through arbitrary chat prompts.

### W2 — ORBIT Weather Skill

Only after W0 and W1 are verified:
- Support current conditions, hourly forecast, tomorrow and morning briefing.
- ORBIT calls only the authenticated HOME-CORE gateway endpoint; the Android app has no direct weather-provider integration.
- Display forecast update time and explain stale/unavailable data.
- Continue serving cached information while WAN is disconnected.

### C0 — Cookbook Skill

- Local recipe library with structured records: title, ingredients, quantities, servings, preparation steps, time, tags, source and notes.
- Search and filter recipes; scale servings; suggest substitutions with clear uncertainty; distinguish saved/verified recipes from AI-generated suggestions.
- Family-shared recipes are explicitly shared; personal recipe notes remain profile-private.
- Add meal plans and shopping lists.
- Add hands-free cooking mode with one instruction at a time and local timers.
- Store data on internal NVMe, separate from `FAMILY-DATA`.

### S0 — Spanish Tutor Skill

- Personal learning module, initially CEFR A1, with progressive lessons in vocabulary, pronunciation, grammar and everyday conversation.
- Local vocabulary/review database, quizzes, spaced repetition, lesson history and progress tracking.
- Practice situations include introductions, café/restaurant, shopping, family, daily routine, directions and travel.
- Start with text lessons and quizzes; add offline Spanish STT/TTS and pronunciation feedback after the local speech pipeline is stable.
- Use recognition feedback for intelligibility and missing words; do not claim precise accent scoring without a validated phonetic assessment system.
- Spanish learning history belongs to the selected personal profile and is not shared with other family members by default.
- Document curriculum sources and licenses for any bundled learning content or speech models.

### Skills integration and order

1. Complete local model and gateway foundations.
2. W0: install and verify HOME-CORE Weather Service.
3. W1: gateway weather adapter.
4. W2: ORBIT Weather Skill.
5. C0: Cookbook Skill.
6. S0: Spanish Tutor text curriculum, then voice/pronunciation support.
7. Add other skills only through the same narrow, permission-checked interface.

## 10. Milestones and acceptance gates

M0 — Baseline and audit:
- Dedicated repository and `home-core-orbit-mk1` branch established.
- Build environment and repository CI understood.
- HOME-CORE read-only audit collected before server deployment.

M1 — Local model:
- Qwen3 1.7B answers a controlled test prompt through local Ollama.
- Record cold-start and warm response time, memory use, CPU load and temperature.
- Confirm requests work without cloud AI. Do not consider the benchmark complete until measurements are recorded.

M2 — Phone visual proof:
- Build installs on SM-G781B / Android 13.
- Eyes render in landscape, touch interactions work, no Gemini key/setup appears.

M3 — Local voice:
- Push-to-talk capture works.
- Offline STT and offline TTS work with WAN disabled.
- Raw audio never leaves device.

M4 — Gateway conversation:
- Phone pairs with gateway over private LAN.
- Streaming text response and local TTS work.
- Gateway does not expose Ollama directly.

M5 — Profile isolation:
- Aleksander, Oleńka and Guest cannot read each other's private memory or private source documents.
- Shared documents only appear when explicitly approved.
- Negative authorization tests pass.

M6 — Privacy/offline:
- Core conversation works with WAN disconnected.
- No cloud AI, external inference or hidden model downloads.
- Privacy mode demonstrably disables camera and microphone capture.

M7 — Weather service and skill:
- W0 collector fetches and caches forecast data on HOME-CORE.
- ORBIT accesses weather only through the local authenticated gateway.
- Cached forecasts remain readable without WAN; staleness is visible.
- Collector sends no conversation or personal-profile data upstream.

M8 — Additional skills:
- Cookbook records, sharing boundaries, serving scaling and timers tested.
- Spanish A1 lessons, local progress records and profile separation tested.
- Offline voice practice tested before pronunciation feature is accepted.

M9 — Physical Mk1:
- ASA enclosure fits measured phone.
- Thermal behaviour acceptable under sustained operation.
- Charging, audio, camera and buttons remain accessible.
- Internal battery is unmodified and protected.

M10 — Mk2 planning:
- Separate design for 2-DOF movement, ESP32, servo power and mechanical safety. No Mk2 electronics included in Mk1.

## 11. Development rules

- Keep changes small and buildable; do not delete Gemini code until all call sites and dependencies are migrated.
- Run unit tests, Android lint and an SM-G781B device smoke test for relevant changes.
- Add tests for gateway protocol, token handling, profile authorization and privacy state transitions.
- Record every model and speech artifact's license and checksum.
- Do not deploy server services until a read-only audit confirms available RAM, mounts, ZimaOS version and current container/app state.
- Never make claims that an item works until verified on the actual device or HOME-CORE host.
