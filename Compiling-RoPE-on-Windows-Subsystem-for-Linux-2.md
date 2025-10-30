>[!Note]
>Superseded by the [RoPE compilation instructions](https://github.com/helenginn/rope/wiki/RoPE-Compilation) on Oct. 30, 2025.

# Introduction
These notes are provided as guidance for creating a development environment and compiling RoPE under WSL2 on Windows 11. 
The instructions _should_ also work for Windows 10, but your mileage may vary...

In order to benefit from near-native Linux performance, make sure that you clone the RoPE repository and create your development environment under the WSL2 filesystem (i.e. `~/...`) and _**not**_ under the Windows filesystem (i.e. `/mnt/c/...`). This is because WSL2 uses the 9P protocol to access the Windows drives, which is _very slow_ compared to native NTFS (what Windows uses to access the same drives) or ext4 (the virtual disks used natively by WSL2).

# Installation
1. Download and install WSL2 and Ubuntu 22.04 distro
2. Download and install Visual Studio Code (on Windows) and follow instructions to enable WSL development
   https://code.visualstudio.com/docs/cpp/config-wsl
3. Install dependencies coding dependencies:
   - `sudo apt-get install git cmake make build-essential gdb`
   - `sudo apt-get install ninja-build`
4. Install meson:
   - Create a python3 virtual environment inside the rope code directory
   - `python -m venv venv`
   - `venv/bin/pip install meson`
   - `ln -s venv/bin/meson meson`
   - `./meson --help`
5. Install RoPE dependencies
   - Install gemmi
     - `git clone https://github.com/project-gemmi/gemmi.git`
     - `cd gemmi`
     - `cmake .`
     - `sudo make install`
   - Install nlohmann-json (very slow ~ 1h)
     - `git clone https://github.com/nlohmann/json.git`
     - `cd json`
     - `cmake .`
     - `sudo make install`
   - Install remaining dependencies
     - `sudo apt-get install libglm-dev libglew-dev libcurlpp-dev libsdl2-dev libsdl2-image-dev libfftw3-dev libboost-all-dev`


# Development
- Configure a debug build directory
  - `cd ./rope` (contains `meson.build` file)
  - `mkdir -p ../build/linux/debug`
  - `../meson ../build/linux/debug --buildtype=debug`
  - `ninja -C ../build/linux/debug`
- Repeat the above but create a release build (using `meson --buildtype=release`)
- (Optional) Create an additional sanitize build
  - `../meson -Dcpp_args="-fsanitize=address" -Dc_args="-fsanitize=address" -Dcpp_link_args="-fsanitize=address" -Dc_link_args="-fsanitize=address"`
- After compilation, install the build
  - `ninja -C ../build/linux/debug install`
  - In case the installation fails, you can manually copy the assets over
    - `sudo mkdir -p /usr/local/share/vagabond`
    - `sudo cp -r assets /usr/local/share/vagabond`
    - `sudo rm -r /usr/local/share/vagabond/assets/shaders`
    - `sudo mv /usr/local/share/vagabond/assets/shaders_450 /usr/local/share/vagabond/assets/shaders`

## Quick commands
- To compile: `ninja -C ../build/linux/debug`
- To reconfigure build: `../meson ../build/linux/debug --reconfigure`
- To clear meson cache (checking for deps): `../meson configure ../build/linux/debug --clearcache`

# Aliases
Optionally, you can create a shell script (`rope_env.sh`) to provide aliases for the different debug/release executables.
```sh, rope_env.sh
export ROPE_DIR=/path/to/rope/directory  # change this with the appropriate path for your system
alias vagabond.gui_dev=$ROPE_DIR/build/linux/debug/vagabond.gui
alias rope_dev=$ROPE_DIR/build/linux/debug/rope
alias vagabond.gui=$ROPE_DIR/build/linux/release/vagabond.gui
alias rope=$ROPE_DIR/build/linux/release/rope
```
Remember to source that file before you do any work (`source ./rope_env.sh`), or add these commands to your `~/.bashrc` file to be loaded automatically.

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
