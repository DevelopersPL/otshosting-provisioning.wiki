In certain situations it is desirable to run a second instance of TFS (or other OTS engine) on the same server (OTS Hosting Service or another server provisioned with our scripts).

Unless you have two different public IP addresses on your server, you cannot run more than one OTS on port 7171. You can, however, use a single login server on port 7171 for two worlds running on different ports. You have to make sure to configure appropriate ports and/or IP addresses in `config.lua`.

Assuming you already run one instance of TFS using our service unit (using `start/stop/restart tfs`), it is really easy to manage more than one process this way. Simply pick a new name, such as "tfs2" and create a new file at `/etc/systemd/system/tfs2.service` with the following content:
```
[Unit]
Description=The Forgotten Server
After=network-online.target mysql.service

[Service]
Type=simple
ExecStart=/home/otsmanager/forgottenserver/build/tfs
WorkingDirectory=/home/otsmanager/forgottenserver
Restart=always

[Install]
WantedBy=default.target
```

In the above file, you have to customize two lines to point to the proper places:

1. Change `ExecStart=` to match the full path to the binary of the second server (e.g. `ExecStart=/home/otsmanager/forgottenserver2/theforgottenserver`)
1. Change `WorkingDirectory=` to match the full path to the directory where your `config.lua` is located (e.g. `WorkingDirectory=/home/otsmanager/forgottenserver2`

That's it, now you must reload your systemd user instance. Execute:
```bash
sudo systemctl daemon-reload
```

Now you are ready to run. Use the regular commands with a new name of the unit file. If you named the above file `tfs2.service` then use:

```bash
sudo systemctl start tfs2
sudo systemctl stop tfs2
sudo systemctl restart tfs2
sudo systemctl status tfs2
```