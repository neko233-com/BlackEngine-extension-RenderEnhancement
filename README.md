# BlackEngine-extension-RenderEnhancement 0.1.0

Original MIT-licensed pure contract. Wang1.0.11, BlackEngine >=0.5.0, exact RenderGraph 0.1.0 immutable tag. No vendor SDK, GPU access, frame interpolation, SDK loading, device/settings modification or FPS/latency claim.

ValidateUpscale uses already compiled Graph.Plan; exact graph-owned color/depth/motion/reactive input and output slots, known formats/dimensions, distinct role slots, canonical unjittered current-to-previous render-pixel motion, subpixel Q16 jitter and positive Q16 exposure. ValidatePresentation uses exact final/HUDless/UI at output resolution and depth/motion at render resolution, forbids physical-slot reuse by later graph writes. These are descriptor checks only: actual resource retain/export, barriers, queue synchronization, GPU fence completion and SDK presentation ownership must be established by future native host. RenderGraph's per-frame Release is not an asynchronous SDK-retirement proof. Imported raw textures are excluded.

Session default is native baseline. Explicit mock mode admits one exact owner/swapchain/graph/version-bound caller capability (not actual SDK support), separately selects upscaling and generated count; camera cut resets history; resize/menu/loss/disable restore baseline; reset refuses while pending. BeginReal receives caller's assertion of validated inputs and only monotonic real frame sequence. Report validates exact current terminal receipt, counts actual caller-reported real/generated/dropped separately, never estimates FPS from requested multiplier. No simulation/input/audio tick generated. No autonomous vendor fallback; callers may explicitly order a mock capability batch. Lost frame has no generated presents. No SDK, render task, actual presentation or native timing is performed.

`Session.ReportMockProviderLoss` accepts a caller-serialized terminal loss receipt for the exact pending frame. It accounts all pending generated frames as dropped, then advances the epoch and restores native baseline before another submission; stale, mismatched, duplicate or native-provider receipts are refused without state changes. The caller must already have retired actual resource uses; this remains a pure mock contract, not a device-loss notification or GPU fence proof. Scoped Wang 1.1.0 CWANG=0 exact case `PendingMockProviderLossRetiresBeforeBaseline` passed strict source, WBC and native on Mac ARM64 (one test each, zero failures and unsupported cases; compiler SHA256 `c91f029a0c06ccb59a06b695a1cb67923c8db8f04a6536876f4df45727f9c72c`). The isolated local-path harness used the exact pinned RenderGraph source and manifest; no new remote dependency installation, full-suite, SDK or GPU execution claim.

Future adapters: distinct optional BlackEngine-extension-DLSS and BlackEngine-extension-FSR (not created as fake adapters). Core must first provide a versioned typed native resource/queue/fence/swapchain/present ABI. NVIDIA Streamline needs exact feature availability and Reflex, depth/motion, HUDless and UI resources, main swapchain integration and reset on resize. AMD FSR SDK needs exact feature and backend support, DXGI or Vulkan swapchain replacement, UI composition and pacing. Vendor SDK licenses, binaries/models and device-specific requirements remain separate; no redistribution or license acceptance here. Core must preserve CWANG=0 default without app C toolchain, no vendor DLL in ordinary baseline. Latency and real/generated display measurements require independently qualified own-app SDK actuals.

