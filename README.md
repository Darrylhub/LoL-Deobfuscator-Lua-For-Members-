# LoL Deobfuscator Lua (For Members)

Community Lua/Luau deobfuscation toolkit built for members who want to inspect, trace, and unpack protected scripts without fighting complex desktop setups. It combines multiple analysis engines—including a sandboxed **ENV Logger**—with a simple `Deobfuscate.cmd` workflow.

## Quick Usage
1. Download the repository or release **ZIP** file.
2. **Unzip / extract** the archive into its own folder (avoid running directly inside a ZIP preview).
3. Double-click **`Deobfuscate.cmd`**.
4. Choose an engine (**ENV Logger** is recommended for most runs).
5. Paste your obfuscated `.lua` script or point the tool to your file.

## Recommended Engine: ENV Logger
* **Best starting point:** Captures runtime behavior, globals, metatables, and calls so you can see what a script actually touches.
* **Great for layered scripts:** Useful when static passes alone leave heavy wrappers or dynamic loaders unclear.
* **Other engines:** Switch to the specialized engine options in the menu when testing specific formats or comparing outputs.

## Tips & Troubleshooting
* **Extract first:** Missing relative paths or sudden exits usually happen when `Deobfuscate.cmd` is launched from inside a compressed archive.
* **Check antivirus / SmartScreen:** Custom `.cmd` launchers and analysis scripts can trigger false positives; verify you downloaded from the official member source.
* **Large files:** Split or test smaller samples first if a multi-layer script stalls or produces huge logs.
* **Bug reports:** Note which engine you picked, whether you pasted or loaded a file, and any console error text before sharing in Discord.
