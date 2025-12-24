# Learning Path – How to Get Started with PointEngine

this tutorial will guide you how to build & run PointEngine 

## Before You Start
Make sure you have installed:
- C++17 (or newer) compiler
- CMake 3.26+
- Git

## 1. Installation Dependencies

### Windows

```cmd 
winget install cmake git
```

### Macos

```bash
brew install cmake git
```

### Linux
```bash
sudo apt install cmake git # Debian based (e.g. Ubuntu, Debian, etc.)

sudo pacman -S cmake git # Arch based

sudo dnf install cmake git # Fedora (Red hat) based
```

# 2. Project Setup & IDE

### Recommended IDE's:
<!-- честно хз я бы комменты про ideшки удалил но лан сам решай -->
- VScode (main developer uses it for coding this project)**
- CLion (clion hasn't been tested but i think it's ok)
- nvim/vim (it's just ok ^_-) (nah it's actually the GOAT -griesson)

### Project Setup:

### 1. Downloading Source Code
```bash
git clone https://github.com/kltz4074/PointEngine
cd PointEngine
```

now you can build or open this folder from you favorite IDE ;)
 
### 3. Building 
```bash
mkdir build
cd build
cmake ..
cmake --build . --config Release
```

### 4. Running
```bash
start PointEngine.exe # for windows
.PointEngine # for linux or macOS
```

## And if you've done everything right the game will run :)
[Previous page](Home) [Continue](Examples)

