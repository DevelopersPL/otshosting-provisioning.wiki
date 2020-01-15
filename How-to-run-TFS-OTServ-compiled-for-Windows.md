## Install wine

You may have to install wine if it's not installed yet. Due to the amount of space used by wine (1.1 GB), we do not pre-install it on the OTS Hosting Service.

> sudo dpkg --add-architecture i386  
> sudo aptitude update  
> echo ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula select true | sudo debconf-set-selections  
> sudo aptitude -y install wine-development

## Test manually
> otsmanager@176-31-89-137:~/ots$ wineconsole YurOTS.exe 

If everything works as expected and after a minute you see a console, you may proceed to change configuration for service unit.

## Set up service unit

You need to edit ```/home/otsmanager/.config/systemd/user/tfs.service``` and set up working directory and binary path.

> otsmanager@176-31-89-137:~$ mcedit /home/otsmanager/.config/systemd/user/tfs.service

Add or change the following three lines if your .exe is /home/otsmanager/ots/YurOTS.exe
> Type=simple  
> ExecStart=/usr/bin/wine YurOTS.exe  
> WorkingDirectory=/home/otsmanager/ots

Save the file (F2) and exit mcedit (F10).

Now you need to reload systemd configuration:
> otsmanager@176-31-89-137:~$ systemctl --user daemon-reload

And start "tfs" (the name "tfs" here refers to the filename in tfs.service):
> otsmanager@176-31-89-137:~$ start tfs

Check "tfs" log:
> otsmanager@176-31-89-137:~$ follow tfs


