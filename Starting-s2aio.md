The s2aio command accepts the following options:
```
usage: s2aio [-h] [-c CLIENT] [-l LANGUAGE] [-p COMPORT] [-b BASE_PATH] [-v]

optional arguments:
  -h, --help    show this help message and exit
  -c CLIENT     default = scratch [scratch | snap | no_client]
  -l LANGUAGE   1=English(default) 2=Chinese(zh-CN) 3=Chinese(zh-TW)
                4=Dutch(NL) 5=French(FR) 6=German(DE) 7=Greek(GR) 8=Korean(KO)
                9=Italian(IT) 10=Portuguese(PT) 11=Spanish(ES)
  -p COMPORT    Arduino COM port - e.g. /dev/ttyACMO or COM3
  -b BASE_PATH  Python File Path - e.g. /usr/local/lib/python3.5/dist-
                packages/s2aio
  -v            Print version and Python path
```
* CLIENT

  The client option determines if Scratch, Snap! or neither is automatically started after s2aio initializes. The "no_client" option allows the user to manually start the client of their choice.

* LANGUAGE

  This option is for Scratch only. The default language selected for the s2aio programming blocks is English. Another language can be selected at start up by using the -l option. This option uses a number to specify the language. So for example, if you would like to start Scratch with French programming blocks, you would start s2aio with the following command:
```
s2aio -l 5
```
The default language can be changed by modifying the configuration file as described [here]().
* COMPORT

Normally, s2aio auto-detects the Arduino comport. It does this for Windows, Linux and MAC. If for some reason, the port is not detected properly, you can use this option to explicitly select the comport.
For example, if you wish to use COM24 in Windows, you would start the program with the following command:
```
s2aio -p COM24
```

* BASE_PATH

The installation directory for the s2aio package files is auto-detected. If you wish to override auto-detection, use this option to explicitly specify the base path directory for the package.
```
s2aio -b /usr/local/lib/python3.5/dist-packages/s2aio
```

* -v

This will print the s2aio version number, release date, and path to the s2aio library files

```
~$ s2aio -v

s2aio version 1.4 - 16 Nov 2015
Python path = /usr/local/lib/python3.5/dist-packages/s2aio
```