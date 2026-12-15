<div align=center style="text-align: center">
  
<h1 style="text-align: center"> Frostbite Modding Tool </h1>
The Frostbite Modding Tool (FMT) is a tool that has been in development since 2019 to create mods for EA / DICE Frostbite Engine games that can be deployed to multiple platforms.

</div>

---

<div align="center">

  ![TotalDownloads][downloads-total-shield]
  ![LatestDownloads][downloads-latest-shield]
  ![Release][release-shield]

</div>

[downloads-total-shield]: https://img.shields.io/github/downloads/fmtdev/fmt.releases/total?style=for-the-badge

[downloads-latest-shield]: https://img.shields.io/github/downloads/FMTDev/FMT.Releases/latest/total?style=for-the-badge

[release-shield]: https://img.shields.io/github/v/release/FMTDev/FMT.Releases?style=for-the-badge

## Summary

This tool enables you to modify game assets, graphics, font, text and tweak gameplay mechanics to generate mod files to use within the in-built mod manager. It supports the 
deployments to multiple platforms including PC (with Registry Support for game detection), Playstation 4 (PS4), Playstation 5 (PS5) and Nintento Switch.
## Special Note about Windows Smart App Control 

FMT is a free, hobby modding project and I do not currently have a code-signing certificate or the budget for one, so Windows Smart App Control's
VerifiedAndReputableDesktop policy blocks the DLLs when they are loaded. The standalone FMT.exe is unsigned as well, so it would be subject to the same policy. You would need to allow it through manually.

## Special Note about Windows Defender and other Anti Viruses
Windows Defender will mark the libraries included in Frostbite Modding Tool as malicious (usually wacatac.c) because of the application's ability to alter memory within active processes to enable modding for certain games. You must mark the folder as "safe" to all of your anti viruses.

