RATools is a standalone executable designed to assist developers of the retroachievements.org community. It's primary purpose is to provide a scripting language for achievement development.

## Setup
1) Download the executable from the [Releases](https://github.com/Jamiras/RATools/releases) page.
2) Unzip it anywhere
3) Edit the `RATools.ini`
    * Change the `RACacheDirectory` value to point to one or more `RACache\Data` directories on your system (these appear under the official RA emulator directories. Multiple values are separated by semicolons.

        `RACacheDirectory=E:\Games\RetroAchievements\RANes\RACache\Data;E:\Games\RetroAchievements\RASNes9X\RACache\Data`
    
        Tells RATools where to look for RACache data for my NES and SNES emulators.
    * Set the `User` property to your RetroAchievements user name. This is currently only used for populating the Author field of generated achievements.
4) Launch the `RATools.exe` executable
5) Open the `Help` > `About` dialog to make sure RATools can find your specified directories.