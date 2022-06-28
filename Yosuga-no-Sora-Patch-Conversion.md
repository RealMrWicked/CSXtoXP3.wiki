## Decrypting the CSX File

The EntisGLS engine used a .csx file for storing the conversation data, we need to extract the data from this file and turn it into an easily readable/editable version.

Firstly download the yosuga.csx/Haruka.csx file, as mentioned before the English translation can be found on the [Discord server](https://discord.com/invite/zTnGA5p).

Then download the [CSX Extractor/Importer](https://proger.me/vn/old/#csx+extractor%2Fimporter) created by [ProgerXP](https://proger.me), after the program is downloaded extract the csx.rar file using 7-Zip or WinRar into a folder.

![](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/blob/main/Pictures/CSXTool-1.png)

Place the yosuga.csx/Haruka.csx file into the new folder, then open a command prompt window in this folder, this can be done by clicking the little folder in the top left corner and then typing the word "cmd".

![](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/blob/main/Pictures/CSXTool-2.png)

Once Command Prompt is open, simply type the command **csx.exe "filename" export-no-names** replacing "filename" with either yosuga.csx or Haruka.csx respectivly, after this has finished you will see that many new files have been created.

![](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/blob/main/Pictures/CSXTool-3.png)

The only files that we need for the conversion are the .utf files, in this case yosuga.utf - yosuga8.utf.

## New Game File Listing
The digital version of Yosuga no Sora is built on the KiriKiri engine and uses .xp3 files to store the data for the game, a picture is included below for reference of the files that came with the game.

![](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/blob/main/Pictures/File-Listing.png)

The files and their uses are briefly listed below:  
html (folder) – Contains the website data for the manual.html file.  
plugin (folder) – Contains various DLL files for windows to use.  
char.xp3 – Contains the character models shown in game.  
data.xp3 – Contains the startup sequence and the text for the game.  
event.xp3 – Contains the pictures for major events in the game (mostly NSFW content).  
manual.html – An instructional file containing instructions for how to play the game.  
parts.xp3 – Contains the backgrounds, pictures and background music for the game.  
readme.txt – Contains the notices from the creators of the game, about copyright, etc.  
voice.xp3 – Contains all the voice files for the characters.  
エンジン設定.exe – An executable that allows for settings of the game to be changed.  
ヨスガノソラ.exe – The actual executable of the game.

## Decrypting the XP3 File

The data.xp3 file is what is used to store the text that is actually displayed in the game such as the conversation between two people and Haruka’s inner thoughts. In order to see the contents of any of the xp3 files a program such as [GARbro](https://github.com/morkt/GARbro) must be used, download the program and open it. Then using the interface in the program navigate to the data.xp3 file, double click on the file and a menu asking for the “Encryption type” will appear. Select the type as **Yome no Imouto to no In’ai**, click ok and the file will open.

![](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/blob/main/Pictures/GarBro-1.png)

Then a menu with 4 files will appear scenario, system, begin.tjs and startup.tjs. Select the four files, right click and click extract.

![](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/blob/main/Pictures/GarBro-2.png)

After that another menu will pop-up, point it to where you want the files to extract to and click ok.

![](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/blob/main/Pictures/GarBro-3.png)

Now that the files are extracted, we will just be focusing on the scenario folder for the conversion.  

The scenario folder contains 306 files which are organized in such a manner:  
00_a001.ks - 00_a034.ks – Sora's Route (47 Files)  
00_b001.ks - 00_b034.ks – Nao's Route (66 Files)  
00_c001.ks - 00_c036.ks – Akira's Route (66 Files)  
00_d001.ks - 00_d044.ks – Kazuha's Route (56 Files)  
00_e001.ks - 00_e037.ks – Mokota's Route (50 Files)  
00_g001.ks - 00_g003.ks – ? (4 Files)  
00_z001.ks - 00_z015.ks – Introduction/Common Route (16 Files)  
macro.ks - ? (1 File)

An example of a few files from the scenario folder can be found below:

![](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/blob/main/Pictures/Scenario-Folder-Inside.png)


## The Conversion
Step 1 - Download and install the latest version of [Python](https://www.python.org/downloads).
 
Step 2 - Download the yosuga.csx file from the [Discord server](https://discord.com/invite/zTnGA5p).

Step 3 - Use the CSX extractor/importer to decrypt the csx file into various .utf files. *[Check CSX Section Above](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/wiki/_new#decrypting-the-csx-file)

Step 4 - Extract the folders from the data.xp3 file. *[Check XP3 Section Above](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/wiki/_new#decrypting-the-xp3-file)

Step 5 - Place the converter.py and the .utf files into the scenario folder.

Step 6 - Open a command prompt window in the scenario folder and type the command **py converter.py**, the script will run and there will be a menu with various options. Select option 1 “Combine various .utf files into hundreds of chapter files”, check to ensure that the script created a few hundred .txt files (in the case of Yosuga no Sora its 305 files).

Step 7 - After the first conversion, the script will re-run itself and then ask you for input again. Select option 2 “Convert the hundreds of chapter files into KiriKiri files.”

NOTE: If there are any errors produced by the script be sure to google them, sometimes characters that cannot be encoded are found and must be removed manually.

Step 8 - Open the files and check that the data transferred properly, this can be determined if the final section (@Hitret) has text above it.

NOTE: The file 00_a030.ks, randomly had @Hitret id=39463, this caused the sequencing for the lines after it to be incorrect, however it was only for that file. 

Step 9 - Play the game and then align the text so that it is not all in one line and is not falling off the edge.