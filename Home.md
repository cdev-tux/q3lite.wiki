<img src="https://raw.githubusercontent.com/cdev-tux/q3lite/master/misc/q3lite/img/spacer.gif" width="1" height="204"><img src="https://raw.githubusercontent.com/cdev-tux/q3lite/master/misc/q3lite/img/q3lite_logo.gif" height="204" alt="Q3lite Logo"><img src="https://raw.githubusercontent.com/cdev-tux/q3lite/master/misc/q3lite/img/spacer.gif" width="1" height="204"><img src="https://raw.githubusercontent.com/cdev-tux/q3lite/master/misc/q3lite/img/q3lite-screenshot.jpg" height="204" alt="Q3lite Screenshot">
## <div style="text-align:center">Q3lite Documentation Wiki </div><br clear="left" />

### What is Q3lite?
&nbsp; &nbsp; **Q3lite** is an updated [id Tech 3](https://en.wikipedia.org/wiki/Id_Tech_3) game engine for embedded Linux systems. The project was created to provide a lightweight game engine for use with low-end processors like those used in Single Board Computers, tablets, development boards, smart phones and more. Q3lite uses a custom [OpenGL ES](https://www.khronos.org/opengles) renderer; the standard for embedded accelerated 3D graphics. The project intends to stay in sync with the updated Quake III Arena engine while adding useful new features that enhance the game experience for both players and server administrators.  The long term plan is to put the code on a diet to improve performance on low-end embedded processors, hence the name Q3lite.

### Platforms

  * Raspberry Pi Zero, Zero W
  * Raspberry Pi 1 Model A+, B, B+ w/512 MB Memory
  * Raspberry Pi 2
  * Raspberry Pi 3
  * Pi platforms are supported on Raspbian Desktop and Raspbian Lite
  * Other platforms are under development

### Features

<img src="https://raw.githubusercontent.com/cdev-tux/q3lite/master/misc/q3lite/img/app_menu.jpg" width="345" align="right" style="margin-left:10px;margin-top:8px" alt="App Menu">

  * Built on the latest ioq3 codebase using OpenGL ES.
  * Set the game resolution independent of your desktop resolution on the Pi.
  * Play full screen with or without x11 running.
  * Optimized player and dedicated server config files included with instructions for each setting.
  * The provided compile script automatically detects the Pi processor type and sets optimized compiler settings.
  * Includes a robust installer to automatically create game directories, copy game files and download&nbsp;/&nbsp;install updated pak files from the Q3A Point Release. It can also install SDL2 dynamic libraries so there's no need to compile or preinstall SDL2. The installer creates game, server, rcon and timedemo launch icons in the applications menu as seen in the image above.  
  **Note:** You'll still need to copy the pak0.pk3 file from your full version of Quake III Arena to play the game. See section 1.1 of the [[Q3lite FAQ|Q3lite-FAQ]] for details.
  * Uninstaller included for removing installation if desired.
  * Includes all files and step by step instructions to run a dedicated server from the applications menu or as a systemd service at boot time.
  * Timedemo four runs at ~140 fps on a Pi 3 at 720P (without overclocking).
  * Also includes a desktop Remote Console (rcon) application to send console commands to the background server.

### Getting Started

  * See the [[Compiling and Installation Guide|Compiling-Install-Guide]] for instructions on how to get Q3lite up and running.  
  * Copy the pak0.pk3 file from your official copy of Quake III Arena or Steam version to `/usr/local/games/quake3/baseq3`.  
  * Set the memory split when installing on the Pi platform.  See section 2.2 of the Q3lite FAQ for details.  
  * Be sure to set the necessary passwords in your server.cfg file located in ~/.q3a/baseq3.  

### Documentation

  * [[Compiling and Installation Guide|Compiling-Install-Guide]]  
  * [[Q3lite FAQ|Q3lite-FAQ]]  
  * See additional documentation in the sidebar to the upper right.

### Q3lite on the Web

  * [Q3lite - Raspberry Pi forums](https://www.raspberrypi.org/forums/viewtopic.php?f=78&t=198680)

### Resources/Links
  * [Q3lite Source Code](https://github.com/cdev-tux/q3lite)
  * [Updated pak files from Q3A Point Release](http://ioquake3.org/extras/patch-data/)
  * [Running Q3lite with the Q3 Demo Data files](https://discourse.ioquake.org/t/what-does-pak0-contain/1097/4)
  * [Secure Your Raspberry Pi Against Attackers](https://makezine.com/2017/09/07/secure-your-raspberry-pi-against-attackers/)
  * [Custom Quake III Arena maps](https://lvlworld.com/)
  * [GtkRadiant Quake3 map editor](https://icculus.org/gtkradiant/)
  * [XQF Game Server Browser](https://xqf.github.io/en)
  * [Installing a Quake III Arena dedicated server](https://github.com/roguephysicist/q3a-server)
  * [Quake III Beginner's Guide](https://www.quake3world.com/q3guide/guide.html)
  * [Quake 3 Smoothness Guide](http://www.mikemartin.co/gaming_guides/quake3_smoothness_guide)
  * [FPS Tweak Commands](https://web.archive.org/web/20150428120157/http://planetquake3.net/tweak/fps_commands.html)
  * [Why Your Framerate Affects Jumping](https://web.archive.org/web/20090205103607/http://ucguides.savagehelp.com:80/Quake3/FAQFPSJumps.html)
  * [Bunnyhopping from the Programmer's Perspective](https://flafla2.github.io/2015/02/14/bunnyhop.html)
  * [In-depth ioquake3 programming](http://openarena.ws/board/index.php?topic=4763.0)

