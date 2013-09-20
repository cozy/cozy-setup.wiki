# Update workflow

## Full update
```bash
sudo cozy-monitor light-update data-system
sudo cozy-monitor light-update home
sudo cozy-monitor light-update proxy
sudo supervisorctl stop cozy-controller
sudo pkill -9 node
sudo npm -g update cozy-controller 
sudo supervisorctl start cozy-controller
```

## Application update
```bash
sudo cozy-monitor light-update <app>
```

## Common workflow
```bash
sudo supervisorctl stop cozy-controller
sudo pkill -9 node
sudo supervisorctl start cozy-controller
```


## 20/09/2013
With the new data-system (which blocks unauthorized requests), cozy-controller configuration should be change. Configuration file, **/etc/supervisor/conf.d/cozy-controller.conf**, should be equal to :
```bash
[program:cozy-controller]
autorestart=true
command=cozy-controller -u --per 755 --auth
environment=NODE_ENV="production"
redirect_stderr=true
user=root
```
