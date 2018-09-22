Server run mqtt server using python and client publish mqtt message. Meanwhile, server host web page.

## server

```
    sudo mosquitto -c mosquitto.conf
    # actually it is started on boot by upstart, in /etc/init/mosquitto.conf
    sudo service mosquitto start # this is the right way to do
```

## server

```
    # use crontab to run detect script every other minute
    python ~/git/whereisZion/atSchool.py
    
    # start listener and http server
    export FLASK_APP=server.py
    nohup python -m flask run --host=0.0.0.0 &
```

## router

```
    # use crontab to run detect script every other minute
    python ~/git/whereisZion/atHome.py
```