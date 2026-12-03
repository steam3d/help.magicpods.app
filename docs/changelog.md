## 2.0.100.0 (03-12-2026)

Added support for Beats 360.

Beats 360 features:

- Configure actions for pressing and holding the earbuds.
- Noise cancellation control.
- Adjust the volume of earbud sounds.
- And more.

Fixed:

- Widget appearance now matches the Windows 26H2 update.
- A minor memory leak that occurred during prolonged app usage.
- An issue that could cause the app to crash when connecting multiple pairs of Beats earbuds.

For MagicAAP users:

The feature management system has been completely redesigned, with new features added:

- Equalizer.
- Earbud button remapping.
- Enable "Off" mode.
- Adjust volume using gestures.
- Control noise levels in "Adaptive" mode.
- And more.

Improved translations in all languages.

## 2.0.99.0 (21-09-2026)

Introducing support for the new AirPods 5.

Fixed:

- The language list is now sorted alphabetically.

Added languages:

- Bengali
- Czech
- Gujarati
- Albanian
- Telugu

Updated translations.

## 2.0.98.0 (20-07-2026)

Beta support added for the following Galaxy Buds models:

- Galaxy Buds 4
- Galaxy Buds 4 Pro
- Galaxy Buds 3 FE
- Galaxy Buds Core

Fixed:

- The interface could freeze when the app was opened while headphones were connecting.
- Restored Adaptive Noise Control for AirPods Max 2.
- Audio output switching was not applied for Beats Pill.

Updated translations.

## 2.0.94.0 (03-04-2026)

🎉 Added support for AirPods Max 2 (2026)

New features:

AirPods Max 2:

- Headphone animation
- Battery level
- Ear detection
- Automatic audio output switching when removing headphones

AirPods Max 2 with MagicAAP:

- Noise cancellation control
- Precise battery level
- Improved ear detection
- Press-and-hold action configuration
- Configuration of noise cancellation modes on the headphones
- Call button settings
- Conversation Awareness
- Personalized Volume
- Digital Crown support
- Tone volume control

Added:

- Starlight color for AirPods Max 2
- Midnight color for AirPods Max 2

Improved:

- Updated translations

## 2.0.94.0 (12-03-2026)

🎉 Added Powerbeats Fit support

New features:

Powerbeats Fit:

- noise cancellation control
- precise battery level
- headphone renaming
- ear detection
- press & hold action configuration
- configuration of noise cancellation modes on the earbuds
- noise cancellation with one earbud
- call button settings
- microphone position
- headphone sounds volume
- case sounds volume

Added:

- Gravel Gray color for Powerbeats Fit
- Jet Black color for Powerbeats Fit

Fixed:

- Restored several missing frames in the AirPods 4 animation
- An issue where it was sometimes not possible to connect to Beats headphones to activate features
  
Improved:

- Updated translations

## 2.0.93.0 (05-11-2025)

🎉 Added Beats Pill support

New features:

Powerbeats Pro 2:

- noise cancellation control
- precise battery level
- heart rate sensor
- headphone renaming
- ear detection
- press & hold action configuration
- configuration of noise cancellation modes on the earbuds
- noise cancellation with one earbud
- call button settings
- microphone position
- headphone sounds volume
- case sounds volume
  
Powerbeats Fit:

- noise cancellation control
- precise battery level
- headphone renaming
- ear detection
- press & hold action configuration
- configuration of noise cancellation modes on the earbuds
- noise cancellation with one earbud
- call button settings
- microphone position
- headphone sounds volume

Beats Studio Pro:

- noise cancellation control
- precise battery level
- headphone renaming
- call button settings
- configuration of noise cancellation modes on the headphones

Beats Pill:

- precise battery level
- speaker renaming
- speaker system sounds volume

Added:

- Quick Sand color for Powerbeats Pro 2

Fixed:

- when launching with already connected headphones, the tray icon could show an incorrect active audio device status
- typos and small errors for all languages fixed
- hidden noise cancellation modes not supported by specific models
- restored wind noise reduction mode for Sony headphones when switching via hotkeys
- Added a hint in case the auto-launch feature is not available on the device


## 2.0.92.0 (20-09-2025)

🎉 Meet AirPods Pro 3 — now supported in MagicPods!

## 2.0.91.0 (28-07-2025)

Support for Beats Solo 4 added

