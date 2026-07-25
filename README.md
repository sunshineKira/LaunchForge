# LaunchForge

一键多启 · 便携多预设启动器，支持鼠标宏录制。

## 快速上手

1. 添加程序：拖拽或点击“添加”按钮。
2. 创建预设：点击“新建”，输入名称，然后添加程序。
3. 一键启动：点击“一键启动”运行当前预设的所有程序。
4. 录制宏：右键程序 → 开始录制，操作后按 Esc 停止。
5. 关闭所有：点击“关闭所有程序”终止所有已启动的应用。

## 按钮说明

- 📂 添加：选择程序文件。
- 🗑 删除选中：移除当前列表中的程序。
- 🚀 一键启动：立即运行列表内全部程序。
- ⏹ 关闭所有程序：结束所有由本工具启动的进程，并退出自身。
- ➕ 新建：创建新的预设方案。
- ❌ 删除：删除当前预设（至少保留一个）。
- 设置菜单：可开启“启动时自动执行上次预设”。
- 鼠标宏菜单（程序上）：开始录制 / 清除宏 / 启动并执行宏。

所有修改自动保存，无需手动操作。

## 配置文件位置

所有数据保存在标准用户目录，不会在程序旁生成文件。

- Windows：%LOCALAPPDATA%\MultiLauncher
- macOS：~/Library/Application Support/MultiLauncher
- Linux：~/.config/MultiLauncher

包含 launcher_presets.json、macros.json 和 macros 文件夹。
如需重置，删除整个 MultiLauncher 文件夹即可。

## 运行与打包

安装依赖：pip install PyQt5 pywin32 pynput
源码运行：python launchforge.py
打包 exe：pyinstaller --onefile --windowed --icon=logo.ico --add-data "logo.ico;." --version-file=version.txt --name LaunchForge launchforge.py

LaunchForge (One-Click Launcher) - Quick Start Guide

[Getting Started]
1. Add programs: Drag and drop files onto the window, or click the "Add" button.
2. Create a preset: Click "New", enter a preset name, then add programs.
3. Launch all: Click "One-click Start" to run all programs in the list simultaneously.
4. Record a macro: Right-click a program -> Start Recording, perform actions on the target app, then press Esc to stop.
5. Close all: Click "Close All Programs" to terminate every launched application.

[Button Overview]
- Add📂: Select program files.
- Delete Selected🗑: Remove the checked items from the current list.
- One-click Start🚀: Launch all programs in the current preset.
- Close All Programs⏹: Forcefully terminate all processes started by this tool and exit the launcher.
- New➕: Create a new preset.
- Delete❌: Delete the currently selected preset.
- Settings menu: Toggle "Auto-launch last preset on startup".
- click menu :
  · Start Recording – Record a mouse macro for this program.
  · Clear Macro – Delete the recorded macro.
  · Launch & Run Macro – Start the program and immediately replay its macro.

All changes are saved automatically – no manual saving needed.

[Configuration & Data]
All data is stored in the standard user data directory. No files are created next to the program.

Windows: %LOCALAPPDATA%\MultiLauncher
macOS: ~/Library/Application Support/MultiLauncher
Linux: ~/.config/MultiLauncher

The directory contains:
- launcher_presets.json (presets and settings)
- macros.json (macro mapping)
- macros\ (macro recordings)

To completely reset LaunchForge, delete the entire MultiLauncher folder.

[Running & Building]
Requires Python 3.6+ and the following libraries:
pip install PyQt5 pywin32 pynput
Run from source: python launchforge.py
Build standalone EXE: pyinstaller --onefile --windowed --icon=logo.ico --add-data "logo.ico;." --version-file=version.txt --name LaunchForge launchforge.py
