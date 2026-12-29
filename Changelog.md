🛠 **Changelog for version 2.5.0** (changes since 2.1.0)

**Raspberry Pi**
- The Pi now needs only one file, ScoreTrace.py, which includes a built-in installer (`python3 ScoreTrace.py install`, add `--display` for the e-Paper screen). It replaces app.py, parser.py, connector.py, pair.py and the other separate Pi files.
- Only one copy of ScoreTrace can run on a Pi at a time, which prevents corrupted data.
- Fixed the Pi showing sample data even with a serial adapter connected.
- The Pi now sends the basketball shot clock to PressRow.

**PressRow**
- Each sport now has its own saved pairing. PressRow support is enabled for football and basketball.
- Pairing is checked when ScoreTrace is launched, and a wrong site or unsupported sport now shows a message.
- Added an **Unpair from PressRow** button, for example when PressRow has removed the device.
- Clock starts and stops are now pushed right away instead of waiting for the next update.
- The play clock now starts and stops independently of the game clock.

**Scoreboard data**
- Fixed the game clock no longer being sent to PressRow in the last minute (ss.t format).
- Football and basketball now provide both `Period` (number) and `PeriodText` (such as 2nd). **If your scorebug showed basketball's Period as text, switch it to PeriodText.**

**Launcher**
- Added status messages for each step of launching on the Pi.
- Fixed Cancel on the exit prompt closing the app.
- Made the shutdown dialogs more stable.
- The connector log now has a size limit and records fewer repeat messages.

**Upgrading:** update the launcher and the Pi's ScoreTrace.py together. Copy the new file to the Pi, run the install command and reboot. See the included Raspberry Pi setup instructions.


**Updates starting with 2.5.0 and beyond changes how the raspberry pi portion works and makes it much cleaner to build. You are free to completely remove the old ScoreTrace files before upgrading/installing the new version or you may leave them as there is no harm in having them there. If all files are removed, a new pairing code will be needed for PressRow**

--------------------------

🧠 Credits 

Created by AJ Fairchild on behalf of Tinora Rams Live and is being developed for community use.

--------------------------

📬 Feedback & Support

While testing ScoreTrace, feel free to leave feedback on our Discord

--------------------------

📊 Disclaimer

ScoreTrace is third‑party software and is not affiliated with, endorsed by, or supported by Daktronics or any scoreboard manufacturer. Use of this software is at your own risk. The developers of ScoreTrace assume no responsibility for hardware malfunctions, data errors, system crashes, or any damage resulting from the use of this application. Connecting ScoreTrace to a scoreboard or control system may affect manufacturer warranties; users are solely responsible for ensuring compliance with all warranty terms and equipment guidelines.
