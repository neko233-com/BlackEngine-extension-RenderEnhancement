# RenderEnhancement engineering rules
- Wang 1.0.11 and BlackEngine >=0.5.0; exact immutable RenderGraph tag/lock. No legacy aliases or alternate resolver.
- Default native path remains independent of SDK. Do not claim vendor support, infer GPU availability, change device settings, acquire proprietary binaries/models, install SDKs or accept vendor licensing.
- Validate exact named Graph.Plan roles, dimensions and slot identity without duplicating scheduling or exporting raw GPU pointers. Graph lifetime is not asynchronous vendor retirement.
- Mock reports and user-supplied descriptors are not live authority. Never couple generated display presents to simulation/input/audio.
- Source and docs are MIT; vendor SDK terms/assets are separate. Real DLSS/FSR adapters need separately authorized typed host ABI and exact vendor/platform proof.
- Run bounded affected strict Source/WBC/native using exact official compiler, CWANG=0, isolated cache. Preserve actual raw refusals; distinguish synthetic metadata from SDK/device execution.

- Explicit preferred/alternative mock selection uses complete exact batch validation, one explicit graphics API, no partial degradation or automatic inventory; malformed or foreign input cannot trigger fallback. Native fallback is caller opt-in and requires terminal retirement. Keep result receipts distinct from SDK proof.

- Optional BeginValidatedMockReal must reuse existing exact Graph.Plan role checks, validate configured presentation even on generation history-prime, explicit inactive names, exact epoch/pending, and pass order before old BeginReal. Descriptor admission is not actual resource/fence or SDK authority; caller owns stable graph and terminal retirement.
