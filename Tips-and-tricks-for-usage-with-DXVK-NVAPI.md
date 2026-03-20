This page contains known tips and tricks or workarounds for usage with DXVK-NVAPI.

# General

DXVK-NVAPI honors [DXVK device filter](https://github.com/doitsujin/dxvk#device-filter). Forcing to advertise only a specific GPU might solve issues in a multi-GPU setup. Additionally, running `nvidia-modprobe -u -c=0` for loading NVIDIA's UVM kernel module might be needed on some systems before using CUDA related features like DLSS or PhysX.

## DLSS SR 1.x

The current DLSS implementation in Proton/DXVK/VKD3D-Proton i.c.w the Linux NVIDIA driver only supports DLSS 2.x. DLSS is not available / cannot be enabled for games that wants to use DLSS 1.x. An example is "Battlefield V".

## DLSS SR 2.x

DXVK-NVAPI uses entry points in VKD3D-Proton and DXVK for implementing DLSS relevant methods.

NVIDIA DLSS also requires `nvngx.dll` and `_nvngx.dll` to be present in the `system32` directory of the Wine prefix. Proton and other popular game launchers copy the relevant files automatically when enabling NVAPI. Both files are part of the NVIDIA driver installation and are usually findable in `/lib64/nvidia/wine/`. Additionally the absence of the registry key `FullPath` (set to `C:\Windows\system32`) in `HKEY_LOCAL_MACHINE\SOFTWARE\NVIDIA Corporation\Global\NGXCore` might prevent NVNGX from initializing correctly.

## DLSS SR 2.1.38 through 2.1.40

DLSS in this version range has a link-time dependency on `nvcuda.dll` and thus needs a CUDA implementation to be present in Wine. This should be given in a.o. Proton and Wine-Staging unless disabled with `WINEDLLOVERRIDES`. An example is "Watch Dogs: Legion".

## DLSS Frame Generation

While DLSS SR requires an NVIDIA Turing GPU (20xx series), DLSS Frame Generation needs an NVIDIA Ada GPU (40xx series) or newer.

Some general tips when frame generation isn't available or does not work correctly:

- In a multi-GPU environment, Wine might assign the same LUID to multiple adapters. Please recreate your Wine prefix when VKD3D-Proton show a log entry like `warn:vkd3d-proton:d3d12_find_physical_device: Multiple adapters found with LUID 03f2`. See [#325](https://github.com/jp7677/dxvk-nvapi/issues/325#issuecomment-3535469808) for a related issue. Tuning the Vulkan loader to point to a single GPU only ([https://vulkan.lunarg.com/doc/view/latest/mac/LoaderDriverInterface.html#driver-discovery](https://vulkan.lunarg.com/doc/view/latest/mac/LoaderDriverInterface.html#driver-discovery)) has a similar effect.
- DLSS Frame Generation needs hardware GPU scheduling being enabled through the D3DKMT API. Proton's Wine should correctly report this for NVIDIA GPUs (Wine/Wine-Staging does not). There are titles ("Black Myth: Wukong") that look for a `HwSchMode` DWORD key in the registry under `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\GraphicsDrivers` which needs to be set to `2`. See [https://old.reddit.com/r/linux_gaming/comments/1ovilj7/black_myth_wukong_benchmark_dlss_frame_gen_bug/](https://old.reddit.com/r/linux_gaming/comments/1ovilj7/black_myth_wukong_benchmark_dlss_frame_gen_bug/) for the original post.
- In case of frame timing issues, overriding the NGX snippets might solve those. See [Passing driver settings](https://github.com/jp7677/dxvk-nvapi/wiki/Passing-driver-settings#ngx-snippet-updates-and-preset-overrides) for guidance.
- In other cases of frame timing issues, it has been reported that replacing an included Streamline version with a newer version from [https://github.com/NVIDIA-RTX/Streamline/releases](https://github.com/NVIDIA-RTX/Streamline/releases) can mitigate this effect. See [#245](https://github.com/jp7677/dxvk-nvapi/issues/245#issuecomment-3264084019) and following posts for context.
- In yet another case of frame timing issues, running the `nvidia-powerd` service on specific laptops has been reported as the cause. Stopping this service on such a setup might solve this. See [#336](https://github.com/jp7677/dxvk-nvapi/issues/336#issuecomment-4093068294) and (https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1061)

Note that there are cases where it is still unknown why frame generation is not available ("Enlisted" / "War Thunder (D3D12)")

## Reflex

Reflex support in DXVK-NVAPI has three flavors.

- Using entry points in [VKD3D-Proton 2.12](https://github.com/HansKristian-Work/vkd3d-proton/releases/tag/v2.12) and newer for D3D12,
- Using entry points in DXVK since [#4632](https://github.com/doitsujin/dxvk/pull/4632) for D3D11,
- Using a [Vulkan layer](https://github.com/jp7677/dxvk-nvapi?tab=readme-ov-file#vulkan-reflex-layer) for Vulkan.

All flavours rely on a Vulkan device having support for the `VK_NV_low_latency2` extension. The NVIDIA proprietary driver supports this extension since driver version R550.

DXVK-NVAPI until version 0.8 additionally supports Reflex using [LatencyFleX](https://github.com/ishitatsuyuki/LatencyFleX). Support for LatencyFlex has been removed in newer versions.

## PhysX

PhysX utilizes CUDA, thus `nvcuda.dll` must also be present in the Wine prefix. A suitable implementation for Wine can be found [here](https://github.com/SveSop/nvidia-libs). Wine-Staging unfortunately no longer ships `nvcuda.dll`. Note that `nvcuda.dll` found in regular/experimental Proton does not work since it only contains a stub implementation (see https://github.com/ValveSoftware/wine/pull/119).
Additionally, the latest PhysX runtime should be used. `Winetricks` (or `Protontricks`) allows installing the PhysX runtime. Having both requirements fulfilled allows enabling "Interactive Paper Debris" and "Interactive Smoke & Fog" in "Batman: Arkham Knight". 

See also this [discussion](https://github.com/ValveSoftware/Proton/issues/421#issuecomment-1093491482) and following posts on the GitHub Proton issues list for additional information for older PhysX implementations. There are also cases known where a title ships its own PhysX files which might interfere, see [discussion](https://github.com/jp7677/dxvk-nvapi/issues/277#issuecomment-2676107210).

# Game / application specifics

## Marvel's Guardians of the Galaxy (gotg.exe)

This game used to be unplayable when an NVIDIA GPU is exposed, but it works fine with the 570 driver version. The following launch options allow DLSS and RTX: `VKD3D_CONFIG=force_raw_va_cbv PROTON_FORCE_NVAPI=1 %command%`. See [https://github.com/HansKristian-Work/vkd3d-proton/issues/1216](https://github.com/HansKristian-Work/vkd3d-proton/issues/1216#issuecomment-1585021226) for more information.