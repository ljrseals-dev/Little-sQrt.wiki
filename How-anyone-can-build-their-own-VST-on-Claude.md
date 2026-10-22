<p align="center">
  <img src="https://github.com/ljrseals-dev/Little-sQrt/blob/main/images/littlesqrt-meter-banner.png" alt="Little-sQrt Banner" width="100%">
</p>


That picture is a layout mockup drawn from the plugin's layout file (littlesqrt.uidesc), with example readings filled in. It is not a screenshot. I haven't seen the real window on screen yet, so your DAW's version may look slightly different.

How anyone can build their own VST on Claude

1. Set up

• In Claude, turn on code execution and file creation under Settings, so Claude can write and compile files.

• On your computer, install Visual Studio 2022 (with "Desktop development with C++"), CMake and Git. These are for Windows. Mac and Linux need an equivalent compiler plus CMake.

• Download the Steinberg VST3 SDK from github.com/steinbergmedia/vst3sdk. The build script in my zip downloads it for you.

2. Ask Claude for the project
Describe exactly what you want. For example: "Make a VST3 plugin using the Steinberg SDK that does X. Give me a CMake project and a Windows .bat file to build it." Include the following:

• What it should do, in as much detail as you have, such as the standard, the measurements, or the effect.

• A link to your own repo or code if you're porting something, as you did with Little sQrt.

• Your operating system, and whether you want a window or just parameters.