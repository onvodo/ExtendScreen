<p align="center">
  <img src="assets/application/logo.png" alt="ExtendScreen" width="320">
</p>

<h3 align="center">Show only the windows you choose on your extended displays.<br>Keep working on your main screen.</h3>

<p align="center">
  <a href="https://github.com/onvodo/ExtendScreen/releases/latest"><b>Download the latest version</b></a>
  &nbsp;·&nbsp; Windows 11 &nbsp;·&nbsp; one portable <code>ExtendScreen.exe</code>
</p>

<p align="center">
  <img src="assets/application/extendscreen.jpg" alt="ExtendScreen control window" width="720">
</p>

---

## What is ExtendScreen?

ExtendScreen is a small native Windows app for presentations, lessons, live demos and second-screen work.
It does **not** copy your whole desktop. You register the applications you want to show (Word, Excel, PowerPoint,
Chrome, a PDF viewer, anything), press **Play**, and each Extend Display shows only the window you are
working in, fullscreen, while your Main Screen stays exactly as it is.

Your private windows, notifications and desktop stay on your Main Screen. Nothing is shown on the other
display unless you registered that application.

<p align="center">
  <img src="assets/application/finalx800.jpg" alt="ExtendScreen in use: the app window on the Main Screen and the same content fullscreen on the Extend Display" width="720">
</p>

## Features

**Show only what you choose**
- **Application IDs**: register an application by browsing the list of installed apps, with Word, Excel,
  PowerPoint and Chrome suggested first, or by dragging a shortcut onto the window.
- Nothing is captured until you press **Play**. Opening ExtendScreen starts nothing.
- The Extend Display never shows your desktop, wallpaper, taskbar or windows of applications you did not register.

**Fullscreen on the Extend Display, read only**
- Each Extend Display shows the chosen window fullscreen, with no title bar and no controls.
- The output is a mirror only. Mouse and keyboard on the Extend Display are never sent to your applications.
- The output follows the document you are working on: move the pointer from Word to Excel and the Extend
  Display follows. Dialogs and popups of the application come along.
- **Pin / Unpin** keeps the Extend Display on one window while you work in others.
- A PowerPoint Slide Show window is picked up automatically as soon as it starts.

**Your Main Screen stays yours**
- Keep using the original applications: clicks, right-click menus, drag and drop, selection, scrolling, clipboard and shortcuts all work as usual.
- A yellow frame keeps maximized and fullscreen windows inside a fixed Frame Size, so the Extend Display shows
  them cleanly. Set the size in Settings, or drag the frame edge to change it.
- ExtendScreen never changes your Windows display mode, resolution or refresh rate.

**Safe with display changes**
- Play works only while Windows is in **Extend** mode. If you switch to Duplicate or a single screen, the running output stops at once.
- Stop and Exit leave nothing running; windows that were framed return to their original state.

**Light and portable**
- One portable `ExtendScreen.exe`, English interface, no installer and no language folders.
- Small memory footprint when idle (about 7 MB working set measured after start-up in our tests).
- On first start the app checks the runtimes it needs and sets them up when they are missing.
- Dark theme, icon-only toolbar with tooltips, system-friendly window behavior.

**Updates from GitHub**
- ExtendScreen checks the latest **stable** GitHub release once per day and asks `Update to vX.Y.Z?` with **Yes** or **No**. No means it will not ask again that day.
- You can also click **Check Update** in *About Us* at any time.
- The download is verified with a SHA-256 checksum, then the portable exe replaces itself and restarts. Your settings are kept.
- The only network request the app makes is this update check to `github.com`. No screen content or window information is ever sent.

## Quick start

1. Download `ExtendScreen.exe` from the [latest release](https://github.com/onvodo/ExtendScreen/releases/latest) and run it.
2. In Windows, set your displays to **Extend** (Win + P, then *Extend*).
3. Click **Browse Application ID** and pick an application, or drag its shortcut into the window.
4. Press **Play** on the tab of your Extend Display. Press **Stop** when you are done.

## Requirements

- Windows 11 (Windows 10 is not tested yet).
- At least one extended display. Without one the app still lets you manage your Application IDs, but Play is not offered.

## Notes

- Windows decides what happens with protected content, UAC prompts and the secure desktop; ExtendScreen does not bypass any Windows permission or protection.
- ExtendScreen is under active development. Please report problems on the [Issues](https://github.com/onvodo/ExtendScreen/issues) page.

## License

ExtendScreen is released under a **Non-Commercial (NC) license**. © Copyright StanleyStudio.
Developed by StanleyStudio.
