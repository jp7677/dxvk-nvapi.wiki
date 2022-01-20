This page contains known quirks / work arounds for usage with DXVK-NVAPI.

# General

## DLSS 1.x

The current DLSS implementation in Proton/DXVK/VKD3D-Proton i.c.w the Linux NVIDIA driver only supports DLSS 2.x. DLSS is not available / cannot be enabled for games that wants to use DLSS 1.x. An example is "Battlefield V".

## DLSS 2.1.38 through 2.1.40

DLSS implementation in this version range have a link-time dependency to `nvcuda.dll` and thus needs an `nvcuda` implementation to be present in Wine. This should be given in a.o. Proton and Wine-Staging unless disabled with `WINEDLLOVERRIDES`. An example is "Watch Dogs: Legion".

# Game / application specifics

## Monster Hunter World (MonsterHunterWorld.exe)

Needs `WINEDLLOVERRIDES=nvngx=` set to prevent a crash during launch. The game wants to initialize DLSS 1.x, but likely fails to handle the resulting error from `nvngx` due to DLSS 1.x not being supported.

## Assassin's Creed Odyssey

Using "Assassin's Creed Odyssey" together with DXVK-NVAPI results in a notification about outdated driver version. Overriding the driver version with `DXVK_NVAPI_DRIVER_VERSION` shows an updated version in the game settings but the notification stays. Likely a still unknown requirement is not given. Disabling the UPlay overlay makes the notification disappear.
