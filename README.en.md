# Stinger Gen5 HUD

[한국어](README.md) · [Issues](https://github.com/leehwany/stinger-gen5-hud/issues)

Can a phone with current maps provide turn-by-turn guidance on the factory cluster and head-up display of a Korean 2019 Kia Stinger 2.0T? On a newly opened highway, KakaoNavi knew the road while the built-in map did not. That gap motivated this independent, AI-assisted student project.

**External guidance on the actual cluster and HUD remains unverified.** Factory navigation works on both. The target is LG Standard Gen5 UVO, Android 4.2.2 (API 17), distinct from Gen5W. Wired Android Auto with KakaoNavi comes first. TMAP, NAVER Map and Apple CarPlay are also in scope.

## Evidence so far

Earlier CarPlay Simulator logs showed maneuver events. Delivery to the Stinger head unit remains open. An earlier replay of 1,371 rows identified nine transitions with 10–142 ms between maneuver index and distance updates. These are historical observations, not a measured vehicle latency or a recommended timeout.

The [synthetic replay](simulator/) demonstrates why a new turn should wait for its own distance. [Test cases](tests/) cover cancellation and stale events.

## Compare results

Please open an issue with the vehicle year, platform, test setting, last observable event and failure conditions. Comparisons with LG Economy Gen5 are especially welcome. Keep proprietary binaries, raw traces, credentials, locations and vehicle identifiers private. This project focuses on isolated PC experiments and has no manufacturer affiliation.
