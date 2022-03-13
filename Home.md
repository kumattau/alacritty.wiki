Welcome to the alacritty wiki!

# Build debian package

(prepare)
```
cargo install cargo-deb
```

(build)
```
cargo deb -p alacritty
```

(build and install)
```
cargo deb --install -p alacritty
```

# Local ConPTY Support

* https://github.com/alacritty/alacritty/pull/4501

## Install PowerShell 7 or later

(PowerShell)
```
winget install --id Microsoft.Powershell --source winget
```

## Install Git for Windows

* https://git-scm.com/download/win

(PowerShell)
```
winget install --id Git.Git -e --source winget
```

You should add `C:\Program Files\Git\cmd` to `PATH` enviornment variable.

## Install rust

### x86_64-pc-windows-msvc

* https://visualstudio.microsoft.com/ja/visual-cpp-build-tools/
* https://www.rust-lang.org/ja/tools/install

You should add `%USERPROFILE%\.cargo\bin` to `PATH` environment variable.

### mingw-w64-ucrt-x86_64-rust (alternative)

Or, alacritty for windows can be built using msys2/ucrt64 environment.

* https://www.msys2.org/
* https://www.msys2.org/docs/environments/

* pros: ucrt64 version does not require VCRUNTIME140.dll.
* cons: binary size is large compared to msvc version (ucrt64 version: 14MB, msvc version: 4MB).

(PowerShell)
```
winget install --id msys2.msys2 --source winget
```

(msys2/ucrt64)
```
pacman -S mingw-w64-ucrt-x86_64-rust
```

You can use git and ssh for Windows by the following settings.

(msys2)
```
cat <<EOF >> ~/.bashrc
export PATH="/c/Program Files/Git/cmd:$PATH"
export PATH="/c/Windows/System32/OpenSSH:$PATH"
EOF
```

## Build conpty.dll and OpenConsole.exe

* https://github.com/microsoft/terminal#prerequisites
* https://github.com/microsoft/terminal#building-the-code

`/p:configuration=release` should be added, otherwise some `_RTC_XXX` unresolved link errors occur.

(PowerShell)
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

* https://github.com/alacritty/alacritty/pull/4501#issuecomment-761687620

(rust)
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

## Alternative conpty.dll and OpenConsole.exe

* https://github.com/wez/wezterm/tree/main/assets/windows/conhost