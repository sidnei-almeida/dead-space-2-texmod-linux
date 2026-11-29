# Troubleshooting

🇧🇷 [Leia em português](TROUBLESHOOTING.pt-BR.md) · [Back to the README](README.md)

DS2TexInject is made and tested on **Linux (Proton) with DXVK**. Most problems below have a quick fix. If yours isn't here, [open an issue](https://github.com/sidnei-almeida/dead-space-2-texmod-linux/issues) and attach `DS2TexInject.log`.

## The mod doesn't load

| Problem | Solution |
|---|---|
| **Windows: nothing changes, F10 does nothing and there is no log** | Update to v1.5.0 or newer: run the installer again. The v1.4.1 plugin needed a file that Windows doesn't have, so Windows refused to load it. |
| **Windows: the log stops right after `d3dx9_43: ok` and nothing changes** | On some PCs the plugin can't hook Windows' own Direct3D 9. Run the game with **DXVK**, the setup DS2TexInject is tested on: download the latest [DXVK release](https://github.com/doitsujin/dxvk/releases), open the archive and copy `x32\d3d9.dll` into the Dead Space 2 folder, next to `deadspace2.exe` (the game is 32-bit, so it has to be the `x32` one). To go back, delete that `d3d9.dll`. If you use ReShade, install it for **Vulkan** instead of Direct3D 9, since DXVK needs the `d3d9.dll` slot. |
| **No `DS2TexInject.log` file appears** | On Windows, look in `%LOCALAPPDATA%\DS2TexInject\` first: when the game folder is protected (`C:\Program Files`), the log goes there. If it isn't there either, the plugin isn't loading. Check that `dinput8.dll` (your ASI loader) is in the game folder, that `plugins/DS2TexInject.asi` exists, and that the launch option from [Step 2](README.md#step-2-add-the-steam-launch-option) is set. |
| **The log has no `MATCH` lines** | Make sure you ran `ds2tex.py` and that `texmod/_cache/` has files in it. Also play a bit: suits and weapons only appear later in the game. |

## Performance and stability

| Problem | Solution |
|---|---|
| **The game crashes after playing a while** | Dead Space 2 is a 32-bit game and can run out of memory with many 4K textures. Set `Pool=default` in [`DS2TexInject.ini`](README.md#settings-ds2texinjectini), or remove some packs. |
| **The game stutters when entering new areas** | Make sure you're on v1.3.0 or newer (`LoadBudget` in `DS2TexInject.ini`) and that Pillow is installed, then run `ds2tex.py` again so every texture is game-ready. If it still stutters, lower `LoadBudget` to `2`. Part of the first-visit stutter is DXVK compiling shaders; keep Steam's shader pre-caching on and it fades as you play. |
| **Windows: the game runs badly with DXVK** | DXVK translates Direct3D 9 to Vulkan, so it depends on your GPU's Vulkan driver. Update your GPU driver first. DXVK 2.x needs Vulkan 1.3: on older GPUs, try [DXVK 1.10.3](https://github.com/doitsujin/dxvk/releases/tag/v1.10.3) instead. If it's stutter in new areas and not low FPS all the time, it's shaders compiling (Windows has no Steam shader pre-cache for DXVK); [dxvk-gplasync](https://gitlab.com/Ph42oN/dxvk-gplasync) reduces it a lot. If DXVK doesn't start at all, your GPU has no Vulkan support. |
| **Edges still look jagged far away** | Some of it is the 2011 engine (thin poles, cables, grates). Rendering at a higher resolution helps: in the gamescope launch option, use 1.5x or 2x your screen size in `-w`/`-h` (for example `-w 5160 -h 2160` on a 3440x1440 screen) and set the same resolution in the game's video options. |

## Textures

| Problem | Solution |
|---|---|
| **A texture looks wrong** | Press **F10** to confirm the pack causes it, then open an issue and say which pack it is. |
| **Something else** | Open an issue (button below) and attach `DS2TexInject.log`. |

<p align="center"><a href="https://github.com/sidnei-almeida/dead-space-2-texmod-linux/issues"><img alt="Need help Open an issue" src="https://img.shields.io/badge/Need%20help-Open%20an%20issue-ff5a3c?style=for-the-badge&labelColor=0d1a1f&logo=github&logoColor=white"></a></p>
