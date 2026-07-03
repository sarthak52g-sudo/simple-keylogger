# Simple Keylogger

This project is a basic Python keylogger that records and logs keystrokes to a file. It captures both regular and special keys with timestamps.

## Features
- Records all keystrokes in real time
- Logs both regular keys and special keys (Shift, Enter, Ctrl, etc.)
- Timestamps every keystroke
- Saves all keystrokes to a log file
- Press ESC to stop the keylogger

## Technologies Used
- Python
- pynput
- datetime
- os

## Installation

Install the required dependency:

```bash
pip install pynput
```

## How to Run

```bash
python keylogger.py
```

## Example

```text
==================================================
  Simple Keylogger - Educational Use Only
  Press ESC to stop.
  Logging keystrokes to: C:\Users\...\keylog.txt
==================================================
[2026-05-26 10:30:01] Key: h
[2026-05-26 10:30:01] Key: e
[2026-05-26 10:30:01] Key: l
[2026-05-26 10:30:01] Key: l
[2026-05-26 10:30:01] Key: o
[2026-05-26 10:30:02] Special Key: Key.enter
```

## Output File

All keystrokes are saved to `keylog.txt` in the same directory.

## Ethical Notice
This tool is built for educational purposes only. Always obtain explicit permission before running a keylogger on any system. Unauthorized use is illegal.

## Author
