SystemUpdate - Educational Keylogger + Screenshot Tool

Silent keylogger + automatic screenshots every 4 seconds 
Built purely for educational and personal learning purposes.



✨ Features

- ✅ Completely hidden (no console window appears)
- ✅ Logs every keystroke with precise timestamps (letters, numbers, special keys, Ctrl, Alt, etc.)
- ✅ Takes a screenshot of the entire screen every 4 seconds
- ✅ One-file toggle system: **Double-click the same .exe to start OR stop
- ✅ Fully self-contained single `.exe` (no extra files or Python installation needed to run)
- ✅ All data saved locally right next to the executable
- ✅ Clean shutdown (no leftover processes)



🚀 How to Use

1. Double-click `SystemUpdate.exe` → Starts silently in the background  
2. Double-click the exact same `SystemUpdate.exe` again** → Stops the keylogger and screenshot tool cleanly

That’s it. No terminal, no extra steps.



📁 Files & Folders Created

| File / Folder          | Description                                      |
|------------------------|--------------------------------------------------|
| `keystrokes.log`       | All keystrokes with date & time                  |
| `screenshots/`         | Folder containing PNG screenshots (every 4 sec)  |
| `kl.lock`              | Internal toggle file (automatically managed)     |

All files appear in the same folder where you placed `SystemUpdate.exe`.


🛠️ For Developers (Source Code)

If you want to edit the Python source:

Requirements

pip install pynput mss pillow


Build your own .exe

Bashpython -m PyInstaller --onefile --noconsole --name "SystemUpdate" keylog.py
