
# PyMoIP Gateway Wiki
***
## 1. Usage

[To be completed]

## 2. Known bugs

So far, not much as I'm trying to fix bugs as soon as they're discovered but many features are still "wet" and had only few functionnal testing.

**Bug #1 (recurrent) : "Rogue port scanners"**

I've observed time to time some random crashes or hang of either 'PyMoIP Gateway' or 'PyMoIP Server' caused by port scanners. Some safety measures have been implemented in order to prevent those as :
- Trace any received byte per launch/session. This is optionnal as it needs some proper maintenance and voids any (possible ?) confidentiality, but it will help in further diagnostics.
- Automatic @IP ban, when sessions are vibily not human (too short or typing too fast). There's a risk of false positive. To force the unban of an @IP, it's necessary to stop 'PyMoIP Gateway' and manually edit the relevant .JSON file. [currently, about 200 @IP are banned]. Automatic unban after a delay (by default, 100 days).
- Invalid unicode received as payload of port scanners. Try to avoid raw printing of received data but there might be some places in the code [PyMoIP Gateway and/or Server] where those debug points remain. That's difficult to exclusively track this down. [While videotext is mostly 7 bits characters, PyMoIP Gateway is agnostic to parity and must support transparently 8 bits characters to allow passing photovideotext]

**Bug #2 (known) : "Redirected Local/Line"**

In a Teletel scenario, a user will type in a service short name and will be redirected to that videotext service. During this time, while the user session is redirecting/redirected to a 'remote' videotext service, that initial user session to the Teletel server is maintained in order to simulate the virtual billing. The gateway needs to monitor the [local/Line] function key in order to end the 'remote' videotext service session and revert the user to it's initial Teletel session. The gateway also needs to monitor the [local/Line] function key in order to end the 'Teletel' videotext service session while the user is not redirected.

Due to the asynchronous and reentrant nature of the code, if the user press [Local/Line] immediately after <service_code>[Send] (whatever the delay or the redirecting/redirected state), it'll be wrongly interpreted as a request to end the 'Teletel' videotext service session instead of a request to end the 'remote' videotext service session.

Workaround : 'remote' videotext server may request ASAP an automatic reply from the terminal (IE : ENQ ROM) or the user may press any key between <service_code>[Send] and [local/Line] function key.

**Bug #3 (known) : "Restart Teletel server"**

If initiated from the Display console, all messages from the Teletel server instance will appear in PyMoIP Gateway's terminal and not in a new one.

Workaround : Restart both PyMoIP gateway and the Teletel server instance by a proper script (PyMoIP gateway first, followed by a small delay, then, the Teletel server instance)


**Bug #4 (To be investigated) : "Restart PyMoIP Gateway while Teletel server instance is already running"**

While it's designed to work correctly (retries and so on), communication between both programs appears to fail time to time

Workaround : Restart both PyMoIP gateway and the Teletel server instance by a proper script (PyMoIP gateway first, followed by a small delay, then, the Teletel server instance)

## 3. Parameter file

It's a simple JSON file named 'GatewayConfig.json' and located in PyMoIP **dump, logs & config folder** (IE : '/home/pi/dir' by exemple)

"GatewayExecCount": 5
- Mandatory parameter
- If empty/unfoundable .json file, will start count at zero
- Read and incremented at each Gateway launch
- Purpose : Count Gateway launches in order to keep dumped data files with unique file names

"DumpData": true
- Optionnal parameter
- Defaults to false
- Read at each Gateway launch
- Purpose : Activate the dump of all user inputs to keep full user trace (dumped data files in "DumpDataPath") [currently, only for Telnet users]

"DumpDataPath": "~/dir/"
- Mandatory parameter when "DumpData"==true
- Defaults to "~/dir/"
- Read at each Gateway launch

## 4. Glossary

**Default videotext server** : Refers mostly to 'Teletel server instance'. This is the WebSocket videotext server that PyMoIP Gateway will contact and try to connect to the arriving user. It's defined by parameters in the command line.

**Gateway** : Refers mostly to 'PyMoIP Gateway' program.

**dump, logs & config folder** : Refers to a folder that keeps configuration, dump and logs files for PyMoIP.
- This folder must be Read/Write and persistant (not cleared when host reboots)
- Written data (and data write rate) to this folder should remain low but volume may increase in time
- PyMoIP Gateway related files in this folder :
  * PyMoIP Gateway configuration file : 'GatewayConfig.json'
  * PyMoIP Gateway banned file : 'banned.json' (Note : This file is copied to '/tmp' folder by start script and copied back from '/tmp' folder by stop script. As a side effect, banned/unbanned @IP aren't kept in case of system crash, system shutdown, or unclean [CTRL+C, kill -9] stop of the gateway)
  * PyMoIP Gateway DumpData files : DumpData_<GatewayLaunchNumber>_<GatewayUserSessionNumber>.dmp files, created when option "DumpData" is true (Note : Not designed to go to '/tmp' folder but a risk to corrupt the filesystem)

**Teletel server instance** : Refers mostly to 'Default videotext server'. This WebSocket videotext server is supposed to be running PyMoIP Server and module_teletel.py, have a command channel port openned for direct communication with the Gateway and allow redirections.

