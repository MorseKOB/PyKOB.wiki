# pykob — Morse code modules

**Source code:** [pykob](https://github.com/MorseKOB/PyKOB/tree/master/pykob)

`pykob` is a package that collects several modules to support Morse code software:
* `pykob.config` to read and set configuration information
* [pykob.kob](https://github.com/MorseKOB/PyKOB/wiki/pykob.kob#pykobkob--key-and-sounder-support) to control a key and sounder
* [pykob.morse](https://github.com/MorseKOB/PyKOB/wiki/pykob.morse#pykobmorse--text-to-morse-and-morse-to-text-conversion) to convert Morse code to and from text
* [pykob.internet](https://github.com/MorseKOB/PyKOB/wiki/pykob.internet#pykobinternet--connect-to-remote-stations-over-the-internet) to communicate with remote stations in Morse code over the internet
* `pykob.newsreader` to extract text from an RSS news feed
* `pykob.log` to log status and error messages.

There is also a package-level attribute, `pykob.VERSION`, that returns the version number of the `pykob` package.
