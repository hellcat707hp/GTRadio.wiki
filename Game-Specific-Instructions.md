# Getting Started
These instructions may make more sense with some context. See the [structure overview page](https://github.com/hellcat707hp/GTRadio/wiki/Audio-File-Folder-Structure-Overview) if things aren't making sense.

# Parent Folder
- First, if you don't already have a parent folder to house these station groups (games), make one.
- We'll call this `{Games_Folder}`

# GTA III

GTA III is considered a Gen1 game and the easiest to setup.

**Remember**: You must own these games to get the audio files from them.

### Basics
- Inside of your [`{Games_Folder}`](#parent-folder) we need to create a new station group folder for GTA III.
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

- Copy your `{Games_Folder}` to your Android device, and you're ready to listen to GTA III stations through GTRadio!



***



# GTA Vice City

GTA Vice City is considered a Gen1 game but requires other tools in order to setup.

**Remember**: You must own these games to get the audio files from them.

### Basics
- Inside of your [`{Games_Folder}`](#parent-folder) we need to create a new station group folder for GTA Vice City.
- So our current directory setup should look like this:
```
📁 {Games_Folder}
├──📁 GTA Vice City
```
- Now, let's add the required `stationGroupInfo.json` file to `{Games_Folder}\GTA Vice City` filled out with the following values:
```
{
  "generation": 1,
  "name": "GTA Vice City"
}
```
- Next, create or obtain a logo image file for the station group/game. This should probably be a GTA Vice City logo or icon. Then add this to `{Games_Folder}\GTA Vice City` as well.
- Now our directory setup should look like this:
```
📁 {Games_Folder}
├──📁 GTA Vice City
│   ├── stationGroupInfo.json
│   └── logo.{image}
```
### Adding Stations
- Start by locating your game install directory. For Steam, this is often `{steam_library_location}\steamapps\common\Grand Theft Auto Vice City`. We are going to refer to this as `{GTAVC_Install_Dir}`
- Next find the `{GTAVC_Install_Dir}}\Audio` folder, and look for the .adf files.
- Each of these .adf files correspond to certain radio stations in-game. Below is a list of the file names and the corresponding stations:
```
File Name    │  Station
─────────────│──────────
EMOTION.adf  │ Emotion 98.3
ESPANT.adf   │ Radio Espantoso
FEVER.adf    │ Fever 105
FLASH.adf    │ Flash FM
KCHAT.adf    │ K-CHAT
VCPR.adf     │ VCPR
VROCK.adf    │ V-Rock
WAVE.adf     │ Wave 103
WILD.adf     │ Wildstyle
```
- For each of the files, create a new directory inside `{Games_Folder}\GTA Vice City` with the name of the station as the folder name.
- Use a tool like [adf2mp3](https://github.com/Codeuctivity/adf2mp3) to convert the .adf file of a station into a playable media file like an MP3.
- Add the resulting MP3 (or other) file of the corresponding station to the new directory, as well as a logo image file for that station, then rinse and repeat for the remaining stations.
- Our final folder structure should look something like this:
```
📁 {Games_Folder}
├──📁 GTA III
│   └── ...
├──📁 GTA Vice City
│   ├──📁 Emotion 98.3
│   │   ├── EMOTION.mp3
│   │   └── logo.{image}
│   ├── ... (repeat more station folders)
│   ├── stationGroupInfo.json
│   └── logo.{image}
```

- Copy your `{Games_Folder}` to your Android device, and you're ready to listen to GTA Vice City stations through GTRadio!


***


# GTA San Andreas
San Andreas is considered a Gen2 game, and is more complex to setup with more files and special tools needed.

**Remember**: You must own these games to get the audio files from them.

### Basics
- Inside of your [`{Games_Folder}`](#parent-folder) we need to create a new station group folder for GTA San Andreas.
- So our current directory setup should look like this:
```
📁 {Games_Folder}
├──📁 GTA San Andreas
```
- Now, let's add the required `stationGroupInfo.json` file to `{Games_Folder}\GTA San Andreas` filled out with the following values:
```
{
  "generation": 2,
  "name": "GTA San Andreas"
}
```
- Next, create or obtain a logo image file for the station group/game. This should probably be a GTA San Andreas logo or icon. Then add this to `{Games_Folder}\GTA San Andreas` as well.
- Now our directory setup should look like this:
```
📁 {Games_Folder}
├──📁 GTA San Andreas
│   ├── stationGroupInfo.json
│   └── logo.{image}
```

### Adding Stations
- Start by locating your game install directory. For Steam, this is often `{steam_library_location}\steamapps\common\Grand Theft Auto San Andreas`. We are going to refer to this as `{GTASA_Install_Dir}`
- Next identify the `{GTASA_Install_Dir}}\audio\streams` folder.
- In this folder, the table below indicates which files correspond to which audio data and stations:
```
File Name  │  Station
───────────│──────────
ADVERTS    │ Adverts*
BEATS      │ Beats
CH         │ Playback FM
CO         │ KROSE
CR         │ K-DST
DS         │ Bounce FM
HC         │ SFUR
MH         │ Radio Los Santos
MR         │ Radio X
NJ         │ CSR
RE         │ K-JAH
RG         │ Master Sounds
TK         │ WCTR

*Adverts isn't a full station, but we will need to extract it and give it its own folder.
```
- For each of these files, create a new directory inside `{Games_Folder}\GTA San Andreas` with the name of the station as the folder name.
  - Don't forget to give Adverts its own folder with the name `Adverts`. 
- Use a tool like [radio-free-san-andreas](https://github.com/creideiki/radio-free-san-andreas) to extract the archived files from a corresponding file in the list.
   - Using radio-free-san-andreas requires you to compile the tool itself. On Windows this is easiest using WSL then runnning the commands in the `bootstrap` file of the repository to compile it.
- Organize the resulting audio files of the corresponding station in the new directory following a structure resembling below:
  - The Adverts folder should just have all files in the directory, no organization necessary.
```
├──📁 {Station_Name_1}
│   ├──📁 Announcer
│   │   ├── {any_file_name}.{audio}
│   │   └── ...
│   ├──📁 DJ Chatter
│   │   ├──📁 Evening
│   │   │   ├── {any_file_name}.{audio}
│   │   │   └── ...
│   │   ├──📁 Morning
│   │   │   ├── {any_file_name}.{audio}
│   │   │   └── ...
│   │   ├──📁 Night
│   │   │   ├── {any_file_name}.{audio}
│   │   │   └── ...
│   │   ├──📁 Other
│   │   │   ├── {any_file_name}.{audio}
│   │   │   └── ...
│   │   ├──📁 Weather
│   │   │   ├──📁 Fog
│   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   └── ...
│   │   │   ├──📁 Rain
│   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   └── ...
│   │   │   ├──📁 Storm
│   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   └── ...
│   │   └   └──📁 Sun
│   │           ├── {any_file_name}.{audio}
│   │           └── ...
│   │   
│   ├──📁 Songs
│   │   ├──📁 Song 1
│   │   │   ├── {song_name1} (Intro).{audio}
│   │   │   ├── {song_name1}.{audio}
│   │   │   ├── {song_name1} (Outro).{audio}
│   │   │   ├── {song_name1} (Outro DJ {X}).{audio}
│   │   │   ├── {song_name1} (Intro DJ {X}).{audio}
│   │   │   └── ... (any further DJ intro and outro files)
│   │   └── ... (repeat for other songs)
│   └── logo.{image}
```
- Our final folder structure should look something like this:
```
📁 {Games_Folder}
├──📁 GTA III
│   └── ...
├──📁 GTA Vice City
│   └── ...
├──📁 GTA San Andreas
│   ├──📁 Adverts
│   ├──📁 Bounce FM
│   │   ├──📁 Announcer
│   │   │   ├── {any_file_name}.{audio}
│   │   │   └── ...
│   │   ├──📁 DJ Chatter
│   │   │   ├──📁 Evening
│   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   └── ...
│   │   │   ├──📁 Morning
│   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   └── ...
│   │   │   ├──📁 Night
│   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   └── ...
│   │   │   ├──📁 Other
│   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   └── ...
│   │   │   ├──📁 Weather
│   │   │   │   ├──📁 Fog
│   │   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   │   └── ...
│   │   │   │   ├──📁 Rain
│   │   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   │   └── ...
│   │   │   │   ├──📁 Storm
│   │   │   │   │   ├── {any_file_name}.{audio}
│   │   │   │   │   └── ...
│   │   │   └   └──📁 Sun
│   │   │           ├── {any_file_name}.{audio}
│   │   │           └── ...
│   │   │   
│   │   ├──📁 Songs
│   │   │   ├──📁 Between The Sheets
│   │   │   │   ├── {song_name1} (Intro).{audio}
│   │   │   │   ├── {song_name1}.{audio}
│   │   │   │   ├── {song_name1} (Outro).{audio}
│   │   │   │   ├── {song_name1} (Outro DJ {X}).{audio}
│   │   │   │   ├── {song_name1} (Intro DJ {X}).{audio}
│   │   │   │   └── ... (any further DJ intro and outro files)
│   │   │   └── ... (repeat for any other songs)
│   │   └── logo.{image}
│   ├──📁 ... (repeat for other stations)
│   ├── stationGroupInfo.json
│   └── logo.{image}
```

- Copy your `{Games_Folder}` to your Android device, and you're ready to listen to GTA San Andreas stations through GTRadio!



***


# GTA IV
> Instructions coming. 