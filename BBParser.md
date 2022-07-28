## About
BBParser is a program that accompanies mods for Battle Brothers.
It is able to read the log.html file and look for commands that mods write to it.
Once found, it can then write files that the game can read. 
This allows mods to use data that is supposed to stay between campaigns, such as settings or keybinds, and allows for new kinds of mods.

## How to use
Download BBParser.exe and put it in a folder. To start it, doubeclick on it.\
The first time you launch the program, you will need to select the data folder, and the log.html file.

If you have the game on Steam, you can navigate to the data folder by selecting the game in your library, 
rightclicking on it,
and then selecting 'Manage' -> 'Browse local files'.
Enter the data folder, then copy the path by clicking in the address bar and pressing Rightclick -> Copy.
In BBParser, click the first "Browse" button. 
Click on the address bar, and rightclick -> Paste. Then, click "Select Folder".

To select the log.html file, click on the second "Browse" button. 
Navigate to "C:\Users\<Your UserName>\Documents\Battle Brothers".
Click on the log.html file and press 'Open'.

After you've designated the data folder and the log.html file, you can start parsing your log. 
To do so, just press on "Update Settings".
The program will now continuously look for new messages in the log, 
and if it finds a command, 
it will automatically handle it.

The next time you open the program, 
it will start in the taskbar
and automatically scan for commands.

## Mod Files
Mod files written by this program will be placed in the new "data\mod_config" folder. 
Each mod gets its own folder, with each different command getting a file.\
Files are loaded by mods on a need-basis.

## Delete Mod Files
You can delete some or all files of a mod.\
Clicking on the "Delete mod files" button will open a window 
where you can select either a mod, or a mod : file combination.
Selecting the mod will delete all files related to that mod.\
Selecting the mod : file combination will only delete that specific file.

## Delete All Settings
This button will delete all the settings and files of BBParser, including any mod settings.



