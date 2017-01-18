##Installation

`pip install betfairlightweight`

Install the library by downloading [the source](https://github.com/LiamPa/betfairlightweight/archive/master.zip), navigate in the terminal to the folder containing **betfairlightweight** and then run:

```python
python setup.py install
```

If you want to install to anaconda run the following:

```python
python setupconda.py install
```

##Application Key

Application keys are required from [betfair](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/Application+Keys), these can be provided to the client or added to your .bashprofile:

```bash
export username = "appkey"
```

##Certificates
Certificate files are also required from [betfair](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/Non-Interactive+%28bot%29+login), the directory can be provided to the client or they need to be placed in /certs.