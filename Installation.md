Player Recorder installieren
`apt-get install git vlc mplayer streamripper ffmpeg`

NTP Server eintragen:
`nano /etc/systemd/timesyncd.conf`

Install pm2 unter /usr/bin/pm2

`sudo apt update`

`sudo apt install -y curl`

`curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -`

`sudo apt install -y nodejs`

`node -v  # Should show v22.x.x`

`npm -v   # Should show the npm version`

`sudo npm install -g pm2 --prefix /usr/lib/node_modules`

`sudo ln -s /usr/lib/node_modules/bin/pm2 /usr/bin/pm2`

`pm2 -v  # Should show the PM2 version`


Repository klonen:
`git clone https://github.com/WebDaD/awas.git`

Install Dependencies:
`cd awas`

`npm install`

`In /var/awas/database Ordner anlegen:`
`mkdir archive crons records users`

User-File in users kopieren (sonst kein Login möglich)

`cp -r /root/awas/database/users/* /var/awas/database/users/`

`sudo chmod -R 777 /var/awas/`

Benutzer für VLC anlegen (Passwort: vlc)
`adduser vlc`

Manuell starten und testen:
`pm2 start /root/awas/app.js --name awas -- 8080`

App should run.

Überprüfen:
`pm2 status`

Wenn alles ok und korrekt gestartet, Autostart aktivieren:
`pm2 save`

`pm2 startup systemd`