## Credits
- EA Sports & DICE - Without their engine and suite of games, this tool and the addiction to modding them wouldnt exist. Many thanks to all those who develop it and Frostbite!
- [@CadeEvs / Frosty Toolsuite](https://github.com/CadeEvs/FrostyToolsuite) development team. As of September 2022, Frosty Toolsuite is open source on [GitHub](https://github.com/CadeEvs/FrostyToolsuite) but seems to be unmaintained? I would recommend that tool for most older Frostbite games.
- [FIFA Editor Tool](https://www.fifaeditortool.com/) development team. This tool **unofficially** adds support to compile to FIFA Mod Manager *.fifamod files.
- [DirectXTexNet](https://github.com/deng0/DirectXTexNet) - Used library and rewrote parts for latest Chunk File Collection texture import [LICENSE](https://raw.githubusercontent.com/deng0/DirectXTexNet/master/LICENSE)
- [CSharpImageLibrary](https://github.com/KFreon/CSharpImageLibrary) - Exceptionally helpful in creating a library for importing/exporting in game images & textures

## Supported Games
Please be aware some game support was deprecated. See the notes field for more information.

| Game         | Platform     | Supported    | Notes           |
|--------------|--------------|--------------|-----------------|
| BATTLEFIELD 1| PC           | 0%           |  |
| BATTLEFIELD 4| PC           | 0%           |  |
| BATTLEFIELD 5| PC           | 0%           |  |
| BATTLEFIELD 6| PC           | 0%           |  |
| CFB 27       | PC           | 50%          |  |
| Dead Space   | PC           | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| Dragon Age:VG| PC           | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| FC 24        | PC           | 100%         |                 |
| FC 24        | Switch       | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| FC 24        | PS4          | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| FC 25        | PC           | 100%         | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-26.10.9654.14105)    |
| FC 25        | Switch       | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-26.10.9654.14105)    |
| FC 25        | PS4          | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-26.10.9654.14105)    |
| FC 26        | PC           | 100%         | |
| FC 27        | PC           | 100%         | |
| FIFA 17      | PC           | 50%          | EXPERIMENTAL    |
| FIFA 18      | PC           | 25%          | EXPERIMENTAL    |
| FIFA 19      | PC           | 0%           | NO PROFILE      |
| FIFA 20      | PC           | 0%           | NO PROFILE      |
| FIFA 21      | PC           | 100%         | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.14.9170.27631)                |
| FIFA 22      | PC           | 75%          | NO MESH SUPPORT |
| FIFA 23      | PC           | 100%         | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.14.9170.27631)                |
| MADDEN 21    | PC           | 0%           | NO PROFILE       |
| MADDEN 22    | PC           | 0%           | NO PROFILE      |
| MADDEN 23    | PC           | 0%           | NO PROFILE      |
| MADDEN 24    | PC           | 0%           | NO PROFILE      |
| MADDEN 25    | PC           | 0%           | NO PROFILE      |
| MADDEN 26    | PC           | 50%          | |
| MADDEN 27    | PC           | 50%          | |
| NFS Unbound  | PC           | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| NHL 22       | PS4          | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| NHL 23       | PS4          | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| NHL 24       | PS4          | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| PGA Tour     | PC           | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |
| SKATE        | PC           | 0%           | ONLINE ONLY - NO PROFILE      |
| SWSquadrons  | PC           | 50%          | [Last supported release](https://github.com/FMTDev/FMT.Releases/releases/tag/FMT-25.17.9240.24186)    |

## Nuget Packages generated by this project

| Name         | Nuget Url     | GitHub Url | Downloads |
|--------------|--------------|----------------|----------------|
| FMT.Compilers   | https://www.nuget.org/packages/FMT.Compilers/ | | [![Download FMT.Compilers](https://img.shields.io/nuget/dt/FMT.Compilers?style=for-the-badge)](https://www.nuget.org/packages/FMT.Compilers/) |
| FMT.Core   | https://www.nuget.org/packages/FMT.Core/ | | [![Download FMT.Core](https://img.shields.io/nuget/dt/FMT.Core?style=for-the-badge)](https://www.nuget.org/packages/FMT.Core/) |
| FMT.Db   | https://www.nuget.org/packages/FMT.Db/ | | [![Download FMT.Db](https://img.shields.io/nuget/dt/FMT.Db?style=for-the-badge)](https://www.nuget.org/packages/FMT.Db/) |
| FMT.Ebx   | https://www.nuget.org/packages/FMT.Ebx/ | | [![Download FMT.Ebx](https://img.shields.io/nuget/dt/FMT.Ebx?style=for-the-badge)](https://www.nuget.org/packages/FMT.Ebx/) |
| FMT.FileTools   | https://www.nuget.org/packages/FMT.FileTools/ | | [![Download FMT.FileTools](https://img.shields.io/nuget/dt/FMT.FileTools?style=for-the-badge)](https://www.nuget.org/packages/FMT.FileTools/) |
| FMT.Hash   | https://www.nuget.org/packages/FMT.Hash/ | https://github.com/FMTDev/FMT.Hash | [![Download FMT.Hash](https://img.shields.io/nuget/dt/FMT.Hash?style=for-the-badge)](https://www.nuget.org/packages/FMT.Hash/) |
| FMT.InitfsSupport   | https://www.nuget.org/packages/FMT.InitfsSupport/ | | [![Download FMT.InitfsSupport](https://img.shields.io/nuget/dt/FMT.InitfsSupport?style=for-the-badge)](https://www.nuget.org/packages/FMT.InitfsSupport/) |
| FMT.Logging   | https://www.nuget.org/packages/FMT.Logging/ | | [![Download FMT.Logging](https://img.shields.io/nuget/dt/FMT.Logging?style=for-the-badge)](https://www.nuget.org/packages/FMT.Logging/) |
| FMT.Models.Assets   | https://www.nuget.org/packages/FMT.Models.Assets/ | | [![Download FMT.Models.Assets](https://img.shields.io/nuget/dt/FMT.Models.Assets?style=for-the-badge)](https://www.nuget.org/packages/FMT.Models.Assets/) |
| FMT.PluginInterfaces   | https://www.nuget.org/packages/FMT.PluginInterfaces/ | | [![Download FMT.PluginInterfaces](https://img.shields.io/nuget/dt/FMT.PluginInterfaces?style=for-the-badge)](https://www.nuget.org/packages/FMT.PluginInterfaces/) |
| FMT.ProfileSystem   | https://www.nuget.org/packages/FMT.ProfileSystem/ | | [![Download FMT.ProfileSystem](https://img.shields.io/nuget/dt/FMT.ProfileSystem?style=for-the-badge)](https://www.nuget.org/packages/FMT.ProfileSystem/) |
| FMT.Registry   | https://www.nuget.org/packages/FMT.Registry/ | https://github.com/FMTDev/FMT.Registry | [![Download FMT.Registry](https://img.shields.io/nuget/dt/FMT.Registry?style=for-the-badge)](https://www.nuget.org/packages/FMT.Registry/) |
| FMT.Resources   | https://www.nuget.org/packages/FMT.Resources/ | | [![Download FMT.Resources](https://img.shields.io/nuget/dt/FMT.Resources?style=for-the-badge)](https://www.nuget.org/packages/FMT.Resources/) |
| FMT.ServicesManagers   | https://www.nuget.org/packages/FMT.ServicesManagers/ | | [![Download FMT.ServicesManagers](https://img.shields.io/nuget/dt/FMT.ServicesManagers?style=for-the-badge)](https://www.nuget.org/packages/FMT.ServicesManagers/) |

## Open Source Projects

| Name         | GitHub Url |
|--------------|--------------|
| FMT.Hash | https://github.com/FMTDev/FMT.Hash |
| FMT.Registry | https://github.com/FMTDev/FMT.Registry |
| FMT.Madden26Plugin | https://github.com/FMTDev/FMT.Madden26Plugin |
| FMT.FifaAttribDbAppPlugin | https://github.com/FMTDev/FMT.FifaAttribDbAppPlugin |

## Open Source Game Profile Plugins

| Name               | GitHub Url   | Extra Info |
|--------------------|--------------|------------|
| FMT.Madden26Plugin | https://github.com/FMTDev/FMT.Madden26Plugin | Madden 26, Madden 27, College Football 27 |

## Where is the source code?

The source code for this project is a mixture of closed and open source projects, please see the (Open Source Projects) for the open source projects. This project is compiled and deployed using GitHub actions within the main closed source project.

## Video Tutorials

### How to Install Mods for FC 25
[![Watch the video](https://img.youtube.com/vi/Z-OLVsXOwyY/maxresdefault.jpg)](https://youtu.be/Z-OLVsXOwyY)

### How to Install Mods for FC 26
[![Watch the video](https://img.youtube.com/vi/ejoSjDPUSEM/maxresdefault.jpg)](https://youtu.be/ejoSjDPUSEM)

### Making your own Mods for FC 25
[![Watch the video](https://img.youtube.com/vi/2r7jW2PU81M/maxresdefault.jpg)](https://youtu.be/2r7jW2PU81M)

#FrostbiteModdingTool #FrostbiteEngine #GameModding #ModdingTool #Gaming #GameDevelopment #FrostbiteMods #ModdingCommunity #OpenSource #GitHub














