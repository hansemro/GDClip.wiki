## Cross-Compiling with MSYS2/MinGW-w64 on Windows

1. Install MSYS2 from https://www.msys2.org/

2. Launch "MSYS2 MSYS" from Start menu

3. Run `pacman -Syu && pacman -S mingw-w64-cross-gcc scons make git` inside MSYS2 shell

4. Clone repo
```
git clone https://github.com/hansemro/GDClip
```

5. Retrieve submodules
```
cd GDClip && make prep
```

6. Fix line 71 in `./godot-cpp/SConstruct` by replacing
```
if sys.platform.startswith("linux"):
```
with
```
if sys.platform.startswith("linux") or sys.platform == "cygwin":
```

7. Build with `CXX=x86_64-w64-mingw32-g++ make PLATFORM=windows` (parallelize build by setting `NPROC` variable)

8. Retrieve built library at `./bin/libgdclip.dll`

## MinGW-w64 error: `error: 'CLSID_WICPngDecoder2' was not declared in this scope; did you mean 'CLSID_WICPngDecoder'?`

Solution: Update MinGW-w64 toolchain to 8.0.0 or newer (provides GCC 10.x+).

Related: https://github.com/dacap/clip/issues/51