References: [NVIDIA DLSS-G](https://github.com/NVIDIA-RTX/Streamline/blob/main/docs/ProgrammingGuideDLSS_G.md), [AMD FSR swapchain](https://gpuopen.com/manuals/fsr_sdk/techniques/frame-interpolation-swap-chain/), [NVIDIA NGX license](https://github.com/NVIDIA-RTX/Streamline/blob/main/external/ngx-sdk/license.txt), [AMD SDK license](https://gpuopen.com/manuals/fsr_sdk/license/).

## Actual scoped qualification

Official Wang 1.0.11 Linux x86_64 musl, compiler SHA256 `6d9e46b347e4f833bdf36102db3267db7957fd7df71aff0c242ab5cf8816b5e2`, CWANG=0. Immutable RenderGraph `rendergraph-v0.1.0` commit `bbf0a044d79efae27a9ee8a3a1170c95be8c83d3`, tree `483e54468593ace5162c961ed196d99e7ddd2b07`, exact generated v3 lock SHA256 `f1d87fe7c058217ad200039f00adcd58e28e76eaf547dddb11a747c698240f21`. Initial direct test-file strict invocation refused E_GIT_PACKAGE_SCOPE before executing tests; immutable dependency acquisition, locked get and ordinary product root strict passed. A separate ordinary test-entry sibling changed only private manifest entry selection, same source/test/lock; corrected strict zero and six cases each Source/WBC/native passed (18 actual). Initial receipt SHA256 `cb6473e9d69c4ecb067ec47af50e7c2d57e1adcfc48de0bcf978cbb8ea681875`, corrected `dd1fd311ae70f1d5f3d144772242bcedc06c30631ce82df53b4575e71df83fef`. No native SDK or GPU proof.

### Explicit ordered mock negotiation

`Session.NegotiateMock(candidates, api, upscale, generated, allowNativeFallback)`
accepts an ordered caller-supplied list of zero to two **distinct** DLSS/FSR mock
reports and an explicit D3d12/Vulkan API. The caller owns and serializes the
session and keeps the list stable for the synchronous call. It validates every report's exact
owner/swapchain/graph revision, API, ABI and SDK revision/feature bounds before
any state changes, including a non-selected alternative. A malformed or foreign
report is not an availability miss and never triggers fallback. The first report
supporting the complete requested upscale/generation combination wins. Listing
a second candidate explicitly permits that alternative; no partial feature
downgrade, API switch or automatic inventory detection. If none qualifies, only
explicit `allowNativeFallback` permits native baseline through the same reset
retirement gate. An empty list is a caller assertion of no available mock reports,
not proof about installed SDKs. `MockSelection` contains a read-only result,
selected list index (or -1), effective features and new epoch on success. False
results are neutral with no session change; inspect `Ok` before using the receipt.
Pending presentation refuses negotiation. Successful selection or baseline reset
advances the epoch and clears generation history; first subsequent real frame
must prime it before generated presentation. Existing `ConfigureMock`, real and
generated accounting, resize/loss gates and SDK-free native baseline are retained.

Three small synthetic tests cover preferred/alternative selection, no state effects
on malformed/foreign/duplicate/mixed-API reports and explicit native fallback
without partial degradation. Actual scoped Wang1.1.0 macOS ARM64
compiler SHA256 `c91f029a0c06ccb59a06b695a1cb67923c8db8f04a6536876f4df45727f9c72c`,
CWANG=0, empty PATH, one worker: strict ownership check 68 functions/3 modules,
zero diagnostics. New selected tests each Source/WBC/native 3/3, zero failed,
skipped or unsupported, all four stderr streams empty. The first fixture check
refused three borrowed Capability list stores (E_BORROW_ESCAPE) before any test;
only the fixture was corrected to copy owned immutable scalars. The actual
isolated local-path harness reused exact pinned RenderGraph source and manifest;
no independent installed dependency, old test rerun or other-platform claim.
Owned scratch removed. Previous historical test receipts, package/toolchain and
RenderGraph dependency declarations unchanged.
No SDK availability detection, adapter loading, device/fence/presentation, actual
frame interpolation or GPU performance claims.

### Optional typed mock frame graph admission

`Session.BeginValidatedMockReal(owner, swap, graphRevision, epoch, frame,
generated, plan, upscalePass, presentationPass, spec, roles)` is an optional
operation-specific descriptor gate for an already configured mock provider.
It checks the exact session/epoch/frame, pending and history limits before any
effect. It delegates exact graph role, shape, format and slot-lifetime checks to
the existing ValidateUpscale and ValidatePresentation. ConfigureMock/NegotiateMock
upscale requires the named upscale pass, and any configured frame generation
requires the presentation pass even for a real history-priming frame with zero
requested generated presents. Unused feature pass names must be empty. When
both features are configured, the upscale pass must precede presentation in the
compiled plan. This is structural ordering only, not a proof of postprocess
pixel lineage, texture ownership, or GPU submission. The app serializes access
to a stable Plan/spec/roles and supplies its exact current graph revision.

On success this calls the existing BeginReal once and returns a read-only
MockFrameAdmission with the admitted frame/epoch. Refusal returns an explicit
code and neutral frame/epoch, never creates pending state or changes history or
counters. Report still requires the caller's independent terminal retirement;
no receipt is a device token/fence or actual SDK invocation. Native baseline and
existing BeginReal remain unchanged. No actual graph execution, GPU handles,
raw FFI, DLSS/FSR SDK, physical presentation or real frame interpolation claim.
Three small synthetic tests cover typed graph role/format/reuse/order admission,
prime/pending/reset, both independent features and ordinary native baseline.
Scoped Wang 1.1.0 Mac ARM64 qualification with CWANG=0 and an empty PATH:
strict ownership check 72 functions, 3 modules, zero diagnostics; selected
Source, WBC and native tests each 3/3, all stderr empty. The temporary project
used the exact RenderGraph tag source as a local path dependency; scratch was
removed. No historical suite rerun, installed dependency or other-platform
claim, or package/toolchain/Graph dependency migration.
