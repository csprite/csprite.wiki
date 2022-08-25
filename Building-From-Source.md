### Windows
1. Install [msys](https://www.msys2.org/)
2. Install required dependencies in msys:
```bash
pacman -S scons make git mingw-w64-x86_64-clang mingw-w64-x86_64-SDL2 mingw-w64-x86_64-python mingw-w64-x86_64-python-numpy mingw-w64-x86_64-python-pillow
```
**Note**: If you want to build for x32 bit system replace the `x86_64` from above packages with `i686`

3. Get The Source Code: `git clone https://github.com/pegvin/csprite --recursive`
4. Generate Required Assets: `make gen-assets`

**Note**: in my case i had `pillow` & `numpy` installed from above command but python did not found them, in that case i had to manually run each script with `python3w` command like this:
```bash
python3w.exe tools/create_icons.py
python3w.exe tools/create_assets.py
python3w.exe tools/create_rc.py
```

5. Generate RC For Windows: `make gen-rc`
6. Build The Source for Debug: `make` or For Release: `make release`

### Linux

1. Install SDL2
On Arch & it's children you can just install it using pacman: `sudo pacman -S sdl2` but on debian & it's children the repositories are older than my grandma so we need to [build SDL2 from source](https://www.glfw.org/):

```bash
git clone https://github.com/libsdl-org/SDL
cd SDL
mkdir build
cd build
../configure
make
sudo make install
```

2. Install Other Dependencies:
    - Arch: `pacman -S gcc make scons python3 python-numpy python-pillow`
    - Debian: `apt install gcc g++ make scons python3 python3-pip && python3 -m pip install --upgrade Pillow && python3 -m pip install --upgrade numpy`

3. Get The Source Code: `git clone https://github.com/pegvin/csprite --recursive`
4. Generate Required Assets: `make gen-assets`
5. Build The Source for Debug: `make` or For Release: `make release`

### MacOS

1. Install Deps With HomeBrew: `brew install scons sdl2 pillow numpy`
2. Get The Source Code: `git clone https://github.com/pegvin/csprite --recursive`
3. Generate Required Assets: `make gen-assets`
4. Build The Source for Debug: `make` or For Release: `make release`
