# landingpage
serve at port 80 to route viewers on to the various parts of the server

### setup
```bash
cd $HOME
git clone https://github.com/zacherywalter/landingpage
# serve landingpage with:
# python -m http.server 80

# add some lines to crontab
line="@reboot sudo python -m http.server 80 --directory /$HOME/landingpage"
(crontab -u $(whoami) -l; echo "$line" ) | crontab -u $(whoami) -
     
```

