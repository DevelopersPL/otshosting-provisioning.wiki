# Connecting via SSH to the server using Google Chrome

1. Install SSH (Secure Shell) client [here](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo)
1. Open the SSH client from your Chrome Apps (or go to URL: chrome-extension://pnhechapfaindjhompbnflcldabbghjo/html/nassh.html)
1. Configure SSH connection:  
  ![SSH configuration](http://i.dondaniello.com/2015-12-14_15-09-12_E3v4.png)
1. When asked about host key confirmation, type in ```yes``` and pres **Enter**
1. When asked about password, copy your password and paste it by pressing **SHIFT + INSERT** keys or type it in manually.  
  **The password you paste or type will NOT be visible. Just trust it is there and press Enter.**

  ![login-password](http://i.dondaniello.com/2015-12-14_15-13-09_H73X.png)

1. You are now connected!

# Troubleshooting

* **Problem:** I reinstalled my server and now I see: "WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!"  
  **Solution:** On Secure Shell tab press F12 and open up Javascript console.  
    Type: ```term_.command.removeDirectory('/.ssh/')``` and press enter. You can now connect as usual.