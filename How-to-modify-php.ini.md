In case you want to modify some settings in `php.ini`, you can find them in `/etc/php5/fpm/php.ini`.

You can edit the file using nano or any other editor by typing either:
```
sudo nano /etc/php5/fpm/php.ini
```
or
```
sudo mcedit /etc/php5/fpm/php.ini
```

Then to apply changes, you want to restart `php-fpm`:
```
sudo systemctl restart php5-fpm
```