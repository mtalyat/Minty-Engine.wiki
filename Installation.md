# Installation Guide
This is a guide to installing the game engine, both as an application, as well as the dev environment.

These guides assume you are using a 64-bit Windows 10/11 device, as those are the only supported operating systems at the moment.

## Application
This is how to download and install the Minty Engine for use as a game engine.

WIP.

## Source
This is how to download the Minty Engine source code, and edit/run the source code that way.

1. Install CMake.

[https://cmake.org/download/](https://cmake.org/download/)

The most recent version should be fine. It is easiest to install the Windows x64 Installer (cmake-3.29.4-windows-x86_64.msi).

2. Clone the repository.

```
cd C:/your/path/to/the/repository
git clone https://github.com/mtalyat/Minty-Engine.git
```

3. Add the path of the engine to the system/user environment variables.

    1. Search Windows for "environment variables".
    2. Click "Edit the system environment variables".
    3. Click "Environment Variables...".
    4. Click "New..." for either User variables or System variables. If you are unsure, do a user variable (top section).
    5. Enter "MINTY_PATH" for the "Variable name".
    6. Enter the path to the Minty-Engine repository directory for the "Variable value".
    7. Click "OK" x3.

You must *restart your device* for the changes to take effect.

4. Build the Runtime, Assembly, and Editor.

Open the following Visual Studio solutions (in Visual Studio) and build each of them for Debug x64, and Release x64.
- Runtime/MintyRuntime.sln
- Editor/MintyEditor.sln
- Assembly/MintyEngine.sln