Fixed:

- Incorrect volume restoration at 100% or 0% when reading notifications
- Rounding error in the "Tone volume" function

## 2.0.85.0 (17-06-2025)

Improved application stability.

Added:

- Restored features: ear detection, auto switch sound output for AirPods and Beats headphones with the H2 chip.
- Custom hotkeys for noise cancellation control.
- Additional setting allowing selection of only the desired noise cancellation modes to be activated via hotkey.
- The "Conversation Awareness" feature now automatically lowers the volume during conversations.
- New feature: "Default Headphone Volume".

Fixed:

- Sometimes the battery level continued to display after disconnecting the headphones.
- The order of noise cancellation modes is now consistent across all headphones.
- Fixed an issue where the app could crash when frequently opening the headphone case.

## 2.0.84.0 (30-04-2025)

Added support for PowerBeats Pro 2 and Beats Solo Buds.

Fixed:

- Incorrect color display for AirPods Max for some users.
- An issue where the AirPods battery status was not displayed when using MagicAAP.
- Freezing of MagicPods when locking and unlocking the computer.
- The pop-up animation not closing even after removing AirPods from the case.
- Removed unsupported noise cancellation modes for Galaxy Buds, which caused freezing when switching modes.
- Renamed some tooltips, buttons, and other interface elements.


## 2.0.82.0 (20-02-2025)

Meet Galaxy Buds support in MagicPods!

- View the battery level of each earbud separately.
- Control noise cancellation directly from the app.
- Automatically switch to speakers when you take out your earbuds.
- And many other useful features.

All this is available on most Galaxy Buds models.

## 2.0.81.0 (13-01-2025)

First Update of 2025: The app now supports right-to-left written languages!

Interface:

- Unified settings components, improving performance.
- Added a button to go to the website.
- Removed unused elements.
- The selected language now also applies to the system tray icon and the widget.
- Fixed an issue where keyboard shortcuts were not showing in the system tray icon's context menu.
- Some interface elements now disabling instead of disappearing to avoid confusion for users.

Added:

- New feature "Display sound output change": when the sound switches to speakers, the icon becomes transparent, and vice versa — when switching to headphones.
- Improved interface adaptability: the app now works correctly on small and vertical screens.
- Added alpha support for AirPods Pro 2 with Airoha AB1571AM chip.

Improved:

- Fixed rare bugs causing app crashes.
- Fixed an issue where the app would incorrectly close on Windows 10.0.17763.
- Speed up headphone loading (by 1-15 times).
- Headphones now load without a 15-second delay when turning Bluetooth on/off.
- All headphone connection-dependent functions now activate 1 second faster.
- Reduced delay when getting battery level using the "Charge level via Handsfree" function.
- Fixed memory leaks when closing pop-ups.
- Fixed an issue where multiple context menus could be created in the system tray.
- Optimized overall performance.

New Languages:

- Arabic
- Persian
- Hebrew
- Urdu
- Finnish

## 2.0.79.0 (12-11-2024)

Added support for AirPods 4 without ANC.

## 2.0.78.0 (31-10-2024)

Introducing a new home for hotkeys!
Now all the hotkeys are gathered on one page for easier customization.

Added:

- Separate hotkey for connecting headphones
- Separate hotkey for disconnecting headphones
- Separate hotkey for connecting streaming devices
- Separate hotkey for disconnecting streaming devices
- Hotkey for managing Bluetooth
- Hotkey for skipping notification reading
- Option to switch icon styles
- Option to force audio output switching when connecting headphones
- Animation of blue AirPods Max 2024

Fixed:

- Optimized memory usage
- Fixed an issue where the low battery notification setting was not reflected on the tray icon


## 2.0.75.0 (02-10-2024)

Added advanced features such as noise cancellation switching for AirPods 4 ANC and AirPods Max 2024 when using the MagicAAP driver

## 2.0.74.0 (24-09-2024)

Added beta support for AirPods 4 and AirPods Max 2024

Fixed:

- The colors of the welcome animation were not displaying correctly for some users
- In some cases, numbers on the tray icon were not centered

## 2.0.73.0 (22-08-2024)

New charge level icons in the system tray, as well as the ability to customize colors and other icon settings.

Fixed:

- Optimized RAM consumption
- Text icon did not display translucent pixels correctly
- Some UI elements had the wrong style

