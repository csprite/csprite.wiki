### Windows
1. Install Clang, Git, MinGW Make or Make For Windows
    - [Clang](https://github.com/llvm/llvm-project/releases) ( `LLVM-x.x.x-win64.exe` or `LLVM-x.x.x-win32.exe` )
    - [Git](https://git-scm.com/downloads)
    - [Make For Windows](http://gnuwin32.sourceforge.net/downlinks/make.php) (Skip if you have MinGW installed and `mingw32-make --version` shows some version)

2. Get The Source Code: `git clone https://github.com/DEVLOPRR/CSprite`
3. Build The Source: `make -j4`
    - Replace the `make` command with `mingw32-make` if you have it installed.
    - Replace `4` in `-j4` with the number of CPU cores you have to decreease the compile time.
    - Add `release` in the command to make a release build (i.e. 'optimized') (Example: `make release -j4`)

### Linux

1. Install GLFW
    - Debian: `sudo apt-get install libglfw3 libglfw3-dev`
    - Arch: `yay -S glfw`
    - Or Build From Source, [Get GLFW](https://www.glfw.org/).

2. Install Required Tools: `make` `clang`
3. Get The Source Code: `git clone https://github.com/DEVLOPRR/CSprite`
4. Build The Source: `make release -j4` (Replace the `4` in `-j4` with the number of CPU Cores you have)

---
### Customizing
- Use `opts="SHOW_FRAME_TIME"`, now the build will log frame time every 1 second in console.
- Use `opts="SHOW_HISTORY_LOGS"`, now the build will log information related to Undoing and Redoing.
- You can use These 2 options in one like this: `opts="SHOW_FRAME_TIME SHOW_HISTORY_LOGS"`

---

you can skip this part as it's Not necessary until you want to use a custom font in UI.

So to keep the program simple i am using [Binary To Compressed C](https://github.com/ocornut/imgui/blob/master/misc/fonts/binary_to_compressed_c.cpp) to convert my fonts for the UI to a header file containing all the data, this results in no extra folder/file to be required to run the program.

On Linux you have to compile and generate the header file yourself or you can use the `generateFont.sh` to convert the font to the header file, on windows you can the [pre-compiled binaries](https://www.dearimgui.org/binaries/?C=M;O=D) for the tool and then generate your font to a header file.

but if you aren't changing any fonts and stuff you don't need to mess with this as i already generate the font to a header and update that in the repository ([include/FontMontserrat_Bold.h](https://github.com/DEVLOPRR/CSprite/blob/master/include/FontMontserrat_Bold.h)).