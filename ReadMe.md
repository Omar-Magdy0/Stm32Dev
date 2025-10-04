
# STM32 Project Development Dev Container

## Overview

This repository provides a fully featured development container for STM32 microcontroller projects. It leverages Docker and VS Code Dev Containers to ensure a consistent, reproducible, and portable development environment for embedded systems engineers. The container is pre-configured with all essential tools for building, debugging, and flashing STM32 firmware, making onboarding and collaboration seamless for teams.

## Use Case

- Rapidly set up a development environment for STM32 projects without manual installation of toolchains and dependencies.
- Develop, build, debug, and flash STM32 firmware from any OS (Linux, Windows, macOS) using Docker.
- Collaborate across teams with identical tooling and configuration.
- Debug STM32 devices using SWD/JTAG, CMSIS-DAP, or ST-Link interfaces.
- Use VS Code extensions for C/C++, Python, CMake, serial monitoring, and Cortex-M debugging.

## Prerequisites

Before using this dev container, ensure you have:

- **Docker** installed ([Get Docker](https://docs.docker.com/get-docker/))
- **Visual Studio Code** ([Download VS Code](https://code.visualstudio.com/))
- **Dev Containers extension** ([Install Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers))

## Tools Included

The dev container comes with the following tools and extensions:

### System Tools
- Ubuntu (base image)
- Python 3 & pip
- CMake & build-essential
- ARM GCC toolchain (`gcc-arm-none-eabi`, `gdb-arm-none-eabi`)
- OpenOCD (for hardware debugging)
- PyOCD (CMSIS-DAP debug support)
- gdbgui (graphical GDB interface)
- usbutils

### VS Code Extensions
- C/C++ (ms-vscode.cpptools)
- Cortex-Debug (marus25.cortex-debug)
- CMake Tools (ms-vscode.cmake-tools)
- Python (ms-python.python)
- Serial Monitor (ms-vscode.vscode-serial-monitor)
- GitHub Copilot & Copilot Chat

## How to Use

1. **Clone this repository:**
	```sh
	git clone <repo-url>
	cd Stm32Dev
	```

2. **Open in VS Code:**
	- Launch VS Code and open the `Stm32Dev` folder.

3. **Reopen in Container:**
	- If prompted, click "Reopen in Container". Otherwise, open the Command Palette (`Ctrl+Shift+P`), search for `Dev Containers: Reopen in Container`, and select it.

4. **Wait for the container to build:**
	- The first launch will build the Docker image and install all dependencies. This may take several minutes.

5. **Start developing:**
	- Use the integrated terminal, build tools, and debugging extensions as you would on a native system.
	- Connect your STM32 device via USB for flashing and debugging.

## Notes

- The container runs with privileged access and USB passthrough for hardware debugging.
- The `vscode` user is added to the `dialout` group for serial/USB device access.
- All build and debug tools are pre-installed; you can add more via the Dockerfile if needed.

## Troubleshooting

- If you encounter USB device access issues, ensure your user is in the `docker` group and Docker is running with appropriate permissions.
- For extension or build errors, rebuild the container from the Command Palette: `Dev Containers: Rebuild Container`.

## References

- [STM32 Development](https://www.st.com/en/microcontrollers-microprocessors/stm32-32-bit-arm-cortex-mcus.html)
- [VS Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers)