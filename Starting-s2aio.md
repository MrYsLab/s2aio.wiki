The s2aio command accepts the following options:
```
usage: __main__.py [-h] [-c CLIENT] [-l LANGUAGE] [-p COMPORT] [-b BASE_PATH]
                   [-s SLEEPER] [-v] [-r RPI]

optional arguments:
  -h, --help    show this help message and exit
  -c CLIENT     default = scratch [scratch | snap | no_client]
  -l LANGUAGE   1=English(default) 2=Chinese(zh-CN) 3=Chinese(zh-TW)
                4=Dutch(NL) 5=French(FR) 6=German(DE) 7=Greek(GR) 8=Korean(KO)
                9=Italian(IT) 10=Portuguese(PT) 11=Spanish(ES)
  -p COMPORT    Arduino COM port - e.g. /dev/ttyACMO or COM3
  -b BASE_PATH  Python File Path - e.g. /usr/local/lib/python3.5/dist-
                packages/s2aio
  -s SLEEPER    Set timeout to allow Scratch to initialize.
  -v            Print version and Python path
  -r RPI        Set to TRUE to run on a Raspberry Pi

```
**IMPORTANT NOTE:** The **language** option is only available for Scratch clients.

For details on starting s2aio for Scratch click [here](https://github.com/MrYsLab/s2aio/wiki/Starting-And-Customizing-s2aio-for-Scratch).

For details on starting s2aio for Snap! click [here]
(https://github.com/MrYsLab/s2aio/wiki/Starting-And-Customizing-s2aio-for-Snap!).
