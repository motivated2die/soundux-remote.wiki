# Welcome to the Soundux Remote wiki!
Here you will find a full setup guide for **Soundux** and the **Soundux Remote**, fixes for audio issues, a full feature description of the app and other helpful resources! You can also find a setup guide video on the https://soundux.rocks/download site.


***
## 🚀 QUICK START 🚀 installation guide and optimal settings
### PC App Installation
1. **DOWNLOAD**: get the newest .exe from the [Releases](https://github.com/motivated2die/soundux-remote/releases) page
2. **INSTALL**: choose default full install and keep "Install VBCable (recommended)" checked
3. **STARTUP**: open the application ✅

### PC App Setup 
3. **OUTPUT DEVICE**: choose CABLE Input from the dropdown
4. **SET-UP NOW**: if prompted with "detected a misconfiguration", select "set-up now" and choose your default mic
> If this step fails, look up the manual mic setup section below
5. **ADD TAB**: Click on "add tab" and select a folder with sound files (repeat for every tab you want)
6. **SETTINGS**: Open "settings" and choose "mute microphone during playback"
7. **HOTKEY**: choose the same button you use in-game to talk ✅

### Game/App/Discord Setup
8. **GAME MIC**: In a game/discord, choose "CABLE Output" as your microphone (now plays your mic and sounds)
9. _**OPTIONAL**: If your game supports double keybinds, set an unused F-Key (e.g. F7) as second push-to-talk button and select that for step 7_

### Soundux Remote App Installation
10. **DESKTOP**: right-click on the Soundux taskbar icon (bottom right of taskbar under [ᐱ] )
11. **PHONE BROWSER**: on your phone's browser, visit the IP shown for "Use Remote" (e.g. 192.168.178.36:8080)
12. **Enter PIN**: on the Soundux Remote login screen, enter the "Remote PIN" from the taskbar icon
13. **APP ICON**: optionally, for easy access use your browser's "Add to Home Screen" feature

### Done 🎉
Let yourself be guided through the remote by clicking the top right tutorial button (or access it through the top right settings cog)


***


### Tips and Tricks
1. **SOUNDS**: find tons of quick to download soundboard sounds on https://soundbuttonsworld.com or https://www.myinstants.com
2. **CUT AUDIO**: quickly cut audio files locally through https://audiocutter.online
3. **USE F-KEY**: using an F-Keys as _secondary_ push-to-talk button in game and Soundux desktop (step 7) avoids unwanted inputs when triggering the soundboard in other apps

### 🎤 Manual Microphone Setup / Verify Microphone Setup
If automatic device configuration fails, do the following:
1. open the start menu and search for "Control Panel", then navigate to Hardware and Sound > Sound
2. on the "Recording" tab, right click on the primary microphone you use
3. on the "Listen" tab, check "Listen to this device" 
4. below, for "Playback through this device" choose "CABLE Input (VB-Audio Virtual Cable)"
5. make sure your primary microphone, "CABLE Output" and "CABLE Input" (Sounds > Playback tab) are all at full level and unmuted in the "Levels" tab
6. play a soundboard sound OR speak while one the "Recording" tab ➤ both should cause green output lines for the "CABLE Output" device


***

## How to use the Soundux Web Remote! 🚀

This nifty feature lets you control your Soundux soundboard from any device with a web browser on your **local network** – think your phone 📱, tablet 📟, or another computer 💻, without needing to install anything extra on those devices.

This guide will give you a quick tour of what you can do with the Web Remote.

## Project Gallery

| ![Image 1](https://github.com/user-attachments/assets/2b574460-eab9-4c01-b2ab-88d1091aafc8) | ![Image 2](https://github.com/user-attachments/assets/b1daa5f8-0560-483a-b00c-671a5e3076c2) | ![Image 3](https://github.com/user-attachments/assets/02dc2569-6054-4ce9-8fb8-91ab375d45ed) |
| --- | --- | --- |
| ![Image 4](https://github.com/user-attachments/assets/b1c99ca2-d93a-4308-bff9-607ec2644d95) | ![Image 5](https://github.com/user-attachments/assets/b9d4f3bf-fa3f-4bb7-8e78-ffd9771b1d70) | ![Image 6](https://github.com/user-attachments/assets/5b807afa-0b4c-473e-8312-c26287e3aeed) |


### Getting Started 🔌

1.  Make sure Soundux is running on your main computer.
2.  Right-click on the tray menu icon of the Soundux Windows application
3.  You will see the local IP-Address of your PC, followed by `:8080`.
    *   Example address: `http://192.168.1.100:8080`
4.  On your remote device (phone, tablet, etc.), open this address with a web browser.
5.  You should see the Soundux Web Remote interface!

<img src="https://github.com/user-attachments/assets/48b3ec8c-34e0-4708-8732-9a96a78c0711" height="200">

### How to Log Into Your Remote 🔒

**PIN Protection:** To prevent unauthorized access, Soundux uses a **PIN system**. The first time you connect (or after clearing sessions), you'll be asked for a 6-digit PIN.

*   🔒 **Find your PIN:** Right-click the Soundux tray icon on your main computer. The current PIN will be displayed in the menu.
*   Once you enter the correct PIN, your device will be remembered (using a cookie/token) for future sessions, unless you log out or reset sessions from the tray menu.

*The Web Remote is accessible by **any device** on your local Wi-Fi/network by default. Be mindful of where you use Soundux with the web server enabled.*

### The Interface at a Glance ✨

*   **Sounds Grid (Main Area):** Shows all the sounds in your currently selected tab. Tap to play! ▦
*   **Tabs Bar (Bottom):** Your soundboard tabs live here. Tap or swipe to switch between them. 📑 Includes a dedicated ⭐ **Favorites** tab!
*   **Header (Very Bottom):** Shows the Soundux logo, connection status, and the main action buttons like Push-to-Talk and the big red **STOP** button. 🛑
*   **Top Bar:** Contains controls like global Play/Pause, Edit Mode toggle, and App Settings. 🔝

### Core Controls 🎧

*   **Playing Sounds:** Simply tap any sound button in the grid to play it through Soundux. ▶️
*   **Stopping Sounds:** Hit the big red **STOP** button in the bottom header to immediately halt all playing sounds.
*   **Global Play/Pause:** The ▶️ / ⏸️ button in the **top bar** allows you to pause or resume *all* currently active sounds at once, useful for quick interruptions without stopping them completely.
*   **Push-to-Talk (PTT):** Tap and hold the 🎤 button in the bottom header to activate your configured PTT keys in Soundux (if any are set). This also temporarily pauses any playing sounds and unmutes your mic (if Soundux was muting it) for the duration you hold the button. Release to stop PTT and resume sounds/mic state.

### Navigation 🧭

*   **Switching Tabs:** Tap a tab in the bottom bar to switch. You can also **swipe left or right** anywhere in the main sounds grid area to navigate between tabs quickly.

### Customization & Editing 🛠️

Want to personalize your remote layout or sound settings? **Edit Mode** is your friend!

*   **Toggle Edit Mode:** Tap the **pencil icon** ✏️ in the top bar. The bar will turn green, and the icon will change to a checkmark ✅. Tap the checkmark to exit Edit Mode.
*   **Editing Layouts:**
    *   **Reorder Sounds:** While in Edit Mode, simply **tap and drag** sound buttons within the current tab to rearrange them.
    *   **Change View:** Tap the layout button in the top bar (visible only in Edit Mode) to cycle between different grid densities or a list view for the current tab.
*   **Editing Sound Buttons:** Need to tweak a specific sound?
    *   **Access:** In Edit Mode, simply **tap** a sound button. (Outside of Edit Mode, you can usually **long-press** or **right-click** a sound button).
    *   **The Settings Menu:** A panel will slide up from the bottom, allowing you to:
        *   **Favorite ⭐:** Toggle the star to add/remove the sound from your Favorites tab.
        *   **Preview 👂:** Play the sound locally on the remote device (if your browser supports it).
        *   **Volume 🔊:** Adjust the playback volume specifically for this sound relative to the default volume (uses a +/- slider). You can also reset it back to default.
        *   **Color 🎨:** Assign a background color to the button for visual organization.
        *   **Emoji ✨:** Add a background emoji to the button.

### App Settings ⚙️

Tap the **cogwheel icon** in the top bar to open the App Settings modal. Here you can:

*   **Set Preferences:**
    *   Toggle auto-fullscreen on interaction.
    *   Swap the position of the top-bar buttons (left/right alignment).
*   **Manage Layouts & Settings:**
    *   **Reset Visuals:** Long-press to reset colors/emojis for the current tab. 🔄
    *   **Reset Layout:** Long-press to reset the button order for the current tab/view. 🔄
    *   **Reset ALL:** Long-press to wipe *all* remote settings (visuals, layouts, favorites) back to default. 💣
    *   **Import/Export:** Save your current remote layout and customizations to a file 📤, or load a previously saved configuration 📥.

### Handy Tips ✨

*   **Add to Home Screen (PWA):** Most modern mobile browsers will let you "Add to Home Screen". This installs the Web Remote like an app for quick access and a more native feel! 📲
*   **Screen Wake Lock:** The remote tries to keep your device's screen awake while it's open, preventing it from locking during use. You'll see a small eye icon 👁️ in the bottom header indicating if the wake lock is active.