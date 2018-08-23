|  **Game** | **Distro** | **Driver** | **Specs** | **Notes** |
|  :------: | :------: | :------: | :------: | :------ |
|  **10 Seconds Ninja** | Ubuntu 18.04 | NVIDIA 396 | Intel i5-3210M  NVIDIA GeForce 610M | works fine |
|  **100% Orange Juice** | Kubuntu 18.04 | Mesa 18.1.6 | i5 3570 / RX 480 8GB | No noticeable issues |
|  **200% Mixed Juice!** | Elementary OS 0.4.1 Loki  | NVIDIA 396.51 | FX-6100 / GTX 1050 | No noticeable issues |
|  **20xx** | xubuntu 18.04 | nvidia 39something | i5 / gtx 970 | tested earlier with steam through wine and it worked then also |
|  **A Ghost of a Tale** | Ubuntu 18.04 | radeon Mesa 18.1.5 | i7-4770 / R7 260x | need to use the following settings: "PROTON_USE_WINED3D11": "1" and "PROTON_NO_ESYNC": "1" you can find this setting file in .steam/steamapps/common/Proton(version)/ |
|  **Ace Combat: Assault Horizon** | Ubuntu 18.04.1 | AMD open source from PPA mentioned in FAQ | AMD Ryzen 2700X - AMD Radeon RX 480 |  |
|  **Age of Empires II: HD Edition** | ArchLinux | NVIDIA 396.51 | i7-8700K / Nvidia GTX 1080 | Workaround: Rename the game executable to Launcher.exe |
|  **Age of Empires II: HD Edition** | Arch Linux (Kernel 4.18.1-arch1-1-ARCH #1) | radeon/R600 (mesa 18.1.6-1) | Intel(R) Core(TM) i7-3612QM CPU @ 2.10GHz | Performance is a bit on the low side, requires workaround: https://steamcommunity.com/app/221380/discussions/2/828935361270250345? |
|  **Age of Empires II: HD Edition** | Manjaro Stable | NVIDIA 396.51 | TR 1900x / NVIDIA GTX 1070 | Renamed the Aok executable to Launcher.exe, otherwise works perfectly |
|  **Age of Mythology** | Kubuntu 18.04 | Mesa 18.3-devel | i5-3210/Intel HD 4000 | Must skip launcher |
|  **Airport Madness 3D** | Fedora 28 | Nvidia 390.48 | Intel i7-4770K, Nvidia GTX 780Ti | Game just works perfectly, no slowdowns, performance is good, there is music and sounds. |
|  **Airport Madness: World Edition** | Fedora 28 | Nvidia 390.48 | Intel i7-4770K, Nvidia GTX 780Ti | The game starts fullscreen, if you then go to a window, you can't go back to proper fullscreen. |
|  **Alan Wake** | Kubuntu 18.04.1 | Mesa 18.3.0-devel | Ryzen 7 2700X / AMD R9 Fury |  |
|  **Alien Swarm: Reactive Drop** | Kubuntu 18.04.1 LTS | ? | Intel i5-6500 3.20GHz / R9 280 |  |
|  **Allods Online (English Version)** | Kubuntu 18.04 | open source Intel Mesa drivers | Intel HD 3000 | The Steam API dll needs to be deleted from the game folder, otherwise the game complains about Steam "not running" |
|  **Audiosurf** | KDE Neon 5.13 | NVIDIA 396.51 | Ryzen 5 1600 / GTX 960 | No noticeable issues. |
|  **BADASS** | Ubuntu 18.04.1 | NVIDIA 396.1 | i5-3230M/ GTX 670MX | Just a few minutes. But It should be okay. |
|  **Banished** | Manjaro | NVIDIA 396.51-1 | 4770K, GTX 970 | Sound works. |
|  **Banished** | Antergos | mesa 18.1.6 | i7-7700HQ / Intel(R) HD Graphics 630 | No sound by default, xact required (#54) |
|  **Banished** | Ubuntu 16.04.5 (Kernel 4.4.0 | radeon | A6-3670 / R9 270 | No sound |
|  **Batman: Arkham Origins** | Linux Mint 19 | Nvidia 396.51 | AMD Ryzen 1700 / Nvidia GTX 1080 |  |
|  **Battlefield: Bad Company 2** | Antergos | NVIDIA 396.51-6 | Ryzen 7 1700X / GTX 1070 | It's slightly choppy at max graphical settings during intense action |
|  **BATTLETECH** | Manjaro 17.1.12 | Mesa  18.1.6-1 | i5-3570K / R9 380 | [FIX BECAUSE I FORGOT THE APPID]<br/><br/>"Performance is the same as on Windows, but the game will only work with two workarounds:<br/><br/>1) It must be launched with the '-force-glcore' parameter<br/>2) The CCCP codec pack must be installed in the Proton prefix as follows.<br/><br/>a) Download the CCCP latest 32 and 64 bit codecs from cccp-project.net<br/>b) Navigate to the folder where the .exes are located and open a terminal<br/>c) Run the following commands. An installer will appear for each of them.<br/>WINEPREFIX=""$HOME/.steam/steam/steamapps/compatdata/637090/pfx"" wine Combined-Community-Codec-Pack-2015-10-18.exe<br/><br/>WINEPREFIX=""$HOME/.steam/steam/steamapps/compatdata/637090/pfx"" wine Combined-Community-Codec-Pack-64bit-2015-10-18.exe<br/>d) Enjoy BATTLETECH<br/><br/>So far the game has been tested vanilla and with the latest RogueTech. I am not sure if the mod injector itself works, since I copied the files over from Windows, but after the modified Assembly-CSharp.dll has been created everything runs as expected.<br/><br/>BUGS: Sound distortion while loading missions, but only on the loading screen. After the 'BEGIN MISSION' button is pressed the sound is normal." |
|  **Bejeweled 3** | OpenSuse Leap 15.0 | ? | NVidia 1080 ti |  |
|  **Bejeweled 3** | Solus 3.9999 (Kernel 4.17.14-86.current) | Mesa 18.1.6-97 | Ryzen 1700 / R9 290X | Works perfectly |
|  **Binary Domain** | Debian sid | Mesa 18.1.5, DRM 3.25.0, 4..0-1Mesa 18.1.5, DRM 3.25.0, 4.17.0-1-amd64-amd64 | A10-7890k / RX 560 | Necessary to run included configuration utility before launching the game |
|  **BioShock** | Ubuntu 16.04 | Nvidia 384.130 | i7-7700HQ / GTX 1060m | Played through intro, no issues. Starts in 1024x768, but resolution can be changed in-game |
|  **BioShock** | Ubuntu 18.04 | Nvidia 396.51 | i5-6600K / GTX 980 Ti | Had to switch resolution, go windowed and back. Otherwise very smooth. |
|  **BioShock** | Manjaro | Nvidia 390.48 | GeForce 820M |  |
|  **BioShock** | XUbuntu 18.04.1 | Nvidia 390.48-0ubuntu3 | Intel i5-7200U/Nvidia 940MX | After installing I needed to restart Steam |
|  **BioShock** | Fedora 28 64-bit (kernel 4.16.3) | Mesa 18.0.1 | i7-7600U / iGPU HD 620 | No issues whatsoever |
|  **Blackguards** | Kubuntu | Mesa 18.3.0-devel - padoka PPA | Ryzen 5 1600 / AMD RX560 | no |
|  **Blockland** | Fedora 28 64-bit (Kernel 4.17.14) | Mesa 18.0.5 | AMD Athlon X4 760K Quad (4) @ 4.100GHz / GTX 750 Ti |  Runs flawlessly |
|  **Blood Bowl: Legendary Edition** | Mint 19 | Nvidia 396.51 | AMD FX 8350/ GTX 970 |  |
|  **Bloodstained: Curse of the Moon** | Ubuntu MATE 18.04 | NVIDIA 396.51 | i7-4770k | Retro style game, so no performance issues. |
|  **Borderlands** | Ubuntu | 396.51 | i7-6700HQ @ 2.60GHz / GP104M [GeForce GTX 1070 Mobile] | Maybe you have to lower some graphic values for max performance. |
|  **Botanicula** | Debian unstable | nVidia 390.77 | i5-7400 / nVidia GTX 1070 | Works perfectly |
|  **Brawlhalla** | Xubuntu 18.04 | Nvidia 396.51 | i7 2600 / GTX 960 4 GB | Perfect, no cons! |
|  **Bullet Soul Infinite Burst** | Elementary OS 5.0 | Mesa 18.3.0-devel padoka | TR 1900x / RX 56 |  |
|  **Burnout Paradise: The Ultimate Box** | Arch Linux (Kernel 4.17) | Nvidia 396.45 | Intel i3-4150 / GTX 750ti |  |
|  **Burnout Paradise: The Ultimate Box** | Ubuntu 18.04 | Mesa 18.0.5 | Ryzen 1700 / RX Vega 56 |  |
|  **Burnout Paradise: The Ultimate Box** | Linux Mint 18 64-bit (Kernel 4.14) | amdgpu | i3-6100 / Radeon R9 380 | Steam Controller doesn't initially show up. Use the keyboard to get to the point where you can drive, and then manually set each button to Steam Controller input. After this, it works fine. |
|  **Call of Duty Modern Warfare 2 SP/MP** | Gentoo | AMDGPU / Mesa 18.20-rc3 | Ryzen 1800x / AMD R9 380 | Runs buttery smooth at high FPS, 1920x1080, graphics set to "extra". Multiplayer runs excellent. |
|  **Call of Juarez: Gunslinger** | Ubuntu 18.04 | 390.48 | Xeon E3 1231v3 / GTX 750 | Works out of the box |
|  **Car Mechanic Simulator 2015** | Arch Linux | Mesa 18.1.6 | i5-5500K / RX 470 | Needs Steam runtime |
|  **Carcassonne: The Official Board Game** | Ubuntu 18.04.1 | Nvidia 390.77 | i5-6600K / Nvidia GTX 1060 | online play not tested |
|  **Castle Crashers** | Debian Stretch | Nvidia 296.54 | i7-4770k / GTX 1080ti |  |
|  **Castle Crashers** | Manjaro | NVIDIA 390.77 | NVIDIA GeForce 820M |  |
|  **Castle Crashers** | Antergos | AMDGPU/RadV ? | AMD A10 8700P |  |
|  **Castle Crashers** | Manjaro Testing | NVIDIA 396.51 | i7-8700K | Runs completely great |
|  **Castle Crashers** | Solus 3.9 64-bit (Kernel 4.17.14) | Mesa 18.1.6 | i5-3570K / HD 7979 | Works with wireless Xbox 360 controller receiver |
|  **Castle Crashers** | Kubuntu | Mesa 18.3.0-devel - padoka PPA | Ryzen 5 1600 / AMD RX560 | no |
|  **Castle Crashers** | Arch Linux 4.17.14-arch1-1-ARCH | NVIDIA 396.51-1 | AMD FX9370 Black Edition | Xbox 360 wired clone controller(Datafrog brand) mapped perfectly |
|  **Castle of Illusion** | Ubuntu 16.04 | AMDGPU / Mesa | Ryzen 1700, RX 580 | When exiting to the menu, there is some graphical corruption. This is the ONLY problem i've observed |
|  **Cat Quest** | Kubuntu 18.04.1 (Kernel 4.17.3) | NVIDIA 396.51.02 | Intel E5-1660 / GTX 1080 11Gbps | Controller input works, no graphical glitches with DXVK. Candidate for Whitelisting! |
|  **Caveblazers** | Antergos | Mesa 18.1.6-1 | Intel HD 530 |  |
|  **Cinemaware Anthology: 1986-1991** | Mint 19 | Nvidia 396.51 | AMD FX 9350/GTX  970 |  |
|  **Civilization IV Beyond the Sword** | Kubuntu 18.04 | Mesa 18.3.0-devel | i5-3210, Intel HD 4000 | Didn't try to install mods or play for very long |
|  **Civilization IV: Beyond The Sword** | Kubuntu 18.04 | Nvidia 390.48 | AMD FX8350 / GTX 660 | Installation, movie intro and five minutes of gameplay work perfectly |
|  **Clicker Heroes** | Antegos (Kernel 4.18.3) | NVIDIA 396.51 | Ryzen 3 1200 / GT 1030 | No |
|  **Cogmind** | Xubuntu 18.04.1 | NVIDIA 390.48 | Ryzen 5 1600 | Runs perfectly! |
|  **Cognition: An Erica Reed Thriller** | Kubuntu 18.04 | NVIDIA 396.51 | AMD FX8350 / NVIDIA GTX660 | Installs and runs fine.  Tested 10 minutes of gameplay with no problems at all. |
|  **Coin Crypt** | Debian Stretch | AMD Mesa 13.0.6 | Ryzen 5 1600 / HD 7950 | No noticeable issues |
|  **Command & Conquer 3: Kane's Wrath** | Fedora 28 x86_64 | ? | i5 / switchable graphics (Intel HD 4000 and AMD Radeon 530) |  |
|  **Command & Conquer 3: Kane's Wrath** | Kubuntu 18.04.1 | mesa 18.1.6 | Ryzen 5 1600 / AMD RX580 |  |
|  **Command & Conquer 3: Tiberium Wars** | Ubuntu 16.04.5 | ? | Dell Inspiron 3537, i5, 8gb ram, 256gb ssd, Intel HD 4400 integrated graphics | works perfectly |
|  **Command & Conquer 3: Tiberium Wars** | Kubuntu 18.04.1 | mesa 18.1.6 | Ryzen 5 1600 / AMD RX580 | Works perfectly |
|  **Command & Conquer: Red Alert 3** | openSuse Tumbleweed | Mesa 18.1.5-204.2 | R5 2600 / RX 580 | The game takes a while to start (around 1 minute), the performance is locked at 30 fps even though vsync is disabled. There were some minor graphical glitches from time to time but they are not permanent and don't disturb the gameplay) |
|  **Command & Conquer: Red Alert 3 - Uprising** | KDE Neon 5.13 | NVIDIA 396.51 | i5 4670 / GTX 1060 |  |
|  **Command & Conquer: Red Alert 3 - Uprising** | Arch Linux (Kernel 4.17) | Nvidia 396.45 | Intel i3-4150 / GTX 750ti | Tested tutorial missions |
|  **Company of Heroes** | Ubuntu 18.04 | Nvidia 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **Company of Heroes** | Xubuntu 18.04.1 (Kernel4.15.0-32-generic) | Nvidia 396.51 | I7 4770K/GTX 970 | I was even able do internet multiplayer with a windows player ! As the host. |
|  **Company of Heroes** | Arch Linux 64-bit (Kernel 4.17.14) | i915 | i3-3271U / Intel HD 4000 | Works flawlessly. |
|  **Contrast** | Archlinux 64-bit (Kernel 4.18.3) | NVIDIA 396.51 | i7-7700HQ / GTX 1060 | Solid 60 FPS in the beginning areas. Game was not tested further. No bugs to report. |
|  **Cossacks: Art of War** | Ubuntu 18.04 | Nvidia 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **Crash Bandicoot N. Sane Trilogy** | Antergos 64-bit (Kernel 4.18.3) | Mesa 18.1.6 |  AMD Ryzen 7 1700X / Vega 56 | Need to start steam in offline mode.<br/>Game might need to be started with -4kb argument first time. |
|  **Crayon Physics Deluxe** | Debian stretch (custom kernel, 4.18.3) | Mesa 18.1.6 | Ryzen 5 1600 / RX 470 | No sound. (I'm using ALSA with a custom ~/.asoundrc.) |
|  **Crazy Taxi** | Arch Linux | Nvidia 396.51 | i7-4790K / GTX 750 Ti | Config screen works fine, but hangs at loading screen. EDIT: works with steam-runtime |
|  **Crazy Taxi** | Antergos | ? | ? | No noticeable issues |
|  **Crazy Taxi** | Ubuntu 16.04 | NVIDIA 396.51 | i7-2700K / GTX 970 | no noticeable issues |
|  **Crazy Taxi** | Manjaro Stable 64-bit (Kernel 4.14.65) | Nvidia 390 (Bumblebee) | i5 3210m | Runs great |
|  **Crimson Clover** | SteamOS | ? | FX 8350 / 1050ti | Complete playthrough. No issues. |
|  **Critter Crunch** | Gentoo Linux | Nvidia 396.24 | i7-3770k | Works fine, didn't test multiplayer but the leader boards work |
|  **Crusader Kings 2** | Ubuntu 16.04 | Nvidia 390.77 | Quadro M1200 |  |
|  **Crusader Kings Complete** | Kubuntu | Mesa 18.3.0-devel - padoka PPA | Ryzen 1600 / AMD RX560 | no |
|  **Crysis ** | Manjaro | Nvidia 390.48 | GeForce 820M | Ran for a few minutes |
|  **Crysis 2** | Arch | NVIDIA 396.51 | 7700k/GTX 970 | Minor performance loss |
|  **Crysis 2 Maximum Edition** | KDE Neon 5.13 | NVIDIA 396.51 | i5 4670 / GTX 1060 | Have to turn off steam overlay, else there is heavy stuttering |
|  **Crysis 2 Maximum Edition** | Fedora 28 | amdgpu 18.0.1 | r7-1700/Radeon RX 580 | Initial error that GPU was not recognized. Also had some difficulty changing resolution. |
|  **Cuphead** | Ubuntu 18.04.1 | ? | TR 1950X / GTX 1080Ti | Works great with Xbox One Controller |
|  **Cuphead** | Solus Budgie | NVIDIA 390.77 | FX-6300 / GTX 750 TI | Didn't test controller support |
|  **Daikatana** | Debian Testing | NVIDIA 390.77 | i5-4690 / GTX 660OC | John Romero is going to make you his bitch |
|  **Dariusburst Chronicle Saviours** | Elementary OS 5.0 | Mesa 18.3.0-devel padoka | TR 1900x / RX 56 |  |
|  **DARK SOULS™ III** | Mint 19 64-bits (Kernel 4.15) | GTX 1050 Ti | Ryzen 3 1200 | Like 60%~70% of Windows performance, noticeable dips when entry new zones.  |
|  **DARK SOULS™ III** | openSuse Tumbleweed (Kernel 4.18) | NVIDIA 390.77 | i7-8700K / GTX 1070 | Runs perfectly fine. However, it takes very long to load (when I launch the game, it stays at a black screen for a long time). |
|  **DARK SOULS™: Prepare To Die™ Edition** | Arch Linux | Nvidia 396.51 | I5 3550 / GTX 1060 | You need to disable Steam Controller system to use a joystick. |
|  **DARK SOULS™: Prepare To Die™ Edition** | Ubuntu 18.04.1 LTS | 3.0 Mesa 18.0.5 | i7-6700k / AMD R9 FURY X | No issues, only tested first area. |
|  **Dark Void Zero** | Kubuntu 18.04.1 64bit | propierty GPU Driver ? | GeForce GT 240  |  |
|  **Darkness Within 2: The Dark Lineage Director's Cut Edition** | Ubuntu 18.04.1 LTS | Mesa 18.03.0 | I5 3570k / AMD HD 7870 | No noticeable issues |
|  **Dead Island Riptide** | Linux Mint 19 | NVIDIA 396.51 | AMD Ryzen 1700 / Nvidia GTX 1080 | Great performance, no workarounds needed |
|  **Dead Space** | Arch | mesa 18.1.6-1 | i3-540 / Radeon HD6850 | Lower FPS |
|  **Dead Space** | Debian unstable | NVIDIA 390.77 | i5-7400 / NVIDIA GTX 1070 | Works perfectly |
|  **Dead Space 2** | Arch | NVIDIA 396.51 | i7-4770K / GTX 970 | Ran at stable 60 FPS |
|  **Deadlight** | Ubuntu 16.04 | Mesa/ AMDGPU | Ryzen 1700, RX580 |  |
|  **Death Skid Marks** | Gentoo | Nvidia 396.51 | i7-6700HQ / GTX 950M | Sound effects, but not music, do not work (which is not really a detriment in this) |
|  **Deathsmiles** | Debian 9 | amdgpu | i7-6500U / Radeon R7 M340 (Intel HD 520) |  |
|  **Deathsmiles** | SteamOS | ? | FX 8350 / 1050 ti |  |
|  **Deathstate: Abyssal Edition** | Solus | Mesa ? | Ryzen 5 2400g | No noticeable issues |
|  **Deep Rock Galactic** | Ubuntu 18.04 | NVIDIA 396.51 | ? | No noticeable issues |
|  **Désiré** | Arch Linux 64-bit (Kernel 4.18.3) | NVIDIA 396.51 | i5-4690K / GTX 960 | The game seems to work without any problems. There was a Linux version in the past but was removed - also the game tested is removed from steam and was re-released under different id. |
|  **Deus Ex: Game of the Year Edition** | Kubuntu 18.04 | NVIDIA 396.51 | i5-3470 / GT 1030 | No noticeable issues |
|  **Deus Ex: Human Revolution Director's Cut** | Ubuntu 18.04 | NVIDIA 396.51 | Ryzen 7 2700X / GTX 1060 6GB | 60 FPS with occasional drops+stutter, but win version did that too (engine feature) |
|  **DiRT 3 Complete Edition** | Linux Mint Rosa | Default Open Source driver ? | AMD A4-6300, a4's igpu (HD 8370D) |  |
|  **DiRT 3 Complete Edition** | Arch Linux 64-bit (Kernel 4.17.14) | i915 | i3-3271U / Intel HD 4000 | Works out of the box.  |
|  **Dishonored** | Ubuntu 18.04 | NVIDIA 396.51 | i5 6600k / GTX 980 Ti | No noticeable issues |
|  **Dishonored** | Debian unstable | NVIDIA 390.77 | i5-7400 / NVIDIA GTX 1070 | Works perfectly, though maybe with some FPS drops, worked perfectly with Wine |
|  **Dishonored** | Ubuntu 18.04.1 LTS | 3.0 Mesa 18.0.5 | i7-6700k / AMD R9 FURY X | 60+fps, high settings, 1080p |
|  **Dishonored** | Ubuntu 18.04 | Mesa 18.3.0-devel | Ryzen 5 1400 / RX 580 | There's some frame lag when initially loading the front menu |
|  **Dishonored** | Arch Linux 64-bit (Kernel 4.18.3-zen) | NVIDIA 396.54 | Ryzen 7 1700X / GTX 1070 | 2560x1440, maxed, FoV 100, mostly 80-110FPS, rare drops down to 60 |
|  **Divinity: Dragon Commander** | Fedora | Nvidia 396.51 | i7-4770K / GTX 770 |  |
|  **DoDonPachi Resurrection** | Elementary OS 5.0 | Mesa 18.3.0-devel padoka | TR 1900x / RX 56 |  |
|  **Domina** | Linux Mint 19 x64 (Kernel 4.17.10) | NVIDIA 390.77 | i7-6700HQ / GeForce GTX 960M | Works great. |
|  **DOOM** | Ach Linux 64-bit 4.17.14-arch1-1-ARCH | NVIDIA 396.51 | i7-7700k / GTX 1070 | Vertical Sync on 144Hz Monitor works - use full screen instead of fullscreen windowed for best performance and graphics.  |
|  **Doom (2016)** | Antergos | Mesa 18.1.6 | i5 6500, R9 380 | On Arch based distros you need to run the game via Steam (Runtime), and set "+r_renderapi 1" as a launch option to launch the game in Vulkan. It does not work in OpenGL mode. |
|  **DOOM (2016)** | Ubuntu 18.04 LTS | NVIDIA 396.54 | i5-4690K / NVIDIA GTX 1080 | Framerate Spikes but otherwise stable |
|  **DOOM (2016)** | Solus 3.9999, latest sync | NVIDIA 390.77 | i7-7700HQ / GTX 1080 Ti | Vulkan version works @60FPS, OpenGL @50FPS |
|  **DOOM (2016)** | Mint 19 64-bits (Kernel 4.15) | NVIDIA 396.51 | Ryzen 3 1200 / GTX 1050 Ti | Almost 100% of windows performance. Flawless. |
|  **Doom III BFG Edition** | Ubuntu 18.04 | ? | Intel(R) Xeon(R) CPU E3-1505M v5 @ 2.80GHz / Quadro M2000M | Haven't played for any extended time. It starts and just works. |
|  **Double Dragon Neon** | Debian Stretch | Nvidia 396.54 | i7-4490K / GTX 1080ti |  |
|  **Downwell** | Ubuntu 18.04 | NVIDIA 396.51 | i5-6600K / GTX 980 Ti | No noticeable issues after one run |
|  **Downwell** | Arch Linux | NVIDIA 396.51 | Nvidia GeForce GT 730 | Runs perfectly provided you expand the file descriptors like the github says, which maybe people should follow |
|  **Downwell** | Arch Linux | Nvidia 396.51-5 | i5-4670K @ 3.8GHz, GTX 770 | It would initially crash from `eventfd: Too many open files`; I increased the file descriptor limit, and it no longer crashes. See here: https://github.com/zfigura/wine/blob/esync/README.esync#L9 |
|  **Dragon Age: Origins - Ultimate Edition** | Debian unstable | NVIDIA 390.77 | i5-7400 / NVIDIA GTX 1070 | Works perfectly |
|  **Dragon Age: Origins - Ultimate Edition ** | Arch Linux 64-bit (Kernel 4.18.3) | NVIDIA 396.51 | i5-3570 / GTX 970 | Everything seemed to work |
|  **Dreamfall: The Longest Journey** | Arch Linux | Nvidia 396.51 | 3770k / Nvidia 1080TI |  |
|  **DuckTales Remastered** | Ubuntu 18.04 | nvidia 396.51 | Intel i7 6700HQ / GeForce GTX 1060 | flawless |
|  **Dungeon of the Endless** | Fedora 27 | Nvidia 390.48 | i7-5820K / GTX 1060 | No noticeable issues. Detected previous save game and was able to open 3 doors and place modules w/ no issues |
|  **Dungeon of the Endless** | Solus | NVIDIA 390.77 / Mesa 18.1.6 | FX-6300 / NVIDIA GTX 960 4GB | No issues. |
|  **Dungeon of the endless** | Arch Linux | NVIDIA 396.45 | i5-4460 | No noticeable issues. Detected previous save game and was able to open 3 doors and place modules w/ no issues |
|  **Dungeon Siege III** | Ubuntu 18.04 LTS | Mesa 18.3.0-devel | I5-4690k/R9 280 | 1080p/60 fps. Wired Xbox 360 controller functioned perfectly. |
|  **Duskers** | Manjaro XFCE 17.1.12 |  | i5 3570k / AMD R9 380 | Also available native, but I always ran it through wine-steam because the native version had problems launching. |
|  **ELEX** | Ubuntu 18.04 64-bit | Mesa 18.3 (git from 22.09.2018) | Ryzen 5 1600X | ~80% of native Windows performance |
|  **Endless Space** | Ubuntu 18.04 | NVIDIA 396.51 | Ryzen 7 2700X / GTX 1060 6GB | Online MP not tested. |
|  **Endless Space** | Debian unstable | NVIDIA 390.77 | i5-7400 / NVIDIA GTX 1070 | Works perfectly |
|  **ESCHATOS** | Ubuntu 18.04 64-bit | NVIDIA 396.51 | FX-8320 / GTX 1080 | Essentially flawless |
|  **Eternal Card Game** | Neon 5.13 | NVIDIA 384.130 | i7 6700K / NVIDIA GTX 1080 TI | Possible audio issue (crackling sound effects) when changing windows with alt+tab. May be linked to menus, did not occur consistently. |
|  **Eternal Card Game** | Antergos 64-bit (Kernel 4.18.3) | Mesa 18.1.6 | i5-4690K / R9 280 | No noticeable issues |
|  **Evil Genius** | Sabayon Linux 18.09 | Mesa 18.1.6 | i7-7700K / Radeon RX 580 | Couldn't figure out how to get the widescreen patch to work with it, probably a DLL override issue |
|  **EYE Divine Cybermancy** | Slackware 14.2 | NVIDIA 396.24 | FX-8350 / GTX 770 |  |
|  **F.E.A.R.** | Solus 3.9999, latest sync | Mesa 18.1.6 | R7 1700x, RX VEGA 56 | No issues detected. Runs perfectly. |
|  **Fallout: New Vegas** | Debian buster/sid 64-bit (Kernel 4.16.0-2-amd64) | NVIDIA nvidia-driver 390.48-3 | GeForce GTX 750 Ti | None |
|  **Fate of the World** | Fedora 28 | nVidia 396.51 | i7-6700HQ / GTX970m | Seems a bit slow to load before the intro / menu but runs perfectly |
|  **Fate of the World** | Ubuntu 16.04 | Intel HD 4000 | i5 3320 | (except some weird leftovers when shutting down/taking a while to exit properly) |
|  **Fate of the World: Tipping Point** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **FEMINAZI: The Triggering** | Ubuntu 18.04 16 GB RAM | NVIDIA 396.51 | Ryzen 5 1500X / GTX 1070 8GB | Haven't tested fullscreen |
|  **FEZ** | Fedora 28, 64-bit (Kernel 4.17.14) | Nvidia 390.48 | Intel i7-4770K / Nvidia GTX 780 Ti | I made a mistake, FEZ actually has a native Linux release... So could you delete my previous entry, and this entry for for FEZ? I'm sorry for giving you extra work. |
|  **Fhtagn! - Tales of the Creeping Madness** | Ubuntu 18.04.1 64-Bit (Kernel 4.15) | NVIDIA 390 | i7-8750H/GTX 1050 TI Mobile | Works perfectly |
|  **FINAL FANTASY VII** | Linux Mint 19 | NVIDIA 396.51 | AMD FX 8350 / GTX 1080 |  |
|  **FINAL FANTASY VII** | Manjaro | Nvidia 396.51 | Ryzen 5 1600 / GTX 970 |  |
|  **FINAL FANTASY VII** | Gentoo | Mesa 18.2 / AMDGPU | i5 / Radeon RX 580 |  |
|  **FINAL FANTASY VII** | Arch Linux 64-bit (Kernel 4.18.1) | Mesa 18.1.6 | Intel Core i5-3337U / iGPU | Requires Square Enix account to login. Game runs! |
|  **Final Fantasy XII THE ZODIAC AGE** | Linux Mint 19 | NVIDIA Driver Version 396.51 | NVIDIA GTX 970 / Intel Core i7 5820k | Configuration utility won't run from Steam - launch FFXII_TZA_GameSetting.exe via Wine in a terminal in the game's installation directory to configure video settings. |
|  **Flatout (1)** | Linux Mint 18.3 | NVIDIA 396.51 | NVIDIA GTX 660 | Works flawless. |
|  **Flatout 2** | Ubuntu 18.04.1 | Mesa 18.3.0 | I5 4460/AMD RX 580 | Works like it is on windows |
|  **Flatout 2** | Linux Mint 18.3 | Nvidia 390.77 | i5-6500 / GTX 460 |  |
|  **Flight Control HD** | Fedora 28 | Nvidia 390.48 | Intel i7-4770K / Nvidia GTX 780 Ti | Game runs great, menu options all work. Music plays, sounds play. All great. Did not test trackpad mode, I don't have a trackpad. |
|  **Fortified** | Ubuntu 64-bit (Kernel 4.15) | NVIDIA 396.51 | i5 4460 / GTX 960 | Pretty good. No workarounds. |
|  **Four Last Things** | Ubuntu Mate 16.04 | ? | i7-7500U / Intel 5916 |  |
|  **Frostpunk** | Manjaro Stable 64-bit Kernel (4.18.3) | Mesa 18.1.6 | Ryzen 5 1600 / RX 480 | Everything working. Performance is great. |
|  **Full Spectrum Warrior** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **Gabriel Knight: Sins of the Fathers 20th Anniversary Edition** | Ubuntu 18.04.1 LTS | Mesa 18.3.0 | I5 3570k / AMD HD 7870 | No noticeable issues |
|  **Galactic Civilizations II** | Mint 19 | Kernel 4.18 | 8350/ R9 280x |  |
|  **Galactic Civilizations II** | Antergos | Mesa 18.1.6-1 | Intel HD 530 |  |
|  **Galcon Fusion** | Fedora 28, 64-bit (Kernel 4.17.14) | Nvidia 390.48 | Intel i7-4770K / Nvidia GTX 780 Ti | Performance: very good, no FPS drops or lag.<br/><br/>Music and sound work.<br/><br/>Options menu works fine, audio/music volume sliders work. Even full-screen/windowed and resolution options work fine.<br/><br/>Multiplayer: error in the server browser (Error message is: "EOO: invalid method"). So the multiplayer doesn't work. |
|  **Garfield Kart** | Manjaro KDE Stable | NVIDIA 396.51 | i7-4790K / NVIDIA GTX 980 Ti | 60 FPS stable - 4K res, Very High settings. |
|  **GemCraft - Chasing Shadows** | Manjaro | Kernel 4.18 | i7 7700HQ / GTX 1050ti |  |
|  **Gems of War** | Debian unstable | NVIDIA 390.77 | i5-7400 / NVIDIA GTX 1070 | Works perfectly |
|  **Geneforge** | Kubuntu 18.04 | Mesa 18.0.5 | i5-2520m / Intel HD 3000 | As expected, this runs perfectly. I would imagine the same will be true of all Spiderweb Software games. |
|  **Getting Over It with Bennett Foddy** | Linux Mint 19 64-bit (Kernel 4.15) | NVIDIA 396.51 | Ryzen 7 2700X / GTX 1070 | Same performance as windows (i.e. slightly stuttery). Mouse control feels native. |
|  **Ghost 1.0** | Debian Testing kernel 4.17.0-1-amd64 | Nvidia 396.54 | NViDia Quadro K1100 M |  |
|  **Gothic 3** | Arch Linux (4.17.14-arch1-1-ARCH) | 18.1.6-1 | Intel i5-6200U / NVIDIA GeForce 940M | Worked fine for a full hour of gaming |
|  **Gothic II: Gold Edition** | Debian unstable | NVIDIA 390.77 | i5-7400 / NVIDIA GTX 1070 | Works perfectly. No Steam overlay. |
|  **Grand Thef Auto: San Andreas** | Xubuntu 18.04 | NVIDIA 396.51 | i7 2600 / GTX 960 4 GB | Runs perfectly with 1080p and antialiasing 3 |
|  **Grand Theft Auto 2** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | Settings window behaves oddly, but game itself runs normally |
|  **Grand Theft Auto 2** | Fedora 28 |  Nvidia 390.48 | Intel i7-4770K / Nvidia GTX 780 Ti | Game launches, plays properly, sounds and music work. The GTA 2 options menu (which launches in a seperate window) also works fine, but I'm unsure if the Resolution option actually works here? |
|  **Grand Theft Auto: San Andreas** | Fedora 28 |  Nvidia 390.48 | Intel i7-4770K / Nvidia GTX 780 Ti | Runs good, at 1680x1050 with anti aliasing 3. Music/sounds work. Subtitles work. Performance is good. Game ran fine for the 15 minutes I tried it. |
|  **Grand Theft Auto: San Andreas** | Manjaro Stable 64-bit (Kernel 4.14.65) | Nvidia 390 (Bumblebee) | i5 3210m | Runs great |
|  **Grand Theft Auto: Vice City** | Manjaro Stable 64-bit (Kernel 4.18.2) | NVIDIA 396.51 | i7-4790 / GTX 970 | Works perfectly |
|  **Graviteam Tactics: Operation Star** | Ubuntu 18.04.1 | Mesa 18.3.0 | I5 3570k/AMD HD 7870/8GB ram | No problems at all. 2D tactical map/3d real time battles, load/save, music,sound/visual effects, everything works with very good performance |
|  **Grim Dawn** | Antergos | ? | Ryzen 7 1700 / RX 480 | No noticeable issues |
|  **Grim Dawn** | Xubuntu 18.04.1 | NVIDIA 390.48 | Ryzen 5 1600 / GTX1050ti | Runs perfectly! |
|  **Grim Dawn** | Xubuntu 18.04.1 | NVIDIA 390.48 | Ryzen 5 1600 / GTX1050ti | Runs perfectly! |
|  **Grim Dawn** | Solus 3.9999 (Kernel 4.17.14-86) | NVIDIA 390.77 | i7-5960X / GTX 1080 Ti | No issues found |
|  **Grim Dawn** | Ubuntu 18.04.1 | Mesa 18.1 | Intel P. G4560 / RX 460 4Gb | Played only 15 mins, it was perfect, no errors. |
|  **Groove Coaster** | Fedora 28 | Mesa 18.0.5 | M3-7Y30 / Intel HD 615 | Works Fine |
|  **GUILTY GEAR ISUKA** | Kubuntu 18.04.1 64bit | ? | GeForce GT 240  |  |
|  **Hamilton's Great Adventure** | Linux Mint 19 | Nvidia 396.51 | AMD Ryzen 1700 / Nvidia GTX 1080 | No Vsync enabled and no option in the settings |
|  **Hard Reset Extended Edition** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues. Your GPU may scream in the menu, but this happens on Windows too |
|  **Heat Signature** | Ubuntu 18.04.1 64-Bit (Kernel 4.15) | NVIDIA 390 | i7-8750H/GTX 1050 TI Mobile | Works perfectly |
|  **Hector Ep. 3** | Ubuntu 18.04 | NVIDIA 396.51 | i5-6600K / GTX 980 Ti | Has severe graphical glitches running natively on Mac. No problems here. |
|  **Hector Episode 1** | Fedora 28 | NVIDIA 396.45 | i7-6700k / NVIDIA GTX 980ti | Performance just like windows |
|  **Helen's Mysterious Castle** | Lubuntu 18.04 | Mesa 18 | psbdrmfb    onboard celeron | works better tha windows |
|  **Her Story** | Ubuntu 18.04 | NVIDIA 396.51 | i5-6600K / GTX 980 Ti |  |
|  **Heretic: Shadow of the Serpent Riders** | Debian Stretch | Mesa 13.0.6 | Ryzen 5 1600 / HD 7950 | No noticeable issues. Uses DosBox too |
|  **HeXen: Beyond Heretic** | Debian Stretch | Mesa 13.0.6 | Ryzen 5 1600 / HD 7950 | No noticeable issues |
|  **HeXen: Deathkings of the Dark Citadel** | Debian Stretch | Mesa 13.0.6 | Ryzen 5 1600 / HD 7950 | No noticeable issues |
|  **Hyperdimension Neptunia U** | Ubuntu 18.04 64-bit | Mesa 18.1.6 | AMD A10-4600m | Character models doesn't load |
|  **Icey** | Archlinux | NVIDIA 396.51 | AMD Ryzen 7 1700 / GTX 980 | Changing VSYNC option to "Half" makes the game really laggy until you restart it. Press left to make it go straight from "On" to "Off" and avoid "Half". |
|  **Ikaruga** | ArchLinux | ? | ? | No noticeable issues |
|  **INFRA** | Sabayon Linux 18.09 | Mesa 18.1.6 | i7-7700K / Radeon RX 580 | No issues found, runs perfectly. |
|  **Injustice: Gods Among Us Ultimate Edition** | Debian Stretch | Nvidia 296.54 | i7-4770k / GTX 1080ti | Some drops in frames now and then, but mostly perfect. |
|  **Insaniquarium! Deluxe** | Antergos | NVIDIA 296.24 | Intel i7 4710HQ | Just works |
|  **INSIDE** | Arch 64-bit (Kernel 4.18) | NVIDIA 396.54 | AMD FX-8320 / GTX 960 | All good. |
|  **Into the Breach** | Antergos | ? | ? | Completely Stable |
|  **Jamestown** | Arch | NVIDIA 396.51 | I7 6700K / GTX 1060 | Seemingly no issues from my 30 minutes of playtime. |
|  **Jamestown** | Solus 3.9999, latest sync | xf86-video-ati 18.0.1 | Intel Core i7-4770K/ AMD Radeon RX570 4GB | Runs flawlessly |
|  **Jamestown** | Fedora 28 | Nvidia 396.45 | i5-8600K / Nvidia 1060 | Audio/visual was perfect. Played with wired XboxOne controller |
|  **Jet Set Radio** | Ubuntu 16.04 64-bit (Kernel 4.13.0) | NVIDIA 390.77 | AMD A10-7850K | Must swap the executable "jsrsetup.exe" with "jetsetradio.exe" to start. Once running, there are no notable issues with the game. |
|  **Jolly Rover** | Arch Linux | NVIDIA 396.51 | i7-4790K / GTX 750 Ti | No noticeable issues |
|  **Jolly Rover** | Debian Stretch | Nvidia 396.54 | i7-4770K / GTX 1080ti | no issues found |
|  **Jones on Fire** | Debian stretch (custom kernel. 4.18.3) | Mesa 18.1.6 | Ryzen 5 1600 / RX 470 | No problems noted. |
|  **Kamui** | Elementary OS 5.0 | Mesa 18.3.0-devel padoka | TR 1900x / RX 56 |  |
|  **Kero Blaster** | Arch Linux | ? | Nvidia GeForce GT 730 | No noticeable issues |
|  **Killing Floor 2** | Antergos | Nvidia 396.51-6 | Ryzen 7 1700X / GTX 1070 | Server browsing froze whole game, it is slightly choppy with max details |
|  **Kingdom Come: Deliverance** | Arch Linux 64-bit (Kernel 4.18.3-zen) | NVIDIA 396.54 | Ryzen 7 1700X / GTX 1070 | 35-55 FPS, medium settings, 2560x1440, GPU constantly 100% |
|  **KrissX** | Kubuntu 18.04.1 (Kernel 4.15) | NVIDIA 340.106 | Geforce GT 240 | perfectly |
|  **Left 4 Dead** | Manjaro Stable 64-bit (Kernel 4.18.3-1) | NVIDIA 396.51 | Intel Core i5-8600 / GeForce GTX 1060 3GB | Just works, I didn't notice any issues. |
|  **Legacy of Kain** | Antergos | ? | ? | No noticeable issues, it runs without any additional programs unlike windows |
|  **Legend of Grimrock 2** | Archlinux | NVIDIA 396.51 | i5 4690k / GTX1070 | Performs flawlessly |
|  **Lego Marvel Super Heroes** | Fedora 28 | mesa 18.0.5 | i7-4790K / AMD RX 480 | No issues |
|  **Lego Marvel Super Heroes** | Manjaro 17.1.12 | Mesa 18.1.6 | AMD Raven Ridge 2200G | Intro unskippable when using keyboard, Menu entries vanish when ALT+TAB, over 60FPS 1920*1080P |
|  **LEGO Worlds** | Xubuntu | Nvidia proprietary ? | i5 6600k and 780ti |  |
|  **Lexica** | Arch Linux | ? | ? | No noticeable issues |
|  **Life is Strange ** | Ubuntu Budgie 18.04 | Nvidia driver 396.51 | i5-5200U / Nvidia Geforce 930M |  |
|  **Light Bound** | Debian stretch (custom kernel, 4.18.3) | Mesa 18.1.6 | Ryzen 5 1600 / RX 470 | Native build is not expected to happen. |
|  **Lone Survivor: The Director's Cut** | Solus 3.9999 | Mesa 18.1.6 | R7 1700x, RX VEGA 56 | Loaded into menus and first level with no issues. Runs perfect. |
|  **Lost Horizon** | Kubuntu 18.04 | NVIDIA 396.51 | AMD FX8350 / NVIDIA GTX660 | Works perfectly |
|  **Lucid** | Kubuntu 18.04.1 (Kernel 4.15) | NVIDIA 340.106 | Geforce GT 240 | woof |
|  **Lumino City** | Antergos | Mesa ? | Ryzen 7 1700 / RX 480 | No noticeable issues |
|  **Machinarium** | Kubuntu 18.04 | Nvidia 390.48 | AMD FX8350 / GTX 660 | No problems after 10 minutes of gameplay and solving two areas |
|  **Magical Drop V** | Solus 3.9999, latest sync | xf86-video-ati 18.0.1 | Intel Core i7-4770K/ AMD Radeon RX570 4GB | Runs flawlessly |
|  **Maitetsu** | Solus | NVIDIA 390.77 / Mesa 18.1.6 | FX-6300 / NVIDIA GTX 960 4GB | Font issues. Workaround: add LC_ALL=ja_JP.UTF-8 %command% as a launch option. |
|  **MarZ Rising** | Solus linux (4.17.14-86.current) | Nvidia 390.77 | GTX 650M | Works fine |
|  **Max Payne** | Ubuntu 18.04 | NVIDIA 396.51 | i5 4460 / GTX 960 | Only tested tutorial level |
|  **Max Payne** | Xubuntu 18.04 | Nvidia 390.48 | AMD FX(tm)-8350 / GXT970 | audio works fine, unlike in windows |
|  **Max Payne 2** | SOlus 3.9999, latest sync | Mesa 18.1.6 | FX-6300, R9 270X | Tested the beginning of the game, everything seems to work perfectly. |
|  **Memoria** | Linux Mint 19 Cinnamon 64-bit (Kernel 4.15) | Mesa 18.3.0-devel | i5-7Y54 / iGPU HD 615 | Visionaire Configuration Tool won't start. |
|  **Men of War: Vietnam** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **Metal Gear Solid V: The Phantom Pain** | Arch Linux | nVidia 396.54 | i5 4690/1060 6gb |  |
|  **Mini Ghost** | Ubuntu MATE 18.04.1 | xserver-xorg-video-ati | i5-750 / AMD Radeon HD 5850 | Workshop doesnt work |
|  **Mirror's Edge** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **Mirror's Edge** | Fedora 28 | NVIDIA 396.45 | Intel(R) Core(TM) i5-4670 | The cursor doesn't warp back to the center (when moving the camera). Font is low resolution. |
|  **Mirror's Edge** | KDE Neon 5.13 (Kernel ) | NVIDIA 396.51 | i5-4670 / GTX 1060 | All good |
|  **Mitsurugi Kamui Hikae** | Slackware 14.2 | Nvidia 396.24 | AMD 8350 / GTX 770 |  |
|  **Momodora III** | Manjaro Stable | NVIDIA 396.51 | TR 1900x / NVIDIA GTX 1070 | No issues in five or so minutes of play |
|  **Monkey Island 2: Special Edition** | Fedora 28 | nVidia 396.51 | i7-6700HQ / GTX970m |  |
|  **MURDERED: SOUL SUSPECT™** | Archlinux 64-bit (Kernel 4.18.3) | NVIDIA 396.51 | i7-7700HQ / GTX 1060 | Played for a few minutes, very good performance on maximum settings (between 60 and 85 FPS). No noticeable issue. |
|  **Mushihimesama** | SteamOS | ? | FX 8350  / 1050ti |  |
|  **Mutant Mudds Deluxe** | Linux Mint 18.3 64-bit (Kernel 4.15) | Mesa 18.0.5 | Pentium E6700 / Radeon HD 5750 | Stable at 60fps. Seems to have some framepacing imperfections that might be noticeable. |
|  **Nekopara Vol. 1** | Solus | NVIDIA 390.77 / Mesa 18.1.6 | FX-6300 / NVIDIA GTX 960 4GB | Font issues. Workaround: add LC_ALL=ja_JP.UTF-8 %command% as a launch option. |
|  **Next** | Arch Linux 64-bit (Kernel 4.18.3) | NVIDIA 396.51 | i5-4690K / GTX 960 | Works without any problems, played through all the levels. |
|  **Nexus: The Jupiter Incident** | Manjaro Stable 64-bit (Kernel 4.14) | Mesa 18.1.6 | i5-4670K / R9 280X | Working perfectly, didn't see any bug in solo (multiplayer not tested) |
|  **Ni No Kuni II** | Ubuntu 18.04 | NVIDIA 396 | i7 7700 / GTX 1080 | No noticiable issues, 60 fps stables                        |
|  **NieR: Automata** | Antergos | Mesa ? | ? |  |
|  **No Man's Sky** | Solus | NVIDIA 390.77 / Mesa 18.1.6 | FX-6300 / NVIDIA GTX 960 4GB | No issues. No difference in perfomance. |
|  **Not Tonight** | Ubuntu Linux 18.04 x64 | Proprietary Nvidia ? | Intel core i7 8700K / Geforce GTX 1080 |  |
|  **Objects in Space** | Solus (rolling) |  | Intel i5-7200U, no dGPU installed | No issues so far, time will tell if I missed something. |
|  **Objects in space** | Solus (rolling) | Intel iGPU ? | i5-7200U | A native Linux version is planned. No issues so far. Time will tell if I missed something. |
|  **Objects in Space** | Solus 3.9999 | ? | i5-7200U + iGPU | Please edit the entry I already filled in the form, I left a typo in the title of the game. I wrote: "Objectfs in space" |
|  **Oddworld: Abe's Exoddus** | Ubuntu 18.04 | radeon | i7-4770 / R7 260x | none |
|  **OK/NORMAL** | Xubuntun 16.04 | Nvidia 396.51 | i5-7400 / GTX 1060 |  |
|  **OneShot** | Ubuntu Mate 16.04 | ? | i7-7500U / Intel 5916 |  |
|  **OneShot** | Arch Linux | Mesa 18.1.6/AMDGPU | Ryzen 1700X/AMD RX 560 |  |
|  **OneShot** | Ubuntu 18.04 | NVIDIA 396.51 | NVIDIA GeForce GTX 750 Ti | works great |
|  **Onirim** | Debian Testing | NVIDIA 390.77 | i5-4690 / GTX 660OC | Played a full game, flawless |
|  **Orcs Must Die 2** | Antergos | NVIDIA 396.24 | i5-4460 / GTX 960 |  |
|  **Orcs Must Die!** | Solus 3.9999, latest sync | Mesa 18.1.6 | R7 1700x, RX VEGA 56 | Completed the first level with no issues. All grafics look flawless. good performance. |
|  **Ori and the Blind Forest: Definitive Edition** | Ubuntu 18.04 (kernel 4.15) | NVIDIA 396.51 | NVIDIA GeForce GTX 750 ti | Performs completely smoothly |
|  **Overcooked** | Arch Linux | Arch , Nvidia 396.51 | Intel© Core™ i7-4790K |  |
|  **Overcooked** | Gentoo | mesa 18.1.3 | i7 2600 / R9 280x |  |
|  **PAC-MAN Championship Edition DX+** | Debian sid | Mesa 18.1.5, DRM 3.25.0, 4.17.0-1-amd64 | A10-7890K / RX 560 | No issues |
|  **Payday: The Heist** | Linux Mint 19 | Mesa 18.2 git | Ryzen 5 1500x / RX 470 |  Runs Flawlessly |
|  **Peggle Deluxe** | Arch Linux 64 bit | Nvidia 396.51 | i5-6600k / GTX  1070 | 25-30 FPS in full screen 1440p, 60+ FPS in windowed mode |
|  **Phoning Home** | Ubuntu 18.04.1 LTS | NVIDIA 396.51 | NVIDIA GTX 1080 TI | Resolutions available not displayed correctly in the configuration menu. (but selectable) |
|  **Pinball Arcade** | Fedora 28 | NVIDIA 396.45 | i7-6700k / GTX 980 Ti | The configuration utility doesn't launch so you can't change the resolution :( |
|  **Pinball FX2** | Debian Stretch | Nvidia 396.54 | i7-4770K / GFX 1080ti | No issues found |
|  **Pit People** | Xubuntu 18.04 64-bit (Kernel 4.18.3) | NVIDIA 396.51 | i7-4970 no K / GTX 960 | One click to install, and everything work flawless |
|  **Pizza Express** | Arch Linux | NVIDIA 396.51 | i7-4790K / GTX 750 Ti | Tested with both steam and native runtimes |
|  **Planetarian: The Reverie of a Little Planet** | Artix 64-bit | "NVIDIA 396.51 | Intel(R) Xeon(R) CPU E5640 | Needs compatible font, Sazanami Gothic works well |
|  **Plants vs. Zombies: Game of the Year** | Fedora 28 | mesa 18.0.5 | i7-4790K / AMD RX 480 | Had to set launch option of: -changedir |
|  **Poker Night at the Inventory** | Ubuntu 18.04 | Nvidia Proprietary | Geforce 750 TI |  |
|  **Port Royal 3** | Ubuntu 16.04 (Kernel 4.4.0-127) | NVIDIA | i7-4770K | Sound redirects to wrong device |
|  **Portal** | Arch | Mesa git 18.3 | i7-4770k / Vega 56 |  |
|  **Prey (2006)** | Kubuntu 18.04 | NVIDIA 396.51 | i5-3470 / GT 1030 | No noticeable issues |
|  **Princess Maker 2 Refine** | Arch Linux | NVIDIA 396.51 | i5-4690K / NVIDIA GTX 960 | WAVE sound works, MIDI not / fullscreen problem (game doesn't scale, just fills with black) |
|  **Puzzle Quest** | Kubuntu 18.04 | NVIDIA 396.51 | i5-3470 / GT 1030 | No noticeable issues |
|  **Puzzle Quest 2** | Ubuntu 18.04 LTS | Mesa 18.3.0-devel | I5-4690k/R9 280 | Flawless. |
|  **Puzzle Quest: Galactrix** | Debian unstable | NVIDIA 390.77 | i5-7400 / NVIDIA GTX 1070 | Works perfectly |
|  **QP Shooting - Dangerous!!** | elementary OS 0.4.1 Loki | NVIDIA 396.51 | FX-6100 / GTX 1050 | Currently using a 1280x1024 monitor. When going fullscreen the image gets cropped to mantain the 5:4 aspect ratio. |
|  **Quake 4** | Manjaro | Nvidia 390.48 | GeForce 820M |  |
|  **Quake 4** | Pop!_OS 18.04 LTS(4.15.0) | NVIDIA  396.24 | GTX 970M | No errors detected. Game defaults to low settings mode but can be changed once game begins. Linux Native version has issues with sound and may no longer be supported.  |
|  **Qvadriga** | Fedora 28, Nvidia 390.48 | ? | Intel i7-4770K, Nvidia GTX 780Ti | There is a slight audio stutter/glitch at start up, but this goes away quickly, and then things just work fine. Performance is good, sound and music works. |
|  **Rabi-Ribi** | Arch Linux 64-bit (Kernel 4.17.14) | Nvidia 396.51 | I7-4790K / GTX 970 | The game ran perfectly ootb for me |
|  **Race 07** | Ubuntu 18.04.1 LTS | 3.0 Mesa 18.0.5 | i7-6700k / AMD R9 FURY X | 60fps/1080p/vsync |
|  **Raft** | Manjaro Stable 64-bit Kernal 4.14 | NVIDIA 396.51 | i7-4790K GTX1080 | Possible mouse input issue difficult to replicate issue (Might be hardware) |
|  **Rampage Knights** | Ubuntu 16.04 | NVIDIA 384.98 | i7-2600k / gtx 770 | runs smooth |
|  **Rayman Origins ** | Arch Linux 4.17.14 | i915 | i3-3271U / Intel HD 4000  | No |
|  **realMyst: Masterpiece Edition** | Antergos | Mesa ? | Ryzen 7 1700 / RX 480 | No noticeable issues |
|  **Red Faction Guerrilla Re-Mars-tered** | Arch Linux | NVIDIA 396.51 | i7-4790K / GTX 750 Ti | Requires steam-runtime, fails to boot with steam-native. Otherwise, no noticeable issues. |
|  **Reflex Arena** | Manjaro Stable 64-bit Kernal 4.14.65-1 | NVIDIA 396.51 | i7-4790K GTX1080 | Performance is fine, Possible texture issue on Lava? |
|  **Ridge Racer Unbounded** | Debian Stretch | Nvidia 396.54 | i7-4770K / GTX 1080ti |  |
|  **Riptide GP: Renegade** | OpenSUSE Leap 15.0 | ? | NVidia 1080 ti |  |
|  **Riptide GP2** | openSuse Leap 15.0 | ? | NVidia 1080 ti |  |
|  **Risen** | Arch Linux | NVIDIA 396.51 | i7-6700k / GTX 1070 | works fine, played for 2 hours |
|  **Risen 3** | Ubuntu 18.04 16 GB RAM | NVIDIA 396.51 | Ryzen 5 1500X / GTX 1070 8GB |  |
|  **Rocketbirds 2 Evolution** | Antergos | AMDGPU/RadV ? | AMD A10 8700P |  |
|  **RollerCoaster Tycoon 3: Platinum!** | Manjaro Testing | NVIDIA 396.54 | i7-7700k / MSI GeForce GTX 1060 6GB | runs smoothly |
|  **RollerCoaster Tycoon 3: Platinum!** | Linux Manjaro (Testing) | Nvidia 396.54 | Intel i7 7700K / MSI GeForce GTX 1060 6GB OVC1 |  |
|  **Runaway: The Dream of the Turtle** | Debian Stretch | Nvidia 396.54 | i7-4770K / GTX 1080ti | No issues found |
|  **Runespell: Overture** | Ubuntu 18.04 LTS | Mesa 18.3.0-devel | I5-4690k/R9 280 | Works perfectly. |
|  **Ryse: Son of Rome** | Xubuntu 18.04 | NVIDIA 396.51 | i7-6700 / NVIDIA GTX 1060 | Xbox360 Wireless Controller works out of the box |
|  **S.T.A.L.K.E.R: Shadow of Chernobyl** | Arch Linux | NVIDIA 396.54 | Ryzen 7 1700X / Nvidia GTX 1070 | 150+ FPS all maxed 2560x1440 |
|  **Safecracker: the ultimate puzzle adventure** | Ubuntu 18.04 64-bit (Kernel 4.15.0) | NVIDIA 390.48 | i5-5200U / NVIDIA GeForce 830M | nothing |
|  **Sam & Max 101: Culture Shock** | Arch Linux | NVIDIA 396.51 | i7-4790K / GTX 750 Ti | No noticeable issues |
|  **Sanctum** | Arch Linux 4.18.3 | NVIDIA 396.51 Mesa 18.1.6 | i7-7700HQ / GTX 1060 | Tested singleplayer for a few minutes, solid 60+FPS on an empty map. Drops slightly when large numbers of ennemies appear. Multiplayer not tested. |
|  **Scribblenauts Unlimited** | Ubuntu 18.04 64-bit (Kernel 4.15) | NVIDIA 396.51 | i7-6700HQ | Performance is smooth with no issues |
|  **Secret Files: Tunguska** | Kubuntu 18.04 | NVIDIA 396.51 | AMD FX8350 / NVIDIA GTX660 | Works perfectly (letterboxing is normal) |
|  **Serious Sam 2** | Gentoo 4.18.1 | nVidia 396.51 | i5-3470 / GTX 950 2GB |  |
|  **Sethian** | Ubuntu Mate 16.04 | ? | i7-7500U / Intel 5916 |  |
|  **Shadowverse** | Linux Mint 19.0 | NVIDIA 390.48 | E3-1230 V2 / NVIDIA GTX 650 Ti Boost | None |
|  **Shantae: Risky's Revenge DC** | Linux Mint 18.3 | Nvidia 396.51 | GTX 1070 | Runs flawless |
|  **Shante: Half-Genie Hero Ultimate Edition** | Ubuntu 18.04 | nvidia 396.51 | Intel i7 6700HQ / GeForce GTX 1060 | 64bit version crashes, but default 32bit runs perfect. |
|  **Shut Up And Dig** | Ubuntu MATE 18.04.1 | xserver-xorg-video-ati (Radeon) | AMD Radeon HD 5850 | No |
|  **Shut Up And Dig** | Ubuntu MATE 18.04.1 | xserver-xorg-video-ati | i5-750 / AMD Radeon HD 5850 | No |
|  **Sid Meier's Civilization® III Complete** | Ubuntu 16.04 | NVIDIA 396.51 | i7-2700K / GTX 970 | Runs fine but fullscreen resolution and bounding of mouse is wonky. Use widescreen ini setting to fix: https://pcgamingwiki.com/wiki/Civilization_III#Widescreen_resolution |
|  **Sid Meier's Railroads!** | Manjaro KDE | Nvidia 396.51-1 | 4770K, GTX 970 |  |
|  **Silent Hunter III** | Ubuntu 18.04.1 | NVIDIA 390.48 | i5-6600K | Plain Vanilla game runs perfectly, but of course you cannot install the mods, since most of them use an .exe installer. |
|  **Sim City 4** | Arch Linux | MESA 18.1.6 | i5-3320m / Intel HD 4000 |  |
|  **Sim City 4 Deluxe** | Ubuntu | Mesa 18.0.5 | AMD Ryzen 7 1700x | Works out of the box without any apparent issues. |
|  **SimplePlanes** | Kubuntu 18.04 | ? | i7 5820k / GTX 980 | Alt tab causes game to stop working, otherwise works as intended |
|  **Sin** | Manjaro Stable 64-bit (Kernel 4.17.17-1) | Mesa 18.1.6 | Ryzen 5 2600 / RX 560 | Works perfect. |
|  **Singularity** | Manjaro Stable 64-bit (Kernel 4.17.17-1) | Mesa 18.1.6 | Ryzen 5 2600 / RX 560 | Works perfect. |
|  **Sonic & All-Stars Racing Transformed Collection** | Arch Linux | NVIDIA 396.24 | Intel i7 4710HQ | Performance comparable to running the game on windows |
|  **Sonic Adventure 2** | Ubuntu 16.04 64-bit (Kernel 4.13.0) | NVIDIA 390.77 | AMD A10-7850K | Must swap the executable "Launcher.exe" with "sonic2app.exe" to start. Once running, there are no notable issues with the game. |
|  **Sonic Adventure DX** | Arch Linux | NVIDIA 396.51 | i7-4790K / GTX 750 Ti | No noticeable issues |
|  **Sonic Adventure DX** | Manjaro Stable 64-bit (Kernel 4.14.65) | Nvidia 390 (Bumblebee) | i5 3210M | Runs great |
|  **Sonic Mania** | Arch Linux 4.17.14 | i915 | i3-3271U / Intel HD 4000 | No |
|  **Sonic Mania** | Antergos 64-bit (Kernel 4.18.3) | AMDGPU Mesa 18.1.6 | i5 6500 . R9 380 | Works beautifully with no problems!  |
|  **Sonic Mania** | Void Linux 64-bit (Kernel 4.9.119) | NVIDIA 390.77 | i7-2670QM / GT 525M | Everything works fine, including controller support (used and Xbox 360 Controller with wireless receiver). Some slowdowns after triple buffering activation. |
|  **South Park - The Stick of Truth** | Arch, Nvidia 396.51 | ? | Intel© Core™ i7-4790K , GTX 1070 |  |
|  **South Park The Stick of Truth** | Kubuntu | AMD GLX | Ryzen 5 1600 / RX560 | Works great |
|  **Space Giraffe** | Slackware 14.2 | Nvidia 396.24 | AMD 8340 / GTX 770 |  |
|  **Space Hack** | Arch Linux 64-bit (Kernel 4.18.4) | Mesa-git 104270.aa79cc2bc8-1 | i5-4690K / RX 580 | Everything seems to work correctly |
|  **Spec Ops: The line** | Ubuntu 18.04 | AMD GPU (Mesa 18.3.0-devel) | i5 4670K / R9 390 | Minor pause when loading new area. Very minor though, runs well. |
|  **SpellForce: Platinum Edition** | Kubuntu 18.04.1 | NVIDIA 396.51 | i7-7700HQ / GeForce GTX 1060 Mo | Throws an error on first start when trying to install GameSpy  |
|  **Spelunky** | Debian Stretch | AMD Mesa 13.0.6 | Ryzen 5 1600 / HD 7950 | No noticeable issues |
|  **Spelunky** | Arch Linux, Nvidia 396.51 |  | i7-2600K + GTX 960 4GB VRAM | Alt-tabbing didn't work at all, but the game worked perfectly in every other facet. No noticable input lag using my keyboard, gamepad not tested. |
|  **Spelunky** | Fedora 28 |  Nvidia 390.48 | Intel i7-4770K / Nvidia GTX 780 Ti | Performance is good, music and sounds play as normal. Keyboard control works, as does the Xbox360 controller. There seems to be a slight input lag when using the controller, but I'm not very sure about that. |
|  **Spelunky** | Solus 3.9999, latest sync | NVIDIA 390.77 | i7-7700HQ / NVIDIA GTX 1050 Ti | Steam Controller works. Alt-tabbing results in no cursor visible but apart from that everything's perfectly fine. |
|  **Spelunky** | Arch Linux | Mesa 18.1.6 | i7-6700HQ / HD Graphics 530 | Graphics glitch out if you change resolution (default is only 720p). This can be fixed by turning fullscreen off and back on again. |
|  **Spelunky** | Linux Mint 19 64-bit  | NVIDIA 390.48 | Ryzen 2200g | Tested with ps3 controller, works flawlessly |
|  **Spintires** | Kubuntu 18.04.1 Linux 4.18.3 |  Mesa 18.3.0-devel | Ryzen 7 2700X / AMD R9 Fury |  |
|  **Spintires: MudRunner** | Ubuntu 18.04 | nVidia 396.51 | i5-6600K / GTX 980 Ti | Maybe washed out looking? |
|  **Spintires: MudRunner** | KDE Neon (18.04) | Nvidia 396.51 | i5-4670k / GTX 770 | My odd Steam Controller config was loaded perfectly too.  |
|  **Splinter Cell: Chaos Theory** | Antergos 64-bit (Kernel 4.18) | Mesa 18.2 | i5-4670 / RX 570 4GB | Stable and fluid. |
|  **Spore** | arch | intel | i5 7200U / HD 620 | everything works |
|  **Spore** | Ubuntu 18.04 | AMDGPU Mesa 18.3.0-devel | AMD A10 7870K / AMD R7 370 | No |
|  **Spore** | Manjaro Stable 64-bit (Kernel 4.14.65) | Nvidia 390 (Bumblebee) | i5 3210m | Runs great |
|  **STALKER: Call of Pripyat** | Arch Linux | 396.54 | i5 4690/1060 6gb |  |
|  **Star Realms** | Debian Testing | NVIDIA 390.77 | i5-4690 / GTX 660OC |  |
|  **Star Wars Battlefield 2 (2005)** | Pop!_OS 18.04 | nvidia 396.24 | i7-8700K 3.70GHz 1070 |  |
|  **Star Wars Empire at War: Gold Pack** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **Star Wars Republic Commando** | Solus 3.9999, latest sync | Mesa 18.1.6 | R7 1700x, RX VEGA 56 | Runs with no performance or grafical issues. Mouse sensitivity is crazy, but that is the same as windows. |
|  **Star Wars: Battlefront 2** | Antergos 64-bit (Kernel 4.18.3) | AMDGPU Mesa 18.1.6 | i5 6500 / R9 380 | Works amazingly!  |
|  **Star Wars: Knights of the Old Republic** | Debian Sid | Nvidia-driver 390.77 | i5-3570K / GTX 950 | Needs edit to swkotor.ini to run in windowed mode, otherwise windows are messed up and game not visible after splash screens. However, after editing the ini file, seems to run perfectly |
|  **Steins;Gate** | Ubuntu 18.04 | Nvidia 390.25 | NVIDIA GTX 1050 TI | Errors weren't found. Performance quite stable |
|  **Store Page PAC-MAN Championship Edition DX+** | Ubuntu 18.04 | nvidia 396.51 | Intel 6700HQ / nvidia 1060 | flawless |
|  **Stories Untold** | Ubuntu 18.04 | NVIDIA 396.51 | i5-6600K / GTX 980 Ti | No noticeable issues, ran off Windows ntfs mount |
|  **Stronghold Crusader 2** | Ubuntu 18.04 | NVIDIA 396.51 | i7-3930k / NVIDIA GTX 980 | I didn't test multiplayer, but the lobby loads fine and shows running games |
|  **Stronghold Crusader HD** | Arch Linux | Nvidia 396.51 | Ryzen 5 1600X / GTX 1080 |  |
|  **Stronghold HD** | Arch, Nvidia 396.51 |  | Intel© Core™ i7-4790K , GTX 1070 |  |
|  **Subnautica** | Gentoo | NVIDIA 396.52 | i5-6600K / GTX 1070 | when "-force-opengl" is set in launch options, runs without any noticable issues. |
|  **Super House of Dead Ninjas** | Ubuntu 18.04 Nvidia 196.51 |  | Intel i7-6700HQ Nvidia gtx960m |  |
|  **Superflight** | Arch Linux 4.17.14 | NVIDIA 396.51 | i7-4790K / GTX TITAN (Maxwell) | Everything appears to work flawlessly windowed and fullscreen, several audio sinks tested and all in game options |
|  **Swords and Soldiers HD** | Ubuntu 18.04 | Mesa 18.3-dev | Ryzen 7 1700 / AMD R9 270 | Works great |
|  **Syberia** | Kubuntu 18.04 | NVIDIA 396.51 | i5-3470 / GT 1030 | No noticeable issues |
|  **Syberia 2** | Debian unstable | nVidia 390.77 | i5-7400 / nVidia GTX 1070 | Works perfectly in the first scene |
|  **Syberia 2** | Arch Linux 64-bit (Kernel 4.18.1) | NVIDIA 396.51 | i5-4690K / GTX 960 | Seems to work with no problems. |
|  **Tachyon: the Fringe** | Xubuntu 18.04.1 | Mesa 18.3.0-devel | i3-6100U / Intel HD 520 | Works better than in Windows |
|  **Tales from the Borderlands** | Ubuntu 18.04 | Mesa 18.2 | Ryzen 7 1700 / R9 270 |  |
|  **Tales of Berseria Demo** | Ubuntu 18.04 | NVIDIA 396.51 | Ryzen 5 1400 / GTX 1060 3GB | DXVK metrics won't show up. The demo version is by far the most stable game I ran with Steam Play. |
|  **Talisman: The Horus Heresy** | Arch Linux | Mesa 18.1.6 | AMD RX550 | n/a |
|  **Technobabylon** | Ubuntu 18.04 | AMDGPU Mesa 18.3.0-devel | AMD A10 7870K / AMD R7 370 | No pre-game prompt to change settings |
|  **Tharsis** | openSuse Tumbleweed | AMDGPU Mesa 18.1.5 | R5 2600 / RX 580 | Runs without problems |
|  **The Age of Decadence** | Ubuntu 18.04.1 | Mesa 18.3.0 | I5 3570k/AMD HD 7870/8GB ram | Everything works perfect. Fullscreen/window/alt-tab, battles, dialogues, music etc.  |
|  **The Age of Decadence** | Ubuntu 18.04 | NVIDIA 396.51 | i7-950 / NVIDIA GTX 970 | Seems to work perfectly with highest graphics settings (tested only shortly) |
|  **The Baconing** | Fedora 28 | nVidia 396.51 | i7-6700HQ / GTX970m |  |
|  **The Basement Collection** | Manjaro Linux (Testing) | Nvidia 396.54 | Intel i7 7700K / MSI GeForce GTX 1060 6GB OVC1 |  |
|  **The Binding of Isaac** | Ubuntu 18.04 | NVIDIA 390.48 | FX-8350 / GTX 760 | No noticeable issues |
|  **The Binding of Isaac** | Arch Linux | mesa-git-104238.2c020dbf06 | Intel Core i5-4690k / AMD Radeon RX 580 | Crashes when going fullscreen in-game, but forcing fullscreen from WM works |
|  **The Dark Eye: Chains of Satinav** | Linux Mint 19 Cinnamon 64-bit (Kernel 4.15) | Mesa 18.3.0-devel | i5-7Y54 / iGPU HD 615 | Visionaire Configuration Tool won't start |
|  **The Dig** | Fedora 28 | nVidia 396.51 | i7-6700HQ / GTX970m | Windowed |
|  **The Elder Scrolls III: Morrowind** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **The Elder Scrolls IV: Oblivion** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **The Elder Scrolls IV: Oblivion** | Debian Stable | Nvidia 384.130 | AMD FX-4350 / Nvidia GTX 760 |  |
|  **The Elder Scrolls IV: Oblivion<br/>** | KDE Neon 5.13 | NVIDIA 396.51 | Ryzen 5 1600 / GTX 960 | No noticable issues.<br/> |
|  **The Elder Scrolls V: Skyrim** | Fedora 28 | mesa 18.0.5 | i7-4790K / AMD RX 480 | This is the original Skyrim release |
|  **The Elder Scrolls V: Skyrim** | Ubuntu 18.04.1 LTS | 3.0 Mesa 18.0.5 | i7-6700k / AMD R9 FURY X | Tested as far as Riverwood, Good performance, no issues. |
|  **The Elder Scrolls V: Skyrim** | Solus 64-bit (Kernel 4.17.14) | Mesa 18.1.6 | i5-3570K / R9 280X | Almost same speed as Windows |
|  **The Elder Scrolls V: Skyrim Special Edition** | Arch Linux | Mesa/amgpu ? | i5 7500U/ amd r7 m445 | The sound is kinda duplicated and a little distorted, something that does not happen in "normal wine". |
|  **The Forest** | Ubuntu 18.04.1 | NVIDIA 396.51 | i5-3570 / GTX 1070 | It crashed when I tried to exit the game |
|  **The House in Fata Morgana: A Requim for Innocence** | Gentoo 4.18.3 | Mesa git | Ryzen 1600 / Rx 550 | Standalone DLC for The House in Fata Morgana, so no doubt the original runs as well (it does in vanilla Wine) |
|  **THE KING OF FIGHTERS XIII STEAM EDITION** | KDE Neon 5.13 (Kernel 4.15.0-32-generic) | NVIDIA 396.51 | i5-4670 / GTX 1060 | --- |
|  **The Last Remnant** | Ubuntu 18.04 | Mesa 18.3.0-devel | Ryzen 5 1400 / AMD Radeon RX 460 | Performance mostly good, usually more than 60 fps, drops to ~30-35 in complex scenes.  |
|  **The Mystery of the Druids** | Arch Linux | NVIDIA 396.51 | i7-4790K / GTX 750 Ti | No noticeable issues |
|  **The Red Solstice** | Linux Mint 19 | NVIDIA 396.51 | i7 7700HQ / GTX 1060 | no problems on max settings |
|  **The Secret of Monkey Island: Special Edition** | Fedora 28 | nVidia 396.51 | i7-6700HQ / GTX970m |  |
|  **The Vanishing of Ethan Carter Redux** | Arch, Nvidia 396.51 |  | Intel© Core™ i7-4790K |  |
|  **The Witcher** | Gentoo | Mesa 18.1.6 | Intel UHD620 | Sound was distorted until I dropped the in game volume a notch. |
|  **The Witcher 3** | Gentoo 17.0 (Kernel 4.14.7) | NVIDIA 396.51 | i5-6600K/GTX 1060 | Sounds cracks a bit if loud. |
|  **The Witcher 3: Wild Hunt** | Ubuntu 18.04.1 | ? | TR1950x / GTX 1080Ti | No Hairwork |
|  **The Witcher Enhanced Edition** | Antergos 64-bit | Mesa-git 18.3 | i5-8400, RX 480 | The performance is okay, I get from 70 to 95fps in outdoor areas |
|  **The Witcher: Enhanced Edition** | Ubuntu 18.04 | NVIDIA 396.51 | i7 4790k / GTX 1080 Ti | No noticeable issues |
|  **The Witcher: Enhanced Edition** | Linux Mint 18.3 64-bit | NVIDIA 384.130 | i5-3570 | Seems to run perfectly |
|  **The Wolf Among Us** | Solus 3.9 64-bit (Kernel 4.17.14) | Mesa 18.1.6 | i5-3570K / HD 7979 | Native performance |
|  **Them's Fighting Herds (Early Access)** | Ubuntu 18.04 | nVidia 396.51 | i7-8700K / GTX 980 | This uses the Z-Engine for graphics, like Skullgirls. |
|  **There's Poop In My Soup** | Ubuntu 18.04 | AMGPU Mesa 18.3.0-devel | AMD A10-7870K / AMD R7 370 | No |
|  **Titan Quest** | Linux Mint 18.3 64-bit | NVIDIA 384.130 | i5-3570 | Works great |
|  **Titan Quest Anniversary Edition** | Ubuntu 18.04.1 | NVIDIA 396.51 | AMD Phenom II X6 1100T / GTX 950 | Minor fps drops here and there but fully playable. |
|  **Titan Quest Anniversary Edition** | Solus 3.9 64-bit (Kernel 4.17.14) | Mesa 18.1.6 | i5-3570K | Didn't start on first launch. Afterwards it ran flawless  |
|  **Titan Quest Anniversary Edition** | Ubuntu 18.04 LTS | Mesa 18.3.0-devel | I5-4690k/R9 280 | Flawless. |
|  **Titan Souls** | Ubuntu 18.04 | Nvidia 390.48 | AMD A8-6600K | Only played to jelly boss. Haven't tested controller support. |
|  **Titan Souls** | Arch | xf86-video-intel 1:2.99.917+831+ge7bfc906-1 | i5-4200U / HD Graphics 4400 | The mouse is invisible in steam overlay and the arrow gets glitchy when thrown into a snowball but you can still interact with it and then it gets backs to normal |
|  **Tomb Raider: Anniversary** | Ubuntu 18.04 | NVIDIA 390.48 | Ryzen 5 1600X / GTX 1070 | Played for about 30 minutes without a single issue or glitch |
|  **Tony Hawk's Pro Skater HD** | Ubuntu 16.04 | NVIDIA 396.51 | i7-2700K / NVIDIA GTX 970 | No issues |
|  **Torchlight** | Kubuntu 18.04 | NVIDIA 390.48 | AMD FX8350 / GTX 660 | Brief gameplay seems to work fine, no slowdowns or gliches |
|  **Town of Salem** | Ubuntu 18.04.1 | NVIDIA 396.51 | AMD Phenom II X6 1100T / GTX 950 |  |
|  **Trails in the sky FC, SC and 3rd** | Linux Mint | Nvidia 936 | 13 530 and Nvidia GT 710 2GB | If you have trouble launching the game just run it from the config launcher. |
|  **Train Simulator** | Ubuntu 18.04 | Mesa 18.0.5 | AMD Ryzen 7 1700x | On highest graphics setting, some far away landscape does not get rendered |
|  **Train Simulator 2017** | Mint 19 | Nvidia 396.51 | AMD FX 8350/GTX 970 | Just takes forever to load........ |
|  **Tropico4** | Linux Mint 19 | NVIDIA 390.48 | Quad core Intel Core i7-3770 (-MT-MCP-) arch: Ivy Bridge rev.9 cache: 8192 KB            flags: (lm nx sse sse2 sse3 sse4_1 sse4_2 ssse3 vmx) bmips: 27138            clock speeds: min/max: 1600/3900 MHz 1: 1710 MHz 2: 1623 MHz 3: 1682 MHz 4: 1608 MHz            5: 1692 MHz 6: 1662 MHz 7: 2264 MHz 8: 1654 MHz | suave |
|  **Ty The Tasmainian Tiger** | Ubuntu 18.04.1 LTS | NVIDIA 396.51 | Intel(R) Core(TM) i5-4690 CPU @ 3.50GHz / NVIDIA GTX 1070 | No errors, works perfectly fine. |
|  **Ty the Tasmanian Tiger** | Linux Minx 18.3 | NVIDIA 396.51 | i5-4690K | Works flawlessly |
|  **Ultimate Doom** | Ubuntu 18.04 | Mesa 18.1.5 | Ryzen 5 / Vega64 | No noticeable issues |
|  **Ultimate General Civil War** | Mint 19 Tara | Mesa git 18.3 | AMD Ryzen 5 1600/RX 580 |  |
|  **Unreal Gold** | Ubuntu MATE 18.04.1 | xserver-xorg-video-ati | i5-750 / AMD Radeon HD 5850 |  |
|  **Unreal Gold** | Ubuntu MATE 18.04.1 | xserver-xorg-video-ati | i5-750 / AMD Radeon HD 5850 |  |
|  **Unreal Gold** | Arch | NVIDIA 396,51 | I5-4650 / NVIDIA GTX 1060 6GB | No |
|  **Unreal Tournament 2004** | Kubuntu | glx 1.4 | Ryzen 5 1600 / AMD RX 560 | Nothing notable |
|  **Unreal Tournament 3** | Ubuntu 18.04 | NVIDIA 396.51 | Ryzen 7 2700X / GTX 1060 6GB | Online MP not tested. |
|  **Unreal Tournament 3: Black Edition** | Fedora | Nvidia 396.51 | i7-4770k / GTX 770 |  |
|  **Unreal Tournament: Game of the Year Edition** | Arch | Default ? | i5 / Integrated Graphics |  |
|  **URU: Complete Chronicles** | Arch Linux (Kernal 4.18.3) | NVIDIA 396.51 | i7-3770K / Nvidia 1080TI | Audo glitches in Relto |
|  **Valkyrie Drive -Bhikkhuni-** | Gentoo | Mesa 18.1.3 | i7 2600 / R9 280x |  |
|  **Vampire: The Masquerade - Bloodlines** | 18.04.1 | NVIDIA 396.51 | i3-6100H / GeForce 940M | No problems. Haven't tried mods or forced widescreen resolution. |
|  **Vampire: The Masquerade - Bloodlines** | Debian unstable | NVIDIA 390.77 | i5-7400 / NVIDIA GTX 1070 | Works perfectly, didn't finish the process on exit. |
|  **Vampire: The Masquerade - Redemption** | Linux Mint 19 | NVIDIA 396.51 | i7-7700hq / NVIDIA GTX 1060 | 	No noticeable issues |
|  **Vessel** | Kubuntu 18.04 |  | i7 5820k / GTX 980 | Other than an issue with alt-tabbing the game functions as expected |
|  **Vessel** | Kubuntu 18.04 64-bit (4.15.0-32) | NVIDIA 396.51 | AMD FX8350 / NVIDIA GTX660 | No issues, worked OOTB with controller support. |
|  **Walking Dead: Season Two** | Antergos, Mesa 18.1.5 |  | Ryzen 5 1600, rx 560 |  |
|  **Warhammer 40,000: Dawn of War - Dark Crusade** | Arch Linux | NVIDIA 396.51 | i7-4790K / GTX 750 Ti | No noticeable issues |
|  **Warhammer 40,000: Dawn of War - Soulstorm** | Arch Linux | NVIDIA 396.51 | i7-4790K / GTX 750 Ti | No noticeable issues |
|  **Warhammer 40,000: Dawn of War - Soulstorm** | Arch Linux 4.17.14 | i915 | i3-3271U / Intel HD 4000 | No |
|  **What Remains of Edith Finch** | Manjaro Testing 64-bit (Kernel 4.18.3) | NVIDIA 396.54 | i5-4590 / GTX 970 | Equal performance with Windows |
|  **Wizardry 8** | Ubuntu 18.04.1 | Mesa 18.3.0 | I5 3570k / AMD HD 7870 | No noticeable issues |
|  **Wolfenstein 3D** | Debian Stretch | Mesa 13.0.6 | Ryzen 5 1600 / HD 7950 | No noticeable issues |
|  **Wolfenstein 3D** | Antergos 64-bit (Kernel 4.18.3) | AMDGPU Mesa 18.1.6 | i5 6500 / R9 380 | Works with no issues. |
|  **Wolfenstein II: The New Colossus** | Arch Linux 64-bit (Kernel 4.18.3) | NVIDIA 396.51 | FX-8350 / GTX 970 | Only with the Steam runtime active if Steam set to native it crashes. |
|  **Wolfenstein: The New Order** | Arch, Nvidia 396.51 |  | Intel© Core™ i7-4790K , GTX 1070 |  |
|  **Wolfenstein: The New Order** | Arch Linux | NVIDIA 396.51-1 | Ryzen 5 1600 / GTX 1070 |  |
|  **Wolfenstein: The New Order** | Debian Stretch | Nvidia 396.54 | i7-4770K / GTX 1080ti | None |
|  **World of Tanks Blitz** | Linux Mint Cinammon Newest | NVIDIA 390.48 | AMD Athlon X2 245 / GeForce GTX 550 Ti | Nope. Middle option 55-~60fps (60 fps locked) |
|  **Worms Armageddon** | Arch | NVIDIA 396.51 | I7 6700K / GTX 1060 | No Noticable Issues |
|  **Worms Ultimate Mayhem** | Kubuntu 18.04 |  | FX-6300 / Rx480 (Mesa Driver) | Everything functions, including videos.  Network play untested. |
|  **Worms Ultimate Mayhem** | Xubuntu | Nvidia proprietary drivwr | i5 6600k, 780ti |  |
|  **Worms Ultimate Mayhem** | Antergos | Nvidia 396.51-6 | Ryzen 7 1700x / GTX 1070 |  |
|  **Yar's Revenge** | Linux Mint 18.3 | Nvidia 396.51 | GTX 1070 | Only works in windowed mode has noticable issues with mouse and some artifacting  |
|  **Ys Origin** | Debian Sid | Mesa 18.1.6 | Ryzen 7 2700x / RX 580 | Got through the opening tutorial and boss, it runs at full speed. |
|  **Ys Origin** | Arch Linux | NVIDIA 396.51 | i7-6700K / GTX 1070 | seems to work fine, tested with a dualshock 4 controller |
|  **Ys VI: The Ark of Napishtim** | Debian Sid | Mesa 18.1.6 | Ryzen 7 2700x / RX 580 | Got up to the first galba boss with no issues, runs at full speed.  |
|  **Yume Nikki** | Ubuntu 18.04 64-bit | NVIDIA 396.51 | FX-8320 / GTX 1080 | No errors or performance issues |
|  **Zombie Driver HD** | OpenSuse Leap 15.0 | NVIDIA 390.77 | i7-6700K / GTX 1080 ti | Works great. Cutscene dialog cut off in letterboxing but I can't compare with windows |
|  **東方天空璋 ～ Hidden Star in Four Seasons.** | elementary OS 0.4.1 Loki | NVIDIA 396.51 | FX-6100 / GTX 1050 | No noticeable issues |