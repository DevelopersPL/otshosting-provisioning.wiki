First, make sure the domain name points to your server through A records.

Then, execute the following commands:

```bash
sudo apt install python3-certbot-nginx

sudo certbot --nginx --agree-tos --no-eff-email -m your-email@example.com -d your-domain-name.com
```

You will see a success or failure message, depending on how it went. If it worked, your certificate will be automatically renewed every 60 days.