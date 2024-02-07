# rM Hacks Documentation

1. [Installation](#installation)
1. [Settings / Configuration](#settings--configuration)
1. [Features Overview](#features-overview)
1. [Features Deep Dive](#features-deep-dive)
   - [Gestures](#gestures)
   - [Strokes](#strokes)
   - [Bookmarks](#bookmarks)
   - [Pen Button Actions](#pen-button-actions)
   - [Document-level Settings](#document-level-settings)

## Installation

> [!NOTE]
> The instructions below walk through steps to connect to the tablet via ssh (to run the installation command).
>
> See also [SSH Access](https://remarkable.guide/guide/access/ssh.html) (https://remarkable.guide/guide/access/ssh.html) for more information.
>
> Also see installation instructions in the [rM Hacks README](https://github.com/mb1986/rm-hacks/blob/main/README.md).

To install rm-hacks, you have to connect to your reMarkable tablet from a computer. You can use either USB or Wi-Fi to connect, but connect now before proceeding. To connect to Wi-Fi, make sure that you aren't in Flight mode in the Settings, and make sure the Wi-Fi settings shows Connected
![image](https://github.com/mb1986/rm-hacks/assets/4382563/c6a2ddfa-52f4-4283-a39e-0a7eafbbfbda)
![image](https://github.com/mb1986/rm-hacks/assets/4382563/ec10983c-303b-4305-9cdb-3872fbf492e7)

### Get IP address and rM password
- From the main settings screen, press the **Help > About** button
  ![image](https://github.com/mb1986/rm-hacks/assets/4382563/e72145bd-e0d3-4454-a210-1f74b1c614b3)
- Then press **Copyrights and licenses**
  ![image](https://github.com/mb1986/rm-hacks/assets/4382563/2dd41672-4249-4de2-93b9-e396023da9ae)
- Then scroll all the way down to find your password and IP address:
  ![image](https://github.com/mb1986/rm-hacks/assets/4382563/6ae03b67-0529-4ee3-9d28-66ccc3ed0bc2)
  - If you are connected to both USB and Wi-Fi, you may see 2 IP addresses listed. If so, you can use either one.

### Connecting to reMarkable from a Windows computer
- From the Windows menu, type ```CMD``` to open a Command Prompt
  ![image](https://github.com/mb1986/rm-hacks/assets/4382563/4edbde51-54f9-4fd0-b750-048f5f4ab472)
- Type ```ssh root@your_ip_address``` and hit **Enter**. When prompted, carefully type your rM password, which will not appear as you type it, and then press **Enter**. If you are successful, your screen should look like this:
  ![image](https://github.com/mb1986/rm-hacks/assets/4382563/073b42eb-5a01-4ac3-9a97-0da63f9126dd)
- Type in the following and hit enter:
```
sh -c "$(wget https://raw.githubusercontent.com/mb1986/rm-hacks/main/install.sh -O-)"
```
- Your screen should look like this:
![image](https://github.com/mb1986/rm-hacks/assets/4382563/22bba133-dc1b-4ef1-860a-7d569cc74c61)
- If you ever want to use a stylus with a button, reply ```Y``` to install **'ddvk/remarkable-stylus'**. This is what happens next:
![image](https://github.com/mb1986/rm-hacks/assets/4382563/ba3bea50-2a21-4ce6-a622-ad8072cddeed)
- rm-hacks optionally displays a clock, but you need to set the timezone. If you need to change the timezone or set it the first time, you will get a list of all the valid responses:
![image](https://github.com/mb1986/rm-hacks/assets/4382563/1655ded9-3d01-416b-a3ed-0efae5d299af)
Find the one closest to you and type it in as you see it in the list and hit Enter. The reMarkable will restart and rm-hacks is installed!
![image](https://github.com/mb1986/rm-hacks/assets/4382563/58322b59-c037-42ec-8788-026d9765b126)


### Connecting to reMarkable from a Mac
(Coming soon)

----------------------------------------------

## Settings / Configuration

After installing rM Hacks, tap
  - &#x2630; Menu
  - &#x2699; Settings
  - <sup>&#x2699;</sup><sub>&#x2699;</sub> rM Hacks

This displays the rM Hacks Configuration page.

See [Settings / Configuration](Settings-Configuration-0.0.8) for more details.

----------------------------------------------

## Features Overview

Below is a brief listing of features.

See [Features Overview](Features-Overview-0.0.8) for more details.

### Toolbar additions

- Clock display
- Battery and WiFi indicators
- Current page / Page count display and button
- Bookmarks button to toggle bookmark and show navigation grid
- Table of Contents button
- Brush / Tool icon (when toolbar is closed)

### Navigation

- Bookmarks navigation grid
- Compressed List option for document lists
- Tags are alphabetized on Menu &#x21D2; Tags display
- Swipe two fingers up from the bottom of the page to cycle between two recent documents.
- Tap the current page/page count numbers to open fast page scroll.

### Writing

#### Gestures for writing

- Swipe one finger down in the body of the page to open/close toolbar.
- Swipe one finger down in the top left corner (right-handed)/right corner (left-handed) to switch between the last two tools.
- Swipe one finger up in the top left corner (right-handed)/right corner (left-handed) to switch between the writing tool and eraser.
- Swipe one finger down in the top right corner (right-handed)/left corner (left-handed) to swap the last two pen thicknesses (strokes).
- Swipe one finger up in the top right corner (right-handed)/left corner (left-handed) to swap the last two colors.
- Five-finger tap triggers screen refresh

#### Sleep mode

- Enable sleep mode by swiping up from the top of the screen (light or deep sleep selectable in Settings/Security).
- Display `...zzZ` in the top right corner during light sleep mode instead of a big black banner.

#### Bookmarks for writing

- Tap in the top corner opposite the toolbar to toggle a bookmark for the current page.
- Long press in the top corner opposite the toolbar to create a named bookmark or to change the name of an existing one.
- New toolbar bookmarks button showing all bookmarks in the currently open document.
- Long press the bookmarks toolbar button to toggle a bookmark for the current page.
- Long press the bookmark grid item from the bookmarks menu to rename the bookmark.

### Settings

#### Settings / Configurations menus under

- &#x2630; Menu
- &#x2699; Settings
- <sup>&#x2699;</sup><sub>&#x2699;</sub> rM Hacks

#### Document-level toggle buttons (accessible through the _Share and Convert_ menu):

- Enable/disable WiFi Connection
- Enable/disable All Gestures
- Enable/disable rM1 Buttons (rM1 only)
- Enable/disable Automatic Updates
- Show/hide clock display
- Show/hide Battery/WiFi Levels display
- Enable/disable Straight Lines

#### Miscellaneous

- New notebook name defaults to the current date and time (format: `yyyy-mm-dd_hhmmss`).

----------------------------------------------

## Features Deep Dive

### Gestures

Gestures include
- Open / close toolbar
- Swap the last two tools
- Swap last tool with eraser
- Swap the last two pen thicknesses (strokes)
- Swap the last two colors
- Open previous document
- Full screen refresh
- Sleep mode

See [Gestures](Gestures-0.0.8) for more details.

### Strokes

rM Hacks adds additional stroke sizes (line thicknesses).

- five additional sizes for writing tools
- three additional sizes for the eraser

See [Strokes](Strokes-0.0.8) for more details.

### Bookmarks

With Bookmarks enabled, any page can be bookmarked and each bookmark can have short text to describe it.

On any page, tapping the bookmarks toolbar icon will show the bookmarks navigation grid where you can jump to any bookmark.

See [Bookmarks](Bookmarks-0.0.8) for more details.

### Pen Button Actions

See [Pen Button Actions](Pen-Button-Actions-0.0.8) for more details.

### Document-level Settings

This feature allows you to toggle some settings without leaving a document.

- WiFi Connection
- All Gestures
- rM1 Buttons (rM1 only)
- Automatic Updates
- Clock
- Battery/WiFi Levels
- Straight Lines

See [Document-level Settings](Document-Level-Settings-0.0.8) for more details.


