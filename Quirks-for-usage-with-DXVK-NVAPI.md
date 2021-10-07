This page contains known quirks / work arounds for usage with DXVK-NVAPI.

## Monster Hunter World (MonsterHunterWorld.exe)

Needs `WINEDLLOVERRIDES=nvngx=d` set to prevent a crash during launch. The game wants to initialize DLSS 1, but likely fails to handle the resulting error from `nvngx` due to DLSS 1.x not being supported.
