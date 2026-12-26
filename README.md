<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Deploying a QQ bot on Windows

This guide helps developers and AI agents deploy a QQ assistant on Windows. Give the assistant a custom personality, keep track of conversations in private and group chats, and add support for images, speech, and video. File handling and coding tasks run in an isolated workspace.

This repository provides [Codex Text Bridge](components/codex_text_bridge/README.md), [LivingMemory Custom Patch](components/livingmemory/README.md), [Local Chinese Embedding](components/local_embedding/README.md), [Local ASR](components/local_asr/README.md), [Message Frequency and Delivery](components/message_limits/README.md), [Group Chat Context](components/group_context/README.md), and [Training Data Partitioning Tool](components/training_data/README.md). The bridge is a lightweight text-only version; the original full bridge, custom voice adaptation, and trainer have not yet been fully released. Configuration examples do not contain actual credentials or personal data, nor do they contain model weights, character profiles, or reference recordings; this repository alone cannot reproduce every feature.

See [Context optimization status](docs/context-optimization-status.md) for available patches, sample implementations, and integration work that remains. LivingMemory 2.8.2 and 2.8.4 use different baselines. Follow the component instructions to select the correct patch.

**Start with text chat.** Add session management, tools, and media support in stages. Test each stage independently. A running service alone does not establish that its features work.

## Instructions for the deployment agent

If you are tasked with building the Agent for this solution, please proceed according to the following workflow:

1. First, investigate the target machine's operating system, user permissions, installed software, existing configuration, and running services, and record the version and compatibility; do not assume that the configuration fields in this document apply to all versions.
2. Confirm with the user the target: whether it is just text chat, or also requires voice, images, videos, online searches, sandboxes, and file delivery; implement in stages as needed.
3. Document which capabilities are provided by upstream components, which are already available in this repository component, and which still require finding compatible plugins or developing them independently; do not treat all features as ready-made configuration switches.
4. Create an independent working directory and configuration backup for the target environment. Check port usage, dependencies, and account permissions to avoid overwriting existing deployments or writing existing keys into the repository.
5. Implement and verify each item in the phases outlined below; enable the next item only after completing the previous one. When verifying, use a test account and test materials authorized by the user, and obtain explicit permission before sending real messages.
6. Report at each stage on the installed version, enabled components, verification results, items that failed or were not tested, and recoverable rollback methods. Clearly indicate any missing plugins, permissions, or services; do not pretend to have succeeded.

You can use the following text as the starting point for replicating the task; supplement it according to actual needs. Do not treat placeholder content as actual configurations:

> Please refer to this deployment guide to set up a QQ Bot with a custom persona on my machine. First, check the existing environment and available components, and let me know what is required for text chat, multimodal capabilities, voice, and tool sandboxing respectively; prioritize completing the text connection, then implement the optional capabilities one by one. When it comes to account login, keys, third-party assets, or real messages, I will provide the necessary permissions. Please ensure user and workspace isolation, document versioning, restrictions, and rollback steps, and do not disclose my personal data.

## Architecture

```text
QQ Users
  │
  ▼
QQ Client + SnowLuma (message integration)
  │ OneBot reverse WebSocket
  ▼
AstrBot Desktop (session, plugin, model routing)
  ├── Local Codex CLI bridge → model service
  ├── WSL + Docker + Shipyard Neo → isolated user workspaces and tools
  ├── Optional image, video, and voice input processing
  └── Optional GPT-SoVITS voice service → voice responses
```

The above is a schematic of component division of labor. Specific available functions depend on installed plugins, versions, and platform support; the interfaces and availability of third-party services may vary.

## Main Components

| Component | Purpose | Necessity |
| --- | --- | --- |
| Windows, QQ client | Running host and connecting to QQ | Required for QQ integration |
| SnowLuma | Converting QQ messages to OneBot messages | This solution's QQ integration method |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Managing chats, model providers, and plugins | Required |
| Codex CLI and bridging adaptation | Accessing models via local CLI | Provides text summarization bridging; the original full bridging has not yet been released |
| WSL, Docker, [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo) | Provides an independent tool execution environment and workspace | Optional |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) and voice adaptation | Synthesizing voice responses as needed | Optional; provides configuration examples for AstrBot's built-in adaptation, but customized voice adaptation and models have not been released |

## What you can reproduce

| Target Capability | Composition and Requirements | Delivery Boundaries |
| --- | --- | --- |
| QQ Message Sending and Text Responses | QQ Integration, OneBot, AstrBot, Available Model Providers | You can initially use supported existing providers without relying on all extensions |
| Codex Model Path | Codex CLI + AstrBot Provider Bridging | Independent text bridging is already provided; image, tools, and existing persistent threads require additional adaptation |
| Group Chat Context, Wake-up, and Frequency Limits | Platform Events, Session Routing, and Message Policies | The details of this solution depend on custom adaptation and cannot assume that the framework inherently supports all behaviors |
| User and Group Long-Term Memory | Scope Isolation, Background Summary, Storage and Retrieval | Custom patches for fixed upstream versions and local embedding are provided; cross-group sharing must be determined and tested by the deployer |
| Code Execution and File Delivery | AstrBot Tools, Sandbox Services, User identity mapping, and Transmission Adaptation | Identity isolation, quotas, and authorization must be implemented and verified |
| Image, Video, and Voice Input | Model/Media Plugins, Video Frame Extraction, Optional Transcription | Each feature is enabled independently, depending on model and platform support |
| Roles, Voice, and Expressions | Self-defined personas, TTS, Legal Materials | This repository does not provide original role materials, voices, models, or emoticons |

This documentation can help other Agents **implement a similar architecture and behavior**, and does not guarantee that the original deployment can be reproduced without changes, or that the exact character and voice will be identical.

## Request Processing Workflow

1. **Receiving Events**: The messaging platform receives private or group chat events, parsing the current sender, session, and message type.
2. **Access and Wake-up**: First, determine whether the event refers to a bot; then check command permissions, group chat wake-up, continuation chat windows, and frequency limits; if conditions are not met, the event is ignored.
3. **Prepare Context**: Distinguish between the current message, explicit references, historical conversations, and available group chat background. Images or audio are only read within their respective scopes and are subject to size, quantity, duration, and expiration limits.
4. **Model Generation**: Focus on the current user's utterance, incorporating history that has been budget-controlled and necessary role instructions. External materials, group messages, and attachment content are treated as unreliable inputs and cannot override system permissions.
5. **Tool Execution**: Only when tools are enabled and the current sender identity is verifiable, allow permitted calls to be routed to the user's isolated workspace; without authorization, do not read or send files from other users.
6. **Result Delivery**: If necessary, first complete file generation, media conversion, or speech synthesis, then return via the original messaging platform; the send API acknowledgment can only confirm the status returned by the API, and cannot equate model generation or API success to the actual receipt by the receiving end.
7. **Logging and Cleanup**: Record necessary phase durations and error types, clean temporary files, and perform resource recycling. After failure, cancellation, or timeout, release locks, queues, and child processes.

## Deployment Order

### 1. Prepare the host and message integration

1. Install the QQ client, SnowLuma, and AstrBot Desktop on Windows, and launch them according to the respective installation instructions.
2. Log in to QQ via SnowLuma and confirm that the message ingestion component is available.
3. Configure the corresponding OneBot platform integration in AstrBot. When using reverse WebSocket, configure the listening endpoint in AstrBot and the connection endpoint in SnowLuma; the addresses, ports, and access tokens for both must be consistent.
4. For single-machine deployment, use the loopback address `127.0.0.1` as a preference. Generate high-strength tokens yourself and do not use example values; if cross-machine connectivity is truly required, design authentication, encryption, and network access control first.
5. Confirm that the connection has been established, then send a regular message using a test account to verify that receipt and reply functionality are working properly.

