# Introduction
These notes are provided as guidance for creating a development environment for compiling RoPE under various OS: Linux (Ubuntu 20.04), macOS Tahoe, and Windows Subsystem for Linux (WSL) on Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11.

# Installation
## WSL 2 Prerequisite for Windows
1. [Download and install WSL 2](https://learn.microsoft.com/en-us/windows/wsl/install) and the Ubuntu 22.04 distribution
2. Download and install Visual Studio Code (on Windows) and follow instructions to [enable WSL development](https://code.visualstudio.com/docs/cpp/config-wsl)
3. Carry on with the instructions in the Linux section.

In order to benefit from a near-native Linux performance, make sure that you clone the RoPE repository and create your development environment under the WSL 2 filesystem (i.e. `~/...`) and _**not**_ under the Windows filesystem (i.e. `/mnt/c/...`). This is because WSL2 uses the 9P protocol to access the Windows drives, which may result in a _very slow_ compiling process compared to that on native NTFS (what Windows uses to access the same drives) or ext4 (the virtual disks used natively by WSL 2).

## Instructions
1. Open terminal:
  - <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd> in Linux
  - Search for "terminal" using <kbd>⌘</kbd>+<kbd>Space</kbd> in macOS
2. For macOS, install and use Homebrew, a package manager for macOS:
  - `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
3. Install dependencies:
  - Linux
    - `sudo apt-get install git cmake make build-essential gdb`
    - `sudo apt-get install ninja-build`
  - macOS
    - `brew install git cmake make gcc dpkg pkg-config gdb`
    - `brew install ninja`
4. Install meson:
  - Create a python3 virtual environment inside a parent rope directory
  - `mkdir rope`
  - `cd rope`
  - `python -m venv venv`
  - `venv/bin/pip install meson`
  - `ln -s venv/bin/meson meson`
  - `./meson --help` to check on the install
5. Clone RoPE:
  - `git clone https://github.com/helenginn/rope.git` to clone the source code inside the rope parent directory.
6. Install RoPE dependencies:
  - `cd ~/` or simply `cd` to go to your root directory (or whatever directory where you'd wish to clone the dependencies)
  - Install gemmi
    - `git clone https://github.com/project-gemmi/gemmi.git`
    - `cd gemmi`
    - `cmake .`
    - `sudo make install`
    - `cd ..`
  - Install nlohmann-json (very slow ~ 1h)
    - `git clone https://github.com/nlohmann/json.git`
    - `cd json`
    - `cmake .`
    - `sudo make install`
    - `cd ..`
  - Install remaining dependencies
    - Linux
      - `sudo apt-get install libglm-dev libglew-dev libcurlpp-dev libsdl2-dev libsdl2-image-dev libfftw3-dev libboost-all-dev`
    - macOS
      - `brew install glm glew curlpp sdl2 sdl2-image fftw boost`

# Development
## Configure a debug build directory:
  - Go to the RoPE source code; it should contain a `meson.build` file. (You can look for it using `find meson.build` from inside the directory.)
    - `cd <...>/rope/rope` # adjust the full filepath as needed
  - `mkdir -p ../build/{linux,macos}/debug` # you can adjust the path for the appropriate OS: "linux" or "macos". For the rest of this section, "linux" will be used.
  - `../meson ../build/linux/debug --buildtype=debug`
  - `ninja -C ../build/linux/debug`
    - For macOS, in case ninja fails because of a missing dependency, search for it in brew (`brew search <pkg>`) or build/clone it.
  - Repeat the above, creating a release build instead (using `meson --buildtype=release`)
    - `mkdir -p ../build/linux/release`
    - `../meson ../build/linux/release --buildtype=release` 
    - `ninja -C ../build/macos/release`
  - (Optional) Create an additional sanitize build
    - `../meson -Dcpp_args="-fsanitize=address" -Dc_args="-fsanitize=address" -Dcpp_link_args="-fsanitize=address" -Dc_link_args="-fsanitize=address"`
  - After compilation, install the build
    - `ninja -C ../build/linux/debug install`
    - In case the installation fails, you can manually copy the assets over.
      - `sudo mkdir -p /usr/local/share/vagabond`
      - `sudo cp -r assets /usr/local/share/vagabond`
      - `sudo rm -r /usr/local/share/vagabond/assets/shaders`
      - `sudo mv /usr/local/share/vagabond/assets/shaders_450 /usr/local/share/vagabond/assets/shaders`

## Quick commands
  - To compile: `ninja -C ../build/linux/debug`
  - To reconfigure build: `../meson ../build/linux/debug --reconfigure`
  - To clear meson cache (checking for deps): `../meson configure ../build/linux/debug --clearcache`

## Aliases
Optionally, you can create a shell script (`rope_env.sh`) to provide aliases for the different debug/release executables.
```sh, rope_env.sh
export ROPE_DIR=<PARENT_DIR>  # change this with the appropriate path for the RoPE parent directory on your system
alias rope.gui_dev=$ROPE_DIR/build/linux/debug/rope.gui
alias rope_dev=$ROPE_DIR/build/linux/debug/rope
alias rope.gui=$ROPE_DIR/build/linux/release/rope.gui
alias rope=$ROPE_DIR/build/linux/release/rope
```
Remember to source that file before you do any work (`source <PARENT_DIR>/rope_env.sh`), or better yet, add an execute for it in `~/.bashrc` file to be loaded automatically at startup.
  - In macOS, you may need to create `.bash_profile` if you are using the native Terminal.app, for it does not follow the same convention as in Unix/Linux, using `touch .bash_profile`.

<details>
<summary>.bashrc Example</summary>

```
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
    . /etc/bashrc
fi

# User specific aliases and functions
source ~/rope/rope_env.sh # Adjust the file path as needed for your local tree
```

</details>

***

# Directory structure
The final directory structure should look something like this:
```
rope/ 
├─ build/           # The various local builds
│  └─ linux/
│     ├─ debug/
│     └─ release/
├─ rope/            # RoPE source code
│  ├─ ...
│  └─ meson.build
├─ venv/            # Contains the Python installation of Meson
├─ meson            # Symbolic link pointing to ./venv/bin/meson (for easy access)
└─ rope_env.sh      # Aliases for quickly switching between the debug/release builds
```
  - `brew install tree` if you want to produce this for your local build on macOS.
