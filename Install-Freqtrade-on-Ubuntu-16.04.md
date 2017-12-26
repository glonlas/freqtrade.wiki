## Ubuntu intallation

### Prepare Ubuntu 16.04
This bot requires Python 3.6 and TA-LIB

**Install Python 3.6**
```bash
add-apt-repository ppa:jonathonf/python-3.6
apt-get update
apt-get install python3.6 python3.6-venv
```


**Install TA-LIB**
Official webpage: https://mrjbq7.github.io/ta-lib/install.html
```bash
wget http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz
tar xvzf ta-lib-0.4.0-src.tar.gz
cd ta-lib
./configure --prefix=/usr
make
make install
cd ..
rm -rf ./ta-lib*
```

### Setup the project
```bash
git clone git@github.com:gcarq/freqtrade.git
cd cryptobot/
git checkout custom_setup
python3.6 -m venv .env
source .env/bin/activate

pip3.6 install -r requirements.txt
pip3.6 install -e .
pip3.6 install hyperopt
```

## Create config
```bash
cp config.json.example config.json
```
Do not forget to put the bot in Dry-run `"dry_run": true,` otherwise it will start to buy and sell coins.
For more detail read README.md


## Start the bot
```bash
python3.6 ./freqtrade/main.py -c config.json --dynamic-whitelist
```

## Update from the repot and start the bot
```bash
git pull; pip3.6 install -r requirements.txt; pip3.6 install -e .; python3.6 ./freqtrade/main.py -c config.json
```