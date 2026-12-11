# xHPTDC8 User Guide Example

This directory contains a project to compile the C++ example shows in the user guide of the cronologic xHPTDC8 time-to-digital converter. The project is a `Console` App.

You can download the user guide from the [product web page](https://www.cronologic.de/products/tdcs/xhptdc8-pcie).

Output is `xhptdc8_ugex.exe` for Windows, and `xhptdc8_ugex` for Ubuntu/Debian, and is found on the root shared folder [`/bin`](./bin).

## Directory Structure
```
    .
    ├── src/        # source code: .cpp file (or alternate .c file)
    ├── tools/      # files and scripts of the tools, e.g. building tools (CMake, etc...)
    └── build/      # (default) compiled output for any OS, configuration, platform
```

## Build the project
- The project is a `Console` App.
- The project is built using `CMake`.
- If you don't have `CMake` installed, refer to [Installing CMake](https://cmake.org/install/) for instructions. You can check if `CMake` is installed by running `cmake --version`.
- On **Windows**, you can build the project using either `CMake` directly, or using Visual Studio 2019 (or later), see [Build Using `CMake`](#build-using-cmake) or [Build Using Visual Studio](#build-using-visual-studio), respectively.
- On **Linux**, you can build the project using `CMake`, see [Build Using `CMake`](#build-using-cmake).
- It is possible to run the example project without actual access to the xHPTDC8 hardware by utilizing the `dummy library`. In that case, copy the DLL corresponding to your particular platform from the `.lib/<platform>` directory to the _driver directory_. E.g., for the platform _x64 Release_ `.exe`, copy `xhptdc8_driver_64.dll` from [`lib/dummy`](../lib/dummy/) to the _driver directory_.

---

### Build Using Visual Studio
It is mainly done using `CMakeSettings.json` file provided in [`tools` folder](/tools/CMakeSettings.json) package, that uses the projects [`CMakeLists.txt`](/tools/CMakeLists.tx).

**Prerequisites**
- Visual Studio 2019 or later
- [C++ CMake tools for Windows](https://docs.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio#installation)

  You can install these from the _Visual Studio Installer_ under 
  _Desktop development with C++_.

**Open and configure the project**
1. Open Visual Studio.
2. Select `Open a local folder`.
3. Select the project folder, e.g., `ndigo5g_babel\ug_example`.
4. If a "CMake Integration" message _to enable Visual Studio's CMake support with this workspace_ is displayed
   1. Select `Enable and set source directory` button.
   2. In "Select CMakeLists.txt" Dialog, navigate to `<path\to\project\folder>\tools`, and open `CMakeLists.txt` file, e.g. `ug_example\tools\CMakeLists.txt`

**Compile and Link**

Select `Build -> Build All` from the menu bar (or any standard Visual Studio way to build the project).

**Project Environments and Configurations**

| Configuration     | `CMakeSettings` | `Build root`                     | `CMake generator`     |
| ----------------- | --------------- | -------------------------------- | --------------------- |
| **x86_64 Debug**  | x64-Debug       | `${projectDir}\..\build\bfvsD`   | Visual Studio 17 2022 Win64 |
| **x86_64 Release**| x64-Release     | `${projectDir}\..\build\bfvsR`   | Visual Studio 17 2022 Win64 |

> **Notes**
> * The provided file builds the project using Visual Studio 2022, however, you can change `generator` in [`CMakeSettings.json`](./tools/CMakeSettings.json) to any other Visual Studio generator you have on your machine.
> * The output folder is the same for both release and debug builds.

---

### Build using `CMake`

In a terminal, navigate to `tools\` and run the following command:

| Platform          | Configuration | Configure CMake command                           | Compile & Link Command                            | 
| ----------------- | ------------- | ----------------------------------------------    | ------------------------------------------------- | 
| **Windows x86_64**| Release       | `cmake -B ..\build\bfR -A x64`                    | `cmake --build ..\build\bfR --config Release`     | 
| **Windows x86_64**| Debug         | `cmake -B ..\build\bfD -A x64`                    | `cmake --build ..\build\bfD --config Debug`       | 
| **Linux x86_64**  | Release       | `cmake -B ../build/bfR -DCMAKE_BUILD_TYPE=Release`| `cmake --build ../build/bfR`                      | 
| **Linux x86_64**  | Debug         | `cmake -B ../build/bfD -DCMAKE_BUILD_TYPE=Debug`  | `cmake --build ../build/bfD`                      | 

> **Notes**
> * The default configuration is `Debug` on Windows, and `Release` on Linux.
> * The output folder is the same for both release and debug builds.
> * You can change the build/output directory from `CMakeLists.txt` file.
> * Linux `x86` is not supported.

---

## Run/Debug the Sample

### Command-line options

| Option | Behavior |
| --- | --- |
| No option or `-normal` | Run the internally triggered example. |
| `-group` | Run the example with grouping enabled. |
| `-yamlentry` | Read YAML from the terminal and apply it to a default configuration with `xhptdc8_apply_yaml`. Enter a tab followed by Enter to submit the YAML. |
| `-help` | Show the available options. |

In grouping mode, the example retrieves the current manager configuration,
then calls `xhptdc8_update_config_for_grouping_mode` from `xhptdc8_util.h` for
device index 0. The helper enables all eight TDC channels on that device,
sets their threshold to `XHPTDC8_THRESHOLD_N_NIM` (-0.35 V), and enables
manager-wide grouping. Channel 0 triggers each group and defines its time
reference. The example uses a window from 10 ns before the trigger to 120 ns
after it, passed as `-10000` and `120000` picoseconds. The optional arguments
default to falling-edge detection and retaining trigger-only groups.

After the helper succeeds, the example applies the updated configuration
with `xhptdc8_configure` before starting capture. The example links against
`xhptdc8_util.lib` on Windows and `libxhptdc8_util.so` on Linux.
See the [grouping API reference](../util/README.md#xhptdc8_update_config_for_grouping_mode).

### Windows
In a terminal, navigate to `/bin` and run the executable. Alternatively, if you are using Visual Studio, you can run/debug the program from within Visual Studio.

### Linux
1. `Cronologic PCI Linux Kernel Module` needs to be installed on your machine. You can build it from [`cronologic_linux_kernel`](https://github.com/cronologic-de/cronologic_linux_kernel) on GitHub.
2. In a terminal, navigate to the _Output Folder_ and run the executable. `sudo` privileges may be necessary.
