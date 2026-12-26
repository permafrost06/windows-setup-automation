# Windows 10 Setup Automation
I use this script to automatically set up some essential software and make some changes on a fresh install of windows.

Some of these stuff I already knew how to do (e.g., `/q` and `/quiet` flags) - I just had to put them in a script. Others I had to figure out how to do them - for some of them I found registry keys online that I could modify to get what I wanted. But for the rest I had to fire up Process Monitor from Sysinternals to see what was happening when I changed a particular setting - then after some trial and error figured out the exact steps to do for my desired outcome.

## Effects:
1. Quietly installs microsoft visual c++ and directx
1. Change clock to 24h format
1. Set first day of the week to saturday
1. Add dvorak keyboard layout, set as default, change layout switch hotkey to ```ctrl+shift```
1. Remove recycle bin from desktop
1. Disable mouse acceleration
1. Show file extensions
1. File explorer/```win+e``` opens _This PC_ instead of _Quick Access_
1. Don't send files to recycle bin and delete permanently; display confirmation dialog
1. Make taskbar icons small, show label, delete default icons, hide cortana and task view button
1. Set up file and context menu associations for existing (portable) apps: 7-zip, Everything search, AutoHotkey, Rainmeter
1. Add ahk script(s) to startup.
