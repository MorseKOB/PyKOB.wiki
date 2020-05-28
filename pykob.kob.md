# pykob.kob — key and sounder support

**Source code:** [pykob/kob.py](https://github.com/MorseKOB/PyKOB/blob/master/pykob/kob.py)

This module defines a class whose objects correspond to a key and sounder. Either or both may be attached to the computer by a serial port.
* Key inputs can be processed synchronously by using the _key_ function, or asynchronously by specifying the optional _callback_ parameter.
* The speakers may be used as a simulated sounder, in addition to or instead of a real sounder, by setting the audio parameter to _True_.
* The echo parameter should be set to _True_ if a sounder driver is used rather than a loop interface.
* This module requires pySerial if the serial port is used, and PyAudio if the simulated sounder is used.

## KOB class

_class_ pykob.kob.**KOB**(_port=None, audio=False, echo=False, callback=None_)
* _port_: device name or None; typical device names are 'COM3' for Windows or '/dev/ttyUSB0' for Linux
* _audio_: send simulated sounder audio to the speakers (_True_ or _False_)
* _echo_: cause sounder output to follow key input (_True_ or _False_)
* _callback_: function called whenever a [code sequence](Code-sequences#code-sequences) is received from the key

### KOB methods

KOB.**key**()
* returns a [code sequence](Code-sequences#code-sequences) received from the key

KOB.**sounder**(_code_)
* _code_: the [code sequence](Code-sequences#code-sequences) to be sent to the sounder

KOB.**callback**(_code_)
* _code_: a [code sequence](Code-sequences#code-sequences) received from the key