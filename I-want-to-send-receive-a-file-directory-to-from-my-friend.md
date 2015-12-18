Sharing a file from the server is really easy! Downloading it via WinSCP and uploading to a file sharing site or sharing via e.g. Skype may be slow depending on your connection. However, you can use the full network bandwidth of your server to instantly share a file or a directory!

Here is how to share a file or a directory on your server:
> otsmanager@176-31-89-137:~$ transfer /path/to/file/or/directory

It may look like this:
> otsmanager@176-31-89-137:~$ transfer forgottenserver/  
> ######################################################################## 100.0%  
> https://transfer.sh/HqJs7/forgottenserver.zip  
> otsmanager@176-31-89-137:~$ 

As a result you get a download link that you can instantly download with not captcha or waiting time!

# Downloading a file from a friend
Let's do the opposite. Your friend (or you) uploaded a file from their desktop to https://transfer.sh.

In order to download it, just execute:
> otsmanager@176-31-89-137:~$ wget [url]

Example:
> otsmanager@176-31-89-137:~$ wget https://transfer.sh/HqJs7/forgottenserver.zip  
> --2015-12-18 16:55:36--  https://transfer.sh/HqJs7/forgottenserver.zip  
> Resolving transfer.sh (transfer.sh)... 54.171.37.237, 54.194.40.145  
> Connecting to transfer.sh (transfer.sh)|54.171.37.237|:443... connected.  
> HTTP request sent, awaiting response... 200 OK  
> Length: 39344766 (38M) [application/zip]  
> Saving to: ‘forgottenserver.zip’  
>  
> forgottenserver.zip 100%[=====================>]  37.52M  20.3MB/s   in 1.8s   
>   
> 2015-12-18 16:55:38 (20.3 MB/s) - ‘forgottenserver.zip’ saved [39344766/39344766]  
>   
> otsmanager@176-31-89-137:~$ 