Added:

- Ability to customize battery icon colors
- Battery icon now displays charge separately for right and left earpiece
- Ability to customize text icon colors
- Ability to customize the font of the text icon
- Ability to customize text icon font size

## 2.0.72.0 (17-06-2024)

MagicPods are ready for something special.

Fixed:

- Loading of the list of headphones has been accelerated up to 1000 times

Added:

- Getting the charge level from the Bluetooth settings page

## 2.0.71.0 (02-05-2024)

Added Beats Studio Pro support. Updated and improved translation for most languages.

## 2.0.66.0 (06-03-2024)

The Support page design updated

Added:

- Beats Fit Pro Gray animation
- Filipino language

Fixed:

- Position of popup window when two or more monitors

## 2.0.65.0 (04-01-2024)

Meet Windows 11 widgets ✨

Fixed:

- After enabling the tray icon, the app was not detecting the system theme
- Some Fake AirPods displayed incorrect settings
- Sometimes buttons were highlighted when opening a window
- After resetting the settings, moving the window did not work
- Optimized application work in background

## 2.0.59.0 (04-12-2023)

Updated and improved translation for most languages.

❤️ Thanks to our community for their help.

## 2.0.58.0 (09-11-2023)

Fixed:

- The ear detection feature did not work for some AirPods Max users

## 2.0.57.0 (06-11-2023)

Added support for 🎧Sony WF-1000XM3, 🎧Sony WH-1000XM4 and 🎧Beats Studio Buds+

Fixed:

- Sometimes commands for control Fake AirPods could be sent multiple times
- Some bugs in the interface

## 2.0.56.0 (12-10-2023)

Fixed issue when some headphones were not displayed

## 2.0.55.0 (25-09-2023)

Added AirPods Pro 2 Type-C support

## 2.0.54.0 (22-09-2023)

Added a new way to check the battery of unsupported fake AirPods with the Airoha chip.

Added:

- Option to check for updates
- Low audio latency is available for all headphones

Improved:

- Reduce CPU usage when saveing/loading settings
- Some features can now be toggled on/off without reconnecting headphones
- Slightly optimized VoiceOver function
- Some UI elements have new hover effect

Fixed:

- Low audio latency could sometimes crash

Updated translations for various languages

## 2.0.53.0 (11-08-2023)

Added support for all features of Fake AirPods Pro 2 Airoha 1562AE and AirPods 3 1562E. Significantly reduced CPU consumption in the background. 

Fixed:

- The app could crash when trying to open settings for some Fake AirPods models

Added:

- Automatic disabling of Handsfree
- EQ option for Fake AirPods
- AirPods 3 tray icon
- Option to disable pop-up window for Fake AirPods
- Redesigned auto play and auto pause functions
- Native disconnect headphones

Updated translation for different languages.

## 2.0.52.0 (19-07-2023)

Added support for all features of Fake AirPods Pro Airoha 1562AE.

Added:

- Detection of some fake AirPods. Such headphones will be tagged accordingly.

Fixed:

- For some users, the tray icon did not change when turning off Bluetooth.

Updated and added new languages

## 2.0.51.0 (26-05-2023)

Added red Beats Studio Buds

- Pop-ups are no longer displayed in the Alt-tab menu
- Updated translations

## 2.0.50.0 (23-04-2023)

Redesigned settings UI.

Added:

- Media players support: AIMP, Winamp, KMPlayer, PotPlayer, MPV
- Option to change speaker image
- Hotkey to switch sound output
- Connected headphones indicator on tray icon
- Additional pop-up window animations

Fixed:

- Sometimes the tray icon shows wrong status
- Sometimes pressing hotkey “Connect headphones” caused the application to freeze
- Fixed issue when the app crashed when the headphones were low
- Fixed issue when custom headphones images did not delete after reset settings
- Fixed issue when the recommended settings tooltip might not appear

Added languages:

- Hindi (India)
- Malay (Malaysia)
- Portuguese (Portugal)
- Slovak (Slovakia)

## 2.0.49.0 (26-03-2023)

Added support PowerBeats 4 (battery only)

Fixed:

- AirPods Max ear detection did not work for some users
- Possible fixed compatibility with ARM devices
- Hang when press hotkey

## 2.0.45.0 (13-03-2023)

Updated:

- Translations for most languages.

