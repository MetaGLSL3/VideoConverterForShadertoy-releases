# Video converter for Shaders

Copyright (C) 2026 MetaGLSL

Video converter for Shaders turns Shadertoy-style GLSL shaders into H.264 MP4 videos with optional audio, using a native OpenGL renderer and a Windows installer.

This repository only hosts the downloadable releases. The program source code is not published here.

## Download

Open the Releases page of this repository and download `Vcfs.exe`, the Windows installer. It installs the program to `C:\Program Files\MetaGLSL\VideoConverter` and can add a desktop shortcut.

The installer is not digitally signed, so Windows SmartScreen may ask for confirmation the first time you run it.

## Requirements

Windows 10 version 1809 (build 17763) or later, 64-bit, with an OpenGL 3.3 capable graphics driver.

## Third-party software and relinking

The program uses the FFmpeg libraries (release n8.1.3), licensed under the GNU Lesser General Public License version 2.1 or later. They are linked statically. The file `Vcfs-relink-kit-<version>.zip` published next to each installer contains the FFmpeg source, the FFmpeg libraries, the object files of the program and a link command, so you can replace the FFmpeg libraries and relink the program. Its `README-RELINK.txt` explains the steps. The license texts and the third-party notice are installed in the `licenses` folder of the program.

FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.
