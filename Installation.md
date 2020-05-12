### Installation:

_Use Python 3 to install and run the Bot, Python 2 support could be broken._

1. Install Pillow prerequisites:
```
apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk
```

2. Get the project and install my requirements:
```
git clone --recurse-submodules https://github.com/v1nc/butter_bot/
pip install -r butter_bot/requirements.txt
```

3. Go to project sources and give execution permission to usage scripts:
```
cd butter_bot/sources
chmod +x run status kill
```

4. Specify Telegram Bot account Token (get it from @BotFather) in "constants.py" file:
```
Change 'TOKEN' : 'XXXXXXXXX:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
```
5. Edit `OWNER` and `OWNER_NAME` to match your account details!

6. Start a private chat with me, so I can notify you about stuff.

### Usage:

To ease usage, a run, status and kill scripts has been provided.

- Launch the Bot:
```
./run
```

- Check if the script is running:
```
./status
```

- Stop the Bot:
```
./kill
```
