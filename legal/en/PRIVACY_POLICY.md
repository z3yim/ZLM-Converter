# ZLM Converter — Privacy Policy

Terms version 1.0 · Effective 2026-12-19
Copyright © 2026 ZLM Software. All rights reserved.

## 1. Summary
ZLM Converter converts your files entirely on your PC. It connects to the internet only to look for its own updates on GitHub and to download one when you choose to; you can turn the daily check off. The edition from the Microsoft Store does not connect at all: the Store updates it. ZLM Converter has no account, no advertising, no analytics, no telemetry and no crash upload. ZLM Software does not collect, receive, sell or share personal data through ZLM Converter.

## 2. What ZLM Converter reads and writes on your PC
- The audio and video files and folders you add, drop or right-click. They are only read.
- The converted files, next to the originals. While a conversion runs, an unfinished file with a name like .zlm-1a2b3c4d.part sits in the same folder; it becomes the result at the end, or is deleted if the conversion fails or is cancelled.
- Its settings, in the Windows registry under HKEY_CURRENT_USER\Software\ZLM Software\ZLM Converter: design, language, appearance of each design, the right-click menu switch, what the quick window does when it ends, the last format used, the daily update check switch, the time of the last check, the newest version a check has seen and the accepted terms version.
- A short list of the files you right-clicked, in %LOCALAPPDATA%\ZLM Software\ZLM Converter\queue. ZLM Converter reads and deletes it when it starts.
- A short log of installs, updates and uninstalls in %LOCALAPPDATA%\ZLM Software\ZLM Converter\Logs, and a downloaded update in the folder Updates beside it. The log holds the version, the install folder and the result, and stays on your PC.
- Your Windows display language and app theme, to show ZLM Converter in your language and colours.

Descriptive tags inside a file, such as title and artist, are copied to the converted file when its format can hold them.

## 3. Network use
ZLM Converter connects to the internet only to check for and download its own updates:
- when "Daily update check" is on in the settings (the default), at most once a day when the main window opens; and
- when you press "Check now" in the settings.

It sends a standard HTTPS request to api.github.com for the newest published version. Nothing is downloaded until you press "Install"; then the update comes from github.com and GitHub's download servers, and its digital signature and SHA-256 are checked before it runs. GitHub (a Microsoft company) receives your IP address and the program name "ZLM-Converter-Updater", as with any web request, under its own privacy statement: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement. No file, file name, path or other personal data is sent. Converting, in the window or from the right-click menu, never uses the network. You can turn the daily check off in the settings.

The edition from the Microsoft Store has no update check and makes no connection of its own. The Microsoft Store app installs and updates it under the Microsoft Privacy Statement: https://privacy.microsoft.com/privacystatement.

FFmpeg may open only files on your PC, never an internet address, even when a file asks for one. Files you keep on a network drive are read and saved through Windows, like any other folder.

## 4. Removing your data
Uninstalling ZLM Converter offers to delete its settings. You can also delete the registry key and the folder named above at any time. For the edition from the Microsoft Store, Windows keeps the settings and the folder in storage of the app itself and deletes them when you uninstall it. Converted files are yours and are never deleted.

## 5. Children
ZLM Converter collects no personal data from anyone, including children.

## 6. Changes and contact
If this policy changes in a major way, ZLM Converter asks for your consent again. Contact: https://github.com/z3yim/.github (SUPPORT.md).
