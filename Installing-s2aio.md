Make sure that you have an internet connection.

For **Windows users**, open a command window and type:

**pip install s2aio**

For **Linux users**, open a terminal window and type:

**sudo pip3 install s2aio**

This command will install s2aio and all of its required libraries. An executable file will be installed on the execution path for easy startup.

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