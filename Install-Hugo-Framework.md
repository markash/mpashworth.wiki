## Assumptions 
* You will use C:\SDE\Code\Sites as the starting point for your new project.
* You will use C:\SDE\Code\bin to store executable files.

## Set up Your Directories 
You'll need a place to store the Hugo executable, your content, and the generated Hugo website:

* Open Windows Explorer.
* Create a new folder: C:\SDE\Code, assuming you want Hugo on your C drive, although this can go anywhere
* Create a subfolder in the Hugo folder: C:\SDE\Code\bin
* Create another subfolder in Hugo: C:\SDE\Code\Sites

## Technical Users 
* Download the latest zipped Hugo executable from Hugo Releases.
* Extract all contents to your ..\SDE\Code\bin folder.
* In PowerShell or your preferred CLI, add the hugo.exe executable to your PATH by navigating to C:\SDE\Code\bin (or the location of your hugo.exe file) and use the command set PATH=%PATH%;C:\SDE\Code\bin. If the hugo command does not work after a reboot, you may have to run the command prompt as administrator.

## Less-technical Users 
* Go to the Hugo Releases page.
* The latest release is announced on top. Scroll to the bottom of the release announcement to see the downloads. They're all ZIP files.
* Find the Windows files near the bottom (they're in alphabetical order, so Windows is last) – download either the 32-bit or 64-bit file depending on whether you have 32-bit or 64-bit Windows. (If you don't know, see here.)
* Move the ZIP file into your C:\SDE\Code\bin folder.
* Double-click on the ZIP file and extract its contents. Be sure to extract the contents into the same C:\Hugo\bin folder – Windows will do this by default unless you tell it to extract somewhere else.
You should now have three new files: The hugo executable (hugo.exe), LICENSE, and README.md.
Now you need to add Hugo to your Windows PATH settings:

## For Windows 10 Users: 
* Right click on the Start button.
* Click on System.
* Click on Advanced System Settings on the left.
* Click on the Environment Variables… button on the bottom.
* In the User variables section, find the row that starts with PATH (PATH will be all caps).
* Double-click on PATH.
* Click the New… button.
* Type in the folder where hugo.exe was extracted, which is C:\SDE\Code\bin if you went by the instructions above. The PATH entry should be the folder where Hugo lives and not the binary. Press Enter when you're done typing.
* Click OK at every window to exit.

> The path editor in Windows 10 was added in the large November 2015 Update. You'll need to have that or a later update installed for the above steps to work. You can see what Windows 10 build you have by clicking on the  Start button → Settings → System → About. See here for more.