## 2.0.41.0 (03-02-2023)

The new experimental feature allows to get battery level for many headphones.

Changed:

- Added to the context tray menu, a scrollbar.
- Changed text render on tray icon
- Small UI changes

Fixed:

- Sometimes disconnect headphones were failing

Updated:

- Translations for most languages.

Added:

- Bulgarian language

## 2.0.39.0 (04-01-2023)

🎉 Meet 2023 with new update and new features. 
Introduce «Audio streaming» feature. Stream audio from your Bluetooth devices to your PC. The PC acts as a Bluetooth speaker. (Required Windows 10 19041)

New:

- Audio streaming feature
- Popup window when sound out changed

Updated:

- Changed logic of fast search. Now ear detection works much faster
- Headphone names in context menu sorted by its name now

The update is very complex and tested on Windows 10 18362, Windows 10 17763, and Windows 11.

## 2.0.38.0 (27-11-2022)

For some users, the headphone list was empty.

Fixed:

- VoiceOver was causing the headphones detection to crash when Windows does not have any installed voice
- Update live tile was causing the application to crash when Windows has trouble with notification service
- Accessing an audio device could cause the app to crash

Updated:

- Translations for most languages.

The update is very complex and tested on Windows 10 18362, Windows 10 17763, and Windows 11.

## 2.0.32.0 (29-11-2022)

The entire logic of the application has been completely rewritten, which made it possible to add the ability to connect and disconnect any Bluetooth headphones.

Added:

-   Support for some functions for any Bluetooth headphones
-   Change headphone image
-   Dynamic watching of available Bluetooth headphones in the system
-   Dynamic watching of available Bluetooth adapters in the system
-   Enable Bluetooth from the main application window
-   Updated tooltips for problems with Bluetooth adapters
-   Updated tray icons
-   Updated headphone icons in the context menu
-   «Ear detection» supports multiple connected headphones. (Detailed in help.magicpods.app)

Changed:

- Disabled some non-working AirPods Pro 2 features (detailed at help.magicpods.app/fun-capability)

Updated:

- Translations for most languages.

The update is very complex and tested on Windows 10 18362, Windows 10 17763, and Windows 11.

## 2.0.5.0 (27-09-2022)

- Added experimental support 🎧AirPods Pro 2.
- Added and updated languages
- Fixed issue when «Low audio latency» toggle does not work

## 2.0.4.0 (05-08-2022)

A small change under the hood, maybe some users will have a more stable connection with the headphones.

Fixed:

- Accent color was wrong when the user chooses the Light theme in app when the Windows theme was dark
- Fixed problem with exiting the app

Updated:

- Changed connection button style

Added languages:

- Czech (Czech Republic)
- Indonesian (Indonesia)
- Thai (Thailand)

## 2.0.3.0 (09-07-2022)

- Added Beats Studio Buds support
- Fixed ToggleSwitch in headphones settings
- Updated translations for some languages

## 2.0.2.0 (04-07-2022)

- Fixed issue when you open the app it crashes
- Updated translations

## 2.0.1.0 (01-07-2022)

- Fixed Auto-Pause issue
- Updated translations

## 2.0.0.0 (30-06-2022)

Meet MagicPods✨ 2.0

Completely redesigned look and feel to match the new Windows 11 look and feel. The interface logic has been rethought, making it more intuitive and especially convenient for users with multiple headphones.

Added new settings:

- Hotkey to connect and disconnect headphones
- Headphone low battery notification
- Auto-pause when headphones disconnected, or the screen is locked

UI updated:

- Added a card for each headphone, which contains all the available settings
- Added new animated battery icon
- Added tips how to pair headphones with a computer, Bluetooth is turned off, etc.
- Redrawn welcome animations
- Icons in the menu have been redrawn, now they are more detailed

Fixed:

- Bug where the option «Show AirPods charge on icon» was disabled, and when hovering over the icon in the tray, the battery charge was not displayed
- Bug when after turning off and on Bluetooth, pressing the connect button did not work
- Notification when Bluetooth module is not supported.
- Some texts could not be translated into another language
- Reduced memory consumption
- Significantly reduced the size of the application

## 1.0.84.0 (15-05-2022)

- Updated translations

## 1.0.83.0 (19-03-2022)

