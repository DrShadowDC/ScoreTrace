🛠 **Changlog for version 2.1.0**

- gave the UI a face lift, modernizing it and branding it a bit better rather than the generic look it was before. this does not change any functionality from the 2.0.0 version
- Raspberry Pi Setup Change: removed a dependancy on a folder placement for the connector. previously Connector.py needed to be in a folder called Connector despite having no reason to be separated. This requirement has now been changed. Connector.py now needs to be placed directly in the same folder as the ScoreTrace.py. After Connector.py is moved, connection to PressRow will be fixed
- fixed an issue with the config files not loading correctly. this should now be fixed.
- PiConfig.json has been renamed to Config.json as it is a configuration file for the entire UI rather than just the Pi portion. To avoid needing to re-type in all of the configuration data (IP address, username, etc) to create the new Config.json, you can simply rename your current "PiConfig.json" to "Config.json" and all settings should load properly when starting the app.



**Updates starting with 2.0 and beyond changes how the raspberry pi portion works and makes it much cleaner to build. With that being said, any raspberry pis being used for scoretrace verison 1.5.1 or older will need to be re-worked slightly. If possible, reflashing the os for a clean build is recommended but not necessary. Please follow the raspberry pi instructions included in this release to get this new version working again.**
- this change is mainly due to folder structure, making it much cleaner and easier to setup but unfortunately will require reinstalling the files in the correct folder locations as shown in the raspberry pi instructions

--------------------------

🧠 Credits 

Created by AJ Fairchild on behalf of Tinora Rams Live and is being developed for community use.

--------------------------

📬 Feedback & Support

While testing ScoreTrace, feel free to leave feedback on our Discord

--------------------------

📊 Disclaimer

ScoreTrace is third‑party software and is not affiliated with, endorsed by, or supported by Daktronics or any scoreboard manufacturer. Use of this software is at your own risk. The developers of ScoreTrace assume no responsibility for hardware malfunctions, data errors, system crashes, or any damage resulting from the use of this application. Connecting ScoreTrace to a scoreboard or control system may affect manufacturer warranties; users are solely responsible for ensuring compliance with all warranty terms and equipment guidelines.
