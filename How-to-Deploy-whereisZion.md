Server run mqtt server using python and client publish mqtt message. Meanwhile, server host web page.

## mqtt server

```
    sudo mosquitto -c mosquitto.conf
    # actually it is started on boot by upstart, in /etc/init/mosquitto.conf
    sudo service mosquitto start # this is the right way to do
```

## http server

```
    # start listener and http server
    export FLASK_APP=server.py
    nohup python -m flask run --host=0.0.0.0 &
```

## mqtt server side client

```
    # use crontab to run detect script every other minute
    * * * * * python ~/whereisZion/atSchool.py
```

## mqtt router side client

```
    # use crontab to run detect script every other minute
    # python ~/git/whereisZion/atHome.py
    # turns out that python2.7.9+ is not supported on my openwrt, not for paho-mqtt either, I change to bash
    * * * * * ~/whereisZion/home.sh
```

## crontab
```
    # for OpenWrt, cron is not enabled by default
    /etc/init.d/start
    /etc/init.d/enable
```