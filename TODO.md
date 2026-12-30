# sdlmac3 to-do

## Roadmap (2026-12-30)

- [x] Wire 68030 MMU fault delivery (in `esp32emu` Musashi) for Mac OS Virtual Memory. (Done 2026-12-30: removed `M68K_NO_BUS_ERRORS` in `sdlmac3/CMakeLists.txt` so `M68K_BUS_ERR_ENABLE` delivers Format `$A` MMU faults on desktop.)
- [ ] Calibrate CPU pacing against real LC II / LC III benchmarks.
- [ ] Add Ethernet / AppleTalk support.
