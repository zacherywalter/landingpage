# landingpage
primitive html to serve server contents at port 80 
to route viewers happily to server services

### setup
```bash
cd $HOME
git clone https://github.com/zacherywalter/landingpage
# serve landingpage by hand with:
# sudo python3 -m http.server 80 --directory "$HOME/landingpage"

# start it at boot: port 80 needs root, so add the line to root's crontab
# ($HOME is expanded now, to your home, not root's)
line="@reboot /usr/bin/python3 -m http.server 80 --directory $HOME/landingpage"
(sudo crontab -l 2>/dev/null; echo "$line") | sudo crontab -
```

