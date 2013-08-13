To connect to a Firefox OS Simulator instance:

1. Install [FirefoxOS Simulator](https://addons.mozilla.org/en-us/firefox/addon/firefox-os-simulator/) in Firefox
2. Start the Simulator with **Tools** > **Web Developer** > **Firefox OS Simulator**
3. Get the port the Simulator is listening on with this terminal command: `lsof -i -P | grep -i "b2g"` in Linux/Mac.
4. Start `fxconsole` and with the `--port` argument.


`client.listTabs()` will list the currently open apps in the Simulator