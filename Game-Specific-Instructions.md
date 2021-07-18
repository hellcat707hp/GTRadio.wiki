# Getting Started

## GTA III

GTA III is considered a Gen1 game and the easiest to setup.

**Remember**: You must own these games to get the audio files from them.

### Basics
- First, if you don't already have a parent folder to house these station groups (games), make one.
- We'll call this `{Games_Folder}`
- Inside of your `{Games_Folder}` we need to create a new station group folder for GTA III.
- So our current directory setup should look like this:
```
📁 {Games_Folder}
├──📁 GTA III
```
- Now, let's add the required `stationGroupInfo.json` file to `{Games_Folder}\GTA III` filled out with the following values:
```
{
  "generation": 1,
  "name": "GTA III"
}
```
- Next, create or obtain a logo image file for the station group/game. This should probably be a GTA III logo or icon. Then add this to `{Games_Folder}\GTA III` as well.
- Now our directory setup should look like this:
```
📁 {Games_Folder}
├──📁 GTA III
│   ├── stationGroupInfo.json
│   └── logo.{image}
```
### Adding Stations
- Start by locating your game install directory. For Steam, this is often `{steam_library_location}\steamapps\common\Grand Theft Auto 3`. We are going to refer to this as `{GTA3_Install_Dir}`
- Next find the `{GTA3_Install_Dir}\audio` folder, and look for the largest or longest .wav files.
- Some of these .wav files correspond to certain radio stations in-game. Below is a list of the file names and the corresponding stations:
```
File Name  │  Station
───────────│──────────
CHAT.wav   │ Chatterbox FM
CLASS.wav  │ Double Clef FM
FLASH.wav  │ Flashback 95.6
GAME.wav   │ Game Radio
HEAD.wav   │ Head Radio
KJAH.wav   │ K-JAH
LIPS.wav   │ Lips 106
MSX.wav    │ MSX FM
RISE.wav   │ Rise FM
```
- For each of the files, create a new directory inside `{Games_Folder}\GTA III` with the name of the station as the folder name.
- Add the .wav file of the corresponding station to that new directory, as well as a logo image file, then rinse and repeat for the remaining stations.
- Our final folder structure should look something like this:
```
📁 {Games_Folder}
├──📁 GTA III
│   ├──📁 Chatterbox FM
│   │   ├── CHAT.wav
│   │   └── logo.{image}
│   ├── ... (repeat more station folders)
│   ├── stationGroupInfo.json
│   └── logo.{image}
```

- Copy your {Games_Folder} to your Android device, and you're ready to listen to GTA III stations through GTRadio!