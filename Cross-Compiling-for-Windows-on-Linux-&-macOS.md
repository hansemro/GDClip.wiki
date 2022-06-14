Status: Builds with MinGW-w64 cross-compiler and works in Wine/Windows.

1. Install mingw-w64 toolchain (version 8.0.0 or newer).

```
# Arch Linux
sudo pacman -S mingw-w64-gcc
# Ubuntu 21.10
sudo apt-get install mingw-w64
# macOS w/ brew
brew install mingw-w64
```

2. Clone repo
```
git clone https://github.com/hansemro/GDClip
```

3. Retrieve submodules
```
cd GDClip && make prep
```

4. Build with `CXX=x86_64-w64-mingw32-g++ make PLATFORM=windows` (parallelize build by setting `NPROC` variable)

5. Retrieve built library at `./bin/libgdclip.dll`