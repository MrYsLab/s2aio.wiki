From a command or terminal window, simply type:
**s2aio**

The s2aio command accepts the following options:
```
usage: s2aio [-h] [-c CLIENT] [-l LANGUAGE] [-p COMPORT]

optional arguments:
  -h, --help   show this help message and exit
  -c CLIENT    default = scratch [scratch | snap | no_client]
  -l LANGUAGE  1=English(default) 2=Chinese(zh-CN) 3=Chinese(zh-TW)
               4=Dutch(NL) 5=French(FR) 6=German(DE) 7=Greek(GR) 8=Korean(KO)
               9=Italian(IT) 10=Portuguese(PT) 11=Spanish(ES)
  -p COMPORT   Arduino COM port - e.g. /dev/ttyACMO or COM3
```
If no options are specified, and the [configuration file]() is left unmodified, Scratch will be automatically started using English s2aio programming blocks.


See Customizing Startup to see how to start Scratch with a different language version for the s2aio blocks.

For Snap! users, see Starting s2aio for Snap!