Added a new way to connect AirPods. It made connecting AirPods faster and added an AirPods disconnect feature.
The design of the pop-up menu by clicking on the icon in the notification area has been completely redesigned. It now matches the look and feel of Windows 10 and 11.

Fixed:

- Disabled Bluetooth audio services are no longer enabled after AirPods are connected.

## 1.0.81.0 (27-01-2022)

Added new headphones supports:

- Beats Fit Pro
- Beats Solo 3 (only battery)
- Beats Solo Pro (only battery)
- Beats Studio 3 (only battery)
- Beats X (only battery)
- Beats Flex (only battery)
- Power Beats 3 (only battery)

Fixed:

- AirPods Max ear detection 
- VoiceOver read text multiple times when user lock and unlock the screen

Updated translations.

## 1.0.80.0 (04-01-2022)
Introducing Mica - new Windows 11 material. For Windows 11 users the MagicPods will use Mica material instead of acrylic material.

What's new?

- The appearance has been updated, now it is more in line with Windows 11 style
- Manual switching of light and dark themes. Separately for the popup window and for the application itself.
- Multiple display support. The pop-up window will no longer flash, appear in the wrong position or outside the monitor when connecting external monitors. The tray icon will always be clear, even if you change the scaling in the system
- Improve popup performance and animation
- Switch language

Fixed:

- Flashing text when you open the MagicPods for the first time.
- Animation played too fast after hibernation

Add new languages:

- Danish
- Greek
- Serbian (Latin)
- Sinhala

Updated all language translations. Thanks to our community for the work done.

Do not forget to report problems in the support section.
If you have problems after update, try reinstalling the application and reboot PC.

## 1.0.79.0 (01-11-2021)

Say hello to your 🎧 AirPods 3 

- Updated languages
- Add supports AirPods 3

## 1.0.78.0 (16-09-2021)

⚠️ Warning MagicPods has changed the architecture of the application to better support Windows 11. If you have problems, please reinstall the application.

Meet Windows 11 support

- Updated user interface
- Updated logo
- Added tooltips

Fixed:

- An error that caused the application to crash when the user connects AirPods

## 1.0.75.0 (16-09-2021)

New:

- Smoothly decrease and increase the volume when the earbud is removed from your ear
- Now, after disconnect the AirPods, the audio players will be paused if they were playing sound
- Auto switch audio output no longer requires additional components to install

New languages:

- Vietnamese
- Updated other languages

Fixed:

- An error that caused the application to crash when the user turned off the Bluetooth
- An error that caused the application to crash when VoiceOver read notification
- An error where animation played incorrectly on monitors with high refresh rate
- An error that caused the application to crash when selecting some applications from the list VoiceOver apps
- An error in which the animation in the "Status" window blinked when fast search was enabled

## 1.0.74.0 (19-07-2021)

Fixed hide popup window when click outside. (Not works on some pc)

## 1.0.73.0 (17-07-2021)

The popup will now hide when you click outside of it.

- Added Romanian, Japanese and Polish languages
- Updated some languages

## 1.0.72.0 (30-06-2021)

- Added support Play / Pause for iTunes (Microsoft store)
- Added the ability connect the AirPods from tray menu
- Fixes bug when connecting AirPods with some disabled services caused the app to crash.
- Updated translations (Thx our community)

## 1.0.71.0 (22-05-2021)

Say hello to your AirPods Max 👋

New:

- Add supports AirPods Max
- Improved response from opening and closing AirPods case
- Updated translations in many languages
- Changed the hiding time of the pop-up window from 10 seconds to 30 seconds when clicking on the cross.

## 1.0.70.0 (23-04-2021)

This update brings new feature «VoiceOver notification». The built-in announcer will read out new notifications.
Don't worry, the MagicPods does not collect any data, everything is stored only on your computer.

- Added Swedish, Ukrainian, Italian
- Updated some languages
- Added new wiki

## 1.0.68.0 (18-03-2021)

This update will optimize the application.

- Reduce power consumption
- Reduce RAM consumption
- Fixed bug when video blink before start playing
- Bug fixes

## 1.0.66.0 (21-02-2021)

- Fixed crashed the app when after switch user
- Fixed crashed the app when the user has disabled some audio services
- Updated and supplemented translation of some languages
- Added Hungarian language

## 1.0.65.0 (02-02-2021)
- Fixed issue when some users have crashed the settings window.

