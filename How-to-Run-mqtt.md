for this project, server run mqtt server using python and client publish mqtt message.

server

    sudo mosquitto -c mosquitto.conf

server

    python inSchool.py
    
    export FLASK_APP=server.py
    python -m flask run --host=0.0.0.0

router

    python atHome.py