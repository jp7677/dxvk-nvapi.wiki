This page contains known tips and tricks or workarounds for usage with DXVK-NVAPI.

# General

DXVK-NVAPI honors [DXVK device filter](https://github.com/doitsujin/dxvk#device-filter). Forcing to advertise only a specific GPU might solve issues in a multi-GPU setup. Additionally, running `nvidia-modprobe -u -c=0` for loading NVIDIA's UVM kernel module might be needed on some systems before using CUDA related features like DLSS or PhysX.

## DLSS 1.x

The current DLSS implementation in Proton/DXVK/VKD3D-Proton i.c.w the Linux NVIDIA driver only supports DLSS 2.x. DLSS is not available / cannot be enabled for games that wants to use DLSS 1.x. An example is "Battlefield V".

## DLSS 2.x

NVIDIA DLSS also requires `nvngx.dll` and `_nvngx.dll` to be present in the `system32` directory of the Wine prefix. Proton and Lutris copy the relevant files automatically when enabling NVAPI. Both files are part of the NVIDIA driver installation and are usually findable in `/lib64/nvidia/wine/`.

## DLSS 2.1.38 through 2.1.40

DLSS in this version range has a link-time dependency on `nvcuda.dll` and thus needs a CUDA implementation to be present in Wine. This should be given in a.o. Proton and Wine-Staging unless disabled with `WINEDLLOVERRIDES`. An example is "Watch Dogs: Legion".

## Reflex

Using Reflex effectively with DXVK-NVAPI requires [LatencyFlex](https://github.com/ishitatsuyuki/LatencyFleX) being properly set up. See [Installation](https://github.com/ishitatsuyuki/LatencyFleX#installation) for instructions for setting up the Vulkan layer and the Wine extensions. See [why-latencyflex](https://github.com/ishitatsuyuki/LatencyFleX#why-latencyflex) for a general context.

## PhysX

PhysX utilizes CUDA, thus `nvcuda.dll` must also be present in the Wine prefix. Wine-Staging ships a suitable CUDA implementation. Note that `nvcuda.dll` found in regular/experimental Proton does not work since it only contains a stub implementation (see https://github.com/ValveSoftware/wine/pull/119). Additionally, the latest PhysX runtime should be used. `Winetricks` (or `Protontricks`) allows installing a suitable PhysX runtime. Having both requirements fulfilled allows enabling "Interactive Paper Debris" and "Interactive Smoke & Fog" in "Batman: Arkham Knight".

See also this [discussion](https://github.com/ValveSoftware/Proton/issues/421#issuecomment-1093491482) and following posts on the GitHub Proton issues list for additional information for older PhysX implementations.

# Game / application specifics

## Monster Hunter World (MonsterHunterWorld.exe)

Needs `WINEDLLOVERRIDES=nvngx=` set to prevent a crash during launch. The game wants to initialize DLSS 1.x, but likely fails to handle the resulting error from `nvngx` due to DLSS 1.x not being supported.

## Marvel's Guardians of the Galaxy (gotg.exe)

DLSS itself works with this game when NVAPI is present, but it still needs DXVK's DXGI to spoof an AMD GPU to get started. See [https://github.com/HansKristian-Work/vkd3d-proton/issues/1216](https://github.com/HansKristian-Work/vkd3d-proton/issues/1216) for more information and a possible work around.