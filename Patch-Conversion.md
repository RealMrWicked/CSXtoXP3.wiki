## The Conversion
Step 1 - Download and install the latest version of [Python](https://www.python.org/downloads) during the installation be sure to check the box "Add to Path" at the bottom.
 
Step 2 - Download the yosuga.csx or Haruka.csx file from somewhere online (such as a translation group).

Step 3 - Download latest version of the program from Github or [here](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/archive/refs/heads/main.zip).

Step 4 - Extract the zip into a folder and place the yosuga.csx file into that folder.

Step 5 - Open a command prompt window in the folder and type the command **py converter.py**, the script will run and there will be a menu with various options. Select option 1 “Decrypt a csx file into the respective chapter files.”, check to ensure that the script created the "scenario" with a few hundred .txt files (in the case of Yosuga no Sora its 305 files).

Step 6 - After the first conversion, the script will re-run itself and then ask you for input again. Select option 2 “Convert the chapter files into KiriKiri files.”

Step 7 - Open the files and check that the data transferred properly, this can be determined if the final section's @Hitret has text above it.

NOTE: The file 00_a030.ks, randomly had @Hitret id=39463, this caused the sequencing for the lines after it to be incorrect, however it was only for that file. 

Step 8 - Download GARbro and follow the steps listed [here](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/wiki/Patch-Conversion-Information#decrypting-the-xp3-file).

Step 9 - Replace the scenario folder with the one the program created and then re-encrypt the files into a new data.xp3 file by following the steps listed [here](https://github.com/TheRealMrWicked/Yosuga-no-Sora-Patch-Conversion/wiki/Patch-Conversion-Information/#encrypting-the-xp3-file).

Step 10 - Place the newly created data.xp3 file into the Yosuga no Sora game folder and run the game, as you play the game you will notice the text falling off the line, this must be manually fixed by editing each individual file in the scenario folder. 