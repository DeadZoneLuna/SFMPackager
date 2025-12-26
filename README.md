# SFMPackager
GUI Tool for packing SFM content (mostly sessions for now) into ZIP

## Requirements
- [.NET Desktop Runtime 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) (For now)
- Windows 10 version 1607 or newer (Minimum, for now)

## Basic Usage
1. Download the repository using the green "Code" button and select "Download ZIP".
2. Extract all files from the archive into any folder.
3. Run `SFMPackager.exe`.
4. On first launch, the program will show a warning that the build is work in progress and then open the settings window.
5. Specify the path to `gameinfo.txt` from the Source Filmmaker folder  
   (usually `SourceFilmmaker/game/usermod`).
   This can be done automatically using the Detect button or manually.
6. Adjust other settings if required.

After that, the tool is ready to use.

## Adding DMX Files
To add DMX files that need to be packed:
- Right-click inside the empty area of the "DMX List".
- Select "Add dmx".
- Choose one or more DMX files and click "Open".
- The selected files will appear in the list.
- Click "Pack content" and wait for the process to finish.
- When the application requests it, select a location to save the ZIP archive. 
  It is recommended to choose a directory that does not require admin rights.

## Removing DMX Files
There are several ways to remove DMX files from the list:
1. Right-click on a DMX file and select "Remove dmx".
2. Hold CTRL, select multiple files, then right-click and choose "Remove dmx".
3. Hold SHIFT to select a range of files, then right-click and choose "Remove dmx".

## Note
The tool is still under development. Bugs or performance issues may occur.  
If encounter any problems, please report them in the GitHub Issues section.  
It is recommended to attach the output log file, which is created next to the executable on each launch.

---

## Dependency Detection Features
| DMX (SFM Sessions)                                                                                                                                    |
| ------                                                                                                                                                |
| Maps (BSP) in each **DmeFilmClip** (activeClip/subClipTrackGroup (shots))                                                                             |
| Sounds (WAV/MP3) in each **DmeSoundClip/DmeGameSound** (trackGroups)                                                                                  |
| Overlay Materials (VMT) in each **DmeMaterialOverlayFXClip** (trackGroups)                                                                            |
| Skybox from sv_skyname (concommands)                                                                                                                  |
| Sprites (VMT) in each **DmeGameSprite** (scene)                                                                                                       |
| Models (MDL) with material overrides (VTF) in each **DmeGameModel** (animationSets/scene)                                                             |
| Instance Particles/Particle (PCF) from files in each **DmeGameParticleSystem** with childs (*particle system*/*particleFiles* in animationSets/scene) |
| Gobo light textures (VTF) in each **DmeProjectedLight** (animationSets/scene)                                                                         |

| BSP                                                                                                 |
| ------                                                                                              |
| Model/Prop entities with **prop, npc, asw, generic, weapon, cycler** prefixes                       |
| Entities with **material/texture** property                                                         |
| Entities with **snapshot_file** (PCF) property                                                      |
| [**Patch**](https://developer.valvesoftware.com/wiki/Patch) materials                               |
| Skyboxes (all six sides with LDR/HDR textures)                                                      |
| [Detail Props](https://developer.valvesoftware.com/wiki/Detail_props) (without mdl support for now) |
| Static props                                                                                        |

| MDL                                                                                                                                                                                                      |
| ------                                                                                                                                                                                                   |
| VVD, VTX, ANI, PHY, PRE (Only common **PRE** files for now*)                                                                                                                                             |
| [Include Models](https://developer.valvesoftware.com/wiki/$includemodel)                                                                                                                                 |
| All possible model materials (include [Skins](https://developer.valvesoftware.com/wiki/$texturegroup))

| VMT                                                                                                                                                                                                                                                                                       |
| ------                                                                                                                                                                                                                                                                                    |
| **[include, insert, replace](https://developer.valvesoftware.com/wiki/Patch), $fallbackmaterial, [$underwateroverlay](https://developer.valvesoftware.com/wiki/Water_(shader)), [$crackmaterial](https://developer.valvesoftware.com/wiki/Making_a_custom_breakable_surface)** properties |
| Deep scan VMT properties (include [conditional](https://developer.valvesoftware.com/wiki/Material_optimization)) to find all possible (125~) texture properties supported by sfm. ([List](/SupportedVMTTextureList.txt))                                                                  |

| PCF                                                                                                                       |
| ------                                                                                                                    |
| Recursive childs **DmeParticleSystemDefinition** in parent **DmeParticleSystemDefinition** to find all possible particles |
| **renderers** element to find models in particle                                                                          |
| **material** attribute                                                                                                    |

---

## TODO
- **Drag and drop** for **'DMX List'**
- "Filesystem" in *uSource.Core* needs to be refactored. In its current state, it may require more memory and is not very fast at searching for files! (also does not support absolute paths yet! :/)
- Support for the path to the VVD/VTX from **studiohdr2_t** and **studiohdr_t**, because engine trying search VVD/VTX path from there first. (Valve... why..?)
- Material replacements from VTX (some lods can be use different materials after switch)
- Support MDLs from [Detail Props](https://developer.valvesoftware.com/wiki/Detail_props)
- particles_manifest.txt (PCF)
- Add **materialOverlay** support in **DmeFilmClip** (activeClip/subClipTrackGroup (shots))
- Add **DmeEnginePostFXClip** & **DmeColorCorrectionFXClip** support in **DmeTrack**
- Minimize spam in logs when some sub-dependencies not found. (At the moment, this can be very confusing)
- Allow users to control which content will be processed and which will be skipped if they want certain content not to be packed (e.g., private models, textures, particles, etc.) + Also, by default, ignore the packing of built-in content from SFM (with the option to disable this if built-in SFM content needs to be packed).
- Fix support KeyValue DMXes, for now is crashes :(