You do not always need to download files to your machine via WinSCP, edit the and upload them back!

There is an easy way to edit files directly on the server with one of many command-line files editors.
Many people use [nano](https://en.wikipedia.org/wiki/GNU_nano), [vi](https://en.wikipedia.org/wiki/Vi) or [vim](https://en.wikipedia.org/wiki/Vim_(text_editor)). However, we recommending trying **mcedit**, which is part of [**mc**](https://en.wikipedia.org/wiki/Midnight_Commander) - a great command-line file browser.

The syntax to edit a file directly from command prompt is as follows:
> [otsmanager@host ~]# mcedit /path/to/file

Then you can simply edit the file and use one of many hotkeys you see at the bottom of the screen:
* F2 - save file
* F4 - open replace menu
* F7 - search for text in file
* F8 - delete whole line
* F10 - exit mc/mcedit  
See reference: https://www.midnight-commander.org/wiki/doc/editor/hotkeys

Other tricks:
* Select text with mouse - copy to clipboard
* Shit+Insert - paste from windows clipboard

The file editor looks like that:  
![mcedit](https://i.imgur.com/S9X4dnr.png)

# File browser: mc
In case you want to browser directories and files easily, you can simply run mc:
> [otsmanager@host ~]# mc

It will look like this:  
![mc](https://i.imgur.com/Xym1Ynm.png)

Useful hotkeys:
* TAB - switch from left to right panel
* Insert - select file
* F2 - open menu - useful to compress directories
* F5 - copy selected file(s) from one side to another
* F6 - move selected file(s) from one side to another
* F7 - create directory
* F8 - delete file
* F10 - quit
* CTRL+O - open shell in current directory
* CTRL+S and start typing - search for a filename in current directory
* Alt+C and type path - go to directory  
See reference: https://www.midnight-commander.org/wiki/doc/filePanels/hotkeys
