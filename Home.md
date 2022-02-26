Welcome to the alacritty wiki!

# Local ConPTY Support

https://github.com/alacritty/alacritty/pull/4501

## Install msys2/ucrt64

https://www.msys2.org/docs/environments/

alacritty for windows can be built using msys2/ucrt64 environment.

(msys2/ucrt64)
```
pacman -S mingw-w64-ucrt-x86_64-rust
```

## Build conpty.dll and OpenConsole.exe

https://github.com/microsoft/terminal#prerequisites

https://github.com/microsoft/terminal#building-the-code

(PowerShell 7 or later)
```
git clone https://github.com/microsoft/terminal
cd terminal
git submodule update --init --recursive
Import-Module .\tools\OpenConsole.psm1
Set-MsBuildDevEnvironment
Invoke-OpenConsoleBuild /p:configuration=release
```

conpty.dll and OpenConsole.exe have been built in `bin\x64\Release`.

## Build alacritty

https://github.com/alacritty/alacritty/pull/4501#issuecomment-761687620

(msys2/ucrt64)
```
git clone https://github.com/alacritty/alacritty.git
cd alacrity
git remote add fredizzimo https://github.com/fredizzimo/alacritty
git fetch fredizzimo
git cherry-pick fredizzimo/add_openconsole_support
cargo build --release
```

alacrity has been built in `target\release`.

## Run alacritty with local ConPTY

* copy conpty.dll and OpenConsole.exe to the directory where alacritty.exe is located.
* run alacritty.exe