## 1.0.63.0 (01-02-2021)
- Hot fix crash menu for Windows 10 build 18362 and down

## 1.0.61.0 (31-01-2021)

- Updated all languages. Thx our community for the help.
- Added connect icon. (Shows when the app is connecting headphones)
- MagicPods name returned to title bar
- Replace header name to title bar. (Especially useful in the small window where free space is important)
- Fixed issue when some Bluetooth data could crash the app
- Changed some default settings. (Applies only to new installation of the application)

## 1.0.60.0 (24-01-2021)

- Added tooltip for "Auto switch audio output".
- Updated Korean, English and Russian languages.

## 1.0.58.0 (11-01-2021)

The large update brings some new features:

- Auto switch audio output
- Animation position on screen
- New search status animation and icon for it
- Reduce RAM consumption
- Battery step changed from 0%, 10%, 20% ... to 5%, 15%, 25% ...
- Connect button color now uses windows accent color

Added languages:

- Dutch
- German

Note. Translation in some languages is incomplete.

## 1.0.55.0 (23-11-2020)

- Added Korean language 
- Updated translation of the «Connect» button
- Fixed a bug where the low battery notification sometimes displayed the wrong charge


## 1.0.43.0 (04-11-2020)

- Added Turkish language
- Bug fixes

## 1.0.42.0 (20-09-2020)

Introducing a new interface with Microsoft Fluent Design.

New features:

- You can now connect to your AirPods through pop-up window or automatically.
- Supports all media players with system media control (detailed information in the app).
- In addition, VLC, QQMusic, CloudMusic, KuGou are also supported.
- Auto play command when you connect to your AirPods.

Bug fixes:

- Sometimes other Apple device can crash the app.


## 1.0.37.0 (05-08-2020)

- Fixed grammar errors.
- Added languages:
- Chinese (Taiwan)
- French (France)
- Portuguese (Brazil) - partially translated

## 1.0.35.0 (26-07-2020)

- Added Chinese language

## 1.0.33.0 (22-07-2020)

- Added support PowerBeatsPro (beta).
- Added hover text on tray icon.
- Added digital battery information tray icon.
- Added Auto switch dark / light theme for tray icon.

Improved AirPods search.

- Fixed notification with error "Bluetooth low energy does not support". Now if you hide tray icon you will able to close the app.
- Fixed an error that caused to slow frame rate of animation. Now animation plays at 60fps
- Fixed an error that caused to moving the name of the headphones to the second line 
- Fixed an error that caused to trouble with play / pause. Now you can retranslate audio signal or listening your - microphone without blocking play / pause option.

Deleted legacy method of search AirPods. Let me know if you have trouble.

## 1.0.28.0 (14-06-2020)

You asked, I did! Now you can choose size of animation window. Also you can watch battery level on icon tray.

- Added Russian language.
- Fixed a bug when the charge icon on the right earphone was not displayed

## 1.0.25.0 (19-05-2020)

- Fixed a bug when the CPU was loaded at 100% if the Bluetooth is off
- improved performance to Splash screen animation
- Fixed flickering of Splash screen animation
- Improved UI. The welcome page has been deleted and now it’s not confusing
- The application no longer crashes when there are no audio devices in the system

## 1.0.22.0 (08-05-2020)

- [Fixed steam3d/MagicPods-Windows#5](https://github.com/steam3d/MagicPods-Windows/issues/5)
- added Fast search settings

## 1.0.21.0 (06-05-2020)

- Play / Pause for couple apps. It doesn't work very well, but it works :)
- New status page. Connect to AirPods and open the app.
- Hide tray icon option.
- Low audio latency. Useful for audio and video editors.
- Fixed settings. Now app will not restore settings after update.
- New video player. Now the video should not fade or turn to black

Fixed an issue where the charge was displayed incorrectly

## 1.0.17.0 (26-03-2020)

- Fixed AirPods Pro crush.
- Fixed DeviceVideos IDs

## 1.0.16.0 (26-03-2020)

- Fixed Broken Animation screen for AirPods Pro

## 1.0.15.0 (25-03-2020)
- Added AirPods Pro support
- Search device by model ID
- Detect connect of bluetooth device by system event
- Software render for video

## 1.0.12.0 (05-03-2020)

First release.

- Animation
- Battery
- Dark and Light theme
- Notification
- Live tile