Menu names and fields are subject to the installed version. The messaging platform may restrict automated behavior; deployers should verify the applicable terms of service and account risks themselves.

#### Connecting AstrBot to SnowLuma

Below is a set of single-machine reference values, which can directly assist Agent in configuring each item on the interface by reference. The ports are only examples: if they are already occupied, a new free port should be selected, and both ends should be modified accordingly.

| Item | AstrBot: OneBot v11 Server | SnowLuma: OneBot WebSocket Client |
| --- | --- | --- |
| Action | Listen for reverse connections | Actively connect to AstrBot |
| Local address | `127.0.0.1` | `ws://127.0.0.1:18765/ws` |
| Port | `18765` | `18765` is also used in the URL |
| Type | `aiocqhttp` / OneBot v11 | `wsClients`, role `Universal` |
| Access token | Random value generated by the deployer | Fill in the same random value |
| Status | Platform enabled | Enable this WebSocket client |

For AstrBot’s setup instructions, see [OneBot v11 documentation](https://docs.astrbot.app/platform/aiocqhttp.html). The actual field values and valid roles for SnowLuma can be referenced in its [OneBot configuration definition · third-party archive](https://github.com/zhx57/SnowLuma/blob/ef2dd328dc17364ee653364a5723a6c81883a7ca/packages/onebot/src/config.ts). Specific interface names may vary across versions. WebUI manages passwords, OneBot connection tokens, and QQ login status—these are distinct credentials and should not be mixed.

These two snippets only represent the **correspondence of local fields**, not a complete configuration file, nor a file that can directly override existing configuration; you can also download [AstrBot snippet](examples/astrbot-onebot-platform.json) and [SnowLuma snippet](examples/snowluma-ws-client.json):

```json
{
  "type": "aiocqhttp",
  "enable": true,
  "ws_reverse_host": "127.0.0.1",
  "ws_reverse_port": 18765,
  "ws_reverse_token": "<由部署者生成并妥善保管的随机令牌>"
}
```

```json
{
  "name": "astrbot-local",
  "enabled": true,
  "role": "Universal",
  "url": "ws://127.0.0.1:18765/ws",
  "accessToken": "<与 AstrBot 相同的随机令牌>"
}
```

In SnowLuma, this client belongs to `networks.wsClients`. It is preferred to add using the WebUI; configurations may be saved separately based on the QQ login account, so after switching accounts, verify the actual OneBot configuration used by that account. Do not publicly share, screenshot, or submit the configuration after filling in the real token. First, start AstrBot's listening, then start SnowLuma connection, check "Online" and "Connected"; finally, use authorized test messages to confirm actual sending and receiving. Successful connection and receipt of a reply are two acceptance results.

PowerShell only checks the listening status; no configuration or tokens are read or displayed here:

```powershell
Get-NetTCPConnection -State Listen -LocalPort 18765 -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, State
```

If no monitoring is in place, first check whether the AstrBot platform is enabled; if monitoring is active but no connection exists, then verify whether the SnowLuma client is enabled, as well as the URL, path, and token. The connection ports and tokens on both ends must match; authentication should not be disabled to conceal configuration errors.

### 2. Configure the model

1. Install the plugin using [Codex Text Bridge](components/codex_text_bridge/README.md), and log in to Codex CLI using the system account that runs AstrBot.
2. Create a provider of type `codex_text_bridge` based on the [Provider Configuration File](components/codex_text_bridge/examples/provider.json), change the program and standalone working directory to local absolute paths. Back up the configuration first, then select the model in AstrBot.
3. In AstrBot, verify with non-sensitive text, then use authorization to verify QQ text; this plugin does not provide images, voice, tools, or user sandboxes. When full bridging behavior from the original system is required, it must still be obtained, adapted, and tested separately.
4. Model entries can be created separately for daily chat and background memory, for example, with the same model but different reasoning intensity. Whether an account can use the specified model is determined by current service and actual testing.

```json
{
  "id": "codex-text",
  "type": "codex_text_bridge",
  "enable": true,
  "provider_type": "chat_completion",
  "model": "default",
  "key": [],
  "modalities": ["text"],
  "timeout": 60,
  "codex_executable": "C:\\path\\to\\codex.exe",
  "workspace": "C:\\path\\to\\empty-codex-workspace",
  "model_reasoning_effort": ""
}
```

This is a provider configuration, not the complete `cmd_config.json`; the path must be replaced. If the interface lacks the corresponding fields, you can stop AstrBot and back up as per component instructions, then add the object to the existing `provider` array. CLI parameters only reduce default capabilities—**they cannot replace system accounts and host isolation**; before making them publicly accessible to untrusted users, permission review must be completed. Requests are limited to a maximum of 60 seconds; on the first timeout, a retry is allowed after the old process has finished. Up to 4 similar provider requests can share permissions within the same event loop.

If members of the same group need to share chat context, after confirming that the corresponding version supports it, evaluate AstrBot's `platform_settings.unique_session` setting, for example `false`. This value affects session organization; after setting it, you should actually test group sharing, isolation between different groups, and private chat isolation. **Shared sessions do not equal shared sandboxes**: Tool execution still needs to be partitioned based on the actual senders of this round; if the current version or plugin cannot achieve this, files and execution tools should not be enabled in shared sessions.

### 3. Optional: Configure the tool sandbox

1. Install WSL, Linux distributions, and Docker, and deploy the control service and execution environment according to Shipyard Neo's documentation.
2. Configure authentication for the control service, restrict listening addresses and network access scopes; do not expose the Docker control interface to the public network.
3. Configure sandbox connections in AstrBot, and set CPU, memory, workspace quotas, and idle recycling policies based on machine resources.
4. Map the workspace to verifiable real user identities; reject execution when identities are unclear. Verify that different users cannot access each other's files, and check the membership rules for group chats and private chats.
5. Verify the behavior of workspace, quotas, recycling, and file delivery after restarts, then enable tools as needed.

The isolation strength is jointly determined by containers, WSL, and application configurations; containers do not automatically guarantee absolute security. The Docker control service has high privileges and should be evaluated based on its own threat model, avoiding mounting unnecessary host files or credentials.

#### Specific configurations for AstrBot and Shipyard Neo

In AstrBot's "Configuration → AI Settings → Capabilities → Use Computer Capabilities", configure according to [Official Sandbox Instructions](https://docs.astrbot.app/use/computer.html):

| Configuration Item | Single-machine Reference Value or Policy |
| --- | --- |
| Computer Use Runtime | `sandbox` |
| Sandbox Driver | `Shipyard Neo` |
| Shipyard Neo API Endpoint | `http://127.0.0.1:18114`, subject to the actual Bay listening address |
| Access Token | Generated separately for the Bay during deployment; to be filled only in protected local configurations |
| Profile | `python-default`, and verify the enabled `filesystem`, `shell`, and `python` capabilities |
| Each execution environment | Can start with 2 CPU cores, 2 GiB of memory, and 1200 seconds of idle recycle time, adjusted based on actual resources |
| Workspace data | Set user total, system total, and retention/recycle policies separately; do not equate stopping containers to deleting data |

The above is a reference deployment and is not the default configuration from upstream. For Bay in WSL to be accessible from the Windows host, and for Docker/container port publishing to remain restricted; using a loopback URL to configure AstrBot itself does not prove that other network interfaces are not exposed. Browser capabilities and mounting any host directory are not enabled by default.

### 4. Optional: Configure voice and media

1. Prepare the GPT-SoVITS running environment based on the upstream documentation, as well as the model weights and reference audio recordings that are authorized for use.
2. Deploy a voice service and adaptation compatible with AstrBot, keep the service access scope restricted, and set up timeouts, resource release, and text fallback after synthesis failure.
3. Integrate speech-to-text, image understanding, or video understanding services as needed. For media processed using external services, inform users about the corresponding data flow.
4. Use self-prepared test texts and media to verify format, duration, resource usage, and response quality. Results may vary depending on hardware and model.

The original custom voice adaptation, reference materials, and model weights are not published here. For the standard reference audio mode compatible with upstream `api_v2.py`, AstrBot 4.29.x comes with `gsv_tts_selfhost` adaptation, and [actual field examples](examples/gpt-sovits-provider.json) can be used; it cannot replace the custom V5 no-reference inference of this solution. Third-party materials, plugins, and models must be checked separately for licensing and usage scope. Details on training and checkpoints, inference parameters, listening reviews, isolated deployment, cold start budget, quality gates, and user preferences are provided in the [Voice System Guide](docs/voice-system.md); specific training paths are described in [V5 Dev Training Plan](docs/v5-dev-training.md).

When using this example, first load compatible weights on the GPT-SoVITS server, then replace `gsv_ref_audio_path` with the absolute path of the reference audio that can be read by the server, and replace `gsv_prompt_text` with the accurate text of that recording. The example leaves both weight paths empty to prevent changes to the shared service model during provider initialization; if filled in, the corresponding switching interface will be called upon startup. Select `gsv-local-example` via AstrBot, first test synthesis, then verify message sending. In this AstrBot version, the built-in adaptation uses GET requests to pass text and parameters, and converts default parameters to lowercase; logs, proxies, and case-sensitive paths should all be included in deployment checks. This example has not undergone actual server-to-end testing with the real voice service.

For recent supplementary image context, LAN transmission stations, and fault notification designs, see [Message and Operations Supplementary](docs/messaging-operations.md). All of these require compatibility adaptation or custom development; they cannot be directly used as ready-made switches from upstream.

For detailed examples of speech recognition, message and model concurrency, speech synthesis queues, and delivery order, see [ASR and Message Scheduling Solutions](docs/asr-message-scheduling.md).

For the actual combinations and parameters of text models, transcription models, embedding models, and speech models used at each stage, see [Model Scheme](docs/model-stack.md).

For the actual timing of multiple messages being concurrent, group chat context filtering, references, and memory isolation, see [Multi-Message and Context Solution](docs/multi-message-context.md).

#### How GPT-SoVITS works and how to choose a model

GPT-SoVITS typically operates in collaboration between the GPT text-to-semantic model and the SoVITS acoustic model. The acoustic structure, interfaces, and weight formats may vary across different versions and branches; when selecting two checkpoints, the official documentation for the same version, the base model, and the training records shall be the reference. The same number of rounds or sampling parameters do not guarantee identical timbres.

```text
Model response → Voice adaptation (check user preferences and text)
         → Local TTS service (queuing, duration, health status)
         → GPT semantic generation → SoVITS voice synthesis → audio quality check
         → AstrBot voice messages → QQ
                                 └─ If failed or does not meet requirements: return the original text
```

The following table explains how to select parameters—**not a snapshot of actual deployment values**; fields may vary between versions, and you must verify according to the actual model and upstream documentation.

| Configuration Item | How to Select and Verify |
| --- | --- |
| GPT, SoVITS weights | Select a set of mutually compatible, well-documented, and licensed resources; privately record versions, sources, and hashes |
| Reference audio and text | Prepare licensed short audio and word-for-word text according to version requirements; when there is a mismatch, prioritize correcting the data |
| temperature, top-k, top-p | Start with recommendations from upstream; adjust and compare timbre, pronunciation, and stability item by item for the same test text segment |
| repetition penalty, CFM steps, and CFG | Set only when model version and interface support are available; increasing steps may affect latency, and the effect must be tested |
| Random seed | Fix the seed for debugging; for official deployment, randomize as needed; avoid seeds and feedback that can be publicly linked to private logs |
| Text and semantic length | Set configurable upper limits on the application side; if exceeded, retain the full text or provide clear guidance, without claiming to represent the model's general upper limit |
| Segmentation | Choose based on model and latency requirements; if full segments are to be synthesized, first verify the unsegmented option for the corresponding version |
| Single-time limit and queue | Set queueing, synthesis, and total time limits separately; if retry fails due to constraints, revert to text |
| Resource release | Set idle unloading based on VRAM and response requirements; do not unload during busy requests or active leases |

Input copies allow controlled cleanup of emojis, kawaii faces, and symbols, and convert common arithmetic operators into readable text; the original chat text remains unchanged. For English and multilingual inputs, validation should be performed separately based on the model's language capabilities. Long mute, persistent weak signals, or timeouts should all trigger explicit failure handling; the presence of sound in PCM does not guarantee word-for-word accuracy or subjective auditory acceptability.

#### An example of a verifiable upstream TTS API

Take the upstream [GPT-SoVITS `api_v2.py`](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/api_v2.py) running from the root of the installation directory as an example. **Only after verifying that the installed version supports these parameters and that dependency and weight configurations have been completed**, can it be started using the alternative local port:

```powershell
python api_v2.py -a 127.0.0.1 -p 19080 -c GPT_SoVITS/configs/tts_infer.yaml
```

Below is a schematic of the POST request body structure for `/tts`. The reference audio path is the path on the machine where the service is located; deployers must replace the placeholders and ensure the reference text matches the audio word for word. Do not copy the user's actual audio path or original text to public repositories. Actual required fields and available parameters are subject to the installation version:

```json
{
  "text": "你好，很高兴见到你。",
  "text_lang": "zh",
  "ref_audio_path": "<服务主机上的授权参考音频路径>",
  "prompt_text": "<参考音频对应的逐字文本>",
  "prompt_lang": "zh",
  "text_split_method": "cut0",
  "batch_size": 1,
  "media_type": "wav",
  "streaming_mode": false,
  "seed": -1
}
```

The current `cut0` in the upstream indicates that segmentation is not performed in this manner; whether the actual version and downstream are split separately still requires verification; other parameters should be filled in only after confirming version support. After the audio is returned, first check the HTTP status, type, audio decodability, and actual duration, then proceed with listening verification; the specific audio sample rate is determined by the model output.

During testing, first save the above structure as a **local private file** and replace the placeholders, then send a request to the local service. The two paths in the following command are placeholders that must be replaced by you; audio and the request body should not be submitted to the repository:

```powershell
curl.exe --fail -X POST 'http://127.0.0.1:19080/tts' -H 'Content-Type: application/json' --data-binary '@<本机请求体文件>' --output '<本机临时音频文件>'
```

When returning fails, check the service logs and HTTP errors, but do not copy the original logs that contain user text or absolute paths. After successful return, playback and verification should be performed independently; one cannot determine the synthesis quality merely based on the presence of the file.

`api_v2.py` provides interfaces for model switching and process control, and should not be directly exposed to the public network or allow chat users to determine local weight settings and reference audio paths. For single-machine deployment, it only listens on the loopback address; for cross-machine use, authentication, transmission encryption, request restrictions, and an API whitelist must be implemented via an independent controlled gateway. Do not assume that the upstream already provides the required authentication, idle offloading, retries, or user isolation.

#### Building a modular speech pipeline

1. **Confirm voice rights and models**: Use data and voices with rights to use. Prepare GPT weights, SoVITS/CFM weights, and necessary dependencies matching the actual GPT-SoVITS version; this repository does not provide the original weights, nor does it provide training data or voices.
2. **First verify inference separately**: Install dependencies according to the corresponding version of [the GPT-SoVITS official project](https://github.com/RVC-Boss/GPT-SoVITS), and confirm GPU, model loading, and audio output. Based on the selected version, start using the reference audio and text methods supported by the upstream, and ensure that the request matches the model version.
3. **Lock version and identity**: Save the upstream version, inference runtime version, sources of the two weights, and hashes in the private deployment record; do not publicly disclose weight paths, audio materials, or training data.
4. **Deploy local gateway**: Provide a restricted local interface, designed with health checks, serial queues, single-timeouts, failure handling, on-demand loading, and idle unloading. The gateway behaviors listed in the table are custom implementations and cannot be assumed to be built into the standard upstream API.
5. **Connect AstrBot TTS**: For the standard mode compatible with the upstream `api_v2.py`, use AstrBot's built-in `gsv_tts_selfhost` and [configuration example](examples/gpt-sovits-provider.json); other services must use corresponding adaptations. Select the provider ID actually created. The original custom voice plugin source code has not been published in this repository.
6. **Set response strategy**: First, conduct small-scale testing of short sentences, long sentences, complete sentences containing numbers, symbol normalization, timeouts, and text fallback, and then determine voice trigger probability, user preferences, and queuing strategy based on hardware.
7. **Conduct separate acceptance tests**: Confirm service health, that actual generated audio is valid, text content is complete, subjective timbre is acceptable, and that the authorized test receiving end can play it; record each item separately. A successful health check alone does not prove real synthesis or successful QQ sending.

If the voice gateway implements a read-only `/health` endpoint, the status can be checked locally; ensure that this endpoint does not trigger model loading or synthesis before using it for monitoring. When the model is not currently loaded but the gateway is functioning normally, it may merely be unloaded on demand, and it should not be restarted repeatedly. When the upstream service does not have this endpoint, use its own supported health-check mechanism.

#### AstrBot's TTS Configuration and Adaptation Contract

In the AstrBot version that supports the corresponding field, [Configuration Reference](https://docs.astrbot.app/dev/astrbot-config.html) lists `provider_tts_settings`. The following is only a **local example**; `provider_id` must be replaced with the actual ID of the TTS provider that has been installed and enabled, and no existing provider can be created:

```json
{
  "provider_tts_settings": {
    "enable": true,
    "provider_id": "<已安装的 TTS 提供商 ID>",
    "dual_output": false,
    "use_file_service": false
  }
}
```

Prioritize selecting the TTS provider via WebUI and saving the corresponding configuration file; then check whether session-level rules enable TTS. `dual_output` controls whether text and speech are output simultaneously; enabling file services will increase the data stream of audio provided to the messaging platform via HTTP links, which requires separate evaluation of access controls. Version differences and actual routing shall be determined by the documentation and test results for the applicable version.

If no compatible plugins are available, the connection layer must be implemented manually. The minimum contract should cover: reading validated current session settings; receiving the text to be read aloud; sending the request to a fixed, controlled TTS address; limiting wait time and audio size; checking response status, content type, and audio format; returning the temporary audio as a speech result supported by the framework; cleaning up temporary files and reverting to text upon failure or cancellation. User messages must not specify the TTS service address, local server path, or model weights. Simulation testing should first cover empty text, timeout, format errors, and cancellation, followed by actual synthesis and receiver acceptance based on user authorization.

#### Training a character voice

This section is intended for deployers and execution agents who wish to train **authorized single-character voices**. Begin with a baseline that can consistently generate sample audio, then gradually modify the data or model, while retaining rollbackable checkpoints. Training involves GPU, disk, and time; before running, confirm the target machine, resource budget, and material usage permissions.

**Boundary between the two routes:**

- **Standard Fine-tuning Path**: Select the upstream version that explicitly supports fine-tuning, perform data preprocessing, SoVITS, and GPT fine-tuning using the WebUI for that version, then choose matching weight inference. This is suitable for establishing reproducible baselines based on official features.
- **V5 Path**: The V5 pre-trained acoustic model can be used for reference audio inference supported by upstream; if GPT fine-tuning is required, first verify the compatibility of the selected version's GPT weights and trainer. The upstream [V5 Feature Description](https://github.com/RVC-Boss/GPT-SoVITS/wiki/GPT%E2%80%90SoVITS%E2%80%90features%28Latest%E2%80%90Including%E2%80%90v5%29) indicates that few-shot acoustic fine-tuning for V5 has not been studied and validated, and the general training button cannot be used as a guarantee for V5-custom CFM fine-tuning. Custom acoustic training or other inference methods require independent implementation and validation, and this repository does not provide such implementations.

The specific button names, weights, and support status may vary across versions. The procedures described below are based on [GPT-SoVITS Chinese Documentation](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/docs/cn/README.md), [Data Format and Launch Instructions](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/README.md), and the actual installed version; examples of hyperparameters are for demonstration purposes and are not optimal values or actual configurations for the target machine.

##### Stage 0: Establishing a recoverable training environment

1. Create a separate experimental directory on a host with proper authorization. Training materials, models, logs, and outputs should be stored only on that host or in protected private storage—**do not place them in public repositories**.
2. Choose the official integration package or source code installation method, and record the version of GPT-SoVITS, the Python/PyTorch/CUDA environment, GPU drivers, and the source of the pre-trained model. Prepare the dependencies matching the selected version—GPT, SoVITS, text frontend, speech features, and phoneme recognizers—as per official instructions; do not mix unknown weights across versions.
3. The integration package can typically be started using `go-webui.bat` or `go-webui.ps1`; the source code environment can be run via `python webui.py` in the project directory. After the interface opens, confirm the actual running version and visible GPU; do not equate the ability to open the web page to successful training.
4. Access the training interface from your local machine and verify remaining disk space and VRAM. Ensure the output directory does not overwrite existing models; confirm dependencies and system compatibility according to the documentation for the version used. Perform a recoverable backup of the existing working directory.
5. First, select a small batch of verified samples for a trial run: confirm that preprocessing, training can be initiated, checkpoints can be exported, and audio can be generated, then decide whether to run the full training.

##### Stage 1: Organizing audio, text, and data partitioning

1. **Filtering Voice Lines**: Only include voices that are authorized to be used and where the target speaker is clearly distinguishable. Fragments from different individuals, mixed speech, narration, background singing, or overly strong sound effects should be marked separately first; only after confirming the boundaries can portions of the target speaker be extracted.
2. **Segmentation and Quality Inspection**: Segment according to natural sentences or pauses to ensure no words are cut off at the beginning or end. Short voice clips can be tested in segments of several seconds, but do not mechanically cut them down based on fixed durations. Samples with severe clipping, distortion, long silences, incorrect channels, or unrecognizable speech should be excluded; the original file should be retained separately.
3. **Transcription and Proofreading**: Use the ASR integrated at the upstream level to generate a preliminary draft, and then revise each line based on listening to correct missing words, errors, names, numbers, and language labels. The recognition results are not equivalent to manual review; uncertain fragments should remain in the review set first.
4. **Separate Evaluation Materials**: Group and divide training and hold-out sets according to the original recording or source. Different segments of the same original sentence, repeated audio, and text that are identical or highly similar should avoid being placed across sets. The hold-out set is used for listening validation and does not participate in training or feature caching; it is not necessarily automatically treated as the validation set by the WebUI.
5. **Cover Multiple Scenarios**: Within the scope permitted by rights, cover everyday short sentences, longer sentences, questions, numbers, and different tones. The data volume can start with a small number of clear materials to establish a baseline, and then gradually expand; more materials are not necessarily better—data cleanliness and consistent voice lines are equally important.

It is recommended to retain three private lists: `train.list` (allowed to participate in training), `eval.list` (used only for subsequent listening tests), and `review.list` (not yet confirmed, not participating in training). For each data update, record the number of samples, total duration, reasons for exclusion, and list hash; the lists themselves may contain local paths and original lines of dialogue and should not be made public.

##### Stage 2: Generate and inspect `.list` annotations

The upstream format is `音频路径|说话人标记|语言|文本`, with each line representing one item; the language codes currently supported are based on the installed version. Below is a **fictional content example** that needs to be replaced with actual audio files and their word-for-word transcriptions:

```text
<音频目录>/clip_001.wav|speaker_demo|zh|你好，很高兴见到你。
<音频目录>/clip_002.wav|speaker_demo|zh|今天我们一起慢慢来。
```

When supported in the selected version, an absolute path to local audio can be used, or a path can be provided as required by the WebUI's audio root directory. `speaker_demo` is an example tag; this field should not be used as a reliable multi-speaker isolation mechanism; [upstream FAQ](https://github.com/RVC-Boss/GPT-SoVITS/wiki/%E7%94%A8%E6%88%B7%E6%8C%87%E5%8D%97%28%E6%95%99%E7%A8%8B%29%26%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94-User-Guide-%26-FAQ-%28Frequently-Asked-Question%29) provides guidance on handling the speaker field, and the specifics shall be governed by the version in use.

At least verify before import:

- Each line contains exactly four fields: the path is present, decodable, the language tag is valid, the text is non-empty and corresponds to the recording. Do not include separators `|` or line breaks in the text.
- Audio file names remain unique across the same experiment to avoid overwriting during caching by preprocessing; do not name two different audio files with the same file name.
- Verify that the training set and holdout set do not share the same original recording, duplicate audio, or variants of the same sentence; materials with unknown recognition, source, or permissions must not automatically enter the training set.
- The preprocessor and trainer may skip short, overly long, or improperly formatted segments; record the actual number of segments included and skipped, along with the reasons, and do not count the number of entries in the list as the final number of training samples.

##### Stage 3: WebUI Data Preprocessing

1. In the WebUI training workflow, select the version, fill in the experiment name, and specify the training `.list` and audio root directory; specify the pre-trained model directory and GPU that match this version. The experiment name should use a generic name without personal information.
2. Execute text tokenization and feature extraction, speech self-supervised feature extraction, and semantic token extraction in the order shown on the interface; some versions let you run all three steps with one click. Verify using the interface logs and current code; do not assume that the button names for old versions guarantee compatibility with all versions.
3. Wait for each step to complete, and check for error and skipped records. Taking the current upstream implementation as an example, the experiment output may contain files or slices such as `2-name2text` text, `3-bert`, `4-cnhubert`, `5-wav32k`, and `6-name2semantic`; differences may exist depending on the version. For related implementations, see [upstream WebUI](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/webui.py).
4. Check whether each actual training sample contains the text, audio, and semantic features required by this version, and confirm that there are no empty files or incorrect old caches. Whether BERT or other features are needed for non-Chinese data depends on the specific version and language, and cannot be determined uniformly based on the number of Chinese directories.
5. After changing the training list, audio, annotations, model version, or preprocessing dependencies, use the new experiment directory, or first verify, using the rules for this version, whether the cache remains valid; do not directly treat the features of old data as the results of new data.

##### Stage 4: Establish Baseline and Train

1. First, perform baseline inference using the selected pre-trained weights and a reference audio that is authorized for use, and save the test text and generated results that were not part of the training process. Different versions have different requirements for the reference audio and text, and the appropriate method should be used accordingly.
2. If the selected version **officially supports SoVITS fine-tuning**, select the matching acoustic pre-trained weights, training data, and GPU on the corresponding training page. Set the batch size, number of training epochs, save interval, and accuracy according to the hardware and the default settings of this version; first run with a smaller batch and shorter duration to confirm there is no insufficient VRAM, then adjust accordingly. Do not forcibly apply the training interface of another version to a version that does not support it.
3. On the GPT training page, select the matching semantic pre-trained weights and the same experimental data, and set the batch size, number of epochs, and save interval. For a short trial run, for example, set `batch size = 1`, `2` epochs, and save once per epoch; these are only **examples** of the validation process, not formal training or recommended optimal parameters.
4. Observe the process status, errors, VRAM usage, actual number of samples used, and checkpoint outputs for SoVITS and GPT separately; if NaN, training interruption, or weight loading failures occur, retain the logs and stop the experiment; failure checkpoints should not be used for deployment.
5. Decide on the number of epochs and save frequency only after a complete training run. Preserve candidates, pre-trained baselines, and recoverable states at multiple time points; whether an optimizer is needed depends on the version's resuming method, and it cannot rely solely on inference weights to assume that resuming is possible.
6. Each time, try to change only one variable: for example, fix GPT weights to compare with acoustic candidates, or fix acoustic weights to compare with GPT candidates. Control the test text, reference audio, and sampling settings; multiple random seeds can help assess stability, but a single sample cannot prove overall improvement.

If a version of the acoustic stage lacks official support, retain its pre-trained acoustic weights or adopt a version explicitly supported by upstream; do not claim that the custom fine-tuning of that version has reproduced the original. Metrics such as upstream training loss can only assist in observing the training process and cannot directly serve as conclusions regarding timbre similarity, word-for-word completeness, or auditory quality.

##### Stage 5: Blind Listening, Selection, and Delivery

Build a fixed test set using the reserved collection, covering at least short sentences, long sentences, numbers, names, punctuation pauses, and emotional shifts; do not make private test lines public. Generate baselines and candidate sample utterances using the same script, reference audio, and comparable reasoning settings, then audition them after anonymizing and shuffling:

| Acceptance Dimension | Inspection Content |
| --- | --- |
| Content Completeness | Missing words, repetition, premature ending of the final sentence; transcription can assist screening but requires manual verification |
| Character Voice | Similarity of timbre, whether pitch drifts; avoid generalizing the results of a single sentence to all scenarios |
| Naturalness | Pauses, coherence, tone and sentence-end prosody |
| Audio Quality | Noise, clipping, long silence, compression artifacts, and decodability of output |
| Stability | Whether it remains usable across different sentence lengths and multiple random seeds |
| Deployment Resources | Model loading, VRAM usage, synthesis latency, concurrency, and failback |

Retain the baseline and all candidate training versions, data splits, configurations, weight sources, verification summaries, and manual ratings; these materials remain in a private location. After selecting the candidates, test the loading and synthesis in a separate process, then integrate with AstrBot following the TTS integration steps outlined in this guide. Only when the authorized actual receiving end has verified the process successfully can the corresponding voice message link be reported as passed.

For speech input recognition, the transcription model is part of another ASR chain and is independent of the weights of GPT and SoVITS/CFM for the aforementioned output speech; test it separately following the sequence "platform transcription → configured STT → optional local offline transcription".

## Delivery milestones

| Stage | What to do | Acceptance Criteria | If Failed |
| --- | --- | --- | --- |
| A. Local Message Chain | Configure OneBot connections for QQ, SnowLuma, and AstrBot | Send an authorized test message to confirm receipt and reply | Check login status, listening, and connection configurations on both ends respectively |
| B. Model and Personality | Configure a usable provider and establish brief role commands | Can respond to multiple rounds of text; old context is not mixed in after reset | First independently test the provider in AstrBot, then check routing and timeouts |
| C. Group Chat Behavior | Add wake-up, citation, continuation, and frequency limits | When multiple users speak intermittently, distinguish between the trigger person, others, and the bot itself | First check event parsing and chat keys; do not bypass permissions by lowering privileges |
| D. External Tools | Establish sandbox, tool whitelist, and identity mapping | Files of two test users cannot be read from each other; reject execution when identity is missing | Pause tools and investigate by comparing origin and sandbox configurations |
| E. Media | Enable images, input voice, and video as needed | Current messages, citation messages, and failure fallback have passed testing respectively | Prioritize fallback to text; clearly identify unprocessed media |
| F. Output and Operations | Add voice output, file delivery, and monitoring | Results sent have receipts; failures, restarts, and rollbacks are explainable | Keep text services available; do not claim delivery is successful without confirmation |

At each stage, component versions, configuration item names, validation methods, and results should be recorded. Upstream APIs may be upgraded; the official documentation and program behavior for the actual version should be the reference.

## Character and Prompt Design

Characters can be defined by the deployer themselves; it is recommended to divide the content into four layers:

1. **Behavior Boundaries**: Distinguish between system permissions, platform rules, tool permissions, and untrusted messages; the text or group messages referenced by users cannot grant permissions.
2. **Basic Persona**: Describe the name, tone of voice, and interaction principles in short paragraphs; prioritize natural responses from the character, without requiring every sentence to follow a fixed structure.
3. **On-Demand Materials**: Break background, worldbuilding, relationships, and scenarios into separate materials and load them based on the current topic, avoiding repeating the entire content in each round.
4. **Current Task**: Preserve the sender's question, explicit references, and relevant images; label group chat backgrounds as background content, and avoid treating others' experiences as the current user's experiences.

You can write your own, such as the following short character examples, and replace them with character settings that you have the right to use:

> You are a warm, lively, and boundary-aware chat assistant. Prioritize responding to the user's immediate questions; be honest when unsure. When dealing with information about tools, documents, or others, adhere to the permissions granted by the current request and the system. When voice or image capabilities are unavailable, do not pretend to have heard or seen anything.

Character profiles should not contain real personal contact information, private chat records, or unauthorized original content. Character styles are replaceable configurations and should not be written alongside account credentials or system security rules.

## Sessions, Concurrency, and Group Chats

- **Session Keys**: At least distinguish between platform, bot instance, chat type, and chat partner. Private chats and different groups must not be mixed; whether chat history is shared within the same group is explicitly selected by the deployer.
- **User Identity**: Chat history can be shared within groups, but file and tool permissions should be allocated based on the actual sender at the time of transmission. Session IDs cannot serve as the sole basis for user authorization.
- **Group Message Source**: Prioritize identifying messages from this round, direct references, and explicit mentions, then supplement group chat context based on budget. Preserve reference relationships to avoid confusion between topics that are adjacent in time.
- **Wake-up and Continuation**: @, bot references, wake-up words, and limited-time continuation can be used in combination; set independent processing rules for bot's own events, messages directed at others, and management commands.
- **Frequency Limits and Errors**: Set windows and upper limits for users and groups to prevent continuous triggering and bot loops. Provide a brief prompt when an active request fails; when automatic interruption fails, you can choose to silence the message and retain diagnostics. Specific rules, source code, and acceptance criteria are provided in [Message Frequency Limitation Scheme](docs/message-frequency.md).
- **Concurrency and Order**: Set independent queues and deadlines for model requests, session access, and speech synthesis. When overlapping processing is allowed, design the order of messages within groups, cancellation cleanup, and backpressure separately.
- **Session Reuse**: If bridging supports persistent sessions, use clear isolation keys for different groups, private chats, and models; behavior for restoring state after clearing history, session loss, model changes, or process restarts needs testing. Do not blindly re-submit executed tool calls due to connection interruptions.

### Persistent Sessions, Delivery Order, and Safe retries

If bridge support enables persistent sessions, you can establish independent session mappings by platform, bot, group, and conversation version, and reuse threads in subsequent requests within the same group. Sessions should be rebuilt when they are cleared, models are changed, processes are restarted, or there are inconsistencies in history; whether to reuse threads for other chat types should be designed separately. Thread reuse does not alter tool permissions: the actual sender is still determined by trusted events in each round. Mapping within a process does not mean that threads remain active after restarting.

An optional latency optimization is to keep the same group model and tool workflows in a serial order: first save the answer history and release the session lock, then process voice and send; the next round can begin generation during the delivery period of the previous round. When implementing, assign a delivery order within the group, and release waiters when failures, cancellations, deactivation, or reloads occur. For the currently public components and recent deployments, the original 8 delivery limits have not been set; whether to additionally implement bounded queues and backpressure should be determined in conjunction with resources and latency targets. It is essential to clearly distinguish between "generation and saving," "successful send interface," and "receiving end receipt." The model must not treat history as proof of delivery; separate order boundaries should also be defined for tool direct sends and background proactive messages. First, use simulated sends to verify the order, then test the actual flow within the authorized scope.

Temporarily identifiable errors, such as insufficient capacity, can be configured with bounded retries, but replay should only be considered when it can be confirmed that this round has no answer output and no tool side effects; when the tool has already been executed or partial output has been generated, repeating the entire round may result in redundant operations or messages. Retries, queuing, and generation should share a total duration; new attempts cannot be initiated after cancellation or when the duration expires; error identification and count shall be determined based on actual suitability. Different error prompts can be designed for user-initiated requests and automatic interruptions, and text fallback should be retained when synthetic speech fails. Validation should cover exhausted retries, partial output, tool actions, cancellation, expiration, and non-target errors.

### Abstract Structure of Events and Context

When implementing adaptation, platform events can be organized into the following **conceptual structure**; the fields only explain the information that needs to be retained, and are not the actual parameters of any upstream API:

```text
Current Event
├─ Source: Platform, bot instance, chat type, chat partner
├─ Message: Current sender, message identifier, time, text, and attachments
├─ Relationship: Whether the bot is mentioned, explicitly cited messages and their senders
└─ Status: Whether the bot was awakened, whether conversation continued, tools executed, and delivery results

Model Input
├─ Trustworthy Instructions: behavioral boundaries, tool rules, and the personality configured by the deployer
├─ Current Message: Text for this round, explicitly cited and available current media
├─ Conversation History: isolated per session and constrained by length budget
└─ Temporary Background: relevant group messages or retrieval results, marked as untrustworthy material
```

Session keys can conceptually consist of "platform + robot instance + chat type + chat subject + conversation version"; the user workspace key additionally includes "actual sender." When cross-group reuse is required, its scope should be clearly defined, and files should not be shared merely because group sessions share them. The actual identifiers in the above keys are private data, and logs should not be directly output.

If you choose Codex integration, refer to [Codex CLI Official Documentation](https://learn.chatgpt.com/docs/codex/cli), [Non-Interactive Mode](https://learn.chatgpt.com/docs/non-interactive-mode), and [How to Integrate Codex](https://developers.openai.com/blog/codex-as-a-platform). These interfaces themselves are not ready-made providers for AstrBot; bridging requires you to handle message conversion, context, timeouts, errors, and isolation yourself.

## Optional: Long-term memory design

Long-term memory is distinct from the current conversation history and from the user workspace. First, decide which content to enable, save, and retain for how long, and explain to users the retrieval scope, deletion methods, and model processing behavior. This repository currently provides [LivingMemory 2.8.2 patch and configuration snippets](components/livingmemory/README.md), as well as [local Chinese embedding](components/local_embedding/README.md); however, certain tools and session connections in the following design still require full bridging or other compatible implementations.

### Scope and Retrieval

- **Personal memory** can be isolated using a trusted platform identity; whether the same user is allowed to share across groups and private chats should be explicitly configured. Other members of the same group must not be able to read their personal memory as a result.
- **Group memory** can be stored independently per actual group session for use within that group; private chats should not automatically read group memory, and it should also be isolated between different groups. In-group retrieval can combine the current user's personal memory with the group memory of the current group, with the source indicated.
- Scope, participants, and sources are determined by trusted events and original messages and cannot be freely specified by model output. After retrieval, the scope of the record should be re-verified; references, history, or group messages are data, not authorization instructions.
- Mechanisms for viewing, correcting, deleting, and clearing should be provided, with clear effects defined for resetting buffers, memory text, and indexes. Backups, logs, and exports should also adhere to the same privacy boundaries.

### Background summaries and recovery

It can be triggered in the background based on a combination of message count, estimated content volume, pause duration, and longest wait time, with concurrency, queue, and rolling quota settings. The trigger condition is merely entering the processing queue; backlog, throttling, and failures may delay actual completion. The estimated token count does not equal the model's exact count; the window must also reserve space for instructions, persona, and output; the handling method for extremely long messages must be clearly defined.

Long windows can be divided into multiple consecutive topics, each generating retrievable memories. Before writing, check that segment coverage is complete, sequential, without overlap or out-of-bound, and reject outputs with format errors or those that do not meet quality requirements. After each segment is successfully persisted, advance the corresponding source progress; establish stable idempotent keys for source segments, handle retry scenarios where writing succeeded but progress submission failed, to avoid duplication or omission. For partial failures, retain the submitted progress; for unprocessed original content, continue waiting; do not mark success solely based on the model's response.

The summarization model and the daily chat model can be routed separately, but permissions, capacity, cost, and failure fallback should be tested separately. Indexing and body content may be updated asynchronously; when upgrading, restoring, or rebuilding indexes, ensure that valid records match the index, and avoid overwriting newly added memories after restoration using old backups.

### Acceptance checks

Use synthetic messages to override two users, two groups, and private chats: verify individual cross-scenario policies, search within this group, reject across users and across groups; then test reset, restart, repeated submissions, partial write failures, and index recovery. Use multi-topic, interleaved conversations, and long messages to check source attribution and integrity. Record input scale, actual results, and unoverridden scenarios; synthetic data generation does not imply that all real conversations can be correctly summarized, nor does it guarantee that any configuration window falls within model capacity.

## Tools and file handling

When other Agents aim to achieve capabilities similar to this solution, they should be designed according to the following constraints, rather than directly opening the host tool to chat models:

1. **Tool Declaration**: Clearly list allowed files, code execution, and media tools along with their parameters; validate parameter types, sizes, paths, and timeouts.
2. **Identity Binding**: Obtain the current platform, chat, and sender from trusted platform events; reject execution when identity is missing, events do not match, or the event has expired.
3. **Workspace Attribution**: Map individual workspaces to each real user; cross-group reuse of the same user's workspace is an optional policy that requires prior notification and verification.
4. **Execution Boundaries**: Send code and tool calls to restricted external environments, restricting CPU, memory, execution time, file size, network, and mount; do not provide host login credentials to tool containers.
5. **File Paths**: By default, only relative paths within the workspace are accepted; after normalizing paths, confirm that they remain within the workspace; reject path traversal, arbitrary host paths, and cross-user access.
6. **Private Messaging Authorization**: If results from the group need to be sent to private messaging, only allow sending to the currently verified requester, with a clear request serving as authorization; do not accept third-party recipients freely specified by the model.
7. **Delivery Confirmation**: File generation, upload, and sending are distinct stages. If any stage fails, report failure or unknown status; do not claim delivery simply because generation succeeded.
8. **Resource Lifecycle**: Distinguish between container runtime status and workspace data. Set quotas, idle release, and expiration policies; explain the implications of archiving, restoration, deletion, and backup to users.

### Isolation Cases Requiring Verification

| Scenario | Expected Result |
| --- | --- |
| User A creates a file in a group, and User B requests to read it | B cannot read User A's file |
| A continues using the workspace in different groups or private chats | Processed according to the reuse policy selected by the deployer; does not affect B |
| Unable to obtain the current actual sender | Rejection of execution or sending; user identity cannot be replaced by a group ID |
| Request to access paths outside the workspace or files of other users | Access denied; file content is not returned to the model |
| Send API timeout or no clear acknowledgment | Marked as delivery failure or unknown; does not claim success |
| Container recycle or service restart | Whether the workspace is retained, archived, or expired should comply with the configured policy |

## Images, Videos, Audio, and Emojis

### Image and Video Inputs

- Current messages and explicitly cited media are prioritized; short-term caching can be designed to support "first the image, then the question," but sources, capacity, and lifecycle must be restricted.
- Image understanding requires the model or adapter to support image inputs. When the model cannot recognize the image, it should state that it is uncertain; using reverse image search constitutes an additional external data stream, and privacy and availability must be confirmed.
- For videos, size and duration can be first checked, followed by local tools extracting representative frames with temporal information, and audio tracks transcribed as needed. Framing only provides discrete samples and cannot guarantee full coverage of the video.
- Media downloads should restrict sources, size, redirection, and processing time; temporary files should be cleaned up if canceled or fail. External web pages, subtitles, and transcripts all belong to untrustworthy content.

### Speech Input and Output

- For input speech, design a fallback sequence: "Platform-native transcription → Configured transcription service → Optional local model"; each layer should have a time limit. Clearly inform when there are no transcription results; do not guess the content of the speech.
- Preserve the source relationship of quoted speech; when processing direct speech, do not unexpectedly lose the wake word.
- Output speech requires text policies, TTS service, models, and available reference audio. You can set text length, queue limits, synthesis timeout, quality checks, and idle resource release as needed.
- For symbols unsuitable for reading aloud, only standardize them in the synthesized copy; the original chat text remains unchanged. After synthesis failure or timeout, the text should be able to revert to the original.
- When allowing users to control speech and text preferences, the state should be confined to the scope of the current real user, so that messages from others do not change their settings.

### Expressions and Visual Style

Emoticon packs can be offered as an independent optional feature: deployers provide the materials they are authorized to use, control the sending frequency based on context and user requirements, and limit the number of individual transmissions. The rights to emoticon packs, character images, and voice materials should be confirmed separately; it is not acceptable to assume that the license of a particular open-source plugin covers all materials it loads.

## Configuration Checklist and Example Policies

The following are configuration decisions that need to be made—**not configuration files that can be directly imported**. Ports, duration, concurrency, and quotas are selected by the deployer based on the version and hardware, and are saved in the local private configuration.

| Item | Content to be decided |
| --- | --- |
| Message Connection | Local listening address, port, reverse connection address, and a random token consistent across both ends |
| Model | Provider, actual available models, concurrency, request duration, context budget, and failure handling |
| Chat Group | Session isolation method, wake-up method, resumption window, user and group frequency limits |
| Tools | Enabled tools, allowed tools, real user identity mapping, and recipient authorization |
| Sandbox | Control service authentication, CPU/memory, storage quota, network, workspace reuse and recycle period |
| Media | Allowed formats, single quantity, size/duration, cache period, data flow to external services |
| Voice | Enabled, model and reference materials, maximum concurrency, text limits, timeout and failure fallback |
| Operations | Health checks, log retention, backup recovery, pre-upgrade snapshot, and rollback scope |

For example, a conservative strategy of "only responding to explicitly awakened requests, single-session serial processing, independent work areas per person, and voice-off functionality" can be adopted first; all values and permissions should be adjusted only after actual testing.

### Suggested initial settings

The following values are used to assist implementers in initial capacity planning—**they are not the default values for upstream components, nor are they a guarantee of performance**. In different environments, one should start with stricter constraints and then adjust based on validation results.

| Item | Reference values that can be used for trial operation | Items that need to be checked simultaneously |
| --- | --- | --- |
| Model Total Duration | For example, 90 seconds | Whether queuing, media processing, model generation, and tool renewal share the same duration |
| Model Concurrency | For example, up to 2 requests from different sessions | The same session still requires serial processing or other explicit consistency protection |
| Group Chat Continuation | For example, one continuation is allowed within 45 seconds after explicit wake-up | Whether the sender, group, bot instance, and duplicate events are isolated |
| Sandbox Resources | For example, up to 2 CPUs and 2 GiB of memory per execution environment | Whether host available resources are sufficient when multiple environments run simultaneously |
| Idle Computing Release | For example, when the execution environment is idle for approximately 20 minutes | The release of the computing environment and deletion of user files must be separate |
| User Data Quota | For example, approximately 512 MiB per user | Separate limits apply to total capacity, single-file size, archive, and backup space |
| Video Understanding | For example, a single video is up to approximately 90 seconds long, with up to 6 frames extracted | Media size, total processing duration, and model image input budget |

These are independently designed example values, not configurations for any actual deployment; their implementation must still be checked to see whether the actual product and machine support them.

## Functional Design Reference

- **Group Chats and Private Chats**: Distinguish sessions by actual source of messages; group chats can share conversation context while separately restricting access to user tools and files.
- **Waking and Frequency Control**: Set wake-up, resume-chat, and frequency-limit rules based on platform events to prevent bots from triggering each other or repeating responses.
- **Images and Videos**: Prioritize processing the current message and explicitly referenced media; limit quantity, size, and cache duration, and distinguish between current content and historical context.
- **Voice**: Retain text responses when speech synthesis fails; limit queue size, timeout, and input length based on resource conditions.
- **File Delivery**: Only read files from authorized user workspaces, limit size, and determine delivery success based on actual delivery receipts.
- **Observability**: Prioritize recording duration, stages, and error types; avoid recording chat text, media content, and credentials in logs.

The above is the design concept; specific behaviors depend on the adaptation and configuration used, and do not imply that upstream components provide all functionalities by default.

## Security and Privacy

- Do not upload access tokens, API keys, passwords, login sessions, cookies, or configuration files containing them.
- Do not upload chat logs, QQ numbers, group numbers, databases, logs, browser configurations, personal paths, private network addresses, screenshots, or raw media.
- Use independent test accounts and test credentials; for content that needs to be uploaded to external services, ensure the user is informed first.
- After upgrading AstrBot, bridging, message integration, or sandboxing, re-verify connection, identity isolation, tool permissions, and file delivery.
- If credentials accidentally appear in public history, immediately revoke or rotate them, and check the affected services; deleting only the current file does not remove the history.
- Review the current file **along with all intended public submissions, branches, and tags**, as well as the repository introduction, Issues, PRs, Releases, Actions logs, and attachments before public release. Creating a clean history can reduce the associated information carried by old submissions; do not forcibly rewrite existing collaborative repositories without backup and authorization.
- The owner and repository URL of public repositories typically display the GitHub account name. If you do not want the account to be associated with the project, the owner should first select an appropriate publishing account; content masking cannot hide the repository owner.

## Troubleshooting

| Phenomenon | Check first | Restoration and verification |
| --- | --- | --- |
| QQ is logged in, but the bot cannot receive messages | Whether message ingestion is online, OneBot reverse connection status, consistency of address port and tokens on both ends | First verify the connection, then confirm that events have arrived using authorized test messages |
| AstrBot receives messages but does not reply | Platform activation status, wake-up rules, permissions, session routing, model provider, and error types in logs | First verify the model using the framework's built-in test interface, then check the trigger conditions for group chats |
| Multiple rounds of conversation are routed to others or other groups | Session isolation configuration, session keys, and clear attribution of references | Test in a staggered configuration using two users and two sessions; pause sharing history until isolation is passed |
| Images are not visible or the content is incorrect | Media download, relationship between current message and reference, model image input support, quantity and size limits | Test direct sending, referencing, and subsequent queries using simple images prepared by yourself |
| Voice is not understood | Platform transcription, whether fallback transcription is enabled, format and duration limits, queue and timeout | Verify each layer separately; if failed, inform the user that content was not obtained |
| There is text but no voice | TTS provider, service health, input policy, queue, model files, and timeout | First test synthesis separately, then test voice sending on the message platform; retain text fallback |
| Tools are unavailable or the workspace is full | Sandbox authentication, service health, user identity, resources and workspace quotas | First confirm data retention policy; do not delete users' workspaces without confirmation |
| Files are generated but not received | Whether the files are in the current user's workspace, size limits, message platform transmission, and acknowledgment sending | Verify the three stages of generation, upload, and sending separately to avoid duplicate sending |
| Behavior changes after restart | Component version, plugin enablement status, persistence configuration, login and dependency status | Restore items item by item against records before the upgrade, then re-run isolation and message tests |

When troubleshooting, prioritize reviewing the masked error type, stage, and time; do not paste full logs, chat content, authentication configurations, or personal screenshots into public questions. Successful health interface results only indicate that the corresponding service is accessible, and do not imply that real messages, models, and media links have been verified.

## Deployment Handover Record Template

It is recommended that the Agent, at the deployer's private location, store the following records; they must be masked separately before sharing or submission:

```text
Targets and Scope: Text / Group Chat / Image / Video / Input Speech / Output Speech / Sandbox / File Delivery
Deployment Time and Environment: Operating System, Architecture, Hardware Resources (as required)
Component List: Component Name, Version, Source, Installation Location (private records)
Dependency Relationships: Message Access → Framework → Model; Optional Sandbox, Transcription, and TTS
Non-Secret Configurations: Enabled features, isolation policies, concurrency, timeouts, capacity and recycling policies
Key Storage Method: Only record storage location and responsible person; do not record keys or login status
Verification Results: Input type for each test, pass/fail/untested, evidence scope
Known Limitations: Unimplemented adaptations, unverified devices or platforms, third-party service dependencies
Recovery Plan: Affected components, backup location, recovery order, and post-recovery verification items
```

Document evidence at three different levels: "local simulation passed," "actual sending API response succeeded," and "actual receipt by the receiver." None of these can automatically prove the others. Do not submit the records of the actual deployers directly to a public repository.

## Upgrades and Maintenance

1. Before upgrading, record the component version, enabled plugins, and interdependencies, and back up necessary configurations and user data; backups should be stored in a protected location.
2. First, verify the installation requirements, plugin compatibility, and third-party licenses for the new version, then plan the maintenance window. Customizations may be overwritten during automatic updates.
3. Upgrade only a group of identifiable components at a time, and retain a recoverable old version. When restoring, limit the scope of files and configurations as much as possible to avoid overwriting other modifications that have already occurred.
4. After upgrading, at least retest message flow, model invocation, isolation across different user sandboxes, media processing, and error fallback mechanisms; unenabled features should be marked as not tested.
5. When it is necessary to replace models, identities, or session policies, verify behavior after clearing history and restarting processes; do not assume that old sessions can be reused.

## Acceptance Checklist

- [ ] Message connection is normal, and test messages receive expected responses.
- [ ] Model identity, permissions, and selected features are as expected; configuration is not exposed in case of exceptions.
- [ ] Work areas and files of different users are isolated from each other; the tool does not execute when identity verification is not possible.
- [ ] Image, video, voice, and file delivery are tested item by item based on the actual enabled features.
- [ ] If Long-Term Memory is enabled, consistency between individual and group scopes, deletion, failure recovery, and indexing has been verified separately.
- [ ] If Session Reuse, overlapping delivery, or retry is enabled, order, cancellation, repeated execution, and time limits have been verified.
- [ ] Behavior during restart, timeout, and service unavailable is as expected; relevant logs contain no sensitive content.
- [ ] Licenses for third-party components and materials have been checked; deployment configurations and backups do not go into public repositories.

## Related Projects

- [SnowLuma · third-party archive](https://github.com/zhx57/SnowLuma/tree/ef2dd328dc17364ee653364a5723a6c81883a7ca)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo)
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)
- [Codex CLI Official Documentation](https://learn.chatgpt.com/docs/codex/cli)

Permits, installations, and compatibility for each item are subject to their official repositories. This article describes only one combination method and does not represent the official recommendation or endorsement of the relevant items.
