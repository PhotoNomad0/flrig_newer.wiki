If FLRIG is not displaying current settings on the Radio, make sure polling is enabled for the setting.  For example if you have changed the bandwidth on the radio, but it is not updating on FLRIG's display, you must enable BW polling (turn on under config/poll):

<img width="676" height="308" alt="Polling Config" src="https://github.com/user-attachments/assets/5ca26ecd-c01c-4d96-a551-30d37d7565e0" />


***


If FLRIG is crashing on startup, Try renaming configuration folder before startup:
- On MacOS try renaming: `~/.flrig`
- On Windows rename: `~\flrig.files`


***


****Note:**** the FTX-1 tab is experimental. If the latest release crashes, you can try going back to beta 2 which does not have the FTX-1 specific tab.