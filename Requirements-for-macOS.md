Make sure you've got XCode set up: `xcode-select --install` (when the dialog pops up, just say you want the tools). Next, make sure you have [Brew](https://brew.sh/) installed

The packages you'll need are as follows:

- cmake
- git (this will come pre-installed with xcode-select, but make sure it's up-to-date)

Everything else will be built automatically and statically linked against your executable. So **do not** install `libzip`, `ossp-uuid`, `glfw` or any other packages you think you need.

Next, you'll need to build the project.

__CEF builds on macOS are not (yet) supported!__

[Compiling](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling#compiling-on-macos)