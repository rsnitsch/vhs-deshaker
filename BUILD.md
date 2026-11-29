# Building vhs-deshaker

## Windows

```bash
# Ensure Visual Studio BuildTools are installed:
winget install --id Microsoft.VisualStudio.2022.BuildTools --force --override "--add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.Windows11SDK.26100"

# Install pixi
scoop install pixi

# Run the build
pixi run build

# Place vhs-deshaker.exe along with all required DLL files in _install\bin
pixi run install
```
