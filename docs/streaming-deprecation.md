# Streaming deprecation & removal (Meta, 2026-11-06; removed 2026-12-03)

Muninn's streaming role and the OBS media receiver were superseded in the streaming
space (screen and loopback-audio capture, the media sender, and the receiver at
github.com/GameCult/Ratatoskr; forge mirror `GameCult/Ratatoskr-receiver`, distinct
from the unrelated `GameCult/Ratatoskr` chat client).

On 2026-12-03 (`kiko-body:ruling:strip-deprecated-streaming-pipe`), the streaming
stack was removed from the active tree and archived at git tag
`parked/muninn-media-streaming-2026-12-03`.

## Removed surfaces (archived at `parked/muninn-media-streaming-2026-12-03`)

- `crates/muninn-daemon/src/media_send.rs`, `media_send/tests.rs`,
  `media_packetizer.rs`, test fixtures (`clip.h264`), and media capture/mux/catalog
  wiring in `crates/muninn-daemon/src/main.rs`.
- Streaming-only records (`MuninnCaptureStreamRecord`,
  `MuninnCaptureStreamCommandRecord`, `MuninnObsStreamCatalogRecord`,
  `MuninnCommandBoundaryCompatRecord`, `MuninnTransportProfileCompatRecord`) in
  `crates/muninn-contracts`.
- `scripts/wasapi-loopback-capture.ps1`, `scripts/activate-muninn-raven-av-srt.cmd`,
  `scripts/activate-muninn-raven-media.ps1`, dead `.cmd` health stubs, and
  `docs/muninn-media-streaming.md` / `docs/realtime-robustness-cut.md`.
- `muninn.media-producer` and streaming arguments in `deployment/idunn/raven-muninn.toml`.

## Kept

Sensor serving, PS Move tracking (`muninn-move-tracker`, `muninn-psmoveapi-tracker`,
`native/`), `Quest`, `idunn_presence.rs`, and `sleipnir-daemon` remain active.
